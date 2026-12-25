# @osdlc/ref-lease

> 标签: compare-and-swap, coordination, force-with-lease, git, lease, lock, refs

## 简介

Compare-and-swap leases on git refs: create, replace and delete a ref at any git remote only if it still holds the sha you read, through git push --force-with-lease, with the payload as canonical JSON in the ref's commit. The payload type is yours.

## 官网

- 官网：https://github.com/osdlc/osdlc/tree/main/packages/ts/ref-lease#readme
- 源码仓库：git+https://github.com/osdlc/osdlc.git
- npm 页面：https://www.npmjs.com/package/@osdlc/ref-lease

## 历史版本号

- 当前版本：0.4.3

- 0.2.6
- 0.3.0
- 0.3.1
- 0.3.2
- 0.3.4
- 0.3.7
- 0.3.8
- 0.3.9
- 0.4.0
- 0.4.1
- 0.4.2
- 0.4.3

## 获取地址

- npm 安装：`npm install @osdlc/ref-lease`
- npm registry：https://registry.npmjs.org/@osdlc/ref-lease
- Node 要求：^22.22.2 || ^24.15.0 || >=26.0.0
