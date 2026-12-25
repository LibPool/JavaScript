# dsh-copy

> 标签: character-count, copywriting, deepseek-harness, dsh, dsh-plugin, hackernews, marketing, social-media, text-length, twitter, unicode, utm, x, xiaohongshu, 字数, 文案

## 简介

多平台文案长度/格式校验（DSH 插件 + 零依赖 CLI，支持标题/正文分字段）：每个平台声明上限与计数口径（码点 chars / UTF-8 字节 bytes / 显示宽度 width / X 加权 x_weighted），X 的 URL 固定计 23；check 只给结论不改文案，fit 只做前缀截断并标注截断位置（不改写句子），utm 追加归因参数并保留已有参数，未知平台返回 unsupported_platform 不猜。 | DSH plugin that validates copy len

## 官网

- npm 页面：https://www.npmjs.com/package/dsh-copy

## 历史版本号

- 当前版本：0.1.2

- 0.0.0-stage
- 0.0.1
- 0.1.2

## 获取地址

- npm 安装：`npm install dsh-copy`
- npm registry：https://registry.npmjs.org/dsh-copy
- Node 要求：>=22
