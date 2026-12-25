# deepseek-usage

> 标签: budget, circuit-breaker, cordis-plugin, deepseek, deepseek-api, deepseek-balance, deepseek-usage, dsh-plugin, llm-cost-tracking, token-usage, usage-dashboard

## 简介

DSH 里的 DeepSeek 用量与预算面板：官方模式读取宿主已登录账号的余额、账单、每日用量与费用；本地模式读取 DSH 全部 Provider 的会话日志，按可编辑的逐模型费率估算 Token、费用和 API 次数，支持用量日历、趋势、模型排行、会话排行与官方/本地对账。支持主题切换，以及侧边栏 Token、消费、API 次数指标的开关、改名、换图标和拖动排序；可设置每日 Token／CNY 限额，达到上限后熔断所有后续模型调用，在状态栏显示红色告警并在对应会话返回失败原因，北京时间次日自动恢复；顶

## 官网

- 官网：https://github.com/sdiwenchen-lang/DeepSeek-Usage#readme
- 源码仓库：git+https://github.com/sdiwenchen-lang/DeepSeek-Usage.git
- npm 页面：https://www.npmjs.com/package/deepseek-usage

## 历史版本号

- 当前版本：1.0.4

- 0.1.2
- 0.1.3
- 0.1.4
- 0.1.5
- 0.1.6
- 0.1.7
- 0.1.8
- 0.1.9
- 1.0.1
- 1.0.2
- 1.0.3
- 1.0.4

## 获取地址

- npm 安装：`npm install deepseek-usage`
- npm registry：https://registry.npmjs.org/deepseek-usage
- Node 要求：>=18.19.0
