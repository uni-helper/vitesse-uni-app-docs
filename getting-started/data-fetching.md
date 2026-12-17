# 数据获取

你可以使用第三方请求库。一般情况下，直接使用 `uni-app` 内置方法即可。

## `uni-app` 内置方法

`uni-app` 提供 [uni.request](https://uniapp.dcloud.net.cn/api/request/request.html)、[uni.uploadFile](https://uniapp.dcloud.net.cn/api/request/network-file.html#uploadfile)、[uni.downloadFile](https://uniapp.dcloud.net.cn/api/request/network-file.html#downloadfile)、[WebSocket](https://uniapp.dcloud.net.cn/api/request/websocket.html) 等接口。一般情况下，你可以直接使用这些接口。

## @uni-helper/uni-use

[@uni-helper/uni-use](https://github.com/uni-helper/uni-use) 把常用的 uni API 封装成组合式函数。模板已经安装这个包。`src/pages/hi.vue` 用 `useQuery` 读取页面参数：

```ts
import { useQuery } from '@uni-helper/uni-use'

const { value: name } = useQuery('name')
```

完整列表见 [uni-use 文档](https://uni-helper.js.org/uni-use/api/)。这个包不依赖 `@vueuse/core`。

## axios

如果你使用 [axios](https://github.com/axios/axios) 及其生态，可以使用 [@uni-helper/axios-adapter](https://github.com/uni-helper/axios-adapter)。它是为 `uni-app` 和 uni-app x 蒸汽模式开发的 `axios` 适配器。它支持所有 uni-app 平台。

```ts
import { createUniAppAxiosAdapter } from '@uni-helper/axios-adapter'
import axios from 'axios'

axios.defaults.adapter = createUniAppAxiosAdapter()

const response = await axios.get('/user?id=12345')
```

使用 `useAxios` 时，先注册适配器，再安装 `@vueuse/integrations`：

```ts
import { useAxios } from '@vueuse/integrations/useAxios'

const { data, isFinished } = useAxios('/user?id=12345')
```

模板没有安装 `axios`、`@uni-helper/axios-adapter` 和 `@vueuse/integrations`。按需安装它们。

## @uni-helper/uni-network

[@uni-helper/uni-network](https://github.com/uni-helper/uni-network) 是为 `uni-app` 和 uni-app x 蒸汽模式开发的 `Promise` HTTP 客户端。它的灵感来自 `axios@0.27.2`。它基于 `uni-app` API 实现，体积更小，TypeScript 类型更贴近 `uni-app`。

```ts
import { un } from '@uni-helper/uni-network'

try {
  const response = await un.get('/user?id=12345')
  console.log(response)
}
catch (error) {
  console.error(error)
}
```

模板没有安装这个包。按需安装它。
