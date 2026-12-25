# dsh-migration-audit

> 标签: agent, backfill, database, deepseek-harness, dsh, dsh-plugin, idempotent, locking, migration, mysql, postgres, rollback, schema, sql, 数据库迁移

## 简介

Static review of database migration scripts: score lock risk, backfill strategy, rollback-ability, idempotency and concurrent-write safety, naming the statement that would stall production. | 静态审数据库迁移脚本：按锁表风险、回填方式、可回滚性、幂等性、并发写入五项打分，并指出哪一行会导致线上卡住。

## 官网

- npm 页面：https://www.npmjs.com/package/dsh-migration-audit

## 历史版本号

- 当前版本：0.0.1

- 0.0.0-stage
- 0.0.1

## 获取地址

- npm 安装：`npm install dsh-migration-audit`
- npm registry：https://registry.npmjs.org/dsh-migration-audit
- Node 要求：>=22
