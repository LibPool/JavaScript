# dsh-sensitive-guard

> 标签: ai-security, api-key, credential, deepseek-harness, dsh, dsh-plugin, encrypt, gitleaks, leak-prevention, mask, password, privacy, prompt-security, redact, redaction, secret, secret-scanning, secrets, security, sensitive, token, vault, 密钥保护, 打码, 脱敏, 防泄漏

## 简介

密钥贴进对话前自动打码，模型永远看不到真值：API Key、密码、令牌、.env 在进入模型上下文前替换为 <SG_> 占位符；内置 221 条 gitleaks 规则与 .env/JSON 字段识别，明文 AES-256-GCM 加密存本机，点小锁看真值、可导出给命令用。

## 官网

- 官网：https://github.com/wangxy496/dsh-sensitive-guard#readme
- 源码仓库：git+https://github.com/wangxy496/dsh-sensitive-guard.git
- npm 页面：https://www.npmjs.com/package/dsh-sensitive-guard

## 历史版本号

- 当前版本：0.5.8

- 0.3.2
- 0.3.4
- 0.4.0
- 0.5.0
- 0.5.1
- 0.5.2
- 0.5.3
- 0.5.4
- 0.5.5
- 0.5.6
- 0.5.7
- 0.5.8

## 获取地址

- npm 安装：`npm install dsh-sensitive-guard`
- npm registry：https://registry.npmjs.org/dsh-sensitive-guard
- Node 要求：>=18
