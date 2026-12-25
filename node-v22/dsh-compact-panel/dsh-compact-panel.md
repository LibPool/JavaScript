# dsh-compact-panel

> 标签: context-compaction, deepseek-harness, dsh, dsh-plugin, token-usage

## 简介

上下文压缩：轮末判定占用、真正空闲时自动压缩（goal 继续时抢在下一轮之前），并给对话页加上阈值滑条、「立即压缩」与累计压缩次数；阈值按对话预设分别保存、随上次调整生效（边车文件，不重启插件）；后端复用官方 dsh-compaction-basic 与 /compact；bili 接管时自动让位，只认它的 compress 工具。

## 官网

- 官网：https://github.com/monta-6969/dsh-compact-panel
- 源码仓库：git+https://github.com/monta-6969/dsh-compact-panel.git
- npm 页面：https://www.npmjs.com/package/dsh-compact-panel

## 历史版本号

- 当前版本：0.5.3

- 0.0.0-stage
- 0.5.0
- 0.5.1
- 0.5.2
- 0.5.3

## 获取地址

- npm 安装：`npm install dsh-compact-panel`
- npm registry：https://registry.npmjs.org/dsh-compact-panel
