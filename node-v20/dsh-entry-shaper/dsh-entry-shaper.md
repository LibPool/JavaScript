# dsh-entry-shaper

> 标签: context, cost-optimization, deepseek-harness, dsh, dsh-plugin, payload, prefix-cache, prompt-cache, reasoning, token-saving

## 简介

入口塑造（payload shaping）：按类别给会话元素排 op 链（reasoning / toolResult / toolArgs / assistantText），在元素被首次发送前定型；代理通道在 wire 层塑形 ⇒ 前缀单调、零断点税。塑形结果不带任何标记（标记会污染模型，见 docs/POLLUTION.md），推理原文可在侧路寄存表里回溯。

## 官网

- 官网：https://github.com/MaudieHakimi/dsh-entry-shaper#readme
- 源码仓库：git+https://github.com/MaudieHakimi/dsh-entry-shaper.git
- npm 页面：https://www.npmjs.com/package/dsh-entry-shaper

## 历史版本号

- 当前版本：1.1.1

- 0.0.0-stage
- 1.1.0
- 1.1.1

## 获取地址

- npm 安装：`npm install dsh-entry-shaper`
- npm registry：https://registry.npmjs.org/dsh-entry-shaper
- Node 要求：>=20
