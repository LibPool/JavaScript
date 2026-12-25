# dsh-finetuning

> 标签: dataset-audit, deepseek-harness, dsh, dsh-plugin, duplicates, eval-gate, fine-tuning, finetune, regression, tokens, training-cost, 微调, 数据集体检

## 简介

微调流水线的「计划与闸」：估算训练 token 与成本（最省 / 推荐 / 保守三档，每档写明假设；单价读不到标 unknown 不填 0），给数据集做六项体检（数量 / 长度分布 / 重复率（完全+shingle 近似）/ 空样本 / 超长 / 标签缺失，重复率 >30% 判阻断），并用训练前后两组评测分数判定改进 / 持平 / 退步——不达最小可接受改进就明确 fail，不说「有提升」。**不训练、不联网**。 | DSH plugin that plans and gates a fine-tuni

## 官网

- npm 页面：https://www.npmjs.com/package/dsh-finetuning

## 历史版本号

- 当前版本：0.1.0

- 0.0.0-stage
- 0.0.1
- 0.1.0

## 获取地址

- npm 安装：`npm install dsh-finetuning`
- npm registry：https://registry.npmjs.org/dsh-finetuning
- Node 要求：>=22
