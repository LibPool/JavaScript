# dsh-restore

> 标签: backup, deepseek-harness, disaster-recovery, dry-run, dsh, dsh-plugin, journal, recovery, restore, rollback, snapshot, 回滚, 备份, 恢复

## 简介

备份的恢复那半：把一份目录树快照恢复到目标目录，默认只出计划（新增/覆盖/删除三类计数 + 冲突原因），确认后才写，写前先落 journal、逐文件记 pre-image，中途失败可续跑、可回滚。拒绝系统根、home 根与白名单外路径，符号链接一律不解引用。零运行时依赖，含 CLI。 | DSH plugin for the recovery half nobody names: restore a directory-tree snapshot with a readable dry-run plan

## 官网

- npm 页面：https://www.npmjs.com/package/dsh-restore

## 历史版本号

- 当前版本：0.1.0

- 0.0.0-stage
- 0.0.1
- 0.1.0

## 获取地址

- npm 安装：`npm install dsh-restore`
- npm registry：https://registry.npmjs.org/dsh-restore
- Node 要求：>=22
