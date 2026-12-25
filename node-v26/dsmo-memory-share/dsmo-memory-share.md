# dsmo-memory-share

> 标签: agent-memory, deepseek-harness, dsh, dsh-bundle, dsh-market, dsh-plugin, long-term-memory, memory, plugin

## 简介

DSMO 用的 dsh-plugin-memory-share 分支：每段对话只在开头渲染一次记忆（bootSnapshot 默认 session），系统提示词整段对话不变，长对话不再越聊越大。其余同上游 0.6.0：dsh-plugin-MemoryShare — 跨会话共享的长期记忆（冷热两档：hot 每会话常驻、cold 按当前话题加载）：被动注入系统提示词，配 memory_save / memory_update / memory_recall / memory_forget 四个工具、成本审计

## 官网

- 官网：https://github.com/Robinfxa/DSMO/tree/main/forks/memory-share#readme
- 源码仓库：git+https://github.com/Robinfxa/DSMO.git
- npm 页面：https://www.npmjs.com/package/dsmo-memory-share

## 历史版本号

- 当前版本：0.6.2

- 0.0.0-stage
- 0.6.1
- 0.6.2

## 获取地址

- npm 安装：`npm install dsmo-memory-share`
- npm registry：https://registry.npmjs.org/dsmo-memory-share
- Node 要求：>=22
