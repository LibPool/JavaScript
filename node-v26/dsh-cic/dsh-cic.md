# dsh-cic

> 标签: cic, deepseek-harness, dsh-plugin, ecustcic, modelgate, oidc, quota, sidebar

## 简介

把 ECUSTCIC ModelGate（ai.ecustcic.com）接进 DeepSeek Harness：侧边栏展示账户级剩余额度，并在没有密钥时通过浏览器 OIDC 授权自动获取网关 API Key、写入 DSH 凭据，同时把 cic 提供方和初始模型 deepseek-v4-flash（256k，仅文本）写进 profile 配置；模型列表取自网关（自动写入全部 deepseek 系列并按其 supports_vision 标记识图），每个同步回来的 DeepSeek 模型带四档推理等级 of

## 官网

- npm 页面：https://www.npmjs.com/package/dsh-cic

## 历史版本号

- 当前版本：0.7.7

- 0.0.0-stage
- 0.3.1
- 0.3.2
- 0.5.1
- 0.6.0
- 0.7.0
- 0.7.1
- 0.7.2
- 0.7.3
- 0.7.6
- 0.7.7

## 获取地址

- npm 安装：`npm install dsh-cic`
- npm registry：https://registry.npmjs.org/dsh-cic
- Node 要求：^22.19.0 || >=24.0.0
