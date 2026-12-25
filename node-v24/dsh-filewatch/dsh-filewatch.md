# dsh-filewatch

> 标签: change-event, debounce, dedupe, deepseek-harness, dsh, dsh-plugin, file-watch, filewatch, fingerprint, sha256, trigger, url-monitor, watch, 变更, 指纹, 监听

## 简介

监视文件、目录与网页的变化，用 size+mtime 快速判定、内容变了才算 sha256，带去抖合并与过渡去重，状态原子落盘；只产生变化事件，绝不执行任何命令。零运行时依赖，含 CLI。 | DSH plugin that watches files, directories and URLs for changes: size+mtime fast path, sha256 only when content may have changed, debounce merging, transition

## 官网

- npm 页面：https://www.npmjs.com/package/dsh-filewatch

## 历史版本号

- 当前版本：0.1.0

- 0.0.0-stage
- 0.0.1
- 0.1.0

## 获取地址

- npm 安装：`npm install dsh-filewatch`
- npm registry：https://registry.npmjs.org/dsh-filewatch
- Node 要求：>=22
