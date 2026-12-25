# dsh-profile-config-sync

> 标签: backup, deepseek-harness, dsh, dsh-config, dsh-plugin, migration, multi-device, restore, sync, webdav

## 简介

DeepSeek Harness 客户端的多端配置备份、同步与还原插件：把本机配置按 12 组内容抓取成 Git 仓库快照（profile、全局提示、Skills、Agent 预设、插件设置与工作流、插件数据、工作区、会话记录等），可推送到 GitHub / Gitee / GitLab 或上传 WebDAV；换机重装后一条命令拉回并铺开，误改可选档回滚。同步动作在客户端退出后执行（PowerShell on Windows，Node 引擎 on macOS / Linux），面板与文案跟随客户端语言。

## 官网

- 官网：https://github.com/huanyu-a/dsh-profile-config-sync#readme
- 源码仓库：git+https://github.com/huanyu-a/dsh-profile-config-sync.git
- npm 页面：https://www.npmjs.com/package/dsh-profile-config-sync

## 历史版本号

- 当前版本：0.9.1

- 0.7.2
- 0.7.4
- 0.7.5
- 0.7.6
- 0.8.0
- 0.8.1
- 0.8.2
- 0.8.3
- 0.8.4
- 0.8.5
- 0.9.0
- 0.9.1

## 获取地址

- npm 安装：`npm install dsh-profile-config-sync`
- npm registry：https://registry.npmjs.org/dsh-profile-config-sync
- Node 要求：>=22
