# dsh-da-feiyu-memory

> 标签: agent, deepseek-harness, dsh-plugin, file-based-memory, memory

## 简介

纯文件真源的长期记忆插件（DSH）：五层记忆 + 硬 provenance + 留白默认出口 + 巩固空转告警。中文 n-gram + IDF 检索（自然问句召回 20%→100%），召回带 why/missing。v0.2.1 修复：自省段此前只注入 MEMORY.md 的「## 三句话」一节（77 字符），其余内容从未进入上下文；现改为全文注入（可配 maxMemoryChars，超预算截到节边界并显式标注），且空文件/读不到不再静默。

## 官网

- npm 页面：https://www.npmjs.com/package/dsh-da-feiyu-memory

## 历史版本号

- 当前版本：0.2.1

- 0.0.0-stage
- 0.2.1

## 获取地址

- npm 安装：`npm install dsh-da-feiyu-memory`
- npm registry：https://registry.npmjs.org/dsh-da-feiyu-memory
- Node 要求：>=18
