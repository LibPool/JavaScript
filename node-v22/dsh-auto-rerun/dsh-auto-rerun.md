# dsh-auto-rerun

> 标签: deepseek-harness, disconnect, dsh, dsh-plugin, model-fallback, network, rerun, resilience, retry

## 简介

模型断连自动重跑：同一会话内守住当前模型一直重试直到跑通（免费模型易堵塞；退避封顶），只有订阅过期/key 失效这类死路报错才停；另可选回合级 followup 续跑与选模型重试（默认关），并在右侧栏提供运行状态与开关面板。Keep a turn alive across provider hiccups: retries the same model in-session until it succeeds, stops only on dead routes (expired subscription

## 官网

- 官网：https://github.com/good-saltfish/dsh-auto-rerun#readme
- 源码仓库：git+https://github.com/good-saltfish/dsh-auto-rerun.git
- npm 页面：https://www.npmjs.com/package/dsh-auto-rerun

## 历史版本号

- 当前版本：1.8.6

- 0.0.0-stage
- 1.8.4
- 1.8.5
- 1.8.6

## 获取地址

- npm 安装：`npm install dsh-auto-rerun`
- npm registry：https://registry.npmjs.org/dsh-auto-rerun
- Node 要求：>=20
