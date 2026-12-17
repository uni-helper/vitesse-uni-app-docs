# 路由中间件

[`@uni-helper/vite-plugin-uni-middleware`](https://github.com/uni-helper/vite-plugin-uni-middleware) 在跳转发生前执行中间件。中间件可以挂在所有页面上，也可以只挂在某一页上。它适合做登录校验、权限判断和埋点。

## 写一个中间件

中间件放在 `src/middleware` 中。用 `defineMiddleware` 获取类型提示。

```ts
// src/middleware/track.ts
import { defineMiddleware } from '@uni-helper/vite-plugin-uni-middleware/runtime'

export default defineMiddleware((to) => {
  console.log('即将进入', to.route)
})
```

`to` 和 `from` 描述页面地址。它们不是页面实例：

| 字段 | 内容 |
| --- | --- |
| `route` | 页面路径，不带前导斜杠，例如 `pages/index` |
| `url` | 完整地址，带前导斜杠和查询串，例如 `/pages/hi?name=uni` |

## 挂中间件

全局中间件写在 `pages.config.ts` 中。每个页面都会执行它：

```ts
// pages.config.ts
import { defineUniPages } from '@uni-helper/vite-plugin-uni-pages'

export default defineUniPages({
  middleware: ['track'],
})
```

页面级中间件写在页面的 `definePage` 中：

```vue
<!-- src/pages/hi.vue -->
<script setup lang="ts">
definePage({
  middleware: ['hiGuard'],
})
</script>
```

也可以在 `pages.json` 中直接写中间件：

- 顶层 `middleware` 是全局中间件。
- `pages[].middleware` 只作用于该页面。
- `subPackages[].pages[].middleware` 只作用于该子包页面。插件用子包的 `root` 和页面 `path` 拼出完整路由。这个路由与 `getCurrentPages()` 返回的 `route` 相同。

执行顺序是全局在前，页面在后。同一层按 `middleware` 数组的顺序执行。遇到第一个不放行的结果时，守卫停止执行后面的中间件。同一个名字写两遍时，守卫只执行一次。

## 注册守卫

中间件表由插件在构建时生成。从虚拟模块 `virtual:uni-middleware` 导入这个表，并在 `main.ts` 中交给 `createNavigationGuardPlugin`：

```ts
// src/main.ts
import { createNavigationGuardPlugin } from '@uni-helper/vite-plugin-uni-middleware/runtime'
import { middlewares } from 'virtual:uni-middleware'
import { createSSRApp } from 'vue'
import App from './App.vue'

export function createApp() {
  const app = createSSRApp(App)
  app.use(createNavigationGuardPlugin(middlewares))
  return { app }
}
```

中间件表必须由调用方传入。运行时如果自己导入虚拟模块，会和中间件文件形成循环依赖。小程序构建会报 `Circular chunk`。

编辑器需要类型提示时，在声明文件中引用客户端类型：

```ts
/// <reference types="@uni-helper/vite-plugin-uni-middleware/client" />
```

## 中间件名

中间件名由文件路径推导，不是简单去掉扩展名。推导规则如下：

1. 取文件名，去掉扩展名。
2. 文件名是 `index` 时，改用所在目录名。
3. 从外到内把目录段拼到文件名前面。遇到与文件名第一段相同的目录段时停止。
4. 把结果转为 PascalCase，再转为 camelCase。

| 文件 | 中间件名 |
| --- | --- |
| `auth.ts` | `auth` |
| `hi-guard.ts` | `hiGuard` |
| `vip/index.ts` | `vip` |
| `user/profile.ts` | `userProfile` |
| `user/user-list.ts` | `userList` |
| `blog/posts/index.ts` | `blogPosts` |

`user/user-list.ts` 的目录段与文件名第一段都是 `user`。重复部分被去掉，结果是 `userList`。目录名和文件名按大小写、`-` 和 `_` 切分。`user-list` 和 `userList` 等价。

插件不扫描 `.uts` 和 `.d.ts` 文件。两个文件推导出同一个名字时，先扫描到的文件生效。构建时输出警告。

名字写错时构建失败。错误信息列出引用它的页面和所有可用的名字。

## 返回值

| 返回值 | 行为 |
| --- | --- |
| `undefined` / `true` | 放行 |
| `false` | 取消本次跳转。页面已经显示时回退一页。页面栈只有一页时只报错 |
| `string` | 把字符串当作地址，用 `uni.redirectTo` 跳转 |
| `{ url, method?, options? }` | 指定跳转方式。`method` 默认是 `redirectTo` |

中间件可以返回 Promise。守卫等待 Promise 结束后再决定：

```ts
export default defineMiddleware(async (to) => {
  if (!(await checkToken())) {
    return { url: '/pages/login', method: 'reLaunch' }
  }
})
```

中间件抛出异常或返回无效值时，守卫把错误打印到控制台，然后继续执行下一个中间件。用户不会卡在当前页面。

## 两条执行路径

守卫有两个入口。它们覆盖 uni-app 中所有进入页面的方式：

1. 调用 `uni.navigateTo`、`uni.redirectTo`、`uni.reLaunch` 或 `uni.switchTab` 时，守卫先执行中间件。被拦下的跳转不会发生，页面不会渲染。
2. 页面 `onShow` 兜底。点击 TabBar、小程序冷启动和 H5 直接修改地址栏这三类入口不经过上面的 API。页面显示后，守卫再执行一次中间件。需要改道时，守卫再跳转。

兜底路径上页面已经渲染。因此用户会看到一次短暂的闪现。要求完全不闪现时，把受保护页面放在普通页面中，不要放进 TabBar。两条路径不会重复执行同一组中间件。

两个页面互相跳转时，守卫会阻止循环。守卫记录已经离开的页面。如果下一次跳转回到列表中的页面，守卫停止跳转并报错。

`onShow` 兜底可能读不到查询串。此时 `from` 的 `url` 只有 `/${route}`。

## 模板里的例子

- `src/middleware/track.ts` 是全局中间件。它把最近访问的路径写入 `visitedRoute`。`src/pages/hi.vue` 显示这个值。
- `src/middleware/hi-guard.ts` 是页面级中间件。它只在 `pages/hi` 上生效，检查地址中是否有 `name` 参数。

## 限制

- 守卫运行在客户端，只能控制界面。接口权限仍然必须在服务端校验。
- 被拦下的导航不会触发 `success` 和 `fail` 回调。这是 uni-app 拦截器的行为。中间件返回跳转地址时，调用方的回调会附加到那次跳转上。
- playground 构建验证了 H5 和微信小程序。App 平台尚未验证。
- 插件支持 uni-app x 蒸汽模式、TypeScript 和 `.uvue` 页面。它不支持 uni-app x VDOM 模式和 UTS。模板不使用 uni-app x。

完整说明见[插件文档](https://github.com/uni-helper/vite-plugin-uni-middleware)。
