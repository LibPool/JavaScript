# dsh-proxy-on-demand

> 标签: agent-tool, auto-shutdown, borrow, clash, deepseek-harness, dsh, dsh-plugin, idle-timeout, mihomo, on-demand, proxy, proxy-detection

## 简介

DSH 按需代理插件（给 Agent 用的工具）：需要时自动拉起 mihomo 内核，空闲后自动关闭，平时不占端口、不留后台进程。本机已有别的代理（FlClash 等）在跑时直接借道它的出口，一个进程都不起；自己的内核用 7899 而非 7890，不跟 FlClash 抢端口。永不改 Windows 系统代理设置。HTTP 接口 + 必要 CLI 是主入口，设置界面只保留配置来源（订阅 / 从 FlClash 导入 / 手动粘贴）。首次运行会自动联网下载内核（约 61MB）到插件目录，删掉即清除。On-d

## 官网

- 官网：https://github.com/xfgil/dsh-proxy-on-demand#readme
- 源码仓库：git+https://github.com/xfgil/dsh-proxy-on-demand.git
- npm 页面：https://www.npmjs.com/package/dsh-proxy-on-demand

## 历史版本号

- 当前版本：0.2.0

- 0.0.0-stage
- 0.2.0

## 获取地址

- npm 安装：`npm install dsh-proxy-on-demand`
- npm registry：https://registry.npmjs.org/dsh-proxy-on-demand
- Node 要求：>=22
