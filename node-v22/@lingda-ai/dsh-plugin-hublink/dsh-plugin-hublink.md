# @lingda-ai/dsh-plugin-hublink

> 标签: cost-guard, deepseek-harness, dsh, dsh-plugin, finops, hub, lingport, model-routing, permission-gate, policy, telemetry, token-guard, usage, usage-reporting

## 简介

DSH 插件：把本机用量上报到灵港（LingPort）hub，并在模型调用前执行 hub 下发的预算护栏（到线降级、超限硬拦）。outbox + 批量 + 幂等键，凭证只落 0600 文件，脱敏规则强制生效，拉策略走 ETag。零运行时依赖。

## 官网

- 官网：https://github.com/lingda-ai/dsh-plugin-hublink#readme
- 源码仓库：git+https://github.com/lingda-ai/dsh-plugin-hublink.git
- npm 页面：https://www.npmjs.com/package/@lingda-ai/dsh-plugin-hublink

## 历史版本号

- 当前版本：0.3.8

- 0.2.0
- 0.2.1
- 0.2.2
- 0.2.3
- 0.2.4
- 0.3.2
- 0.3.3
- 0.3.4
- 0.3.5
- 0.3.6
- 0.3.7
- 0.3.8

## 获取地址

- npm 安装：`npm install @lingda-ai/dsh-plugin-hublink`
- npm registry：https://registry.npmjs.org/@lingda-ai/dsh-plugin-hublink
- Node 要求：>=22.6
