# dsh-multimodel

> 标签: consensus, cost, council, deepseek-harness, degradation, dsh, dsh-plugin, fallback, judge, multi-model, panel, review, 会审, 多模型, 裁判, 降级

## 简介

多 AI 会审：同一问题并发丢给多家模型（一家失败/超时只影响它自己那条），逐家给结果、用时与成本；judge 让裁判选优并给理由，report 汇总上一轮不重复花钱，providers 列出配置。provider 从本地 JSON 读、不内置任何密钥，缺配置返回 unconfigured；请求 A 实际由 B 服务时标 degraded + servedBy（不静默）；成本缺价标 unknown、不填 0。零运行时依赖，测试零联网。 | Multi-model panel for DeepSeek Ha

## 官网

- npm 页面：https://www.npmjs.com/package/dsh-multimodel

## 历史版本号

- 当前版本：0.1.0

- 0.0.0-stage
- 0.0.1
- 0.1.0

## 获取地址

- npm 安装：`npm install dsh-multimodel`
- npm registry：https://registry.npmjs.org/dsh-multimodel
- Node 要求：>=22
