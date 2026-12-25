# dsh-dataset

> 标签: csv, dataset, deepseek-harness, diff, dsh, dsh-plugin, jsonl, profiling, schema, snapshot, type-inference, 快照, 数据集

## 简介

数据集快照与版本差异（DSH 插件 + 零依赖 CLI）：CSV/JSONL 的可复现快照（行数/字节/字段类型画像/内容 sha256，文件名含内容哈希、同样内容同 hash）、两次快照的 diff（行数增减 +12/-3、字段增删、类型变化 from→to、样例漂移且长值截断）、单次画像与 JSON 导出。类型推断保守：integer/number/boolean/date/string/empty，两类以上并存给 mixed 并附实际分布，绝不强行归一；>50k 行自动采样并标 sampled:tr

## 官网

- npm 页面：https://www.npmjs.com/package/dsh-dataset

## 历史版本号

- 当前版本：0.1.0

- 0.0.0-stage
- 0.0.1
- 0.1.0

## 获取地址

- npm 安装：`npm install dsh-dataset`
- npm registry：https://registry.npmjs.org/dsh-dataset
- Node 要求：>=22
