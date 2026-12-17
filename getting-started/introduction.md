# 介绍

vitesse-uni-app 是一个基于 `Vue` 和 `uni-app` 的开源模板。它用直观且可扩展的方式创建类型安全、高性能的跨端应用。克隆项目后，你可以直接编写 `.vue` 文件，不必从头配置。

模板灵感来自 [vitesse](https://github.com/antfu/vitesse)。

## 为什么

DCloud 为 `uni-app` 建立了自己的生态，例如 HBuilderX 和 uni_modules。这些工具对部分开发者有价值。他们可以快速上手，并使用社区提供的资源。

`uni-app` 的社区生态规模小于 npm 生态。很多功能需要借助 npm 生态实现，而 `uni-app` 的黑盒特性增加了这类工作的难度。

vitesse-uni-app 使用开放生态，例如 VS Code 和 npm。它使用这些工具提供更好的开发体验。

## 主要依赖

vitesse-uni-app 由以下开源包组成：

- 核心工具集：[Uni Helper](https://uni-helper.js.org/)，包括命令行 `unh`、页面、布局、中间件、平台分流插件和 ESLint 配置。
- 引擎：[uni-app](https://github.com/dcloudio/uni-app)。
- 打包器：[Vite](https://vite.dev/)。
- CSS 样式：[UnoCSS](https://unocss.dev/)。
- 代码质量：[ESLint](https://github.com/uni-helper/eslint-config) 和 [TypeScript](https://www.typescriptlang.org/)。

## 下一步

- [起步](./installation)：创建项目并启动开发服务器。
- [命令行与 unh](../guide/concepts/cli)：`dev`、`build` 和平台参数。
- [目录结构](../guide/directory-structure)：每个文件的作用。
