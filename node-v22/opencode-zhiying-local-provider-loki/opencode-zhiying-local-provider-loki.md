# opencode-zhiying-local-provider-loki

> 标签: deepseek, magpie, openai-compatible, opencode, opencode-plugin, provider, zhiying

## 简介

智影中转（Loki fork）：Node 直连 MCP + 自适应轮询 + 模型缓存 + 轮次切换重试；自动读取宿主 just-bash 的 DATA_BUFFER 计算请求上限（原厂 8 MiB→6 MB 并压图；热修 64 MiB→≈49 MB；官方 0.4.39 的 192 MiB→130 MB 原样放行），超限才压图或本地 413。

## 官网

- npm 页面：https://www.npmjs.com/package/opencode-zhiying-local-provider-loki

## 历史版本号

- 当前版本：0.8.13

- 0.0.0-stage
- 0.8.12
- 0.8.13

## 获取地址

- npm 安装：`npm install opencode-zhiying-local-provider-loki`
- npm registry：https://registry.npmjs.org/opencode-zhiying-local-provider-loki
- Node 要求：>=20
