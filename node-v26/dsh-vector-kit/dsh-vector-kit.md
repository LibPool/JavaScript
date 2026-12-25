# dsh-vector-kit

> 标签: bm25, cosine, deepseek-harness, dsh, dsh-plugin, embedding-optional, hybrid-search, jsonl, rag, tombstone, vector, vector-index, 向量, 检索, 混合检索

## 简介

本地向量索引：BM25 + 余弦混合检索（向量由调用方传入，无向量时明确退化成 bm25-only）、元数据过滤、单文件 JSONL 追加 + 原子重建、墓碑删除；不内置 embedding、不联网、不起服务。零运行时依赖，含 CLI。 | Local vector index with BM25 + cosine hybrid search, metadata filters, rebuildable JSONL journal and tombstone deletes; no built-in em

## 官网

- npm 页面：https://www.npmjs.com/package/dsh-vector-kit

## 历史版本号

- 当前版本：0.1.0

- 0.0.0-stage
- 0.0.1
- 0.1.0

## 获取地址

- npm 安装：`npm install dsh-vector-kit`
- npm registry：https://registry.npmjs.org/dsh-vector-kit
- Node 要求：>=22
