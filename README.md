## 简介

MobVue 是一个精心制作的移动端 H5 模板，基于 Vue3、Vite、TypeScript、Vant 等主流技术

## 使用

<details>
<summary>推荐环境</summary>

<br>

- 新版 `Visual Studio Code` 或者 AI IDE `Cursor` 与 `Trae`
- 安装 `.vscode/extensions.json` 文件中推荐的插件
- `node` 20.19+ 或 22.12+
- `pnpm` 10+
- `bun` 最新的

</details>

<details>
<summary>本地开发</summary>

<br>

使用 `Node` + `pnpm`

```bash
# 安装依赖
pnpm i

# 启动服务
pnpm dev
```

使用 `Bun`

```bash
bun i

bun run dev
```

</details>

<details>
<summary>打包构建</summary>

<br>

使用 `Node` + `pnpm`

```bash
# 打包构建预发布环境
pnpm build:staging

# 打包构建生产环境
pnpm build
```

使用 `Bun`

```bash
bun run build:staging

bun run build
```

</details>

<details>
<summary>本地预览</summary>

<br>

使用 `Node` + `pnpm`

```bash
# 先执行打包构建命令生成 dist 目录后再执行以下预览命令
pnpm preview
```

使用 `Bun`

```bash
bun run preview
```

</details>

<details>
<summary>代码检查</summary>

<br>

使用 `Node` + `pnpm`

```bash
# 代码校验与格式化
pnpm lint

# 单元测试
pnpm test
```

使用 `Bun`

```bash
bun run lint

bun run test
```

</details>

<details>
<summary>代码提交规范</summary>

<br>

`feat` 新功能

`fix` 修复错误

`perf` 性能优化

`refactor` 重构代码

`docs` 文档和注释

`types` 类型相关

`test` 单测相关

`ci` 持续集成、工作流

`revert` 撤销更改

`chore` 琐事（更新依赖、修改配置等）

</details>

## 链接

**在线预览**：[github-pages](https://un-pany.github.io/mobvue)

**文档教程**：[链接](https://juejin.cn/column/7472609448201666599)


## 特性

🔥 最新的 [语法](https://vuejs.org/api/sfc-script-setup.html)、[配置](./vite.config.ts)、[依赖](./package.json)

📍 [纯一级路由设计](./src/router/index.ts) - 清晰且缓存友好

📱 移动端适配 [px2vw](./postcss.config.ts) - 并且宽屏友好

🌐 浏览器适配 [@vitejs/plugin-legacy](https://github.com/vitejs/vite/tree/main/packages/plugin-legacy) + [autoprefixer](https://github.com/postcss/autoprefixer) + [browserslist](https://github.com/browserslist/browserslist) - 兼容多种浏览器和低版本浏览器

🧩 [布局系统](./src/layout) - 配置化的

🔒 权限控制 [页面级](./src/router/guard.ts)、[按钮级](./src/pages/demo/permission.vue)

🌗 主题模式 [Dark Mode](./src/common/assets/styles/variables.css)

🫧 [拥抱原子化 CSS](./uno.config.ts)

📲 [PWA](https://github.com/antfu/vite-plugin-pwa) - 渐进式 Web 应用

🔧 [组件](https://github.com/unplugin/unplugin-vue-components) 和 [API](https://github.com/unplugin/unplugin-auto-import) 自动按需导入

🔎 [Husky](./.husky/pre-commit) + [lint-staged](./package.json) + [ESLint](./eslint.config.js) - 规范代码

💪🏻 依然 [TypeScript](./tsconfig.json) - 严格模式且无 `any`

👀 更多功能 - [路由缓存](./src/pinia/stores/keep-alive.ts)、[带防御的水印](./src/common/composables/useWatermark.ts)、[灰色和色弱模式](./src/common/composables/useGrayscaleAndColorblind.ts)、[SVG Loader](https://github.com/jpkleemans/vite-svg-loader)、[VConsole](./src/plugins/console.ts)、[白屏加载动画](./public/app-loading.css)、[单元测试](./tests)、[国际化](./src/plugins/i18n.ts)

## 技术栈

**Vue3**：采用 Vue3 + script setup 最新的 Vue3 组合式 API

**Vant**：轻量、可定制的移动端 Vue 组件库

**Pinia**：传说中的 Vuex5

**Vite**：真的很快

**Vue Router**：路由路由

**TypeScript**：JavaScript 语言的超集

**pnpm**：更快速的，节省磁盘空间的包管理工具

**ESLint**：代码校验与格式化

**Axios**：发送网络请求（已封装好）

**UnoCSS**：具有高性能且极具灵活性的即时原子化 CSS 引擎

**Bun**：一款快速的 JavaScript 运行时

## 项目预览图

![preview](./src/common/assets/images/preview.png)
