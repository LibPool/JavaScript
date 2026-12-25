# dsh-vectordb

> 标签: deepseek-harness, dsh, dsh-plugin, embedding, ivf, kmeans, rag, retrieval, vector, vectordb, 向量库, 检索

## 简介

本地纯向量存储 + 两步检索（质心粗筛 + 候选精确重排），零依赖、不联网：多集合、JSONL 追加日志 + 墓碑 + compact 重写、幂等 opId；返回值永远带 scanned/candidates/returned 与 exact 标记，只有候选覆盖全量时才 exact:true；metric 只支持 cosine/l2，维度不一致直接拒（不截断不补零），基础镜像表查不到这类「不知道」一律记 null 不猜。| Local, dependency-free vector store with

## 官网

- npm 页面：https://www.npmjs.com/package/dsh-vectordb

## 历史版本号

- 当前版本：0.1.0

- 0.0.0-stage
- 0.0.1
- 0.1.0

## 获取地址

- npm 安装：`npm install dsh-vectordb`
- npm registry：https://registry.npmjs.org/dsh-vectordb
- Node 要求：>=22
