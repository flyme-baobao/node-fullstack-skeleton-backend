# Docker 部署与运维手册（Docker Operations Manual）

> 本文档收录本仓库 Docker 相关的**核心校验命令、本地标准启动工作流、日常运维命令**。
> 对应 5 份 Compose 文件：`docker-compose.yml`（生产基座+本地 base，镜像由 CI 提前构建）、`docker-compose.local.yml`（*差异覆盖*，仅将 `fullstack-app` 改为本地构建，需与 `docker-compose.yml` 组合使用）、`docker-compose.test.yml`（*差异覆盖*，仅将 `fullstack-app` 改为拉取已 push 的镜像，需与 `docker-compose.yml` 组合使用）、`docker-compose.develop.yml`（仅中间件，本机跑 Node）、`docker-compose.develop.local.yml`（独立 Compose，Postgres + Redis + App 全在容器内跑开发态，Node 也在容器内）。

---

## 1. 核心校验命令（必用）

启动任何 Compose 栈之前，先用它**校验渲染后的完整配置**，尽早暴露变量缺失 / 语法错误 / 引用不一致：

```bash
# 校验并查看渲染后的完整配置（申明 volumes/networks/services 是否合法、环境变量能否正确插值）
docker compose config

# 导出完整渲染配置用于问题排查 / 存档（后续可按 resolved.txt 逐项核对变量）
docker compose config > resolved.txt
```

> 💡 校验时按启动形态带齐文件和环境文件（见下文 env 分工）。例如本地 base + local：`docker compose -f docker-compose.yml -f docker-compose.local.yml config`；develop 栈：`docker compose --env-file .env.development -f docker-compose.develop.yml config`（`develop.local.yml` 同理换 `.env.development.local`）。若变量未填或写错，`config` 输出中会出现**空值 / 告警**，比 `up` 启动后再失败更早发现。

---

## 2. 本地标准启动工作流

### 0. 前置：环境变量从哪来（三套本地 env vs 生产 CI 注入）

本地不是一份 `.env` 通吃。先按启动形态选 env 文件：三份都被 `.gitignore` 忽略，仓库只跟踪 `.env.example` 字段模板；首次启动按下表复制并填值，库/缓存 host 不要填反。

| env 文件 | 谁读取 / 用来插值 | 使用场景 | 库 / 缓存 host |
|---|---|---|---|
| `.env.development` | 宿主机 Node：`npm run dev` / `dev:server` / `dev:client` / `db:init:dev`；Compose 用 `--env-file .env.development` 插值 | 宿主机 Node + `develop.yml`（Docker 只起中间件） | `127.0.0.1` |
| `.env.development.local` | 容器内 Node：`LOCAL_DOCKER=1` 时 `index.ts` / `dev-client.js` / `db-init.js` 读它；Compose 用 `--env-file` 插值 | `develop.local.yml`（Postgres + Redis + App 全在容器内） | `postgres` / `redis`（服务名） |
| `.env` | base / local / test 这套 Compose 默认插值；Node 开发进程不读；生产运行时也不读 | base + local / base + test（全容器模拟生产 / 验证镜像） | `postgres` / `redis`（服务名） |

> **本地 compose 命令**（`up` / `config`）会自动读取**当前目录的 `.env`** 做 `<VAR>` 占位插值，**无需**通过 `set -a && source .env && set +a` 手动加载进 Shell。用 `--env-file 文件` 是**替换**默认 `.env`，不是合并：develop 两套必须显式指定各自的 env。宿主机/容器 Node 要读 `.env.development` 还是 `.env.development.local` 由 `LOCAL_DOCKER` 决定，见各场景命令。
>
> **生产**：**不落 `.env` 文件**。运行期变量由部署流水线的 CI/CD Variables / Secrets 注入，经远程 shell `export` 后交给 compose。生产机上若调用 `source .env` 会因文件不存在而失败，切勿使用。当前仓库没有 `.gitlab-ci.yml` / `deploy_prod`：GitHub Actions 工作流的 deploy job 仍是注释状态，云效部署仍是可选样例；实际部署/建表以启用的流水线为准（见 [ci-cd-yunxiao.md](ci-cd-yunxiao.md)）。

### 生产无 `.env` 时，pg 驱动怎么拿到 DATABASE_URL

- 原生 pg 驱动没有 schema 文件：连接参数在 [server/src/db/db.config.ts](../server/src/db/db.config.ts) 里从**当前进程环境变量**读取（`DATABASE_URL`，或 `DB_*` 分量拼装），不是固定读某个 `.env` 文件。
- 生产场景下，Compose 会先用外部注入的 `DB_USER`、`DB_PASSWORD`、`DB_HOST`、`DB_PORT`、`DB_NAME`、`REDIS_PASSWORD`、`REDIS_HOST`、`REDIS_PORT` 把 [docker-compose.yml](../docker-compose.yml) 里的 `DATABASE_URL`、`REDIS_URL` 拼出来，再把结果注入 `fullstack-app` 容器进程。
- 因此即使生产机没有 `.env` 文件，只要 `fullstack-app.environment` 里成功注入了 `DATABASE_URL`，[server/src/db/db.config.ts](../server/src/db/db.config.ts) 就能正常通过 `process.env.DATABASE_URL` 读取到它。
- 同理，[server/src/db/db.config.ts](../server/src/db/db.config.ts) 里的 `process.env.REDIS_URL` 也会读取到 Compose 注入值。

```bash
# —— 本地（compose 自动读当前目录 .env 做插值，无需 source）——
docker compose config            # 校验渲染结果（.env 缺失变量会显示空值/告警）
docker compose up -d             # 启动
# 如果 .env 不在当前目录，显式指定：
docker compose --env-file .env config
docker compose --env-file .env up -d
```

> 💡 **生产注入替代品**：部署流水线将 CI 变量经 `ssh ... export` 注入远程 shell 再传给 compose，全程不依赖 `.env` 文件。当前仓库已无 `.gitlab-ci.yml`；详见 [github-ci.yml](../.github/workflows/github-ci.yml)（deploy job 当前为注释）与 [ci-cd-yunxiao.md](ci-cd-yunxiao.md)。

### 分场景启动

```bash
# ---- 1. 纯开发模式（本机跑 Node、Docker 仅启动中间件）----
# 适用：日常业务开发、热更新调试，无需容器打包。命令都在仓库根目录执行
# 固定三步顺序不可乱：①启动PG+Redis中间件 ②执行db:init:dev（首次/改表执行，脚本幂等）③启动本机Node；
# ⚠️②必须在③之前，否则服务启动探测连通但无表，业务请求500；①必须早于②，中间件未就绪db:init:dev直接报错；
# ⚠️compose插值默认只读 .env（容器里的 postgres/redis host 在宿主机连不上），develop 栈必须 --env-file 显式指定 .env.development；
# 准备 .env.development：DB_HOST/REDIS_HOST=127.0.0.1，SERVER_PORT/VITE_PORT 同时写明（示例 3000/5173）
docker compose --env-file .env.development -f docker-compose.develop.yml up -d --wait
# --wait 等 Postgres/Redis healthy 后，再在宿主机执行 db:init:dev 与 dev；dev:client 不等待后端端口
npm run db:init:dev
npm run dev          # 或只启服务端：npm run dev:server

# ---- 1b. 容器内开发（另一套模式：Postgres + Redis + App 全在 Docker，和上面二选一）----
# 独立 Compose，不是 base 的 override，不带 docker-compose.yml。与 1 共用 dev-postgres/dev-redis
# 及同一 project 名，先停 1 的 develop.yml 再起这套，不能同时 up。
# 准备 .env.development.local：DB_HOST=postgres / REDIS_HOST=redis（及 5432/6379），NODE_ENV=development
# App 的 ports 与容器内 dev server 都读其中的 SERVER_PORT / VITE_PORT，需一致
docker compose --env-file .env.development.local -f docker-compose.develop.local.yml up -d --build --wait
# --wait 等 App 容器运行后，在容器内建表：LOCAL_DOCKER=1 使脚本读 .env.development.local
docker compose --env-file .env.development.local -f docker-compose.develop.local.yml exec -T fullstack-app npm run db:init:dev:docker
# 原理（见该 Compose / Dockerfile / vite.config.ts）：构建 Dockerfile 的 builder 阶段；./ 挂到 /app，宿主改码直接进容器；
# /app/node_modules 用匿名卷覆盖，保留镜像 npm ci 装的依赖（改 package*.json 后需重建；需刷新匿名卷时加 --force-recreate --renew-anon-volumes）；
# LOCAL_DOCKER=1 切到 .env.development.local 并开启 Vite usePolling 与 tsx watch 轮询（不含按 OS 分支判断）；
# App 跑 npm run dev:docker：Express 由 tsx watch 重启，Vite 做前端 HMR；浏览器 http://localhost:<VITE_PORT>；没有 prod 的 dist-server 进程

# ---- 2. 本地全容器模拟生产（完整容器环境、本地构建镜像）----
#    适用：上线前本地全量自测、复现线上生产环境
#    local 是 override：必须与 base(docker-compose.yml) 合并，-f 后面的文件覆盖前面的 key。
#    公共内容（postgres/redis/ports/environment/healthcheck…）全部由 base 提供，local 只把
#    fullstack-app 从“CI 预构建镜像”覆盖为“本地 Dockerfile 构建”。
docker compose -f docker-compose.yml -f docker-compose.local.yml up -d --build

#     默认按生产 mode 构建（vite build 无 sourcemap）；
#     需要带调试信息（sourcemap）时，临时注入 MODE 构建参数：
MODE=development docker compose -f docker-compose.yml -f docker-compose.local.yml up -d --build
# ⚠️必须带--build，否则复用旧镜像，不会重新构建Dockerfile，出现代码修改不生效；
# MODE 只影响构建产物（sourcemap 等），运行时仍是 NODE_ENV=production，无 Vite HMR；改码后要重新构建并重建容器才生效
# --build仅生成镜像，建表是运行时操作；首次部署/down‑v重置数据卷/修改init.sql后容器内执行db:init，幂等，普通up/down无需重复执行；
# 容器NODE_ENV=production，不读取.env，使用compose注入DATABASE_URL，以服务名postgres访问数据库
docker compose -f docker-compose.yml -f docker-compose.local.yml exec -T fullstack-app npm run db:init

# 备选方案：up -d --build 之后发现 app 容器崩溃/退出、exec 无法进入时，run --rm 起临时容器执行
#（同一镜像同一环境变量，跑完自动删除）。前置：镜像必须先构建好（上面 up -d --build 已完成）。
# compose run 默认就不发布端口，不会与 app 的 3000 冲突，无需额外旗标；
# 若担心误启依赖可加 --no-deps（db:init 需连库，通常保持默认让 compose 自动带上 postgres/redis）
docker compose -f docker-compose.yml -f docker-compose.local.yml run --rm fullstack-app npm run db:init
# 建表完成之后，再重新拉起业务app
docker compose -f docker-compose.yml -f docker-compose.local.yml up -d fullstack-app

# ---- 3. 本地验证「已 push 的镜像」（拉取测试，不重新构建）----
# 适用：验证 CI 构建推送的镜像能否在本地整套跑起来（不改代码，纯验证镜像可用性）
# 与 local 同理：test 也是 override，仅把 fullstack-app.image 覆盖为 .env 的
# TEST_IMAGE_NAME（前置：在 .env 配完整镜像名含 tag，漏配会空值报错）。
docker compose -f docker-compose.yml -f docker-compose.test.yml up -d

# ---- 4. 停止 local / test 栈（保留数据卷）----
#    local 与 test 是 base + 各自 override，停哪套带对应文件；场景 1/1b 是各自独立的 develop 文件。
docker compose -f docker-compose.yml -f docker-compose.local.yml down
docker compose -f docker-compose.yml -f docker-compose.test.yml down
docker compose --env-file .env.development -f docker-compose.develop.yml down
docker compose --env-file .env.development.local -f docker-compose.develop.local.yml down

# ---- 5. 彻底清空 local / test 数据（测试重置使用，谨慎操作）----
docker compose -f docker-compose.yml -f docker-compose.local.yml down -v
docker compose -f docker-compose.yml -f docker-compose.test.yml down -v
# down 不需要环境变量插值（project 名由 develop.yml 的 name: 决定），带 --env-file 仅为命令统一
docker compose --env-file .env.development -f docker-compose.develop.yml down -v
docker compose --env-file .env.development.local -f docker-compose.develop.local.yml down -v

# ---- 6. 查询容器里面的环境变量 ----
docker ps
# 使用上一步 找到的 NAMES 字段 替换 POD_NAME (下面2个都行)
docker exec ${POD_NAME} printenv
docker inspect ${POD_NAME} -f '{{range .Config.Env}}{{.}}{{"\n"}}{{end}}'
```

### 场景速查表

| 场景 | 用哪个文件 | 命令 | Node 位置 | DB/Redis 访问地址 | db:init 时机 |
|---|---|---|---|---|---|
| 日常开发（本机跑 Node） | `docker-compose.develop.yml` | `--env-file .env.development up -d --wait` → `db:init:dev` → `npm run dev` | 宿主机 | `127.0.0.1`（须在 Node 侧适配）| 中间件 healthy 后、dev 前（宿主机执行） |
| 容器内开发（Postgres + Redis + App 全在容器内） | 独立 `docker-compose.develop.local.yml`（**不配** base） | `--env-file .env.development.local up -d --build --wait` → `exec -T fullstack-app npm run db:init:dev:docker` | 容器（`dev-fullstack-app`） | `postgres` / `redis`（服务名，读 `.env.development.local`）| App 容器运行后、浏览器访问前（`dev-fullstack-app` 内执行） |
| 本地全容器模拟生产 | `docker-compose.yml` + `-f docker-compose.local.yml` | `up -d --build` → `exec db:init` | 容器 | `postgres` / `redis`（服务名）| 首次起栈后（容器内执行） |
| 验证已 push 镜像 | `docker-compose.yml` + `-f docker-compose.test.yml` | `up -d` → `exec db:init` | 容器 | `postgres` / `redis`（服务名）| 首次起栈后（容器内执行） |
| 停止 local / test 栈 | base+local 或 base+test（与启动时一致） | `down` | — | — | 不需要 |
| 重置数据 | base+local 或 base+test（与启动时一致） | `down -v` | — | — | 重启后需重跑（数据卷已清空） |

> ⚠️ `docker-compose.develop.yml` 只有 Postgres + Redis；此时 Node 跑在宿主机，`.env.development` 里的 `DB_HOST` / `REDIS_HOST` 需为 `127.0.0.1`（应用通过该 env 读取）。容器内 App 用服务名 `postgres`/`redis`；两套 develop 互斥（先 `down` 当前套再起另一套），清卷用 `-v` 后要重跑对应建表命令。

---

## 3. 日常运维命令

```bash
# ---- 停止服务、保留数据卷（下次启动数据仍在）----
docker compose down

# ---- 停止服务、清空所有数据（仅测试环境 / 彻底重置使用，谨慎）----
docker compose down -v
```

> `down` 默认保留命名数据卷；`down -v` 额外删除数据卷，**数据不可恢复**，生产环境切勿使用。上面是不带上文 `-f` 的简例；实际按场景 4/5 带齐启动用的 `-f`（develop 两套各有自己的 Compose 文件）；普通重启不用再跑建表。

---

## 4. 生产栈数据库连接（本地模拟 / 生产主机通用）

> 本节讨论的是 **base（`docker-compose.yml`）**：在生产机由 CI/运维注入变量时就是生产栈；本地 base + local/test 起的也是同名的 `prod-postgres` 容器，**不是**连接远程生产服务器。其 `ports` 是**注释掉的**（端口不裸露宿主机），宿主机上的 Navicat / DBeaver 连不上，通常 `docker exec` 进容器内用 psql；本机也可用文末 socat 临时转发。

### 账号/库名的来源链

`prod_user` / `prod_business` 只是示例值；账号和库名是一条链的产物（本地模拟读 `.env`，真实生产由 CI 注入，不落文件）：

```
DB_USER=prod_user / DB_NAME=prod_business（本地 .env 或生产 CI 注入）
  → compose ${} 插值
  → postgres 镜像 environment（POSTGRES_USER / POSTGRES_DB）
  → 镜像首次初始化时用它们建出账号与库
```

`DATABASE_URL` 也是同一份变量拼的：
`postgresql://${DB_USER}:${DB_PASSWORD}@${DB_HOST}:${DB_PORT}/${DB_NAME}`（见 [docker-compose.yml](../docker-compose.yml)）。
改了 `DB_USER` / `DB_NAME` 并重建数据卷后，连接命令里的名字要跟着变（已有数据卷不会自动改名）：本地改 `.env`，生产改 CI 注入的变量。

### 进入生产栈的库

```bash
# ① 容器名直连（最稳：不依赖 compose 解析，生产机无 .env 也不受影响）
#    -it 用于交互式 psql；脚本/自动化场景改用 -T
#    ⚠️ Windows Git Bash（mintty）下 -it 会报 "the input device is not a TTY"，
#      必须加 winpty 前缀；PowerShell / CMD / Linux 直接可用
winpty docker exec -it prod-postgres psql -U prod_user -d prod_business

# ② 复用容器内已注入的 POSTGRES_USER / POSTGRES_DB，不硬编码账号（推荐）
winpty docker exec -it prod-postgres sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB"'

# ③ compose 按服务名进（在 base 栈上；本地 local/test 用 `-f docker-compose.yml -f docker-compose.<local|test>.yml`）
docker compose -f docker-compose.yml exec postgres psql -U prod_user -d prod_business

# ④ 非交互形态①（Git Bash 下无需 winpty）：只保留 -i、不分配 TTY；
#    不进交互提示符，psql 从 stdin 读 SQL（键入后回车执行，Ctrl+D 退出）
docker exec -i prod-postgres psql -U prod_user -d prod_business

# ⑤ 非交互形态②：对应 ② 的去 -t 版本，同样复用容器内注入的账号变量
docker exec -i prod-postgres sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB"'
```

> **非交互 / 脚本场景**：④⑤ 形态无 TTY，psql 不会进入交互提示符，而是从 stdin 读 SQL；
> 一次性 SQL 建议直接带 `-c`：
> `docker exec -i prod-postgres psql -U prod_user -d prod_business -c "SELECT count(*) FROM todos;"`
> 想进交互式 psql（有提示符 / 历史记录）必须用上面的 `-it` / winpty 形态。

### 退出方式速查

| 当前在… | 提示符 | 退出操作 | 说明 |
|---|---|---|---|
| psql 交互提示符 | `prod_business=#` | `\q` 或 `Ctrl+D` | 退出 psql，回到宿主机 shell；**不影响容器** |
| psql 正在执行长查询 | （无提示符） | `Ctrl+C` | 取消当前语句，回到 psql 提示符 |
| 容器 shell（Alpine） | `/ #` | `exit` 或 `Ctrl+D` | 退出 exec 会话；**容器照常运行** |
| socat 隧道（前台） | — | `Ctrl+C` | 断开隧道（加 `-d` 后台跑的不受影响） |

> 例行说明：以上操作退出的只是「本次 exec / 隧道」会话，postgres 服务一直在容器里跑，
> 随时可再 `docker exec` 进入；想真正停止服务请用对应的 `docker compose ... stop` / `down`（按启动时的 `-f`）。

> **容器名 vs 服务名**：`prod-postgres` 是 compose `container_name` 固定名（`docker exec` 用）；
> `postgres` 是 compose **服务名**，只在自定义网络（app-network）内解析，`docker exec` 用不了服务名——
> 按服务名必须走 `docker compose exec postgres`。

### socat 端口转发：宿主机 GUI 直连容器内 postgres

生产 postgres 的 `ports` 注释掉了，宿主机 Navicat / DBeaver 连不上。除了 `docker exec` 进容器用 psql，
还可以用 **socat 临时隧道**把容器内 5432 转发到宿主机回环端口，GUI 工具直连即可（仅本机目标；远程生产要在生产服务器上执行）：

```bash
# ⑥ socat 隧道：宿主机 127.0.0.1:5433 → 同网络内 prod-postgres:5432
#    --rm 用完即删；前台跑，Ctrl+C 断开；常驻加 -d
#    网络名 = compose project 名(默认目录名) + _ + compose 里定义的网络名(app-network)
#    prod-postgres 是 container_name，自定义网络内 DNS 可解析
# 先拉取 alpine/socat
docker pull alpine/socat
# 查询 网桥
docker network ls

docker run --rm -p 127.0.0.1:5433:5432 \
  --network node-fullstack-skeleton-backend_app-network \
  alpine/socat \
  tcp-listen:5432,fork,reuseaddr \
  tcp:prod-postgres:5432
```

> **参数拆解**：
> - `-p 127.0.0.1:5433:5432` — 宿主机 5433 → socat 容器内 5432（绑 127.0.0.1 只允许本机访问）
> - `--network ...app-network` — 加入 postgres 所在的自定义网络，socat 才能按容器名解析 prod-postgres
> - `tcp-listen:5432,fork,reuseaddr` — socat 在容器内监听 5432（fork 支持多连接、reuseaddr 复用端口）
> - `tcp:prod-postgres:5432` — 转发目标：同网络内 prod-postgres 容器的 5432
>
> **使用**：Navicat / DBeaver 填 `127.0.0.1` / 端口 `5433` / `prod_user` / `prod_business` 即可。
> **验证**：`psql -h 127.0.0.1 -p 5433 -U prod_user -d prod_business`（宿主机有 psql 时）。
>
> ⚠️ **前提**：① 栈在跑（`docker ps` 能看到 `prod-postgres`）；② 网络名正确
>（`docker network ls` 核对，示例中的 `node-fullstack-skeleton-backend_app-network` 是按仓库目录名推的；目录名或 project 变了就替换 `--network` 值）。
> 任意一个不对，socat 会解析失败直接退出。
>
> ⚠️ **在本地执行时，这是本地栈的隧道**：连的是本机 Docker 里跑的 postgres（local 栈模拟生产的那套），
> 不是远程生产服务器上的库。远程库需在**服务器本机**做同样操作，或给 compose 临时加 `ports`。

### 开发 vs 生产对照

| 环境 | 容器名 | 端口裸露 | 连接方式 |
|---|---|---|---|
| 开发 | `dev-postgres` | 有（`${DB_PORT}:5432` 映射到宿主机） | Navicat / DBeaver 直连，或 exec |
| 生产 | `prod-postgres` | 无（ports 注释掉） | exec 进容器内 psql，或 socat 隧道转发到宿主机 |

---

## 附：Compose 文件对照

| 文件 | 作用 | image 来源 | Node 进程位置 |
|---|---|---|---|
| `docker-compose.yml` | 生产部署 + 本地全容器模拟生产的 base | `${IMAGE_NAME}:${IMAGE_TAG}`（CI 预构建） | 容器 |
| `docker-compose.local.yml` | 差异覆盖（仅把 `fullstack-app` 改为本地构建） | `build: .` 本地构建 | 容器 |
| `docker-compose.test.yml` | 差异覆盖（仅把 `fullstack-app` 改为拉取已 push 的镜像） | `${TEST_IMAGE_NAME}`（.env 指定镜像） | 容器 |
| `docker-compose.develop.yml` | 纯开发中间件 | 官方镜像 | 宿主机 |
| `docker-compose.develop.local.yml` | 独立全容器开发（Postgres + Redis + App；`target: builder`、源码挂载、`LOCAL_DOCKER=1`） | 本地 Dockerfile 的 builder 阶段 | 容器 |
