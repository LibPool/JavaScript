# dsh-mm-resilience

> 标签: JavaScript

## 简介

图片解析归档复用：每张图片首次入会时解析一次并归档打标，此后所有请求零图片字节重发，从根源避免多模态故障卡死会话；像素上限与每条消息解析（描述）上限接管官方默认值（可调、可恢复默认），多图解析并行数可配；原图按需回看（mm_view_image）。

## 官网

- 官网：https://github.com/GeerMrc/dsh-mm-resilience#readme
- 源码仓库：git+https://github.com/GeerMrc/dsh-mm-resilience.git
- npm 页面：https://www.npmjs.com/package/dsh-mm-resilience

## 历史版本号

- 当前版本：0.0.5

- 0.0.0-stage
- 0.0.1
- 0.0.2
- 0.0.3
- 0.0.4
- 0.0.5

## 获取地址

- npm 安装：`npm install dsh-mm-resilience`
- npm registry：https://registry.npmjs.org/dsh-mm-resilience
- Node 要求：>=22.19
