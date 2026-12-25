# @keep-lts/ip

> 标签: cve-2024-29415, cwe-918-server-side-request-forgery-(ssrf), fork, lts, patch, security

## 简介

Security-maintained drop-in fork of ip. Patches CVE-2024-29415 (SSRF): isPublic/isPrivate/isLoopback now classify the parsed address bytes, so 127.1, 0177.0.0.1, ::ffff:7f00:1, ::ffff:a9fe:a9fe and other spellings of private addresses are no longer report

## 官网

- 官网：https://github.com/keep-lts/ip
- 源码仓库：git+https://github.com/keep-lts/ip.git
- npm 页面：https://www.npmjs.com/package/@keep-lts/ip

## 历史版本号

- 当前版本：2.0.2

- 0.0.0-stage
- 2.0.2

## 获取地址

- npm 安装：`npm install @keep-lts/ip`
- npm registry：https://registry.npmjs.org/@keep-lts/ip
