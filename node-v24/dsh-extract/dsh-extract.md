# dsh-extract

> 标签: deepseek-harness, dsh, dsh-plugin, extract, instructor, invoice, json, json-schema, outlines, resume, retry, schema-validation, structured-output, ticket, 抽取, 结构化

## 简介

结构化抽取插件：按你声明的 JSON Schema 从脏文本（文本/文件/URL）里抽结构化 JSON，自己实现最小 schema 校验（type/enum/const/properties/required/additionalProperties/items/oneOf），校验失败把错误回灌给模型重试并累计成本，没有模型通道时降级为规则抽取并标注 degraded 与 confidence。零运行时依赖，含 CLI。 | DSH plugin that extracts typed JSON from

## 官网

- npm 页面：https://www.npmjs.com/package/dsh-extract

## 历史版本号

- 当前版本：0.1.0

- 0.0.0-stage
- 0.0.1
- 0.1.0

## 获取地址

- npm 安装：`npm install dsh-extract`
- npm registry：https://registry.npmjs.org/dsh-extract
- Node 要求：>=22
