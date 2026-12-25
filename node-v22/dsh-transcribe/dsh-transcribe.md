# dsh-transcribe

> 标签: asr, audio, cost-estimate, deepseek-harness, dsh, dsh-plugin, duration, speech-to-text, srt, stt, subtitle, transcribe, transcription, whisper, 字幕, 语音, 转写

## 简介

音视频转写插件：**开跑前先把钱算清楚**——零依赖解析 wav / mp3 / mp4 头拿到时长（拿不到就标 unknown，绝不猜），按「时长 × 单价」给出美元预估，超过 maxUsd 直接拒绝且「一次 provider 都不调」；没有模型或没有网络时降级为本地 metadata 报告（时长 / 编码 / 比特率，带 degradedReason），绝不假造转写文本。 | DSH plugin that transcribes audio/video with a cost gate: it pr

## 官网

- npm 页面：https://www.npmjs.com/package/dsh-transcribe

## 历史版本号

- 当前版本：0.1.0

- 0.0.0-stage
- 0.0.1
- 0.1.0

## 获取地址

- npm 安装：`npm install dsh-transcribe`
- npm registry：https://registry.npmjs.org/dsh-transcribe
- Node 要求：>=22
