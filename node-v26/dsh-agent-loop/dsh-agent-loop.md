# dsh-agent-loop

> 标签: agent, automation, budget, checkpoint, deepseek-harness, dsh, dsh-plugin, loop, predicate, resume, 循环, 退出条件

## 简介

循环执行 agent 任务直到「退出条件被证明」为止：until 只认白名单结构化断言（predicate / json_path_equals / file_exists / all / any），绝不 eval；每轮只交还本轮提示词 + 上轮结果 + 是否该继续，插件本身不执行任意代码；三道闸 maxRounds / maxUsd / noProgressRounds 任一触发都点名并说明为什么没证明；状态原子落盘、可 status / history / stop / 续跑。零运行时依赖，含 CLI

## 官网

- npm 页面：https://www.npmjs.com/package/dsh-agent-loop

## 历史版本号

- 当前版本：0.1.0

- 0.0.0-stage
- 0.1.0

## 获取地址

- npm 安装：`npm install dsh-agent-loop`
- npm registry：https://registry.npmjs.org/dsh-agent-loop
- Node 要求：>=22
