# @taizan/nest-billing

> 标签: JavaScript

## 简介

计费闸门的执行层：PlatformGateway（租户权益视图 + 30s 缓存 + invalidate）、BillingGateGuard（后台写请求，续费白名单永远放行）、TenantGateMiddleware（C 端打烊）、QuotaCounter 物化计数与乐观锁扣减、BILLING_ENFORCE 总开关。所有判定委托 @taizan/billing-rules，本包只做 Nest 接线、缓存与计数。

## 官网

- 源码仓库：https://github.com/pt21014/taizan-saas.git
- npm 页面：https://www.npmjs.com/package/@taizan/nest-billing

## 历史版本号

- 当前版本：0.1.0

- 0.0.0-stage
- 0.1.0

## 获取地址

- npm 安装：`npm install @taizan/nest-billing`
- npm registry：https://registry.npmjs.org/@taizan/nest-billing
