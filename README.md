# node-fullstack-skeleton-backend

> Base 仓库地址：<https://gitee.com/flyme-baobao/node-fullstack-skeleton>
> 仓库地址：<https://gitee.com/flyme-baobao/node-fullstack-skeleton-backend>

前后端分离小型项目：前端持有静态壳（`client/index.html`）与 **SPA 路由**，**htmx** 做局部交互；后端 **Express** 只提供 `/page/*`（页面片段）与 `/api/*` 接口；**Vite + Tailwind CSS** 负责前端构建与 HMR（开发双端口，生产由 Express 托管 `dist-client`）。

> 💡 开发/提交/版本同步规范请看 [**docs/development-standards.md**](docs/development-standards.md)（GitHub 为主仓库、Gitee 为镜像的同步约定）。
>
> 💡 Docker 镜像构建 / 本地启停 / 日常运维命令请看 [**docs/docker.md**](docs/docker.md)。

本工程是 **Express + Vite** 的实践项目，完整串起「后端 Express 出片段/接口 + 前端 Vite 壳/构建/HMR」的前后端分离开发链路。

## 技术栈选型

| 层 | 选型 | 说明 |
|---|---|---|
| 后端框架 | Express 5 | 纯后端服务：`/page/*` 页面片段 + `/api/*` 接口 |
| 模板引擎 | EJS | 片段外壳 `app-layout.ejs`（注入前端 `#root`）+ partial / page 拆分 |
| 前端交互 | htmx 2 | 通过 `hx-*` 属性做局部交换 |
| 样式 | Tailwind CSS | utility-first，按需生成，和模板类名兼容 |
| 构建 / HMR | Vite 8 | 双端口 dev server；Vite 提供 SPA shell、模块 transform 与 HMR |
| 国际化 | i18next + i18next-http-middleware | URL 参数 / Cookie / Accept-Language 三层语言探测 |
| 数据库 | PostgreSQL 16（`postgres:16-alpine`）+ node-pg | 原生 pg 驱动（无 ORM），连接池实现 `db/postgres.ts`（`db/index.ts` 聚合导出 postgres + redis），SQL 落 `db/sql/` 文件由 `loadSql` 加载；建表走 `npm run db:init` 幂等脚本 |
| 缓存 | Redis 7（`redis:7-alpine`）+ @redis/client | 官方底层驱动，连接管理 `db/redis.ts`（启动 connect+PING 探测、退场 disconnect），业务侧经 `createRedisCache()` 缓存接口使用；compose 注入 `REDIS_URL`，本地用 `REDIS_HOST/PORT/PASSWORD` 拼装 |

## 目录结构

```
project-root/                           # 当前仓库根目录（占位名，取决于 clone 目录名）
├─ server/                           # Node 后端业务
│  ├─ src/
│  │  ├─ adapter/                    # 基础设施适配层（把外部能力接入业务）
│  │  │  └─ webCtx.ts               #   WebContext 标准化请求/响应上下文（controller 只依赖它）
│  │  ├─ constants/                 # 常量
│  │  │  ├─ api.ts                  #   PAGE_PREFIX('/page') / API_PREFIX('/api')
│  │  ├─ controller/                 # HTTP 控制器（业务错误在此 throw HttpError）
│  │  │  ├─ todo.controller.ts        #   待办：API + 局部片段 + 整页
│  │  │  ├─ page.controller.ts        #   页面渲染与重绘（/page/body）
│  │  │  └─ locale.controller.ts      #   语言切换（/api/change-language）
│  │  ├─ service/                    # 业务服务层
│  │  │  └─ todo.service.ts
│  │  ├─ repository/                 # 纯业务数据 CRUD 封装（原生 pg 参数化 SQL 直连 PostgreSQL）
│  │  │  └─ todo.repository.ts
│  │  ├─ db/                         # 后端数据库底层基建目录（原生 node-pg 驱动，无 ORM）
│  │  │  ├─ sql/init.sql            #   建表 DDL（幂等，npm run db:init 执行）
│  │  │  ├─ index.ts                # 数据库模块聚合出口（connect / disconnect）
│  │  │  ├─ postgres.ts             # 全局唯一 pg 连接池（连接 / 断开）
│  │  │  ├─ redis.ts                # Redis 底层连接与配置
│  │  │  └─ db.config.ts            # 数据库全局参数配置
│  │  ├─ dto/                        # 数据传输对象
│  │  │  └─ todo.dto.ts
│  │  ├─ i18n/                      # i18next 核心配置
│  │  │  ├─ config.ts               #   i18next 初始化与语言检测配置
│  │  │  ├─ error-defs.ts           #   错误词条映射（HttpError 反查 message / status）
│  │  │  └─ locales.ts              #   语言包加载
│  │  ├─ locales/                   # 语言包 JSON 资源
│  │  │  ├─ en-US.json
│  │  │  └─ zh-CN.json
│  │  ├─ middleware/                  # Express 中间件
│  │  │  ├─ requestId.middleware.ts   #   requestId 生成 + X-Request-Id 回写
│  │  │  ├─ i18n.middleware.ts        #   语言解析与 res.locals 桥接（t / currentLocale）
│  │  │  ├─ render.middleware.ts      #   res.renderPage 多层布局组装
│  │  │  ├─ fragment.middleware.ts    #   htmx 标记注入 / res.render 片段重写 / /partials 防直访
│  │  │  ├─ staticSpa.middleware.ts   #   托管构建产物静态资源
│  │  │  └─ error.middleware.ts       #   统一错误出口（HttpError 映射）
│  │  ├─ routes/                     # 业务路由（list.ts / locale.ts / pages.ts）+ 业务路由装配
│  │  ├─ runtime/                    # 进程级运行时
│  │  │  ├─ processErrors.ts        #   unhandledRejection / uncaughtException 兜底
│  │  │  └─ shutdownRuntime.ts      #   注册退场逻辑到进程信号（SIGTERM / SIGINT）
│  │  ├─ types/                      # 类型定义
│  │  │  └─ render.ts
│  │  ├─ utils/                     # 通用工具
│  │  │  ├─ logger.ts               #   零依赖 JSON 结构化日志
│  │  │  ├─ asyncHandler.ts         #   async 路由错误转运（.catch(next)）
│  │  │  ├─ gracefulShutdown.ts     #   退场：关闭 HTTP 监听与 socket
│  │  │  └─ listenWithRetry.ts      #   入场：EADDRINUSE 时重试监听端口
│  │  ├─ legacy/                      # 旧实现留存（render-fragment.ts / render-page.ts）
│  │  ├─ views/                      # 服务端视图模板层（EJS）
│  │  │  ├─ layouts/                #   app-layout.ejs 全局布局骨架
│  │  │  ├─ pages/                  #   业务页面（index.ejs / listPage.ejs）
│  │  │  └─ partials/               #   公共片段（item.ejs / list.ejs）
│  │  └─ 根文件：app.ts / index.ts / paths.ts / views.ts / express.d.ts
├─ client/                           # 前端源码：html / Sass / TS / 组件
│  ├─ index.html                     # Vite SPA 入口壳（提供 html/head 全局壳）
│  ├─ vite.config.ts                 # Vite 构建 / 代理配置（读 vite.constants.ts / vite.utils.ts）
│  ├─ vite.constants.ts / vite.utils.ts
│  ├─ public/                        # Vite 静态资源（favicon.ico 等）
│  └─ src/
│     ├─ main.ts                     # 前端入口（样式 + bootstrap 装配）
│     ├─ bootstrapFlow.ts           # 启动装配：串行加载各模块并按依赖顺序执行
│     ├─ index.d.ts                 # 全局类型声明（window.I18n / window.htmx / StringMap）
│     ├─ components/                # UI 组件（同步函数 + 异步模板加载）
│     │  ├─ confirm.ts             #   确认弹窗 + htmx:confirm 拦截（showConfirm / handleHTMXRequestConfirm）
│     │  ├─ toast.ts               #   全局 Toast 提示（showToast）
│     │  ├─ loading.ts             #   请求 Loading（预载模板 + 全局视口遮罩 show/hide）
│     │  └─ loading.scss           #   Loading 样式（.loading-spinner / .loading-region / .loading-overlay）
│     ├─ constants/                 # 常量
│     │  └─ api.ts                 #   PAGE_PREFIX('/page') / API_PREFIX('/api')
│     ├─ htmx/                      # htmx 装配与生命周期
│     │  ├─ index.ts                #   initHtmx：加载 htmx.org → window.htmx + 挂载生命周期
│     │  └─ mountHtmxLifecycle.ts  #   全生命周期事件订阅（confirm/4xx/网络错误/422 等）
│     ├─ i18n/                      # 国际化（前端取词 / 语言切换）
│     │  ├─ translate.ts            #   从 window.I18n 取词条 t()（支持 {{var}} 插值）
│     │  └─ language.ts            #   语言菜单 initLanguageSwitcher / 拉语言包 initLanguagePack
│     ├─ router/                    # SPA 路由
│     │  └─ spaRouter.ts           #   setupSpaRouter：a 拦截 + pushState 补丁 + 首屏加载
│     ├─ templates/                 # 模板按需加载 + 独立 html 模板
│     │  ├─ index.ts               #   loadTemplate（Vite import.meta.glob 惰性拆包）
│     │  ├─ confirm.html
│     │  └─ toast.html
│     ├─ utils/                     # 通用工具
│     │  ├─ logger.ts              #   前端日志工具
│     │  └─ escapeHtml.ts          #   HTML 转义（防 XSS 注入，支持 i18n 兜底）
│     └─ main.scss / tailwind.css   # 样式入口
├─ test/                             # 测试
│  └─ routes/home.test.ts
├─ docs/                             # 文档
│  ├─ development-standards.md / docker.md / ci-cd-yunxiao.md
│  └─ knowledge/                     # 知识点备忘
├─ scripts/                          # Node 构建/开发脚本（.js，兼顾 Windows）
│  ├─ build-client.js               # 仅构建前端产物
│  ├─ build-server.js               # 编译后端 + 拷贝 .ejs/.json 等静态资源
│  ├─ dev-client.js                 # 读 .env.development → 启动 Vite
│  └─ vite-utils.js
├─ dist-client/ / dist-server/       # 构建产物目录（已 gitignore）
├─ Dockerfile                        # 后端服务镜像构建文件（ARG MODE 控制调试构建）
├─ docker-compose.yml                # 全局容器编排（base：app + postgres + redis）
├─ docker-compose.develop.yml / docker-compose.local.yml / docker-compose.test.yml
├─ docker-compose.develop.local.yml  # 容器内开发：Postgres + Redis + builder 阶段 App
├─ tsconfig.base.json                # 全局 TS 基础配置（前后端共用）
├─ tsconfig.json / tsconfig.server.json
├─ package.json
├─ .env.example                      # 环境变量字段模板（入库）
├─ .env(.development / .development.local) # 本地按模式自建（已 gitignore，不入库）
└─ CI/CD 相关目录（.github / .gitee / .yunxiao / .workflow）
```


> 💡 **数据库目录说明**：`server/src/db/`（含 `sql/init.sql`、`postgres.ts`、`redis.ts`、`db.config.ts`）已接入 PostgreSQL（**原生 node-pg 驱动**，无 ORM）与 Redis（**@redis/client**）：`db/postgres.ts` 创建全局唯一连接池，`db/redis.ts` 统一管理 Redis 连接，`db/index.ts` 聚合导出两者；`repository/todo.repository.ts` 直接书写参数化 SQL（`$1` 占位符防注入）；表结构由 `db/sql/init.sql` 定义，执行 `npm run db:init` 幂等建表，原理与改表约定见 [docs/db-workflow.md](docs/db-workflow.md)。

## 启动方式（双端口开发）

开发模式采用**双端口双进程**架构。宿主机开发的 `SERVER_PORT` / `VITE_PORT` 从 `.env.development` 读取（`.env.example` 示例 `3000` / `5173`，请同时写明；漏配 `SERVER_PORT` 时 Express 兜底 `3000`、Vite 代理目标兜底 `3006`，端口会对不上）；全容器开发读 `.env.development.local`。模式和命令见 [Docker 手册](docs/docker.md)。

- **后端 Express**：端口 `SERVER_PORT`，渲染 EJS、提供 `/api/*` 与 htmx 局部片段，并托管构建产物静态资源
- **前端 Vite**：端口 `VITE_PORT`，浏览器唯一入口；开发时只把 `/api/*`、`/page/*` 代理到 Express，其余模块请求、静态资源与 `index.html` 均由 Vite 自身处理

`server/src/index.ts` 不以 middleware 方式加载 Vite，Node(Express) 只做后端、不负责启动前端开发进程。

### 纯 SPA 边界（命名空间约定）

开发态采用纯 SPA 分工：

- **Express 后端保留**：`/api/*`、`/page/*`
- **Vite 前端负责**：`/`、`/src/*`、`/@vite/*`、`/node_modules/*`、`/public/*` 暴露出的静态资源，以及其它所有前端模块/资源请求

这条边界的重点不是“前端不能请求后端接口”，而是：

- 前端静态资源目录、public 文件、源码访问路径**不要使用** `/api` 或 `/page` 作为前缀
- 新增前端资源时，避免出现 `/api/logo.svg`、`/page/app.css` 这类路径
- 因为开发态 Vite 已把这两个前缀保留给后端代理，若前端占用它们，请求会被转发到 Express 而不是由 Vite 提供

一句话：`/api`、`/page` 是**后端保留命名空间**，不是前端静态资源命名空间。

### Vite 代理分流：前缀代理

双端口下浏览器只访问 `VITE_PORT`。当前分流策略很直接：只代理后端保留前缀，其余请求全部留在 Vite。

实际配置（`client/vite.config.ts`）：

```ts
server: {
    port: vitePort,
    proxy: {
        '/api': { target: `http://localhost:${backendPort}`, changeOrigin: true },
        '/page': { target: `http://localhost:${backendPort}`, changeOrigin: true },
    },
},
appType: 'spa',
```

> ⚠️ **易踩坑**：由于 `/api`、`/page` 已被保留给后端代理，前端不要把静态资源、public 文件或源码访问路径设计成这两个前缀，否则开发态会被错误代理到 Express。

```bash
npm install              # 首次安装依赖（含 dotenv）
npm run dev              # 同时启动后端(Express:SERVER_PORT) 和 Vite
npm run dev:server       # 仅启动后端
npm run dev:client       # 仅启动前端（Node 脚本：读 .env.development → 启动 Vite，不等待后端）
npm run build:client     # 仅构建前端产物到 dist-client/（js/*.js + assets/style.*.css），production 模式（无 sourcemap）
npm run build:client:dev # 同上，但用 --mode development 构建，产物带 sourcemap 便于调试
npm run build:server     # 编译后端到 dist-server/（tsc + 拷贝 .ejs/.json 等静态资源）
npm run build:all        # 前后端一起构建（build:server && build:client）
npm run db:init:dev      # 建表（宿主机开发）：NODE_ENV=development 读 .env.development，与 npm run dev 同环境
npm run db:init          # 建表（通用）：跟随 NODE_ENV——非生产读 .env.development（LOCAL_DOCKER=1 读 .local）；生产容器内用注入的 DATABASE_URL
npm test                 # 运行测试
```

### 数据库命令用途（原生 SQL，无 ORM）

这些命令执行同一个脚本 [scripts/db-init.js](scripts/db-init.js)：连接数据库执行 [server/src/db/sql/init.sql](server/src/db/sql/init.sql)，幂等建表（`CREATE TABLE IF NOT EXISTS` 兜底），只补缺失对象、不动已有数据，可重复执行。

- `npm run db:init:dev`：宿主机开发专用。显式 `NODE_ENV=development`，读取本地 `.env.development` 取连接参数（`DATABASE_URL` 或 `DB_*` 分量拼装），与 `npm run dev` 同环境，不受终端残留 `NODE_ENV` 影响。
- `npm run db:init:dev:docker`：容器内开发专用。显式 `NODE_ENV=development` 和 `LOCAL_DOCKER=1`，读取 `.env.development.local`，须在 `dev-fullstack-app` 容器内执行。
- `npm run db:init`：通用形式。跟随当前 `NODE_ENV`——非生产读 `.env.development`（有 `LOCAL_DOCKER=1` 则读 `.env.development.local`）；生产（容器内 `NODE_ENV=production`）不读任何 `.env*` 文件，直接用 compose 注入的 `DATABASE_URL`。

### 本地开发启动顺序

先选一套开发模式。**宿主机跑 Node（Docker 只起 Postgres + Redis）**，准备 `.env.development`（库/缓存 host 为 `127.0.0.1`）后：

1. `docker compose --env-file .env.development -f docker-compose.develop.yml up -d --wait`（等 Postgres/Redis healthy）
2. 首次启动（或 init.sql 有新增建表语句）时执行一次 `npm run db:init:dev`
3. 启动应用：通常直接执行 `npm run dev`；如果只调后端，则执行 `npm run dev:server`

**容器内开发（`docker-compose.develop.local.yml`）** 是一套独立的 Compose（自含 Postgres、Redis、App），不是 base 的覆盖文件。准备 `.env.development.local`（库/缓存 host 为 `postgres` / `redis`），按 [Docker 手册的容器内开发场景](docs/docker.md) 构建启动、在 `dev-fullstack-app` 内执行 `db:init:dev:docker`，浏览器访问 `http://localhost:<VITE_PORT>`。两套开发环境使用相同的 Compose project 和容器名，**先停一套再切另一套**；挂载、轮询与端口口径见手册。

宿主机开发可以按场景理解：

- **改了表结构**：先起 Postgres / Redis，把变更同步进 [server/src/db/sql/init.sql](server/src/db/sql/init.sql) 后执行 `npm run db:init:dev`，再执行 `npm run dev`
- **没改表结构**：起完 Postgres / Redis 后，通常直接执行 `npm run dev` 即可

推荐顺序：

- 本地开发改表结构：先修改 [server/src/db/sql/init.sql](server/src/db/sql/init.sql)，再执行 `npm run db:init:dev`（幂等，可重复执行）
- 生产发布：数据库就绪后执行 `npm run db:init`（幂等），再启动新版本服务

更完整的原理与执行顺序说明见 [docs/db-workflow.md](docs/db-workflow.md)。

> `npm run dev` 由 `concurrently -k` 并发拉起两个进程；其中 `dev:client` 用 `scripts/dev-client.js` 加载 `.env.development` 后直接启动 Vite，**不等待或轮询后端端口**。后端还没监听时，代理可能暂时报错，等 Express 起来后再试。开发时浏览器访问 **http://localhost:${VITE_PORT}**；Express 由 `node --watch-path=server/src` 在后端源码变更时自行重启，Vite 由自己的 dev server 做前端热更。

### Docker 构建时动态注入 mode

镜像里若要走调试构建（带 sourcemap），通过 `Dockerfile` 的 `ARG MODE` 在 build 时注入（默认 `production`）：

- **直接 `docker build`**：

  ```bash
  docker build -t node-fullstack-skeleton --build-arg MODE=development .
  ```

- **经 `docker-compose.yml` + `docker-compose.local.yml`（`up -d --build`）**：后者是 base 的覆盖文件，不能单用；`build.args.MODE` 已从环境变量/machine 插值，临时导出一个即可：

  ```bash
  MODE=development docker compose -f docker-compose.yml -f docker-compose.local.yml up -d --build
  ```

不传/不设 `MODE` 默认 `production`（无 sourcemap）。`MODE` 只控制构建产物；上述组合仍是单端口生产运行时，没有 Vite HMR。详见 [Docker 手册的 local 场景](docs/docker.md)。


### 开发态进程生命周期（退场 / 入场）

开发模式是**两个独立进程**：Express 只做后端，Vite dev server 由 `concurrently` 拉起。这里描述的退场/入场只针对 Express 进程。

服务端源码变更时，Express 由 `node --watch-path=server/src` 重启，旧进程退场、新进程入场之间存在一个短暂交接窗口：

1. **退场**：旧进程收到 `SIGTERM`（watch 重启）或 `SIGINT`（用户 `Ctrl+C`）后，尽快关闭 HTTP server 与现有 socket。
2. **入场**：新进程启动时，若旧进程还没完全释放端口，新的 `server.listen(port)` 可能先遇到 `EADDRINUSE`，此时需要短暂重试。

本项目把这两个阶段拆成两个独立 util：

| 阶段 | 文件 | 作用 |
|---|---|---|
| 退场 | `server/src/utils/gracefulShutdown.ts` | 关闭旧进程的 HTTP 监听与 socket，尽量缩短旧进程占端口时间 |
| 入场 | `server/src/utils/listenWithRetry.ts` | 新进程监听端口时若遇到 `EADDRINUSE`，稍等后重试，避免因为旧进程晚几百毫秒释放端口而直接崩掉 |

`server/src/runtime/shutdownRuntime.ts` 只负责把 Express 的退场逻辑注册到进程信号；Vite 已独立成前端进程，不再由 Express 管理它的资源。

可以把它理解为：

- `createGracefulShutdown` 负责让旧进程**尽快放手**
- `node --watch-path=server/src ...` 负责把新进程**重新拉起来**
- `listenWithRetry` 负责让新进程在旧进程还没完全放手时**先别崩**

注意：`listenWithRetry` 重试的是当前新进程里的 `server.listen(port)`，不是进程重启本身。真正结束旧进程并拉起新进程的，是 `node --watch-path=server/src ...` 这条启动链路。

其中 `SIGINT` 只代表“用户手动结束当前进程”，通常不会自动拉起新进程，所以一般不会进入 `listenWithRetry` 的重试链路；`SIGTERM` 则更常见于 watch 重启，后续才会有新进程入场。

## 国际化（i18n）方案

语言切换与翻译由 **i18next + i18next-http-middleware** 在服务端完成，模板里通过 `<%= t('key') %>` 取翻译，语言包放在 `server/src/locales/` 下的 JSON 文件。

### 语言探测优先级

`i18next-http-middleware` 的 LanguageDetector 按以下顺序探测当前语言（顺序可通过 `detection.order` 配置）：

1. **URL 查询参数** `?lang=`（如 `/?lang=en-US`）——最高优先级，来自语言切换链接
2. **Cookie**（`lang`）——探测到语言后自动写回 cookie，保证后续 htmx 局部刷新时语言一致
3. **请求头** `Accept-Language`——浏览器默认语言

以上都探测不到或语言包缺失时，回退到 `fallbackLng`（`zh-CN`）。

### 语言码归一化

浏览器发送的 `Accept-Language` 写法五花八门（小写、缺区域、乱序），通过 `supportedLngs` + `nonExplicitSupportedLngs` 把它们统一归一到应用支持的语言：

```js
supportedLngs: ['zh-CN', 'en-US'],  // 白名单：只允许这两种语言码，其余一律回退 fallbackLng
nonExplicitSupportedLngs: true,     // 允许“纯语言码”（如 zh / en）按前缀匹配到列表内的完整码
```

| 请求语言 | 匹配机制 | 结果 |
|---|---|---|
| `zh-CN` / `zh-cn` | 大小写不敏感精确匹配（默认行为） | `zh-CN` |
| `zh`（无区域） | `nonExplicitSupportedLngs` 前缀匹配 | `zh-CN` |
| `en` / `en-US` / `en-us` | 同上 | `en-US` |
| `zh-TW` / `ja-JP` 等 | 被 `supportedLngs` 白名单拦下 | 回退 `zh-CN` |

> ⚠️ 前缀匹配按数组顺序取「第一个以该码开头的完整码」。**如果将来同时加入 `zh-CN` 与 `zh-TW`，`supportedLngs` 里谁排在前，纯 `zh` 就归谁**，请把想作为默认中文的放前面。

### 语言切换如何工作

页头导航通过自定义语言下拉菜单（`src/language.ts`）切换语言，**全程无刷新、无页面跳转**：

1. 点击菜单项 → 拦截 `<a>` 默认跳转，SDK 层调用 `switchLanguage(lang)`；
2. **POST `/api/change-language`**：服务端把新的 `lang` 写入 cookie，并返回该语言的语言包 `{ i18nJson, isSuccess }`；前端同步更新 `window.I18n`；
3. **GET `/page/body`（htmx.ajax）**：利用 htmx 取回当前页面主体片段，以 `innerHTML` 整块换进 `#root`（不重载整页、不重新执行脚本，只替换页面内已翻译的文本）；
4. 同步 `<html lang>` 属性；
5. 重新绑定语言下拉菜单（`initLanguageSwitcher()`，因为 `#root` 已是新 DOM）。

### 页内结构约定

得益于 `app-layout.ejs` + `#root` 的页面结构，语言切换只需让服务端用对应语言包重渲染当前页面的带壳片段（`/page/body` 路由），取下整块 `root` 内容替换即可，无需刷新页面；全局 `<html>/<head>` 壳由 Vite 产出的 `index.html` 提供。

> 语言包以 `window.I18n` 注入供前端使用；页面正文由 htmx 局部替换，其余脚本（htmx、样式）不重复加载。

### 传统跳转式（备选）

若不需要无感换语言，可退化为 URL query 方式：

- 选择语言后跳转到 `/?lang=...`，语言随 URL 参数请求发送到服务端；
- 服务端据此确定语言，并写入 `lang` cookie，同时用对应语言包渲染整页（此方式会整页刷新）。

### 模板中的用法

在任意视图（含 partials）中直接使用：

```ejs
<%- t('nav.home') %>
<%= t('todos.count', { count: 12 }) %>   <!-- 支持插值 -->
```

`res.locals.t` 与 `res.locals.currentLocale` 在中间件中按 `req.t / req.i18n.language` 注入，`html lang` 等场景直接取 `currentLocale`。

## 渲染与片段中间件

页面组装由安装于 `server/src/middleware/` 的渲染中间件完成，业务路由只关心「要整页还是片段」：

- **整页**：`res.renderPage(meta.view, { ... })` —— 内容 + `app-layout` 外壳，整体注入 SPA 静态壳 `index.html`。
- **片段（无刷新重绘，如语言切换）**：`res.renderPage(meta.view, { ... })` —— 保留 `app-layout` 外壳，由 front end htmx 整块替换 `#root`。
- **局部元素片段**（待办增删改）：`res.render('partials/…', ...)` —— 由 `fragment` 中间件**自动关闭外壳**，无需手写。

相关文件与中间件：

| 文件 | 导出 | 作用 |
|---|---|---|
| `middleware/fragment.middleware.ts` | `injectFragmentFlagMiddleware` / `fragmentRenderMiddleware` / `protectPartialsRoute` | htmx 标记注入、`res.render` 片段重写、`/partials·` 防直访 |
| `middleware/render.middleware.ts` | `renderPageMiddleware` | 挂载 `res.renderPage` 多层布局组装 |
| `middleware/i18n.middleware.ts` | `i18nRequest` / `localeBridge` | i18n 语言解析与 `res.locals` 桥接 |

> ⚠️ **挂载顺序不可颠倒**：`injectFragmentFlag → fragmentRender → protectPartials('/partials/*') → renderPage`。详细约定见 [**docs/development-standards.md**](docs/development-standards.md)。

## HMR 说明

- **前端**：`client/src/main.ts` 及它引入的 `tailwind.css` / `main.scss`、组件等改动 → 开发态的 Vite 做 HMR 或模块更新；完整刷新后才能确认最终页面效果。
- **后端视图**：`server/src/views/*.ejs` 在开发态修改后，保存并刷新页面查看变化（模板不走 Vite HMR）；`server/src` 的路由、service 等代码改动由 `node --watch-path=server/src` 在宿主机的开发模式自动重启（容器开发用 `tsx watch`）。

## 请求链路与日志

从请求进来到错误出口，全链路靠 **`requestId` 串联**，日志按它分组排查。

### requestId 中间件（`middleware/requestId.middleware.ts`）

每个请求用 `crypto.randomUUID()` 生成唯一 `req.requestId`，并回写 `X-Request-Id` 响应头，供前端/日志按请求追溯。需在业务路由**之前**挂载（`app.ts` 放在 body 解析之后）。

### 结构化日志（`utils/logger.ts`）

零依赖（不引 pino/winston）的 JSON 结构化日志——每行一个 JSON 对象 `{ ts, level, msg, ...meta }`，便于 grep 或按字段过滤：

```ts
import { logger } from '../utils/logger.js';
logger.info('create todo', { requestId: req.requestId, title });
logger.error('[unhandledRejection]', { name, message, stack });
```

`error` / `warn` 走 `console.error/warn`，其余走 `console.log`。若后期要升级文件/级别/轮转，只需改本文件，不影响调用方。

### 进程级兜底（`runtime/processErrors.ts`）

`main()` 之前调用 `installProcessErrorGuard()`（`index.ts` 顶部）：

- `unhandledRejection`：异步 promise 被拒没人 catch，记日志但不立刻退出（可能是单个请求故障，仍可恢复）。
- `uncaughtException`：同步异常冒到顶层、进程状态可能已损坏，记日志后置 `process.exitCode = 1`，交给 `node --watch-path=server/src` / Docker 重启，避免带病运行产生更难排查的问题。

## 控制器与 WebContext 适配层

controller 既可用**传统 `req/res`**（局部片段 `res.render('partials/…')`），也可走**标准化 `WebContext`**（`adapter/webCtx.ts`）。

`createWebCtx(req, res)` 把请求侧（`params/query/body/locals`）与响应侧（`status/send/json/sendHtml/render/renderPage/setHeader/cookie/end`）包装成统一上下文对象，controller 只依赖 `WebContext` 类型而不直接摸 `req/res`，将来替换 Web 框架（Hono / Fastify / Koa…）只需换 `createWebCtx` 一个实现。

## 统一错误处理

**业务错误只在 controller 层 `throw new HttpError({ status, code })`**，由全局中间件统一映射成响应；service / repository 只返回可空结果（`null` / `undefined` / `boolean`），middleware 只发响应，均不抛 HTTP 错误。

错误码分两层登记：`constants/response-codes.ts` 集中登记 `HTTP_STATUS`（常用 HTTP 状态码）与 `BUSINESS_CODE`（数字业务码，格式 `xxyyy`：3 位 HTTP 状态 + 2 位序号，如 `40001`，协议值冻结）；`i18n/error-defs.ts` 的 `ERROR_DEFS` 做词条映射，`code` / `status` 引用上述常量。`HttpError` 构造时按 `code` 反查得到 `message`（i18n key）与 `status`。controller 只需 `new HttpError({ status, code })`，无需自带文案。

controller 若为 **async**，路由须用 `asyncHandler` 包裹：async 抛错会变成 rejected Promise，Express 捕获不到；`asyncHandler` 用 `.catch(next)` 把错误转进错误管道。async handler 里**任何** `throw`（含 `HttpError`、`await` 失败、`render`/`renderPage` 内部异常）都由它兜转，无需为渲染单独处理。同步路由的渲染错误则走 Express 原生 `next(err)` 链路，不需要 asyncHandler。`asyncHandler` 是路由装配工具，放在 `utils/`（不在 error.middleware），属于错误发生前的上游转运。

- `errorHandler`：唯一错误出口——`HttpError` 按其 `status` 发响应，未知异常记日志 + `500`。
- `notFoundHandler`：路由未命中的 `404` 兜底；业务「资源不存在」的 `HttpError(404)` 走 `errorHandler`，不落入此层。
- 挂载位置：`mountRoutes` 末尾（`notFoundHandler` → `errorHandler`），二者是整条请求管道的兜底。
- 响应形态：htmx / 浏览器导航 → 纯文本片段；fetch 等 API → `JSON { error }`。客户端在 `client/src/htmx/mountHtmxLifecycle.ts` 的 `beforeSwap` 阶段**只放行 422**（`shouldSwap=true`、`isError=false`），让表单校验错误就地渲染到目标；其余 4xx/5xx 保持默认不 swap，由 `responseError` 经 `client/src/utils/errorHandle.ts` 弹 toast。注释中的事件时序以实际版本与注册处理器为准。

详见 [docs/development-standards.md](docs/development-standards.md) §9「统一错误处理」。
