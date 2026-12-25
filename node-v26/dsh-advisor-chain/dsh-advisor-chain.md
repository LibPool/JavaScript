# dsh-advisor-chain

> 标签: advisor, advisor-chain, deepseek-harness, dsh, dsh-plugin, fallback-chain, second-opinion, subagent

## 简介

DeepSeek Harness 插件：主模型在需要时（自动判断或用户手动触发）向配置好的顾问模型链征求第二意见。顾问以只读子代理身份运行，自动获得当前会话的有界抄本（或以盲审模式独立判断），失败沿链顺延到下一个模型；支持追问与双意见对比。

## 官网

- 官网：https://github.com/yyty947/dsh-advisor-chain#readme
- 源码仓库：git+https://github.com/yyty947/dsh-advisor-chain.git
- npm 页面：https://www.npmjs.com/package/dsh-advisor-chain

## 历史版本号

- 当前版本：0.7.0

- 0.0.0-stage
- 0.3.10
- 0.3.4
- 0.3.8
- 0.4.0
- 0.5.1
- 0.6.0
- 0.7.0

## 获取地址

- npm 安装：`npm install dsh-advisor-chain`
- npm registry：https://registry.npmjs.org/dsh-advisor-chain
- Node 要求：^22.19.0 || >=24.0.0
