# @irwdone/dsh-tool-call-leak-fix

> 标签: context-repair, deepseek-harness, dsh, dsh-plugin, guard, invoke-tag-leak, leaked-as-text, plugin, self-healing, silent-failure, tool-call, tool-calling

## 简介

Fixes DSH's silent failure where a tool call never executes and its markup (antml:-prefixed or bare invoke/parameter tags) leaks into the reply as text: detects and denies damaged calls, self-heals within the same turn, and after a fork voids the damaged

## 官网

- 官网：https://github.com/IRwDONE/dsh-tool-call-leak-fix#readme
- 源码仓库：git+https://github.com/IRwDONE/dsh-tool-call-leak-fix.git
- npm 页面：https://www.npmjs.com/package/@irwdone/dsh-tool-call-leak-fix

## 历史版本号

- 当前版本：0.5.1

- 0.0.0-stage
- 0.5.0
- 0.5.1

## 获取地址

- npm 安装：`npm install @irwdone/dsh-tool-call-leak-fix`
- npm registry：https://registry.npmjs.org/@irwdone/dsh-tool-call-leak-fix
