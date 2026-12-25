# dsh-cdc-replication

> 标签: agent, arrow, cdc, data-pipeline, deepseek-harness, dsh, dsh-plugin, etl, incremental, mysql, postgres, replication, schema-drift, verification, 数据复制

## 简介

数据复制与变更数据捕获（CDC）的核对层：把源端增量变更搬到目标端，搬运时校验批次是否一致，最后回答「搬了多少、丢了哪几行」。 | A verification layer for CDC data replication: move incremental changes from source to target, validate each batch in flight, and answer exactly how many rows moved and which ones were lost

## 官网

- npm 页面：https://www.npmjs.com/package/dsh-cdc-replication

## 历史版本号

- 当前版本：0.0.1

- 0.0.0-stage
- 0.0.1

## 获取地址

- npm 安装：`npm install dsh-cdc-replication`
- npm registry：https://registry.npmjs.org/dsh-cdc-replication
- Node 要求：>=22
