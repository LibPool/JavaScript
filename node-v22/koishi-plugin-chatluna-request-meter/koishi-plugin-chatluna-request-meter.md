# koishi-plugin-chatluna-request-meter

> 标签: body, chatbot, chatluna, image, koishi, limit, plugin, request

## 简介

观测 ChatLuna 每个模型请求的请求体体积（尤其是 base64 图片），在接近供应商上限时告警，可选超限直接拦截；支持不再以 base64 内联图片发送请求，改为公网链接（offload）或 DeepSeek Files API file_id（files）方式上传图片。

## 官网

- 官网：https://github.com/Star-Hikari/chatluna-request-meter#readme
- 源码仓库：git+https://github.com/Star-Hikari/chatluna-request-meter.git
- npm 页面：https://www.npmjs.com/package/koishi-plugin-chatluna-request-meter

## 历史版本号

- 当前版本：1.4.0

- 0.0.0-stage
- 1.0.0
- 1.1.0
- 1.2.0
- 1.3.0
- 1.4.0

## 获取地址

- npm 安装：`npm install koishi-plugin-chatluna-request-meter`
- npm registry：https://registry.npmjs.org/koishi-plugin-chatluna-request-meter
