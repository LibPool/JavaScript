# dsh-pricing

> 标签: billing, breakeven, cost, deepseek-harness, dsh, dsh-plugin, margin, offline, pricing, quota, unit-economics, 定价, 毛利, 盈亏平衡

## 简介

离线算价：单次成本、建议售价、毛利与毛利率、盈亏平衡调用量、批量价目表、两份价目表对比。区分 quota_type=1 按次与 quota_type=0 按 token 倍率，额度换算 ¥1=500000 写成常量，每条结果带 formula 与 steps 供手工复核；未知项标 unknown 不填 0，读不到价格表就 unconfigured 拒绝给价。零运行时依赖，含 CLI。 | Offline unit-economics for AI/API products: per-call cost,

## 官网

- npm 页面：https://www.npmjs.com/package/dsh-pricing

## 历史版本号

- 当前版本：0.1.0

- 0.0.0-stage
- 0.0.1
- 0.1.0

## 获取地址

- npm 安装：`npm install dsh-pricing`
- npm registry：https://registry.npmjs.org/dsh-pricing
- Node 要求：>=22
