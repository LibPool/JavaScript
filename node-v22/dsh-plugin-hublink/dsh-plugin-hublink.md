# dsh-plugin-hublink

> 标签: cost-guard, deepseek-harness, dsh, dsh-plugin, finops, hub, lingport, model-routing, permission-gate, policy, telemetry, token-guard, usage, usage-reporting

## 简介

DSH 插件：把本机用量上报到灵港（LingPort）hub，并在模型调用前执行 hub 下发的预算护栏（到线降级、超限硬拦）。outbox + 批量 + 幂等键，凭证只落 0600 文件，脱敏规则强制生效，拉策略走 ETag。零运行时依赖。

## 官网

- 官网：https://github.com/lingdawork/dsh-plugin-hublink#readme
- 源码仓库：git+https://github.com/lingdawork/dsh-plugin-hublink.git
- npm 页面：https://www.npmjs.com/package/dsh-plugin-hublink

## 历史版本号

- 当前版本：0.3.10

- 0.0.0-stage
- 0.3.10
- 0.3.9

## 获取地址

- npm 安装：`npm install dsh-plugin-hublink`
- npm registry：https://registry.npmjs.org/dsh-plugin-hublink
- Node 要求：>=22.6
