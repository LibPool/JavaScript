# dsh-db-branch

> 标签: agent, branch, copy-on-write, database, deepseek-harness, disposable, dsh, dsh-plugin, ephemeral, postgres, sandbox, snapshot, sqlite, test-isolation, 数据库分支

## 简介

给 agent 用的秒级数据库分支：用写时复制快照把生产/测试库变成一个可丢弃的分支，跑完即销毁，不污染主库。 | Instant database branches for agents: fork a production or test database into a disposable branch via copy-on-write snapshots, tear it down when the run ends, and never touch the primary.

## 官网

- npm 页面：https://www.npmjs.com/package/dsh-db-branch

## 历史版本号

- 当前版本：0.0.1

- 0.0.0-stage
- 0.0.1

## 获取地址

- npm 安装：`npm install dsh-db-branch`
- npm registry：https://registry.npmjs.org/dsh-db-branch
- Node 要求：>=22
