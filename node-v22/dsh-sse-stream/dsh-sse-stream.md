# dsh-sse-stream

> 标签: backpressure, deepseek-harness, dsh, dsh-plugin, framing, last-event-id, resume, server-sent-events, sse, streaming, usage, utf8, 流式, 背压

## 简介

流式输出的协议层内核（零依赖、不联网、不接 RTMP/HLS）：SSE 分帧严格（\n\n 分隔、多行 data 拆行、按码点切绝不截断 UTF-8、心跳 : ping 不计内容）、背压只给判定（backpressure + waitMs + 依据，缺速率就 null 不猜）、续传只认 id（没有 id 就 no_resume_point，不从头重放）、按流记账（除零 null、缺单价 unknown）。| Protocol-layer core for streaming output: strict

## 官网

- npm 页面：https://www.npmjs.com/package/dsh-sse-stream

## 历史版本号

- 当前版本：0.1.0

- 0.0.0-stage
- 0.1.0

## 获取地址

- npm 安装：`npm install dsh-sse-stream`
- npm registry：https://registry.npmjs.org/dsh-sse-stream
- Node 要求：>=22
