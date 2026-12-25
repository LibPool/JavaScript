# dsh-rampart

> 标签: cpu, deepseek, deepseek-harness, dsh, dsh-plugin, guard, memory, oom, plugin, pressure, resource, windows

## 简介

Fixes the problem where DSH fans out tool calls and subagents without checking how much memory or CPU is left, dragging the machine into swap thrash, a frozen window, or a lost session. Rampart guards DSH by watching its memory budget, free physical/commi

## 官网

- 官网：https://github.com/tataCrayon/dsh-rampart#readme
- 源码仓库：git+https://github.com/tataCrayon/dsh-rampart.git
- npm 页面：https://www.npmjs.com/package/dsh-rampart

## 历史版本号

- 当前版本：0.5.1

- 0.0.0-stage
- 0.4.0
- 0.4.1
- 0.4.2
- 0.4.3
- 0.5.0
- 0.5.1

## 获取地址

- npm 安装：`npm install dsh-rampart`
- npm registry：https://registry.npmjs.org/dsh-rampart
- Node 要求：>=20
