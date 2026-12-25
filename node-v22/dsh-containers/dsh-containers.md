# dsh-containers

> 标签: container, deepseek-harness, docker, dockerfile, dockerignore, dsh, dsh-plugin, image-size, layers, lint, supply-chain, 容器, 镜像体积

## 简介

Dockerfile 静态体检 + 层数/体积预算（只读：不构建镜像、不执行 docker、不联网）：16 条写死规则每条给行号/严重度/原文/修法，可被 .container-audit-ignore 或内联注释抑制且留痕；体积 = 基础镜像快照（带 sourceDate）+ 本地包大小表 + COPY 实际字节，标 estimated 与 ±15% 区间，基础镜像查不到就 unknown_base 不猜。| Read-only Dockerfile lint plus layer and size b

## 官网

- npm 页面：https://www.npmjs.com/package/dsh-containers

## 历史版本号

- 当前版本：0.1.0

- 0.0.0-stage
- 0.0.1
- 0.1.0

## 获取地址

- npm 安装：`npm install dsh-containers`
- npm registry：https://registry.npmjs.org/dsh-containers
- Node 要求：>=22
