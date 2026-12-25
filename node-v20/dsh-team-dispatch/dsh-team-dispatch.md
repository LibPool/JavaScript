# dsh-team-dispatch

> 标签: agent-teams, deepseek-harness, dispatch, dsh, dsh-plugin, enforcement, task-board

## 简介

把复杂任务拆成能同时开跑的子任务，几条线并行推进，原本一个人串行做完的工单被压成并行几条线同时收尾。规则不是建议而是硬拦：systemPrompt 常驻注入派发顺序，tools/pre-execute 直接拒绝「没建任务板任务就 spawn」「建任务不带 write_scopes」「认领不带 expected_revision」，另有三条不阻断的催收/催删/催重派提醒和一条 team_serial_ack 串行声明。需求清单工具 team_requirement 把用户提的每条要求记成可勾销的待办，清单没

## 官网

- 官网：https://github.com/yyyyyyyywsy/dsh-team-dispatch#readme
- 源码仓库：git+https://github.com/yyyyyyyywsy/dsh-team-dispatch.git
- npm 页面：https://www.npmjs.com/package/dsh-team-dispatch

## 历史版本号

- 当前版本：0.4.48

- 0.0.0-stage
- 0.4.48

## 获取地址

- npm 安装：`npm install dsh-team-dispatch`
- npm registry：https://registry.npmjs.org/dsh-team-dispatch
- Node 要求：>=22.19.0
