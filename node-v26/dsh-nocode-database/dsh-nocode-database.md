# dsh-nocode-database

> 标签: aggregate, csv, database, deepseek-harness, dsh, dsh-plugin, join, json, local-first, no-code, nocode, query, table, 无代码数据库, 表格

## 简介

本地表库：把 CSV/JSON 灌成带类型的表，用**结构化 JSON**（不是字符串 SQL）做筛选 / 排序 / 分组聚合 / 左连内连，并导出 CSV/JSON。类型按保守口径推断（前导零、千分位、超安全整数一律 string），mixed 与空值不参与比较并计入 skippedRows；聚合口径显式（avg 分母是非空样本数并返回 n，除零给 null，字符串 sum/avg 直接拒绝）。零依赖、不装 sqlite、数据只存在调用方指定目录（JSONL + 索引元数据、原子写）。 | DSH pl

## 官网

- npm 页面：https://www.npmjs.com/package/dsh-nocode-database

## 历史版本号

- 当前版本：0.1.0

- 0.0.0-stage
- 0.0.1
- 0.1.0

## 获取地址

- npm 安装：`npm install dsh-nocode-database`
- npm registry：https://registry.npmjs.org/dsh-nocode-database
- Node 要求：>=22
