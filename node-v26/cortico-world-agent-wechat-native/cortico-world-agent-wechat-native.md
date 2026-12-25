# cortico-world-agent-wechat-native

> 标签: agent-wechat, cortico, cortico-world, im, messaging, wechat

## 简介

把 NAS 上的 agent-wechat 接入 Coo：微信私聊和群聊各自成为独立会话，共用同一套模型、人格和 Memory。

- 订阅 daemon 的 SSE 事件流，断线按游标续传，不重复交付同一条消息。
- 每个联系人和群聊各有自己的上下文，互不串号；群聊里区分是谁在说话。
- 发文字、引用回复、@群成员；发送带幂等键，超时后先查发送记录，不盲目重发。
- 图片、文件、视频、语音先上传拿 source ID 再发送，不把大文件塞进正文。
- 新增 NAS 微信运行监控：分别显示 API 可达性

## 官网

- 官网：https://github.com/chenyananhao/cortico-world-agent-wechat-native#readme
- 源码仓库：git+https://github.com/chenyananhao/cortico-world-agent-wechat-native.git
- npm 页面：https://www.npmjs.com/package/cortico-world-agent-wechat-native

## 历史版本号

- 当前版本：0.7.2

- 0.0.0-stage
- 0.6.2
- 0.6.3
- 0.6.5
- 0.7.0
- 0.7.1
- 0.7.2

## 获取地址

- npm 安装：`npm install cortico-world-agent-wechat-native`
- npm registry：https://registry.npmjs.org/cortico-world-agent-wechat-native
- Node 要求：>=22
