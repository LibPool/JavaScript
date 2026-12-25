# @broberg/backup

> 标签: aes-256-gcm, backup, broberg, encrypted backup, r2, restore, retention, rsa-oaep

## 简介

Nightly encrypted logical backup for the broberg.ai fleet, ported from broberg-id's production backup. JSON dump of the app's own tables → gzip → AES-256-GCM, the key wrapped with RSA-OAEP: the machine can encrypt, never open. Read back and sha-checked be

## 官网

- 官网：https://github.com/broberg-ai/components#readme
- 源码仓库：git+https://github.com/broberg-ai/components.git
- npm 页面：https://www.npmjs.com/package/@broberg/backup

## 历史版本号

- 当前版本：0.4.0

- 0.0.0-stage
- 0.1.0
- 0.3.0
- 0.4.0

## 获取地址

- npm 安装：`npm install @broberg/backup`
- npm registry：https://registry.npmjs.org/@broberg/backup
- Node 要求：>=20
