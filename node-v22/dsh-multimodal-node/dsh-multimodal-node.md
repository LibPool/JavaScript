# dsh-multimodal-node

> 标签: blender, comfyui, deepseek, deepseek-harness, dsh, dsh-plugin, harness, multimodal, render-farm, task-pool

## 简介

多模态节点：本地算力管理 + 算力互联网共享，一个插件两种身份——服务节点开门（API 接入端口 + 网页端口），按队列自动装卸 ComfyUI / Blender 并仲裁显卡；用户节点不开门，按服务项出图、按租约占 Blender 让 agent 建模。本机显存 ≥ 8 GB 自动进全量模式（侧边栏影像 / 三维 / LLM / 占用 / 本机算力五页），不足只显示用户模式（去掉本机算力）。影像页四个功能（文生图 / 图生图 / 文生视频 / 图生视频）× 三个来源（本机 WorkBuddy / 本机算

## 官网

- npm 页面：https://www.npmjs.com/package/dsh-multimodal-node

## 历史版本号

- 当前版本：0.9.1

- 0.4.4
- 0.4.5
- 0.5.0
- 0.5.1
- 0.6.0
- 0.6.1
- 0.7.0
- 0.7.2
- 0.7.3
- 0.8.0
- 0.9.0
- 0.9.1

## 获取地址

- npm 安装：`npm install dsh-multimodal-node`
- npm registry：https://registry.npmjs.org/dsh-multimodal-node
- Node 要求：>=22.19
