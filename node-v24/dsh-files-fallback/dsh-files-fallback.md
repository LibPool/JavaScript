# dsh-files-fallback

> 标签: attachment, chat, chat-ui, composer, deepseek, deepseek-ai, deepseek-harness, drag-and-drop, drag-drop, dsh, dsh-plugin, dsh-web, dsh-web-gui, fallback, file-attachment, file-reference, file-upload, harness, harness-model-picker, image-description, image-preview, image-upload, lightbox, multi-file, multimodal, openai-compatible, paste, path-reference, plugin, session-cleanup, thumbnail, upload, vision, vision-language-model, vlm, web-gui

## 简介

文件引用与附件：桌面端拖拽一律以 @原路径 零拷贝引用（不落副本、无大小限制，原文件被移动/删除后由读取方报「文件不存在」）；纯浏览器拖拽/粘贴/上传任意类型文件（支持多文件）统一落盘到 .dsh-file-attachment 并以 @绝对路径 引用发送（文本模型可正常使用，50MB 上限、同名 -N、同内容去重）；输入框内联文件/文件夹 chip，聊天区图片渲染为可点击放大的缩略图；非多模态模型下图片自动调用视觉模型生成中文描述——模型从 harness 模型目录下拉选取（默认走 harness 自带

## 官网

- 官网：https://github.com/xinstart-1/dsh-files-fallback#readme
- 源码仓库：git+https://github.com/xinstart-1/dsh-files-fallback.git
- npm 页面：https://www.npmjs.com/package/dsh-files-fallback

## 历史版本号

- 当前版本：0.9.16

- 0.0.0-stage
- 0.9.12
- 0.9.13
- 0.9.14
- 0.9.15
- 0.9.16

## 获取地址

- npm 安装：`npm install dsh-files-fallback`
- npm registry：https://registry.npmjs.org/dsh-files-fallback
- Node 要求：>=18
