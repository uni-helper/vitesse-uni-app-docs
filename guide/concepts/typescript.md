# TypeScript

模板全部使用 TypeScript。类型来源有两类：已安装的类型包，以及插件在构建时生成的声明文件。

## 类型检查

开发和构建时不执行类型检查，以减少构建时间。使用 `vue-tsc` 单独检查：

```bash
pnpm typecheck
```

## tsconfig.json

```json
{
  "extends": "@vue/tsconfig/tsconfig.json",
  "compilerOptions": {
    "lib": ["ESNext", "DOM", "DOM.Iterable"],
    "paths": {
      "@/*": ["./src/*"]
    },
    "types": [
      "vite/client",
      "@dcloudio/types",
      "@mini-types/alipay",
      "miniprogram-api-typings",
      "@uni-helper/uni-types",
      "@uni-helper/vite-plugin-uni-pages/client",
      "@uni-helper/vite-plugin-uni-middleware/client",
      "vitest-environment-uniapp/types"
    ],
    "sourceMap": true
  }
}
```

`types` 中的每个条目负责一部分类型：

| 类型包 | 提供的类型 |
| --- | --- |
| `@dcloudio/types` | `uni` API、页面生命周期和应用生命周期 |
| `@mini-types/alipay` | 支付宝小程序 API |
| `miniprogram-api-typings` | 微信小程序 API |
| `@uni-helper/uni-types` | `uni-app`、`uni-cloud` 和 `uni-ui` 组件 |
| `@uni-helper/vite-plugin-uni-pages/client` | `definePage` 宏和 `virtual:uni-pages` 模块的导出 |
| `@uni-helper/vite-plugin-uni-middleware/client` | `virtual:uni-middleware` 等虚拟模块 |
| `vitest-environment-uniapp/types` | `program`、`Page` 和 `Element` |

`paths` 把 `@/*` 映射到 `src`。因此导入路径可以写成 `@/components/app-logos.vue`。

## 自动生成的声明文件

开发和构建时，插件会向 `src` 写入声明文件。

### `src/uni-pages.d.ts`

这个文件由 `vite-plugin-uni-pages` 生成。它为页面路径和 `uni.navigateTo` 等导航 API 的重载提供类型。输出路径由 `vite.config.ts` 中的 `dts` 选项决定。`definePage` 的类型来自上面的 `@uni-helper/vite-plugin-uni-pages/client`。

### `src/uni-layouts.d.ts`

这个文件由 `vite-plugin-uni-layouts` 生成。它导出 `LayoutKey` 和 `virtual:uni-layouts` 的 `useUhUniLayoutRef` 类型。它同时登记扫描到的布局名。`@uni-helper/uni-pages-types` 用这份登记表收窄 `definePage({ layout })` 的取值。

两个文件都可以提交到仓库。不要手动修改它们。修改布局名或新增页面后，重启 dev server 或重新构建即可更新。

::: warning
模板不使用 `unplugin-auto-import` 和 `vite-plugin-uni-components`。项目中没有 `auto-imports.d.ts` 和 `components.d.ts`。模块和组件都要显式导入。
:::

## `src/shims.d.ts`

```ts
export {}

declare module 'vue' {
  type Hooks = App.AppInstance & Page.PageInstance
  interface ComponentCustomOptions extends Hooks {}
}
```

这段声明把 `App` 和 `Page` 的生命周期挂到 Vue 的选项类型上。只有使用选项式 API 并调用 `this.onLoad()` 这类方法时，才需要这段提示。组合式 API 使用 `@dcloudio/uni-app` 导出的函数，不依赖这段声明。

## `src/vue-shims.d.ts`

这个文件为 `*.vue` 文件提供模块声明，让 `import Foo from './Foo.vue'` 有类型。
