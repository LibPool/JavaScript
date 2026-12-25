# dsh-financial-reconciliation

> 标签: audit, bank-statement, deepseek-harness, dsh, dsh-plugin, explainable, financial-reconciliation, integer-cents, invoice-matching, ledger, reconciliation, 发票核对, 对账, 流水勾兑, 财务对账

## 简介

两本账对账，结果可解释：把两份 CSV/JSON/JSONL 流水逐笔配对，按「精确 → 金额+日期(±N 天) → 金额容差 → 单号」四层降级，每笔给 matchedBy 与 confidence（模糊匹配绝不写成精确匹配）；金额一律整数分（无浮点误差）；重复入账只标 possible_duplicate 并列出全部候选，不替用户判定；五类结果分开，不平就明确说平不了。不联网、不查库、不解析 xlsx、零依赖。 | Explainable two-ledger reconciliation: matc

## 官网

- npm 页面：https://www.npmjs.com/package/dsh-financial-reconciliation

## 历史版本号

- 当前版本：0.1.0

- 0.0.0-stage
- 0.0.1
- 0.1.0

## 获取地址

- npm 安装：`npm install dsh-financial-reconciliation`
- npm registry：https://registry.npmjs.org/dsh-financial-reconciliation
- Node 要求：>=22
