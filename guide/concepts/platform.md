# 按平台开发

同一份代码要在多个平台上运行。平台差异只能写在少数几处。模板提供四种分流方式：按文件名拆代码、按属性拆模板、按前缀拆样式、按平台合并页面配置。

## 平台文件

[`@uni-helper/vite-plugin-uni-platform`](https://github.com/uni-helper/vite-plugin-uni-platform) 按文件名分流。带平台后缀的文件只在对应平台参与构建。导入时不写后缀。

```text
src/platform/greeting.ts           # 基础实现，其他平台使用它
src/platform/greeting.h5.ts        # 只在 H5 构建中生效
src/platform/greeting.mp-weixin.ts # 只在微信小程序构建中生效
```

```ts
import { greeting } from '@/platform/greeting'
```

| 平台 | 实际读取的文件 |
| --- | --- |
| `h5` | `greeting.h5.ts` |
| `mp-weixin` | `greeting.mp-weixin.ts` |
| `app` | `greeting.ts` |

规则：

- 平台后缀加在文件名最后一个点之前。`pages/v1.2/detail.h5.vue` 是 H5 文件。目录名中的点不算后缀。
- 平台文件整个替换基础文件。两个文件的内容不会合并。
- 建议至少保留一份基础实现。只有平台文件而没有基础实现时，切到没有对应文件的平台构建会报错。错误信息包含「缺少基础实现」。
- 插件只替换路径，不改写文件内容。因此 `.vue`、`.uvue`、`.ts`、`.scss` 和平台资产文件都能这样使用。
- 带 `?raw`、`?url` 等查询参数的导入和资产文件也会选择平台文件。

页面也能分流。`src/pages/index.h5.vue` 只在 H5 构建中生效，路由仍然是 `/pages/index`。`vite-plugin-uni-pages` 按插件名识别 `vite-plugin-uni-platform`。它自己过滤其他平台的页面，并去掉平台后缀。

::: tip
磁盘上没有基础文件时，`tsc` 找不到 `@/platform/greeting`。给类型检查添加一个声明即可。写法见[插件文档](https://github.com/uni-helper/vite-plugin-uni-platform#用-typescript-检查没有实体文件的导入)。
:::

## 平台修饰符

[`@uni-helper/vite-plugin-uni-platform-modifier`](https://github.com/uni-helper/vite-plugin-uni-platform-modifier) 让同一个属性按平台写多份取值。编译时只保留当前平台的那一份。

```html
<view
  class="mt-2 rounded px-2 py-1"
  class.h5="mt-2 rounded bg-blue-50 px-2 py-1"
  class.mp-weixin="mt-2 rounded bg-green-50 px-2 py-1"
/>

<button @click="handleDefaultClick" @click.h5="handleH5Click" />
<text v-text="'默认'" v-text.h5.mp-weixin="'H5 和小程序'" />
```

- 一个修饰符可以写多个平台，用点分隔。多个平台按「或」匹配。
- 命中的取值整个替换默认值，不与默认值合并。公共样式要在每份取值中写全。模板的 `src/pages/index.vue` 因此重复写了公共 class。
- 没有平台命中时，保留默认值。
- 同一属性命中多个当前平台修饰符时，使用第一个，并在构建时输出警告。
- `h5` 和 `web` 表示同一个平台。写任意一个都生效。
- 插件处理 `.vue`、`.nvue` 和 `.uvue` 文件。它不改写 `<script>` 和 `<style>` 的内容。

可用平台名来自 `@uni-helper/uni-env` 的 `builtInPlatforms`。常见值有 `h5`、`web`、`app`、`app-android`、`app-ios`、`mp-weixin`、`mp-alipay`、`mp-toutiao`、`mp-baidu`、`mp-qq`、`mp-xhs`。

## 样式里的平台变体

`@uni-helper/unocss-preset-uni` 提供平台前缀。前缀只在对应平台生成 CSS：

```html
<view class="uni-h5:mx-auto" />
<view class="uni-app:mx-auto" />
<view class="uni-mp:mx-auto" />
<view class="uni-weixin:mx-auto" />
<view class="uni-mp-alipay:mx-auto" />
```

前缀不能省略。编辑器中的 UnoCSS 插件不经过 uni-app 构建，读不到当前平台。它会剥掉所有平台前缀，让补全和悬浮提示正常工作。构建平台决定类名是否进入产物。也可以用方括号写法直接写平台名，例如 `uni-[mp-weixin]:mx-auto`。详见[样式](../../getting-started/styling)。

## 页面配置按平台合并

`definePage` 支持函数写法。`define()` 提供链式合并平台配置。条件在扫描阶段解析为普通对象：

```vue
<!-- src/pages/index.vue -->
<script setup lang="ts">
definePage(({ platform, define }) =>
  define({
    type: 'home',
    style: { navigationBarTitleText: '首页' },
  }).ifdef('mp-weixin', {
    style: { navigationBarBackgroundColor: '#07c160' },
  }),
)
</script>
```

- `define(base)` 定义所有平台共享的配置。
- `.ifdef(platforms, partial)` 只在列出的平台合并配置。平台参数可以是字符串或数组。
- `.ifndef(platforms, partial)` 在列出的平台之外合并配置。
- 匹配的配置按声明顺序深度合并。对象递归合并，数组和原始值直接替换。
- `h5` 和 `web` 是同一平台的别名。
- 函数直接返回 `null` 时，当前平台不注册这个页面。
- 函数参数中的 `platform` 是当前构建平台名，例如 `'mp-weixin'` 或 `'h5'`。

## 怎么选

| 要拆分的内容 | 使用方式 |
| --- | --- |
| 整个模块或整个页面的实现 | 平台文件 |
| 模板中的一个属性、事件或指令 | 平台修饰符 |
| 一个 class 的样式 | UnoCSS 平台变体或平台修饰符 |
| 页面标题、导航栏颜色等页面配置 | `definePage` 的 `ifdef` / `ifndef` |
| 少量语句的执行条件 | uni-app 的 `#ifdef` 条件编译注释 |
