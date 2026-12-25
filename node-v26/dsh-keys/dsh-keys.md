# dsh-keys

> 标签: audit, credential, deepseek-harness, dsh, dsh-plugin, keys, redact, secrets, security, 审计, 密钥

## 简介

只读密钥审计 DSH 插件：扫目录里可疑凭据（sk-* / ghp_* / github_pat_* / AKIA* / xox* / Bearer / PEM 私钥 / key=value 赋值），按严重度排序、按轮换策略检查、把文本里的凭据打码。绝不回显凭据本体：输出只有 file:line + 类型 + 严重度/置信度 + sha256 前 8 位指纹 + 已打码上下文；误报用 confidence 表达；默认只读、跳过 .git/node_modules/二进制、不跟随符号链接、路径限 root

## 官网

- npm 页面：https://www.npmjs.com/package/dsh-keys

## 历史版本号

- 当前版本：0.1.0

- 0.0.0-stage
- 0.0.1
- 0.1.0

## 获取地址

- npm 安装：`npm install dsh-keys`
- npm registry：https://registry.npmjs.org/dsh-keys
- Node 要求：>=22
