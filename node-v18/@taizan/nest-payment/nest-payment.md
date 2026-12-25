# @taizan/nest-payment

> 标签: JavaScript

## 简介

支付的 Nest 装配层（蓝图 §4.12）：按 PayChannel 注册 Provider、租户级商户密钥解密解析、统一回调控制器（验签 → 幂等 → 归一化 → 按 outTradeNo 前缀路由到领域处理器）、下单/查单/退款编排、@PaymentHandler 发现，以及供 e2e 驱动整条回调链路的 FakeProvider + TestKit。

## 官网

- 源码仓库：https://github.com/pt21014/taizan-saas.git
- npm 页面：https://www.npmjs.com/package/@taizan/nest-payment

## 历史版本号

- 当前版本：0.1.0

- 0.0.0-stage
- 0.1.0

## 获取地址

- npm 安装：`npm install @taizan/nest-payment`
- npm registry：https://registry.npmjs.org/@taizan/nest-payment
