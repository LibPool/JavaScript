# @dreamariner/dsh-ctl

> 标签: cordis, deepseek-harness, dsh

## 简介

DSH 插件仓标准工具 CLI（dsh-ctl）：实例管理（start/restart/stop/status/probe）+ 工具面子命令（profile-add / dev-hmr / sync-pack-docs / dev）+ 构建依赖策略（manifest-deps 子路径导出）。跨平台（macOS / Windows）：平台差异收口在 platform.mjs，外部工具启动收口在 run-tool.mjs（execa）。脚手架生成仓经 bin 调用，不再持有本地副本。

## 官网

- npm 页面：https://www.npmjs.com/package/@dreamariner/dsh-ctl

## 历史版本号

- 当前版本：0.7.3

- 0.0.0-stage
- 0.6.0
- 0.7.0
- 0.7.1
- 0.7.2
- 0.7.3

## 获取地址

- npm 安装：`npm install @dreamariner/dsh-ctl`
- npm registry：https://registry.npmjs.org/@dreamariner/dsh-ctl
- Node 要求：^24.22.3 || >=26.13.1
