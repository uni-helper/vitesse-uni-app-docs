# 命令行与 unh

模板用 [@uni-helper/unh](https://uni-helper.js.org/unh/) 包装 `uni` 命令。`dev` 和 `build` 先让相关插件把 `pages.json`、`manifest.json` 和 `uni-pages.d.ts` 写入磁盘，再执行 `uni`。因此，冷启动时页面配置已经存在。

## 命令

| 命令 | 实际执行 | 说明 |
| --- | --- | --- |
| `pnpm dev` | `unh dev` | 启动默认平台的开发服务器 |
| `pnpm dev <platform>` | `unh dev <platform>` | 启动指定平台的开发服务器 |
| `pnpm build` | `unh build` | 构建默认平台 |
| `pnpm build <platform>` | `unh build <platform>` | 构建指定平台 |
| `pnpm about` | `unh info` | 打印项目依赖和环境信息 |
| `pnpm typecheck` | `vue-tsc --noEmit` | 类型检查，见 [TypeScript](./typescript) |
| `pnpm lint` | `eslint .` | 检查代码 |
| `pnpm lint:fix` | `eslint . --fix` | 检查代码并自动修复 |
| `pnpm test` | `vitest` | 运行测试，见[测试](./testing) |

## 平台参数

不写平台时，使用 `unh.config.ts` 中的 `platform.default`。模板的默认值是 `h5`。

```bash
pnpm dev              # h5
pnpm dev wx           # mp-weixin
pnpm build app        # app
pnpm build h5:ssr     # h5 的 SSR 构建
```

`unh.config.ts` 配置了两个别名：`w` 和 `h` 指向 `h5`，`wx` 指向 `mp-weixin`。`unh` 先把别名解析为完整平台名。其余参数原样传给 `uni`。因此，`unh build mp-weixin --mode uat` 等于 `uni build -p mp-weixin --mode uat`。`h5:ssr` 是例外：SSR 对 `uni` 是 `--ssr` 开关，因此 `unh` 执行 `uni build -p h5 --ssr`。

用 `pnpm exec unh platform` 查看平台全名。常用值有 `h5`、`mp-weixin`、`mp-alipay`、`mp-toutiao`、`app`、`app-android`、`app-ios`、`app-harmony`。

## unh 做了什么

`uni` 在 Vite 配置阶段读取磁盘上的 `pages.json`。使用 `vite-plugin-uni-pages` 时，冷启动时磁盘上还没有这个文件。`uni` 会读到占位内容，关闭页面特性，产物的页面跳转会在运行时出错。

`unh` 在 `dev` 和 `build` 之前先在子进程中执行一次 Vite 的 `resolveConfig`。这个步骤只触发插件初始化，让插件把真实配置写入磁盘，然后执行 `uni` 命令。预生成只在项目安装了 `@uni-helper/vite-plugin-uni-pages` 或 `@uni-helper/vite-plugin-uni-manifest` 时执行。预生成失败时，`unh` 只打印警告，不阻断命令。

## 配置文件

```ts
// unh.config.ts
import { defineConfig } from '@uni-helper/unh'

export default defineConfig({
  platform: {
    // 不指定平台时使用
    default: 'h5',
    // 平台别名
    alias: {
      'h5': ['w', 'h'],
      'mp-weixin': 'wx',
    },
  },
})
```

其余配置项：

- `platform.alias`：平台别名。一个平台可以配置一个或多个别名。
- `hooks`：在 `prepare`、`dev`、`build` 前后执行自定义逻辑。可用字段为 `prepare`、`dev`、`onDevAfter`、`build`、`onBuildAfter`。
- `env`：按平台和模式加载环境变量，并生成类型声明。`mode` 不能设为 `local`。
- `devtools`：自动打开小程序开发者工具。`devtools.open` 只对 `mp-*` 平台生效。目前只支持微信开发者工具。用 `devtools.cliPath` 指定各平台的 CLI 路径。
- `deploy`：小程序部署配置。字段与 [@uni-helper/deploy](https://github.com/uni-helper/deploy) 一致，见[部署](../../getting-started/deployment)。

`autoGenerate` 已经废弃。配置这个字段不会产生效果。`unh` 会输出一条警告，提示你删除它。

完整说明见 [unh 文档](https://uni-helper.js.org/unh/)。

## 其它命令

```bash
pnpm exec unh prepare      # 只运行 hooks.prepare
pnpm exec unh deploy wx    # 上传微信小程序体验版
pnpm exec unh platform     # 列出可用平台
pnpm exec unh --version    # 显示 unh 版本
```

::: warning
`unh` 只支持 ESM。启动时，它检查最近一层 `package.json` 的 `type` 字段。这个字段不是 `module` 时，`unh` 直接退出。模板已经设置这个字段。把项目改为 CommonJS 会导致 `dev` 和 `build` 全部失败。
:::
