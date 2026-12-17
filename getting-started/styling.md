# 样式

模板用 `UnoCSS` 提供主要样式支持。你也可以使用 CSS 预处理器和组件库。

## UnoCSS

[UnoCSS](https://unocss.dev/) 是按需生成的原子 CSS 引擎。

模板内置了 [@uni-helper/unocss-preset-uni](https://github.com/uni-helper/unocss-preset-uni)。这个预设用 [unocss-applet](https://github.com/unocss-applet/unocss-applet) 兼容小程序，并提供按平台编写样式的能力。预设按平台选择底层预设：小程序使用 `preset-applet`，其他平台使用 `preset-wind3`。`uno` 选项可以改为 `wind4`。

```ts
// uno.config.ts
import { presetUni } from '@uni-helper/unocss-preset-uni'
import { defineConfig, presetIcons, transformerDirectives, transformerVariantGroup } from 'unocss'

export default defineConfig({
  presets: [
    presetUni(),
    presetIcons(),
  ],
  transformers: [
    transformerDirectives(),
    transformerVariantGroup(),
  ],
})
```

`transformerDirectives` 让 `<style>` 可以使用 `@apply` 和 `--at-apply`。模板的 `src/components/hi-counter.vue` 用这种方式写按钮样式。`transformerVariantGroup` 让 `hover:(bg-teal-600 text-white)` 这类分组写法生效。

按平台写类名时，添加 `uni-<platform>:` 前缀：

```html
<!-- 只在 H5 编译时生成 mx-auto 类 -->
<view class="uni-h5:mx-auto" />
<!-- 只在 APP 编译时生成 mx-auto 类 -->
<view class="uni-app:mx-auto" />
<!-- 只在小程序编译时生成 mx-auto 类 -->
<view class="uni-mp:mx-auto" />
<!-- 只在微信小程序编译时生成 mx-auto 类 -->
<view class="uni-weixin:mx-auto" />
<!-- 只在支付宝小程序编译时生成 mx-auto 类 -->
<view class="uni-mp-alipay:mx-auto" />
```

平台前缀不能省略。编辑器中的 UnoCSS 插件不经过 uni-app 构建，因此读不到当前平台。它会剥掉所有平台前缀，让补全和悬浮提示正常工作。构建时的当前平台决定类名是否进入产物。也可以使用方括号写法，例如 `uni-[mp-weixin]:mx-auto`。这几种写法的选择见[按平台开发](../guide/concepts/platform)。

预设的 `attributify` 选项默认关闭。需要属性写法时，传入 `attributify: true` 或预设选项。完整选项见[预设文档](https://github.com/uni-helper/unocss-preset-uni)。

## 图标

`presetIcons` 把图标变成普通 class。模板使用 Carbon 图标集：

```html
<view class="i-carbon-campsite" />
<view class="i-carbon:logo-github" />
```

`@iconify-json/carbon` 已经安装。更换图标集时，安装对应的 `@iconify-json/*` 包。用法见 [Icones](https://icones.js.org/)。

## CSS 预处理器

参考 [Vite 文档的 CSS 预处理器](https://cn.vitejs.dev/guide/features.html#css-pre-processors)。

## 单文件组件样式

参考 [Vue 文档的单文件组件 CSS 功能](https://cn.vuejs.org/api/sfc-css-features.html)。

## 组件库

查看 [awesome-uni-app](https://github.com/uni-helper/awesome-uni-app#ui-%E7%BB%84%E4%BB%B6%E5%BA%93) 整理的组件库，选择一个适合项目的组件库。
