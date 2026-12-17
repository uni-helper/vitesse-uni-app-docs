# 状态管理

组合式 API（Composition API）可以管理状态。简单状态直接使用 `ref` 或 `reactive`。需要完整的状态管理能力时，使用 Pinia。

## Pinia

[Pinia](https://pinia.vuejs.org/zh/) 是 `Vue` 官方推荐的状态管理库。模板没有安装 Pinia。

模板使用 Vue 3.4。Pinia 2.3 及更新版本和 Pinia 3 要求 Vue 3.5。请安装 `pinia@2.0.36`：

```shell
pnpm install pinia@2.0.36
```

安装后注册 Pinia。注意保留 `main.ts` 中注册路由中间件守卫的两行。没有这两行，中间件不会执行。

::: code-group

```ts [src/main.ts]
import { createNavigationGuardPlugin } from '@uni-helper/vite-plugin-uni-middleware/runtime'
import { createPinia } from 'pinia'
import { middlewares } from 'virtual:uni-middleware'
import { createSSRApp } from 'vue'
import App from './App.vue'

const pinia = createPinia()

export function createApp() {
  const app = createSSRApp(App)
  app.use(pinia)
  app.use(createNavigationGuardPlugin(middlewares))
  return {
    app,
  }
}
```

```ts [src/stores/counter.ts]
import { defineStore } from 'pinia'
import { ref } from 'vue'

export const useCounterStore = defineStore('counter', () => {
  const count = ref(0)
  function increment() {
    count.value++
  }
  return { count, increment }
})
```

```vue [src/pages/index.vue]
<script setup lang="ts">
import { useCounterStore } from '@/stores/counter'

const counterStore = useCounterStore()
counterStore.count // 0
counterStore.increment()
counterStore.count // 1
</script>
```

:::

::: warning
版本限制的原因见 [dcloudio/uni-app#4350](https://github.com/dcloudio/uni-app/issues/4350)。
:::

## 简单状态管理

你可以直接使用 `Vue` 提供的 `ref` 或 `reactive` 管理简单状态。

### ref

::: code-group

```ts [src/composables/use-count.ts]
import { ref } from 'vue'

// 全局状态
const globalCount = ref(1)

export function useCount() {
  // 本地状态
  const localCount = ref(1)
  function increment() {
    globalCount.value++
    localCount.value++
  }
  return {
    globalCount,
    localCount,
    increment,
  }
}
```

```vue [src/pages/index.vue]
<script setup lang="ts">
import { useCount } from '@/composables/use-count'

const { globalCount, localCount, increment } = useCount()
</script>

<template>
  <button @click="increment()">
    {{ globalCount }}
    {{ localCount }}
  </button>
</template>
```

:::

### reactive

::: code-group

```ts [src/stores/count.ts]
import { reactive } from 'vue'

export const countStore = reactive({
  count: 0,
  increment() {
    this.count++
  },
})
```

```vue [src/pages/index.vue]
<script setup lang="ts">
import { countStore } from '@/stores/count'
</script>

<template>
  <button @click="countStore.increment()">
    {{ countStore.count }}
  </button>
</template>
```

:::

::: tip
这些例子修改自 Vue 文档的 [用响应式 API 做简单状态管理](https://cn.vuejs.org/guide/scaling-up/state-management.html#simple-state-management-with-reactivity-api)。
:::

## VueUse

你也可以用 VueUse 的 `createGlobalState` 管理全局状态，并用 `useStorage` 持久化数据。

`useStorage` 默认使用 `localStorage`。小程序中没有这个对象。要真正持久化数据，传入一个基于 `uni` 存储 API 的适配器。

::: code-group

```ts [src/utils/uni-storage.ts]
export const uniStorage = {
  getItem(key: string) {
    return uni.getStorageSync(key) || null
  },
  setItem(key: string, value: unknown) {
    return uni.setStorageSync(key, value)
  },
  removeItem(key: string) {
    return uni.removeStorageSync(key)
  },
}
```

```ts [src/composables/use-auth.ts]
import { createGlobalState, useStorage } from '@vueuse/core'
import { computed } from 'vue'
import { uniStorage } from '@/utils/uni-storage'

export const useAuth = createGlobalState(() => {
  const token = useStorage('token', '', uniStorage)
  const isLogin = computed(() => !!token.value)
  const login = (_token: string) => {
    token.value = _token
  }
  const logout = () => {
    token.value = ''
  }
  return {
    token,
    isLogin,
    login,
    logout,
  }
})
```

:::

::: tip
VueUse 在小程序端需要 `TransitionGroup` 的 polyfill。模板已经安装 `vite-plugin-uni-polyfill` 来补齐这个 API。不要删除它。没有这个插件，部分 VueUse 组合式函数会在小程序构建时失败。
:::
