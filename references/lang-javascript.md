# 语言适配:JavaScript / TypeScript

## 1. 识别标志

- **源文件扩展名**:`.js` `.mjs` `.cjs` `.ts` `.tsx` `.jsx`
- **构建/清单文件**:`package.json`(必备)、`tsconfig.json`(TS)、`pnpm-workspace.yaml`/`lerna.json`/`nx.json`(monorepo)
- **共存信号**:`import`/`require`、`package.json` 的 `dependencies`/`scripts`。

## 2. 典型模块布局

- 常见 `src/`,编译产物 `dist/`/`build/`;monorepo 用 `packages/*`(pnpm/yarn workspaces、Nx、Turborepo)。
- 模块边界:npm package + ES module 文件;后端(NestJS)按 module/controller/service 分层,前端按 feature/component 组织。

## 3. API 入口形式

- Express/Koa/Fastify:`app.get`/`router.post` 路由注册。NestJS:`@Controller` + `@Get`/`@Post` 装饰器。
- Next.js:`app/` 或 `pages/api/` 目录约定式路由。GraphQL:resolver + schema。
- 扫描:grep `app.get`/`router.`/`@Controller`/`@Get`;看 `package.json` 的 `main`/`scripts.start` 找入口。

## 4. 对象生命周期的语言化体现

- **常驻对象**:模块级单例(ES module 被缓存,首次 import 时执行,进程内唯一)、NestJS 的 provider(默认单例 scope)、进程启动时创建的连接池/客户端。
- **请求上下文对象**:每请求的 `req`/`res`(Express)、NestJS `REQUEST` scope provider、`AsyncLocalStorage`(Node 异步上下文,类似 threadlocal)。
- **异步更新数据**:`setInterval`/定时任务刷新的内存缓存、配置热加载。读写隔离:单线程事件循环内无并发写(同步代码块原子),但 `await` 之间状态可能被其他任务改动(交错)。

## 5. 并发/执行模型

- 模型:**单线程事件循环**(Node.js);I/O 异步非阻塞;CPU 密集用 Worker Threads 或 child_process;浏览器端类似 + Web Worker。
- 术语:event loop、microtask/macrotask、Promise、`async`/`await`、事件循环阻塞。
- "同步":单线程使同步代码段天然原子;跨 `await` 的逻辑需注意状态交错(race,虽非多线程 data race)。
- 陷阱:同步阻塞事件循环(大计算/同步 I/O)、未处理的 Promise rejection、`await` 间共享可变状态被交错修改、闭包意外持有大对象致内存泄漏。

## 6. 构建·依赖·测试工具

- 构建:npm/yarn/pnpm + tsc/esbuild/webpack/vite;`npm run build`。
- 依赖:`package.json` `dependencies`/`devDependencies`;锁文件 `package-lock.json`/`yarn.lock`/`pnpm-lock.yaml`。
- 测试:Jest、Vitest、Mocha;`npm test`。
- 统计:**务必排除 `node_modules/`**(体量巨大且非项目代码)、`dist/`/`build/`、`.next/`;TS 项目统计 `.ts` 而非编译出的 `.js`。
