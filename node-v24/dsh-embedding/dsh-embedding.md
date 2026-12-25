# dsh-embedding

> 标签: cache, chunking, cost, dedupe, deepseek-harness, dsh, dsh-plugin, embedding, privacy, rag, token-estimate, vector, 去重, 向量化

## 简介

嵌入流水线的账与闸（不调模型、不联网）：plan 按单批 token 上限分批并估算 token/成本/缓存命中，dedupe 两档去重（完全相同 sha256 + 近似 Jaccard，近似只给建议），cache 只存「内容 sha256 → 向量」不存原文，check 校验同库同维度与 L2 归一化、NaN 直接拒。token 估算模型显式（英 3.5 字/token、中 1.6 字/token 加权）并给误差带，单价读不到标 unknown 不填 0。零运行时依赖，含 CLI。 | Batch-em

## 官网

- npm 页面：https://www.npmjs.com/package/dsh-embedding

## 历史版本号

- 当前版本：0.1.0

- 0.0.0-stage
- 0.0.1
- 0.1.0

## 获取地址

- npm 安装：`npm install dsh-embedding`
- npm registry：https://registry.npmjs.org/dsh-embedding
- Node 要求：>=22
