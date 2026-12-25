# mm_account

> 标签: account, auth, credential, domain, login, mm_mod, token, 登录, 认证, 账号

## 简介

认证模块：只管「怎么证明你是你」——凭据（scrypt 加盐哈希、密码强度、失败计数与锁定、防枚举）、令牌（签发、校验、续期、吊销、过期、多端策略，库内只存哈希）与登录动作组合；不存用户主数据（姓名、昵称、角色仍在 mm_users），只用 account_id 关联，因此 mm_game、mm_ai、mm_api 可共用同一套认证而不必各写一份

## 官网

- 源码仓库：git+https://gitee.com/qiuwenwu91/mm_account.git
- npm 页面：https://www.npmjs.com/package/mm_account

## 历史版本号

- 当前版本：2.0.0

- 0.0.0-stage
- 1.2.0
- 2.0.0

## 获取地址

- npm 安装：`npm install mm_account`
- npm registry：https://registry.npmjs.org/mm_account
- Node 要求：>=18.0.0
