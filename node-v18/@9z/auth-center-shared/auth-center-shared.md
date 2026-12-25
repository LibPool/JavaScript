# @9z/auth-center-shared

> 标签: JavaScript

## 简介

授权中心的共享契约。包根提供 `authorization.web` 方法名、各操作输入及结果的编解码。服务器端调用 `requestAuthorization(micro, action, input, signal?)`。登录态为空、业务拒绝、传输失败分别保留为空身份、失败响应和原始异常。Web 和委托凭证的响应格式不合法时抛出 `INTERNAL`。`./scene` 提供场景和授权跳转地址，`./failure` 提供稳定的登录过期错误标识。这两个子入口支持浏览器构建。

## 官网

- npm 页面：https://www.npmjs.com/package/@9z/auth-center-shared

## 历史版本号

- 当前版本：1.1.0

- 0.0.0-stage
- 1.0.0
- 1.1.0

## 获取地址

- npm 安装：`npm install @9z/auth-center-shared`
- npm registry：https://registry.npmjs.org/@9z/auth-center-shared
