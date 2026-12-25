# @tandio/dsh-exp

> 标签: deepseek-harness, dsh, dsh-plugin, expctl, experiment-platform, mcp, tandio

## 简介

DSH 的 Tandio 实验平台接入 bundle：expctl mcp（stdio）+ expd /mcp（Streamable HTTP），浏览器 device 登录换 read+draft Agent token（存 ctx.credentials），工具白名单收敛到课程/实验/待上线链路，prod 写操作走 ctx.approval；CABT-293 起带右侧课程编辑面板（Markdown 预览/受控编辑/版本对比，client 半边走 shell.overlay，浏览器不接触 token）；C

## 官网

- 官网：https://github.com/yangjunlei12/Experiment-platform#readme
- 源码仓库：git+https://github.com/yangjunlei12/Experiment-platform.git
- npm 页面：https://www.npmjs.com/package/@tandio/dsh-exp

## 历史版本号

- 当前版本：0.3.13

- 0.0.0-stage
- 0.3.10
- 0.3.13
- 0.3.8
- 0.3.9

## 获取地址

- npm 安装：`npm install @tandio/dsh-exp`
- npm registry：https://registry.npmjs.org/@tandio/dsh-exp
- Node 要求：>=22.12.0
