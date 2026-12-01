# SaaS 接入示例

本仓库提供四个独立前端示例和聊天 Rust 服务。当前前端源码统一采用 qiankun 标准 `bootstrap`、`mount`、`update`、`unmount` 生命周期，使用 SDK 3.0.0 的 MicroProps 2.0 授权上下文；平台接入配置为 `HTML + TRUSTED`。

另有[独立标准 OIDC BFF 与机器 CLI](oidc-rp/README.md)：它直接使用通用 `openid-client` 库完成 Discovery、code＋S256、ID Token、UserInfo、refresh、撤销和签名登出接收，可以单独打开和部署。该示例只需要运营方提供的公开协议配置及自身凭据文件，不使用宿主 SDK、内部 Rust crate 或数据库。它独立安装和测试，不进入下述四个 qiankun 静态候选包。

| 目录 | 应用编码 / 生命周期导出名 | 页面与能力 | 前端端口 | 独立 API 端口 |
| --- | --- | --- | --- | --- |
| [micro-vue](#vue-微应用) | `vue-workshop` | Vue 3、菜单与角色查询 | 3005 | 使用平台 API |
| [micro-jquery](#jquery-微应用) | `legacy-jquery` | jQuery、遗留页面接入、菜单查询 | 3006 | 使用平台 API |
| [websocket](#socketio-聊天微应用) | `websocket-chat` | React、匿名 Socket.IO 聊天 | 3007 | 3008 |
| [report-center](#独立报表中心) | `report-center` | React、角色查询与运行时通信 | 3009 | 使用平台 API |

## 系统基线

本仓库按全新系统基线维护，各示例的软件版本和依赖以各自的 manifest 与锁文件为准；平台登录使用 SSO/OIDC BFF，独立 OIDC 示例按自身协议运行。历史验收结果不能代表当前版本通过。

## 工具与启动

工具基线由 `.node-version`、`.nvmrc`、`rust-toolchain.toml` 和各 `package.json` 约束：Node.js 24.22.1、npm 11.16.0、Rust 1.97.0。先用 `node --version`、`npm --version`、`rustc --version` 确认终端实际命中的工具。

从本仓库根目录启动所需前端，例如：

```sh
npm --prefix micro-vue ci
npm --prefix micro-vue run dev
```

其他前端对应 `micro-jquery`、`report-center`、`websocket`。各示例独立安装依赖，没有仓库根 package 或跨示例统一启动器。聊天 API 的配置与启动见其说明。公开认证流程仅由独立的 `oidc-rp` 演示；旧 OAuth 演练及其设备授权、密码授权、平台 callback 代理已退役。

Vue/jQuery 的开发服务器直接交付 classic 脚本；报表中心和聊天前端使用构建监听加静态预览，交付 UMD。都不向 qiankun 入口注入浏览器原生 ESM/HMR 客户端；修改代码后在平台重新加载应用。

## 接入约定

宿主通过 qiankun 加载 HTML，生命周期只在 `props.container` 内挂载；平台授权信息完整放入 `props.platform`。不要将 qiankun 的 `container`、`name` 或本地服务扩展并入 MicroProps DTO。应用编码必须与平台登记和上下文中的 `appCode` 一致。

```js
import { loadMicroApp } from 'qiankun'

const application = loadMicroApp({
  name: 'vue-workshop',
  entry: 'http://127.0.0.1:3005/',
  container: '#micro-app-container',
  props: { platform: microProps },
})
await application.mountPromise
await application.update({ platform: nextMicroProps })
await application.unmount()
```

这里的 `microProps` 和 `nextMicroProps` 由真实宿主生成，包含应用令牌、用户、租户、组织、权限、菜单、路由、主题、期限、`contextEpoch`、`signal` 和平台回调。示例不提供伪造平台授权的启动方式。上下文取消与应用卸载必须由宿主执行，以终止旧身份的请求和视图；qiankun 在可信同页环境中运行。

Vue/jQuery、报表中心的 `/api/external/*` 请求发送到浏览器当前平台来源。跨域 HTML 入口的静态 CORS 不会自动代理业务 API。聊天使用单独公开 endpoint；标准 OIDC RP 使用自己的 HTTPS 来源和会话，具体要求见其文档。

## 构建、发布与来源校验

每个前端的 `npm run build` 生成自己的 `dist/`。完整发布 `dist` 到新的不可变版本目录，保留相对资源路径、准确 MIME 和缺失资源的真实 404；跨域加载时允许实际宿主来源访问 HTML、JS、CSS。HTTPS 宿主需要 HTTPS 静态入口和业务服务。应用版本与 SDK 版本分别管理。

SDK 活跃副本来自独立 `saas-micro-app-sdk/releases/3.0.0`，WebSocket 的 `vendor/micro-app-sdk/2.0.0/` 保留为历史归档。仓库根 `dependencies.lock.json` 固定四处 SDK 副本及来源元数据，执行：

```sh
node scripts/check-inputs.mjs
```

`SOURCE.json` 或 `micro-sdk.SOURCE.json` 记录基线提交、实际文件 SHA-256 和 `workingTree`。当前 `workingTree: true` 表示副本包含 SDK 工作树中的未提交迁移内容，不能据此声称已发布版本经提交归档。升级应审阅 SDK 版本、同步副本和来源摘要、更新锁定清单，再运行测试。

`websocket/artifacts/retired-release-1.0.0/` 和 `websocket/artifacts/websocket-chat-1.0.0.zip` 是旧交付档案，不能作为当前 qiankun 发布包。历史归档不进入当前产物门禁和候选包。

四个工程构建完成后，在仓库根验证和生成新的本地候选：

```sh
node scripts/verify-delivery.mjs
node scripts/package-candidates.mjs <新候选名称>
node scripts/verify-candidate.mjs artifacts/candidates/<新候选名称>
```

门禁只读取表中四个当前 `dist`，用禁用执行和外部加载的 HTML DOM 解析处理注释、实体及无引号属性，再检查 classic HTML/相对资源、实际逐脚本执行的四个生命周期、局部挂载、SDK 1/2 上下文拒绝和携带 UUID v7 身份的 SDK 3 上下文接受。构建输出的 `build-provenance.json` 记录源码、public/vendor、包锁及共享构建配置的 SHA-256，以及实际 Node/npm 版本；输入变化或 Node 构建版本不符合当前基线时，门禁要求重建。

候选输出到 `artifacts/candidates/<名称>/`，每个应用包含完整静态文件及逐文件 SHA-256 清单，汇总清单记录 Git 基线、工作树状态、验证器、依赖锁和构建输入摘要。`verify-candidate.mjs` 复核候选文件及其与当前输入的一致性。已有候选目录禁止覆盖；候选不代表已部署或业务授权验收。

## 验证

安装依赖后，在仓库根执行与 CI 对应的前端检查：

```sh
node scripts/check-inputs.mjs
npm --prefix micro-vue test
npm --prefix micro-jquery test
npm --prefix report-center test
npm --prefix websocket test
npm --prefix oidc-rp ci --ignore-scripts
npm --prefix oidc-rp run check
npm --prefix oidc-rp test
```

CI 构建四个前端、运行当前产物门禁并上传候选，对聊天 Rust 服务执行格式检查和 `cargo test --locked`，并独立验证 OIDC RP 与机器 CLI。聊天的 Playwright 测试需单独运行，不属于默认 `npm test`。测试覆盖生命周期、上下文更新、容器作用域、请求清理、classic/UMD 交付、静态 404、标准 OIDC RP 的协议及凭据边界；真实平台授权、真实 OAuth 客户端及双客户端聊天仍需在目标环境验收。

## Vue 微应用

此示例使用 Vue 3.5.43 global 构建和 classic HTML 接入 qiankun。应用编码和最终导出名为 `vue-workshop`，使用 SDK 3.0.0 / MicroProps 2.0，展示菜单、角色、权限与平台导航通信。

### 开发与检查

使用 Node.js 24.22.1、npm 11.16.0，在 `micro-vue` 目录执行：

```sh
npm ci
npm run dev
```

默认入口为 `http://127.0.0.1:3005/`，端口冲突时退出。通过平台加载以取得真实上下文；单独打开页面不生成身份或自动挂载业务视图。开发模式不注入 ESM/HMR，修改后在平台重新加载应用。

```sh
npm test
npm run test:qiankun
npm run build
npm run preview
```

`npm test` 执行业务、生命周期、真实 Vue/SDK 逐脚本沙箱及 HTTP 交付用例；`test:qiankun` 执行名称匹配 qiankun 的子集。构建输出 `dist/`，预览端口同为 3005。

### qiankun 接入

平台登记应用编码 `vue-workshop`、`HTML + TRUSTED` 和已授权菜单。宿主调用方式：

```js
import { loadMicroApp } from 'qiankun'

const app = loadMicroApp({
  name: 'vue-workshop',
  entry: 'http://127.0.0.1:3005/',
  container: '#micro-app-container',
  props: { platform: microProps },
})
await app.mountPromise
await app.update({ platform: nextMicroProps })
await app.unmount()
```

完整 MicroProps 放入 `props.platform`，其中 `appCode` 必须一致。qiankun 的 `name` 仅标识加载实例。入口查找 `props.container` 内的 `#app`；缺失容器或平台上下文会拒绝挂载。

HTML 顺序为 Vue global 运行时、SDK classic 运行时、`app.js` 和最后的 `qiankun-entry.js`。后者导出标准 `bootstrap/mount/update/unmount`。Vue 官方文件的顶层 `var Vue` 在 qiankun 逐脚本函数作用域间不能直接共享，因此本地副本末尾保留 `window.Vue = Vue` 适配，将运行时暴露给当前沙箱。升级 Vue 时需保留该适配和 MIT 许可证，并运行真实 vendor 沙箱用例。

业务通过当前平台来源的 `/api/external/menus`、`/api/external/roles` 查询，使用应用 Bearer token。Vite 静态服务不代理这些接口。宿主提供用户、租户、组织、权限、期限与取消 signal，路由和主题通过 update 推送。授权签名变化取消旧请求并清除旧业务结果；卸载清理 Vue 根、计时器和授权监听器。

### 发布与 SDK 升级

只发布完整 `dist/`，可置于 `/sub-apps/vue/versions/<版本号>/`。相对资源路径适合版本目录；静态服务需正确 MIME、允许实际宿主来源的 CORS、HTTPS 入口，以及缺失脚本的真实 404。公开文件不能包含后端 secret。

SDK 固定副本为 `public/vendor/micro-sdk.js`，来源与 SHA-256 在 `public/vendor/micro-sdk.SOURCE.json`，仓库根锁定文件为 `dependencies.lock.json`。当前 `workingTree: true` 表示所用 SDK 包含未提交迁移字节。升级先审阅来源与实际文件，同步摘要后运行仓库根 `node scripts/check-inputs.mjs` 及本示例测试、构建。应用版本与 SDK 版本分别管理。

## jQuery 微应用

此示例将 jQuery 3.7.1 页面通过 classic HTML 接入 qiankun。应用编码和最终导出名为 `legacy-jquery`，使用 SDK 3.0.0 / MicroProps 2.0，演示平台上下文、菜单查询、通知与导航，以及授权变更后的请求取消。

页面事件委托绑定在本应用挂载容器，避免依赖事件冒泡到宿主 `document`；卸载只清理本容器的 `.mfjq` 事件。菜单请求使用 SDK 当前上下文并在身份切换后取消旧请求。“向主应用发通知”调用宿主 `onNotify` 显示 Toast，不写入持久收件箱；失效上下文不能继续调用。

### 开发与检查

使用 Node.js 24.22.1、npm 11.16.0，在 `micro-jquery` 目录执行：

```sh
npm ci
npm run dev
```

默认入口为 `http://127.0.0.1:3006/`，端口已占用时直接失败。通过平台加载入口以获得授权上下文；单独打开 HTML 不会自动挂载业务视图。开发模式关闭 HMR，修改后重新加载微应用。

```sh
npm test
npm run test:qiankun
npm run build
npm run preview
```

`npm test` 包括业务上下文、真实 jQuery/SDK 逐脚本沙箱、生命周期和 Vite HTTP 交付测试；`test:qiankun` 只执行名称匹配 qiankun 的用例。`build` 输出 `dist/`，`preview` 在 3006 端口预览构建结果。

### 宿主接入

平台应用设置为 `HTML + TRUSTED`，登记准确入口和已授权菜单。宿主示例：

```js
import { loadMicroApp } from 'qiankun'

const app = loadMicroApp({
  name: 'legacy-jquery',
  entry: 'http://127.0.0.1:3006/',
  container: '#micro-app-container',
  props: { platform: microProps },
})
await app.mountPromise
await app.update({ platform: nextMicroProps })
await app.unmount()
```

`microProps` 必须由宿主生成，`appCode` 为 `legacy-jquery`。入口只接收嵌套的 `props.platform`，查找 `props.container` 内的 `#app`，拒绝直接展开的 MicroProps。qiankun `name` 可用于标识加载实例，不能代替授权上下文中的应用编码。

HTML 脚本顺序为 `vendor/jquery.min.js`、`vendor/micro-sdk.js`、`app.js`、`qiankun-entry.js`。最后一个脚本导出 `bootstrap/mount/update/unmount`；不要改成模块入口或将 SDK 当作生命周期注册器。普通路由、主题更新保留界面状态，授权签名或宿主 signal 变化会取消旧请求并清除旧查询结果。卸载释放请求、计时器、jQuery 事件和授权监听器。

页面通过 SDK 请求当前浏览器来源的 `/api/external/menus`，携带当前应用 Bearer token。平台负责提供该 API、应用授权与上下文；Vite 静态服务器没有业务 API 代理。应用不自行保存平台令牌或刷新平台会话。

### 发布与依赖维护

完整发布 `dist/` 到新的版本目录，例如 `/sub-apps/jquery/versions/<版本号>/`。入口内资源是相对路径；静态服务器必须正确返回脚本 MIME、允许实际宿主来源获取资源，并让缺失文件返回 404。HTTPS 平台应登记 HTTPS 入口。不要发布源码、私有配置或 `node_modules`。

SDK 字节和来源说明位于 `public/vendor/micro-sdk.js` 与 `public/vendor/micro-sdk.SOURCE.json`，仓库根 `dependencies.lock.json` 固定摘要。`workingTree: true` 表明当前副本含 SDK 未提交迁移内容。升级后在仓库根运行 `node scripts/check-inputs.mjs`，再执行 `micro-jquery` 的测试和构建。jQuery 副本及许可证随静态包交付；逐脚本测试验证其全局导出只写入当前应用的沙箱。

## 独立报表中心

报表中心是独立 React 微应用，提供组织授权上下文、角色查询、导航/通知回调、计时器与组件状态演示。应用编码和 UMD 导出名为 `report-center`，通过 qiankun `HTML + TRUSTED` 接入，不依赖宿主 React、UI 别名或平台仓库源码。

### 启动和构建

使用 Node.js 24.22.1、npm 11.16.0，在 `report-center` 目录执行：

```sh
npm ci
npm run dev
```

入口为 `http://127.0.0.1:3009/index.html`。`dev` 监听源码构建后提供静态预览；修改后需在平台重新加载，无浏览器 ESM/HMR。单独打开 HTML 仅显示通过平台打开的提示。

```sh
npm run build
npm test
npm run preview
```

`build` 先执行 TypeScript 检查，再将 React、图标、本地组件和 SDK 构建为 `dist/report-center.umd.js` 与 `dist/report-center.css`。静态 HTML 来自 `public/index.html`，依赖许可证写入 `dist/licenses/`；`preview` 使用 3009 且端口冲突直接退出。

### 平台接入与生命周期

```js
import { loadMicroApp } from 'qiankun'

const application = loadMicroApp({
  name: 'report-center',
  entry: 'http://127.0.0.1:3009/index.html',
  container: '#micro-app-container',
  props: { platform: microProps },
})
await application.mountPromise
await application.update({ platform: nextMicroProps })
await application.unmount()
```

`microProps` 为 SDK 3.0.0 的完整 MicroProps 2.0，`appCode` 为 `report-center`。适配器从 `props.platform` 读取授权信息，查找 `props.container` 内的 `#report-center-root`，只导出标准 `bootstrap/mount/update/unmount`。缺失、过期上下文或无效 update 会清除授权视图；后续有效上下文可恢复挂载。

默认路由为 `/micro/report-center`，`/micro/report-center/shared` 展示独立运行时和平台回调。路由与主题通过平台 update 同步，应用通过 `onNavigate` 请求导航。普通 update 保留 React 根、按钮计数和计时器；授权签名变化则取消旧角色请求并屏蔽旧结果。宿主取消、上下文/令牌到期、卸载会清理视图和计时器。

点击查询调用当前浏览器来源的 `GET /api/external/roles`，只发送应用 Bearer token，`credentials: omit`。API 路由与用户/租户/组织授权由平台提供；静态服务器 CORS 不代表业务 API 已配置。

样式以 `.saas-report-center` 为作用域，Tailwind 内部属性使用报表专属前缀，主题写在应用节点上。qiankun 是可信同页执行方案，仍需审阅加载的应用代码与依赖。

### 交付与验证

完整发布 `dist/` 到新的版本目录，例如 `/sub-apps/report-center/versions/<版本号>/`。HTML 通过普通 `script` 加载 UMD，相对引用 JS/CSS；服务器需准确 MIME、静态 CORS、HTTPS 和缺失资源 404。不要将未知脚本请求回退为首页。

`npm test` 实际构建并在 jsdom 执行 UMD，检查生命周期导出、局部挂载、拒绝无效上下文、状态保留、请求取消与迟到响应、授权替换、计时器清理、版本目录 HTTP 交付、CSS 作用域和 SDK 产物清单。它不依赖真实数据库，也不替代平台联调。

固定 SDK 位于 `vendor/micro-sdk/`，`SOURCE.json` 记录来源基线、`workingTree` 和逐文件 SHA-256，`artifact-manifest.json` 描述产物。当前 SDK 包含工作树迁移内容。升级后更新仓库根 `dependencies.lock.json`，执行 `node scripts/check-inputs.mjs` 和本示例测试、构建。

## Socket.IO 聊天微应用

React / TypeScript 前端通过 qiankun HTML + UMD 接入，应用编码和生命周期导出名为 `websocket-chat`。独立 Rust API 提供匿名、无持久化的 Socket.IO 聊天；平台授权上下文控制微应用挂载期，聊天 API 不消费平台令牌。

### 本地启动

使用 Node.js 24.22.1、npm 11.16.0、Rust 1.97.0。以下命令均在本 `websocket` 目录执行。先启动 Rust API，保持终端输入开放，stdin EOF 或 Ctrl+C 会停服：

```powershell
$env:CHAT_ALLOWED_ORIGINS='http://127.0.0.1:3000,http://localhost:3000,http://127.0.0.1:3007,http://localhost:3007'
cargo run --locked --manifest-path backend/Cargo.toml
```

上例同时放行常见本地平台来源与独立页面来源；实际使用时填写浏览器平台的准确来源。另开终端：

```powershell
npm ci
$env:VITE_CHAT_ENDPOINT='http://127.0.0.1:3008'
npm run dev
```

前端默认 `http://127.0.0.1:3007/`，后端为 3008。`dev` 使用构建监听和静态预览，始终交付 classic UMD，不注入 ESM/HMR；修改后手动刷新。未配置 endpoint 时保持离线。配置值只允许无凭据、路径、查询、片段的 HTTP(S) 来源；Vite 从进程环境读取此唯一公开构建值，不读取 `.env`。

独立打开页面可演示匿名聊天，不生成平台身份。通过 qiankun 加载时由宿主调用生命周期；两种模式都需要用户点击 Connect，随后填写用户名并 Join Chat 才能发送消息。连接中断后需重新加入。

### 平台接入

在平台登记 `websocket-chat`，采用 `HTML + TRUSTED`。宿主加载示例：

```js
import { loadMicroApp } from 'qiankun'

const app = loadMicroApp({
  name: 'websocket-chat',
  entry: 'http://127.0.0.1:3007/',
  container: '#micro-app-container',
  props: { platform: microProps },
})
await app.mountPromise
await app.update({ platform: nextMicroProps })
await app.unmount()
```

应用只接收 `props.platform` 内的完整 SDK 3.0.0 / MicroProps 2.0，挂载于 `props.container` 内的 `#root`。qiankun 的 `name/container` 和服务扩展不混入平台上下文。菜单路径可登记为 `/micro/websocket-chat`，应用权限与当前组织授权由宿主处理。

主题和路由更新保留当前连接。token、授权签名或宿主 signal 变化会销毁旧 React 根和 socket，清空聊天状态；用户需再次连接、加入。上下文或 token 到期、撤销、无效更新及卸载会清理 socket 监听器、重连任务、计时器和授权监听器。CSS 限定 `.saas-websocket-chat`。

聊天使用 Engine.IO 根传输路径 `/`，与平台持久通知服务区分。不要将平台 Cookie、应用 token 或 OAuth secret 加入聊天 URL/参数。qiankun 在平台页面中执行，聊天 API 的 Origin 白名单须包含实际平台来源；静态 HTML 来源不会代替浏览器 Origin。

### 测试与构建

```sh
npm run typecheck
npm test
npm run build
npm run preview
cargo test --locked --manifest-path backend/Cargo.toml
```

`npm test` 包括构建、endpoint 配置、UMD/版本目录 HTTP 交付和生命周期用例。浏览器测试单独执行，支持使用已安装的 Edge：

```powershell
$env:SAAS_TEST_BROWSER='msedge'
npm run test:browser
```

也可使用项目 Playwright 的 chromium 等已安装浏览器；`PLAYWRIGHT_BROWSERS_PATH` 必须是绝对路径，默认缓存位于 `tests/.browsers`。浏览器用例构建真实 UMD 并拦截受控 Socket.IO 帧，覆盖连接、加入、消息、重连及 qiankun 撤权清理；它不替代真实 Rust 服务的双客户端通信验收。

### 发布与历史材料

`npm run build` 输出 `dist/index.html`、`assets/websocket-chat.umd.js` 和 CSS。完整复制 `dist/` 到新的不可变版本目录，按实际发布版本登记入口。保留相对资源、准确 MIME、静态 CORS、HTTPS 和缺文件 404。可将当前构建另存为全新 ZIP，不能用旧归档代表当前源码，也不要覆盖已发布版本。

`artifacts/retired-release-1.0.0/` 与 `artifacts/websocket-chat-1.0.0.zip` 保留早期交付字节；旧 HTML 仍是 `type="module"` 入口，不能作为当前 qiankun 交付包。截图也只属于历史材料，不证明当前平台已登记、已授权或服务可用。

SDK 固定副本位于 `vendor/micro-app-sdk/3.0.0/`，`SOURCE.json`、产物清单与仓库根 `dependencies.lock.json` 记录来源和摘要。当前 `workingTree: true` 表示包含未提交 SDK 迁移内容。升级后运行仓库根 `node scripts/check-inputs.mjs` 和本例检查。

本示例没有完整生产 Compose。Rust 服务仅绑定回环地址，生产需在同机设计受控 HTTPS/WebSocket 代理、明确 Origin 白名单和进程管理。协议、限额与后端配置见 [Rust API 说明](#socketio-聊天参考-api)。

### Socket.IO 聊天参考 API

这是独立 Rust / Axum / Tokio / socketioxide 工程，提供临时匿名聊天室，不依赖平台数据库或业务 crate。前端以 qiankun 运行时，平台授权只控制页面挂载期；本服务不验证平台 token，不提供账号认证和持久通知。

#### 运行与配置

使用仓库固定 Rust 1.97.0，在 `websocket/backend` 目录执行：

```sh
cargo run --locked
cargo test --locked
cargo build --release --locked
```

程序通过进程环境读取配置，不自动载入 `.env`。

| 变量 | 默认值 | 约束 |
| --- | --- | --- |
| `CHAT_BIND_ADDR` | `127.0.0.1:3008` | IP + 端口，只允许回环地址；测试可用端口 0 |
| `CHAT_ALLOWED_ORIGINS` | `http://127.0.0.1:3007,http://localhost:3007` | 逗号分隔的 1–16 个准确 HTTP(S) origin，无尾斜杠、路径、凭据、查询或通配符 |
| `CHAT_ALLOW_SANDBOX_ORIGIN` | `false` | 历史兼容开关，`true` 额外允许字面值 `null`；qiankun 接入保持 false |

qiankun 页面请求的 Origin 是实际平台来源。若本地平台为 3000，应在启动前把准确 3000 来源加入白名单。polling、WebSocket Upgrade 都经过 Origin 检查；多个 Origin 头或不在白名单的来源返回 403。没有 Origin 的非浏览器请求允许继续处理，因此 Origin 检查不能作为身份认证。

进程启动输出 JSON `ready` 事件及实际监听地址。stdin EOF 或 Ctrl+C 先关闭 Engine.IO 连接，再关闭 HTTP；通过进程管理器运行时要确保 stdin 的生命周期与预期一致。

#### 协议

Engine.IO 请求路径和 Socket.IO namespace 均为 `/`。该路径与平台的 `/socket.io` 持久通知入口不同。

| 方向 | 事件 | 数据 |
| --- | --- | --- |
| 客户端 → 服务 | `join` | `{ username }`，先加入再发消息 |
| 客户端 → 服务 | `message` | `{ username, content }`，用户名必须与本连接已加入身份一致 |
| 服务 → 客户端 | `users-list` | `{ users }` |
| 服务 → 全部连接 | `user-joined` / `user-left` | `{ user, message }` |
| 服务 → 全部连接 | `message` | `{ id, username, content, timestamp, type }` |
| 服务 → 请求连接 | `error` | 固定 `code` 和 `message`，拒绝无效负载 |

还保留 `test` → `test-response` 诊断事件。用户名与 socket 绑定，重复使用相同用户名加入同一连接不重复广播；改名需断开后重新加入。断线会移除成员，重连后需再次 join。

聊天室上限 256 个成员。用户名为 1–64 个字符、最多 256 字节，不能有首尾空格或控制字符；消息为 1–4096 个字符、最多 16384 字节。join/message 只接受符合字段定义的 JSON 对象，拒绝未知字段。传输负载和缓冲也有上限，详见 `src/server.rs`。

#### 验证和部署边界

单元测试覆盖配置、负载形状、连接身份与成员清理、文本和房间限额。真实 TCP、浏览器 CORS、TLS/WebSocket 代理及双客户端通信应另行联调。

服务本身仅允许回环监听，不能通过将 `CHAT_BIND_ADDR` 改为 `0.0.0.0` 暴露。生产演练需同机反向代理公开 HTTPS 根传输路径，支持 WebSocket Upgrade，并填写实际页面来源。没有随附可直接投产的 Compose、账号系统、历史存储或跨实例房间同步。前端接入见 [聊天微应用](#socketio-聊天微应用)。
