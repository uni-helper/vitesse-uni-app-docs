# 测试

模板带有 Vitest 和 [vitest-environment-uniapp](https://github.com/uni-helper/vitest-environment-uniapp)。测试运行在小程序运行时中。测试通过 [uni-app 自动化测试](https://uniapp.dcloud.net.cn/worktile/auto/quick-start.html) 的 `program` 对象操作页面。

## 命令

```bash
pnpm test        # vitest，watch 模式
pnpm test --run  # 运行一次后退出
```

## 前提

测试依赖微信开发者工具。运行前必须：

1. 安装微信开发者工具。
2. 在开发者工具的设置中打开服务端口。自动化 HTTP 端口必须可以连接。

端口未打开时，Vitest 在初始化测试环境时失败：

```text
测试环境初始化失败 Error: Failed to launch Wechat web devTools , please make sure http port is open
```

CI 不执行测试。CI 只运行 `lint`、`typecheck` 和三个平台的 `build`。

## 配置

```ts
// vitest.config.ts
import { defineConfig } from 'vitest/config'

export default defineConfig({
  test: {
    environment: 'uniapp',
    environmentOptions: {
      uniapp: {
        platform: 'mp-weixin',
        projectPath: './src',
        port: 5121,
      },
    },
  },
})
```

- `environment: 'uniapp'` 使用 `vitest-environment-uniapp` 提供的测试环境。
- `platform` 是测试平台。模板使用微信小程序。
- `projectPath` 是小程序项目目录。`port` 是自动化和开发者工具通信的端口。

::: tip
`program`、`Page` 和 `Element` 的类型来自 `vitest-environment-uniapp/types`。模板已经把它们写入 `tsconfig.json` 的 `types` 数组。测试文件不需要额外声明。
:::

## 写测试

```ts
// tests/index.test.ts
import { beforeAll, describe, expect, it } from 'vitest'

describe('test title', () => {
  let page: Page
  beforeAll(async () => {
    page = await program.currentPage()
    await page.waitFor(3000)
  })

  it('check uni-helper logo label', async () => {
    const el = await page.$('.uni-helper-logo__label')
    const text = await el.text()
    expect(text).toEqual('uni-helper')
  })
})
```

`program` 是小程序端的控制对象。它负责跳转和获取页面。`page` 是当前页面对象，负责查找元素。常用方法如下：

| 方法 | 作用 |
| --- | --- |
| `program.currentPage()` | 获取当前页面 |
| `program.navigateTo(url)` | 跳转页面并返回新页面 |
| `program.callUniMethod(name, ...args)` | 调用 `uni` 上的方法 |
| `program.mockUniMethod(name, result)` | 替换 `uni` 方法的返回结果 |
| `page.waitFor(ms \| selector)` | 等待时间结束或元素出现 |
| `page.$(selector)` / `page.$$(selector)` | 获取一个或多个元素 |
| `el.text()` / `el.property(name)` / `el.tap()` | 读取文本、读取属性或点击元素 |

这是一部分接口。完整列表见 [uni-app 文档](https://uniapp.dcloud.net.cn/worktile/auto/api.html)。
