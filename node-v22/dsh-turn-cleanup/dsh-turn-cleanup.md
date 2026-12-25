# dsh-turn-cleanup

> 标签: agent-hygiene, cleanup, deepseek-harness, dsh, dsh-plugin, turn-stopping

## 简介

任务收尾清场闸门：每轮 turn 结束前检查本轮留下的临时文件与超量 .bak 备份，非空就把清单推回给模型，要求清理或逐条说明理由。只提醒不删除（可选的备份 prune 除外）。附带 Web 面板统计拦截次数、已清文件、释放空间与依从率。

## 官网

- 官网：https://github.com/Leonlee114514/dsh-turn-cleanup#readme
- 源码仓库：git+https://github.com/Leonlee114514/dsh-turn-cleanup.git
- npm 页面：https://www.npmjs.com/package/dsh-turn-cleanup

## 历史版本号

- 当前版本：0.8.4

- 0.0.0-stage
- 0.4.0
- 0.5.0
- 0.6.0
- 0.6.1
- 0.7.0
- 0.7.1
- 0.7.2
- 0.7.3
- 0.8.2
- 0.8.3
- 0.8.4

## 获取地址

- npm 安装：`npm install dsh-turn-cleanup`
- npm registry：https://registry.npmjs.org/dsh-turn-cleanup
- Node 要求：>=20
