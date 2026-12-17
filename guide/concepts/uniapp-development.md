# uni-app 开发

模板基于 uni-app 和 Vue。Uni Helper 在这个基础上提供开源生态。模板使用这个生态实现基于文件的路由、布局系统、路由中间件和平台分流。

模板使用经典 uni-app Vue 3。它不使用 uni-app x。

::: warning
如果你是 uni-app 新手，先在 [uniapp.dcloud.net.cn](https://uniapp.dcloud.net.cn/tutorial/) 阅读文档并查看示例。
:::

## 模板补充了什么

| 能力 | 来源 | 说明 |
| --- | --- | --- |
| 命令行 | `@uni-helper/unh` | 先预生成页面配置，再调用 `uni`，见[命令行与 unh](./cli) |
| 基于文件的路由 | `vite-plugin-uni-pages` | `src/pages` 中的文件即路由，见[视图](../../getting-started/views) |
| 布局 | `vite-plugin-uni-layouts` | 页面套用 `src/layouts` 中的布局 |
| 路由中间件 | `vite-plugin-uni-middleware` | 在跳转前执行，见[路由中间件](./middleware) |
| 平台分流 | `vite-plugin-uni-platform` 等 | 按文件名、属性修饰符或样式前缀区分平台，见[按平台开发](./platform) |
| 原子化 CSS | `unocss` + `@uni-helper/unocss-preset-uni` | 见[样式](../../getting-started/styling) |

这些能力都在 `vite.config.ts` 中注册。删除对应插件即可回到原生 uni-app 的用法。

## 页面生命周期

组合式 API 从 `@dcloudio/uni-app` 导入：

```ts
import { onLoad, onReady, onShow } from '@dcloudio/uni-app'

onLoad((query) => {
  console.log('页面参数', query)
})

onShow(() => {
  console.log('页面显示')
})
```

应用生命周期写在 `src/App.vue` 中，例如 `onLaunch`。`App.vue` 不是页面。不要在这里写 `<template>`。

## 条件编译

uni-app 用注释实现条件编译：

```ts
// #ifdef MP-WEIXIN
console.log('只有微信小程序会执行')
// #endif
```

按平台拆文件时，优先使用[平台文件](./platform)或平台修饰符。条件编译只用于少量语句。两套写法混在一起会增加代码阅读难度。

## 不用 HBuilderX

模板使用 VS Code 和命令行开发。`pnpm dev` 直接启动 Vite 开发服务器。HBuilderX 只在需要它的场景中使用，例如 App 云打包。
