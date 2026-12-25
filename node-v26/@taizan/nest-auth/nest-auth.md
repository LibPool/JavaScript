# @taizan/nest-auth

> 标签: JavaScript

## 简介

三套身份认证：独立密钥的 JWT（platform / staff / member）+ kind 校验、全局 APP_GUARD 默认拒绝 + @Public()/@Auth(kind)、Redis 多会话按 jti 吊销与 refresh 轮换、staff 每请求现查成员关系（30s 缓存、库里角色覆盖 token）、租户解析链、图形验证码。

## 官网

- 源码仓库：https://github.com/pt21014/taizan-saas.git
- npm 页面：https://www.npmjs.com/package/@taizan/nest-auth

## 历史版本号

- 当前版本：0.1.0

- 0.0.0-stage
- 0.1.0

## 获取地址

- npm 安装：`npm install @taizan/nest-auth`
- npm registry：https://registry.npmjs.org/@taizan/nest-auth
