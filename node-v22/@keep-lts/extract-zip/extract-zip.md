# @keep-lts/extract-zip

> 标签: cve-2026-19693, cve-2026-56876, cwe-59-link-following-/-cwe-22-path-traversal, extract, fork, lts, patch, security, unzip, zip

## 简介

Security-maintained drop-in fork of extract-zip. Patches CVE-2026-56876 and CVE-2026-19693 (symlink path traversal / arbitrary file write): symlinks may only point inside the target directory, and files are never written through a symlink. Original API un

## 官网

- 官网：https://github.com/keep-lts/extract-zip
- 源码仓库：git+https://github.com/keep-lts/extract-zip.git
- npm 页面：https://www.npmjs.com/package/@keep-lts/extract-zip

## 历史版本号

- 当前版本：2.0.2

- 0.0.0-stage
- 2.0.2

## 获取地址

- npm 安装：`npm install @keep-lts/extract-zip`
- npm registry：https://registry.npmjs.org/@keep-lts/extract-zip
- Node 要求：>= 10.17.0
