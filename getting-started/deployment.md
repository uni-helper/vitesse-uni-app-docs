# 部署

对 uni-app 来说，部署包括打包和发行。`unh` 提供这些命令。平台名写在命令后面。

## Web

```bash
pnpm build        # 不写平台时构建 h5
pnpm build h5
```

产物在 `dist/build/h5`。把它作为普通 SPA 部署即可。

需要 SSR 时执行：

```bash
pnpm build h5:ssr
```

## 小程序

以微信小程序为例：

```bash
pnpm build wx     # 等价于 pnpm build mp-weixin
```

产物在 `dist/build/mp-weixin`。用微信开发者工具导入这个目录，再上传。

其他小程序使用对应的平台名，例如 `pnpm build mp-alipay`、`pnpm build mp-toutiao`。用 `pnpm exec unh platform` 查看平台全名。

### 自动上传

`unh` 提供 `deploy` 命令。这个命令基于 [@uni-helper/deploy](https://github.com/uni-helper/deploy)，可以上传体验版、生成预览二维码或打开开发者工具。

先安装对应平台的官方 CI 包。以微信小程序为例：

```bash
pnpm i -D miniprogram-ci
```

各平台需要的 CI 包：

| 平台 | CI 包 |
| --- | --- |
| `mp-weixin` | `miniprogram-ci` |
| `mp-alipay` | `minidev` |
| `mp-toutiao` | `tt-ide-cli` |
| `mp-baidu` | `swan-toolkit` |
| `mp-jd` | `jd-miniprogram-ci` |
| `mp-dingtalk` | `dingtalk-miniapp-opensdk` |

在 `unh.config.ts` 中写部署配置：

```ts
import { defineConfig } from '@uni-helper/unh'

export default defineConfig({
  deploy: {
    'mp-weixin': {
      appid: 'wx1234567890',
      privateKeyPath: 'key/private.appid.key',
    },
  },
})
```

然后执行：

```bash
pnpm exec unh deploy                # 上传体验版，默认动作
pnpm exec unh deploy preview wx     # 生成预览二维码
pnpm exec unh deploy open wx        # 打开开发者工具
```

`deploy` 支持 `mp-weixin`、`mp-alipay`、`mp-toutiao`、`mp-baidu`、`mp-jd`、`mp-dingtalk`。`h5`、`mp-qq`、`mp-xhs` 没有部署能力。传入这些平台时命令报错。完整字段见 [unh 文档](https://uni-helper.js.org/unh/)。

::: tip
你也可以使用其他 CI 工具上传，例如 [uni-mini-ci](https://www.npmjs.com/package/uni-mini-ci)。
:::

## App

### 离线打包

- [Android](https://nativesupport.dcloud.net.cn/AppDocs/usesdk/android.html)
- [iOS](https://nativesupport.dcloud.net.cn/AppDocs/usesdk/ios.html)

::: warning
HBuilderX 的云打包仍然可用。这种方式强依赖 HBuilderX，因此不推荐。
:::

## 兼容性

多数情况下不用调整兼容性配置。较新的浏览器、手机和小程序运行环境已经提供足够的支持。

需要支持旧设备时，可以调整构建目标。

### Vite

Vite 底层使用 [esbuild](https://esbuild.github.io/)。设置 `build.target` 和 `build.cssTarget`：

```ts
import Uni from '@uni-helper/plugin-uni'
import { defineConfig } from 'vite'

export default defineConfig({
  build: {
    // esbuild 最低支持 es6
    target: 'es6', // JavaScript 语法
    cssTarget: 'es6', // CSS 语法
  },
  plugins: [
    Uni(),
  ],
})
```

esbuild 不注入 [Polyfill](https://developer.mozilla.org/en-US/docs/Glossary/Polyfill)。旧环境仍然缺少部分 JavaScript API。`@dcloudio/vite-plugin-uni` 的 `viteLegacyOptions` 只 [在 H5 生效](https://github.com/dcloudio/uni-app/issues/3842)。小程序端只能手动注入 `core-js`：

```ts
// src/main.ts
import { createSSRApp } from 'vue'
import App from './App.vue'
// #ifdef MP
// 不要 import 'core-js/actual'。它会增加小程序体积，而且没有必要
// 只构建小程序时手动注入，并按实际情况挑选
import 'core-js/actual/array/at'
// #endif

export function createApp() {
  const app = createSSRApp(App)
  return { app }
}
```

::: tip
你可以用 [core-js-compat](https://github.com/zloirock/core-js/blob/master/packages/core-js-compat/README.md) 生成具体的 Polyfill 清单。
:::

CSS 可以使用 [PostCSS](https://postcss.org/) 和 [postcss-preset-env](https://github.com/csstools/postcss-plugins/tree/main/plugin-packs/postcss-preset-env)：

```bash
pnpm install postcss postcss-preset-env -D
```

```ts
// vite.config.ts
import Uni from '@uni-helper/plugin-uni'
import postcssPresetEnv from 'postcss-preset-env'
import { defineConfig } from 'vite'

export default defineConfig({
  css: {
    postcss: {
      plugins: [
        postcssPresetEnv({
          // 微信小程序 2.11.2 起支持 Vue3，对应 chrome53 和 ios10
          browsers: ['chrome>=53', 'ios>=10'],
        }),
      ],
    },
  },
  plugins: [
    Uni(),
  ],
})
```

::: warning
PostCSS 配置必须写在 Vite 配置中。不要单独写 `postcss.config`。原因见 [dcloudio/uni-app#3367](https://github.com/dcloudio/uni-app/issues/3367)。
:::

### VueUse 兼容

模板已经安装 `vite-plugin-uni-polyfill`。它补齐 `TransitionGroup` API，避免 VueUse 在小程序端编译报错。删除这个插件后，部分 VueUse 组合式函数会在小程序构建时失败。
