# pi-session-integrity

> 标签: concurrency, integrity, multi-writer, pi, pi-coding-agent, pi-extension, pi-package, session, session-history

## 简介

Single-writer ownership for Pi session files: atomic owner pointer (first process wins) + claim heartbeats + /proc write-fd detection; followers register read-only intent; one-shot divergence snapshot. No per-session copies, no input hooks.

## 官网

- 官网：https://github.com/xiaquwan1001/pi-plugins-src/tree/main/pi-session-integrity#readme
- 源码仓库：git+https://github.com/xiaquwan1001/pi-plugins-src.git
- npm 页面：https://www.npmjs.com/package/pi-session-integrity

## 历史版本号

- 当前版本：0.12.0

- 0.5.3
- 0.5.4
- 0.5.5
- 0.5.6
- 0.5.7
- 0.6.0
- 0.6.1
- 0.7.0
- 0.7.1
- 0.8.0
- 0.8.1
- 0.9.0

## 获取地址

- npm 安装：`npm install pi-session-integrity`
- npm registry：https://registry.npmjs.org/pi-session-integrity
- Node 要求：>=22.19.0
