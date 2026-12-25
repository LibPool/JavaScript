# @linlveo/dsh-perf

> 标签: deepseek-harness, deepseek-harness-plugin, dsh, dsh-plugin, native, performance, profiler, profiling, windows, 性能, 零依赖

## 简介

DSH 性能侦测台：三层采样（进程内事件循环/工具与轮次开销归因、进程级 Win32 原生引擎、硬件温度功耗显存与 GPU 利用率），提供 11 个 perf_* 工具、窗口底栏状态条（dsh.client + shell.bottom slot，约 11KB）、自托管面板 /perf/panel 与 GET|POST /perf/* 端点。引擎为 FLINT_CHAN 写的 31KB 原生 exe，零运行时依赖。

## 官网

- 官网：https://github.com/LinLVEO/dsh-perf
- 源码仓库：git+https://github.com/LinLVEO/dsh-perf.git
- npm 页面：https://www.npmjs.com/package/@linlveo/dsh-perf

## 历史版本号

- 当前版本：0.2.5

- 0.0.0-stage
- 0.1.0
- 0.1.1
- 0.1.2
- 0.1.3
- 0.2.1
- 0.2.2
- 0.2.5

## 获取地址

- npm 安装：`npm install @linlveo/dsh-perf`
- npm registry：https://registry.npmjs.org/@linlveo/dsh-perf
- Node 要求：>=20
