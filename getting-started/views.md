# 视图

## App.vue

`App.vue` 是 uni-app 的应用主组件和入口文件。所有页面都在它下面切换。

`App.vue` 不是页面。这里不能写视图元素，也不能使用 `<template>`。

[应用生命周期](https://uniapp.dcloud.net.cn/collocation/App.html#applifecycle) 只能在 `App.vue` 中监听。在页面中监听无效。

```vue
<!-- src/App.vue -->
<script setup lang="ts">
import { onLaunch } from '@dcloudio/uni-app'

onLaunch(() => {})
</script>
```

::: tip 了解 `uni-app` 关于 `App.vue` 的更多信息

<https://uniapp.dcloud.net.cn/collocation/App.html>

:::

## 组件

组件放在 `src/components` 中。组件不会自动注册。你必须在导入后使用组件。要省去手写导入，见[自动导入](../guide/concepts/auto-import)。

```vue
<!-- src/pages/hi.vue -->
<script setup lang="ts">
import HiCounter from '@/components/hi-counter.vue'
</script>

<template>
  <HiCounter />
</template>
```

`@/` 指向 `src`。这个映射在 `tsconfig.json` 的 `paths` 中配置。

::: warning
这里的组件是普通 Vue 组件。`uni-app` 自带的 `easycom` 只扫描 `components/组件名/组件名.vue` 这类两级目录。`src/components/hi-counter.vue` 不符合规则。不导入这个组件，它就不生效。
:::

## 页面

`src/pages` 中的每个 `.vue` 文件对应一个路由。要新建页面，在这个目录中新增文件。

页面配置写在 `definePage` 中。插件在扫描时读取它，并在编译时删除这次调用。

```vue
<!-- src/pages/hi.vue -->
<script setup lang="ts">
definePage({
  layout: 'home',
  middleware: ['hiGuard'],
  style: {
    navigationBarTitleText: 'Hi',
  },
})
</script>
```

`definePage` 必须写在 `<script>` 块的顶层。不要在 `if`、`try` 等语句块中调用它。插件只查找块顶层的调用。写在语句块中的调用不会被读取，也不会从代码中删除。运行时会报 `definePage is not defined`。

`definePage` 的字段与 `pages.json` 的页面条目相同。它另外支持：

| 字段 | 说明 |
| --- | --- |
| `type` | 设为 `'home'` 时标记首页。`'page'` 是普通页面 |
| `layout` | 使用的布局。`false` 表示不使用布局，见[布局](#布局) |
| `middleware` | 页面级中间件，见[路由中间件](../guide/concepts/middleware) |
| `tabBar` | 生成 `tabBar.list` 条目 |
| `style` | 页面样式 |

宏参数可以引用页面文件顶部导入的值。导入路径必须写完整扩展名，例如 `./title.ts`。构建期用 Node 的 `require` 执行宏代码。它不补全省略的扩展名。

需要按平台给不同配置时，`definePage` 可以传函数。函数返回 `null` 时，当前平台不注册这个页面。详见[按平台开发](../guide/concepts/platform)。

::: warning
`vite-plugin-uni-pages` 从 0.4 起移除了 `<route>` 自定义块。写在 `<route>` 中的配置不会进入 `pages.json`。你必须改用 `definePage`。
:::

## 布局

布局包住页面。布局可以放页头、页脚和公共样式。布局是普通 Vue 组件，用插槽接收页面内容。

`src/layouts/default.vue` 是所有页面的默认布局。

```vue
<!-- src/layouts/home.vue -->
<script setup lang="ts">
function toast(message: string) {
  uni.showToast({ icon: 'none', title: message })
}

defineExpose({ toast })
</script>

<template>
  <view class="px-10 py-20 text-center">
    <slot />
    <view class="mt-5 text-sm opacity-25">
      [Home Layout]
    </view>
  </view>
</template>
```

页面在 `definePage` 中指定布局：

```vue
<script setup lang="ts">
definePage({ layout: 'home' })
</script>
```

- `layout: false` 不套任何布局。`layout: true` 等同 `layout: 'default'`。
- 布局名由文件路径推导。`src/layouts/home.vue` 对应 `home`。`src/layouts/blog/posts.vue` 对应 `blogPosts`。
- 布局名写错时，只有这一页不套布局。终端输出警告。
- 布局目录为空或找不到时，插件警告一次。所有页面都不套布局。

### 调用布局里的方法

布局用 `defineExpose` 暴露方法。页面用 `useUhUniLayoutRef` 获取布局实例：

```vue
<!-- src/pages/hi.vue -->
<script setup lang="ts">
import { useUhUniLayoutRef } from 'virtual:uni-layouts'

const uniLayout = useUhUniLayoutRef<{ toast: (message: string) => void }>()

function handleToast() {
  uniLayout.value?.toast('Hi')
}
</script>
```

实例在布局挂载后才有值。在 `onLoad` 中读取会得到 `null`。请在 `onMounted` 或 `onReady` 中读取，或者使用 `watch`。

`useUhUniLayoutRef` 必须写在页面 setup 顶层。插件按变量名给布局标签添加 `ref`。它不支持 Options API。

### 动态布局

要使用具名插槽，先写 `layout: false`，再用 `<uh-uni-layout>` 指定布局：

```vue
<script setup lang="ts">
definePage({ layout: false })
</script>

<template>
  <uh-uni-layout name="home">
    <template #header>
      Header
    </template>
    页面内容
  </uh-uni-layout>
</template>
```

`<uh-uni-layout>` 只在 `layout: false` 的页面模板顶层生效。`name` 接受布局名和 kebab-case 写法。

### page-meta

`<page-meta>` 只在作为页面第一个节点时生效。从 v0.3 起，插件在包裹页面时把它移到布局组件前面。插件只处理页面模板顶层的 `<page-meta>`。

完整说明见[插件文档](https://github.com/uni-helper/vite-plugin-uni-layouts)。

## 静态资源

图片等静态资源放在 `src/static`。构建时，这些文件原样复制到产物。引用路径写绝对路径：

```vue
<image src="/static/logo.svg" />
```
