# dsh-go-connect-mika

> 标签: dsh-bundle, dsh-go, dsh-plugin, gateway, lan, mcp, mika, openai-compatible, plugin

## 简介

把 dsh-go 宿主已接好的模型，以 OpenAI 兼容地址在局域网内共享给任意客户端（Mika、平板、电脑等），并可直连 Mika 的 MCP 把任务派给它。代理跑在引擎进程内，上游端口自动探测；非本机客户端用一键生成的设备令牌（只存哈希、可撤销、失败限速），网关 key 仅限本机，管理接口与调用面分开鉴权；外部调用照常计入宿主用量账本。

## 官网

- 官网：https://github.com/YOUNG-FELIX/dsh-go-connect-mika#readme
- 源码仓库：https://github.com/YOUNG-FELIX/dsh-go-connect-mika.git
- npm 页面：https://www.npmjs.com/package/dsh-go-connect-mika

## 历史版本号

- 当前版本：1.5.2

- 0.0.0-stage
- 1.5.0
- 1.5.1
- 1.5.2

## 获取地址

- npm 安装：`npm install dsh-go-connect-mika`
- npm registry：https://registry.npmjs.org/dsh-go-connect-mika
