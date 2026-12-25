# taichu-memory

> 标签: agent-memory, append-only, belief-tracking, embedding, hybrid-search, ledger, structured-memory, world-model, 太初

## 简介

太初 Taichu — append-only 的时点世界模型账本：谁在第 N 轮以为世界是什么样、欠着什么账、状态如何演化。零模型可判定、写入须证据、时点可重放、自带 FTS5 召回与随包评测；DSH 插件壳（taichu_* 七工具）即装即用，真人消息自动召回注入（hook 级）；撤销/擦除/物理删除三通道留审计（forget + scripts/forget.mjs），推论与技能单独成账，实体图按别名归一、检索反馈驱动重排（含半衰期衰减）；抽取候选池把「自动抽取」与「人确认、证据闸」同时保住（会话指

## 官网

- 官网：https://github.com/huangziyuan-general/taichu-memory#readme
- 源码仓库：git+https://github.com/huangziyuan-general/taichu-memory.git
- npm 页面：https://www.npmjs.com/package/taichu-memory

## 历史版本号

- 当前版本：0.27.0

- 0.4.3
- 0.4.4
- 0.4.5
- 0.4.6
- 0.5.0
- 0.5.1
- 0.5.2
- 0.5.3
- 0.5.4
- 0.5.5
- 0.6.0
- 0.6.1

## 获取地址

- npm 安装：`npm install taichu-memory`
- npm registry：https://registry.npmjs.org/taichu-memory
- Node 要求：>=22.0.0
