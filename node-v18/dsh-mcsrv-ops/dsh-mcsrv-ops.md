# dsh-mcsrv-ops

> 标签: backup, deepseek-harness, deploy, dsh-plugin, minecraft, minecraft-server, ops, panel, pterodactyl, rcon, server, server-management

## 简介

MC 服务器面板：在 DeepSeek Harness 的对话里直接接管 Minecraft 服务器——查状态、读日志、改文件、部署 jar、启停重启、备份回滚。支持翼龙（Pterodactyl）面板 API 与只有 SFTP + RCON 的自研面板；每步写操作都先出变更表、再快照、plan/apply 两阶段复核 sha256、失败自动回滚（含删除新增文件），世界目录/路径越狱/运行中替换 jar 三条护栏任何权限档都不可豁免，全程审计且密钥只从页面录入。

## 官网

- npm 页面：https://www.npmjs.com/package/dsh-mcsrv-ops

## 历史版本号

- 当前版本：0.1.0

- 0.0.0-stage
- 0.1.0

## 获取地址

- npm 安装：`npm install dsh-mcsrv-ops`
- npm registry：https://registry.npmjs.org/dsh-mcsrv-ops
