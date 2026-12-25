# dsh-exec-ledger

> 标签: agent-discipline, audit, coo, deepseek-harness, dsh, dsh-plugin, ledger, pre-execute, precheck

## 简介

执行纪律记账：监听 tools/pre-execute，把没有先过开工自检的执行类工具调用记一行到 ~/.dsh/coo-guard/exec-log.jsonl（2 MB 轮转），只记账、从不拦截；用 coo_guard_stats 查看最近 N 天的未自检比例。 Record-only pre-work-check ledger for DeepSeek Harness: a tools/pre-execute hook counts execution-class tool calls that w

## 官网

- 源码仓库：https://github.com/REPLACE-ME/dsh-exec-ledger.git
- npm 页面：https://www.npmjs.com/package/dsh-exec-ledger

## 历史版本号

- 当前版本：0.1.0

- 0.0.0-stage
- 0.1.0

## 获取地址

- npm 安装：`npm install dsh-exec-ledger`
- npm registry：https://registry.npmjs.org/dsh-exec-ledger
- Node 要求：^22.19.0 || >=24.0.0
