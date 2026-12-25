# dsh-cost-guard

> 标签: budget, cost, cost-guard, deepseek-harness, dsh, dsh-plugin, guard, ledger, limit, llm-cost, quota, spend, token-cost, 成本, 拦截, 预算

## 简介

在烧钱之前拦住：按会话 / 按模型 / 按当天三条预算上限，超限返回 blocked（不抛异常）并说明触发的是哪一条，放行则把本轮预估金额记进原子落盘的账本。零运行时依赖，含 CLI。 | DSH plugin that gates model calls before they burn money: per-session, per-model and per-day budget ceilings, a structured allowed/blocked decision that names t

## 官网

- npm 页面：https://www.npmjs.com/package/dsh-cost-guard

## 历史版本号

- 当前版本：0.1.0

- 0.0.0-stage
- 0.0.1
- 0.1.0

## 获取地址

- npm 安装：`npm install dsh-cost-guard`
- npm registry：https://registry.npmjs.org/dsh-cost-guard
- Node 要求：>=22
