# dsh-lockfile

> 标签: ci, deepseek-harness, dependency-audit, drift, dsh, dsh-plugin, integrity, lockfile, package-lock, pnpm-lock, supply-chain, 供应链, 依赖漂移

## 简介

只读 lockfile 体检：对账 package.json 与 package-lock v2/v3 / pnpm-lock（四类漂移各带修法：清单有锁没有、幽灵依赖、区间不满足、dev-prod 归属不一致），查 integrity（缺 integrity、同 URL 不同 hash）与非公共 registry 来源（按 host 聚合）。不跑 install、不改 lock、不联网；解析不了标 unsupported_format，不猜。| Read-only lockfile audit for

## 官网

- npm 页面：https://www.npmjs.com/package/dsh-lockfile

## 历史版本号

- 当前版本：0.1.0

- 0.0.0-stage
- 0.0.1
- 0.1.0

## 获取地址

- npm 安装：`npm install dsh-lockfile`
- npm registry：https://registry.npmjs.org/dsh-lockfile
- Node 要求：>=22
