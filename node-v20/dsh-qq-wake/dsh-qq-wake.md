# dsh-qq-wake

> 标签: dsh, dsh-plugin, qq, qq-link, resume, session, watchdog

## 简介

跟 QQ 绑定的会话一叫就醒：插件加载时（也就是 DSH 刚起来时）把绑定里的会话挨个叫一遍，没活着的用 ctx.agents.resume() 提起来（带上 provider/model，不然醒了一跑就报 has no provider/model）；之后再用事件驱动 + 1.2 秒 stat 兜底盯 ~/.dsh/logs 当补充手段。设置面板带 provider 选项卡、自动列模型和思考强度、密钥 AES-256-GCM 加密落盘。

## 官网

- 官网：https://github.com/waning-sun/dsh-qq-wake#readme
- 源码仓库：git+https://github.com/waning-sun/dsh-qq-wake.git
- npm 页面：https://www.npmjs.com/package/dsh-qq-wake

## 历史版本号

- 当前版本：0.5.5

- 0.0.0-stage
- 0.5.2
- 0.5.3
- 0.5.4
- 0.5.5

## 获取地址

- npm 安装：`npm install dsh-qq-wake`
- npm registry：https://registry.npmjs.org/dsh-qq-wake
- Node 要求：>=20
