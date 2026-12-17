# 自动导入

模板默认要求手写 `import`：组件从 `src/components` 导入，组合式函数从 `src/composables` 导入。要省去这一步，安装下面两个插件。两个插件互不依赖。你可以只安装一个。

::: tip
模板没有启用这两个插件。安装后，你需要修改 `vite.config.ts`。
:::

## 组件自动导入

`@uni-helper/vite-plugin-uni-components` 扫描 `src/components`。模板中直接写组件名即可使用组件。它不依赖 uni-app 自带的 `easycom`，因此不受 `components/组件名/组件名.vue` 目录规则限制。

### 安装

```bash
pnpm i -D @uni-helper/vite-plugin-uni-components
```

### 配置

插件必须排在 `Uni()` 前面。

```ts
// vite.config.ts
import Uni from '@uni-helper/plugin-uni'
import UniHelperComponents from '@uni-helper/vite-plugin-uni-components'
import { defineConfig } from 'vite'

export default defineConfig({
  plugins: [
    UniHelperComponents({
      dts: 'src/components.d.ts',
      directoryAsNamespace: true,
    }),
    Uni(),
  ],
})
```

- `dts`：组件类型声明的输出位置。默认写入根目录的 `components.d.ts`。
- `directoryAsNamespace`：把子目录名加入组件名。命名规则见下文。

### 使用

`src/components/hi-counter.vue` 不需要导入。模板中直接写标签：

```vue
<!-- src/pages/hi.vue -->
<script setup lang="ts">
import { useQuery } from '@uni-helper/uni-use'

const { value: name } = useQuery('name')
</script>

<template>
  <HiCounter />
  <view>{{ name }}</view>
</template>
```

组件名由文件路径推导：

| 文件 | 组件名 |
| --- | --- |
| `src/components/hi-counter.vue` | `<HiCounter />` |
| `src/components/app-logos.vue` | `<AppLogos />` |
| `src/components/form/field.vue` | `<FormField />` |
| `src/components/uni-button/index.vue` | `<UniButton />` |

`form/field.vue` 这一行要求 `directoryAsNamespace: true`。关闭这个选项时，插件只取文件名，组件名是 `Field`。

生成的 `src/components.d.ts` 保存这些组件的类型。编辑器的类型提示和 `pnpm typecheck` 使用这个文件。

### 引入 UI 库

安装 UI 库后添加 resolver。组件名按库的规则解析：

```ts
// vite.config.ts
import Uni from '@uni-helper/plugin-uni'
import UniHelperComponents from '@uni-helper/vite-plugin-uni-components'
import { UniUIResolver } from '@uni-helper/vite-plugin-uni-components/resolvers'
import { defineConfig } from 'vite'

export default defineConfig({
  plugins: [
    UniHelperComponents({
      resolvers: [
        UniUIResolver(),
      ],
    }),
    Uni(),
  ],
})
```

`@uni-helper/vite-plugin-uni-components/resolvers` 还导出其他库的 resolver：`AnoResolver`、`TDesignUniappResolver`、`UvResolver`、`uViewProResolver`、`WotResolver`、`WotV2Resolver`、`ZPagingResolver`、`HyAppResolver`。

## API 自动导入

`unplugin-auto-import` 把 Vue、VueUse、uni-app 的 API 和指定目录的导出注册为全局名称。你可以在 `<script setup>` 中直接调用它们。

### 安装

```bash
pnpm i -D unplugin-auto-import
```

### 配置

```ts
// vite.config.ts
import Uni from '@uni-helper/plugin-uni'
import AutoImport from 'unplugin-auto-import/vite'
import { defineConfig } from 'vite'

export default defineConfig({
  plugins: [
    Uni(),
    AutoImport({
      imports: ['vue', '@vueuse/core', 'uni-app'],
      dts: 'src/auto-imports.d.ts',
      dirs: ['src/composables'],
      vueTemplate: true,
    }),
  ],
})
```

- `imports`：预设列表。`uni-app` 预设提供 `@dcloudio/uni-app` 的生命周期函数，例如 `onLoad`、`onShow` 和 `onLaunch`。
- `dirs`：要扫描的目录。`src/composables/use-count.ts` 导出的 `useCount` 可以直接使用。新增目录后，把它加入这个数组。
- `vueTemplate`：允许模板表达式使用自动导入的名称。
- `dts`：类型声明的输出位置。默认是 `auto-imports.d.ts`。

### 使用

`src/composables` 的导出和 `vue` 预设中的名称不需要导入：

```vue
<!-- src/components/hi-counter.vue -->
<script setup lang="ts">
const { count, inc } = useCount()
const doubled = computed(() => count.value * 2)
</script>

<template>
  <view @click="inc()">
    {{ count }} / {{ doubled }}
  </view>
</template>
```

`useCount` 来自 `src/composables`。`computed` 来自 `vue` 预设。

### 类型和检查

`dts` 生成的声明文件让编辑器和 `pnpm typecheck` 识别这些名称。`tsconfig.json` 不需要修改。只要不把声明文件排除在外即可。

使用 `@uni-helper/eslint-config` 时，ESLint 配置不需要修改。如果改用会检查未定义变量的 ESLint 配置，这些名称会报 `no-undef`。插件提供 `eslintrc` 选项来生成全局变量表。

::: tip
`src/components.d.ts` 和 `src/auto-imports.d.ts` 是生成的声明文件。它们可以提交到仓库。不要手动修改它们。
:::
