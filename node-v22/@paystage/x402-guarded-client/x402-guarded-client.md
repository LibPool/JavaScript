# @paystage/x402-guarded-client

> 标签: agent-payments, agents, drainer, fail-closed, firewall, onBeforePaymentCreation, payment-safety, payments, preflight, spend-limits, x402, x402-axios, x402-fetch

## 简介

The PayStage gate installed in x402's own v2 client: guardedFetch and guardedAxios refuse a payment before it is signed. Fail-closed by construction — a check that errors, times out or answers something unreadable produces no signature.

## 官网

- 官网：https://paystage.xyz/x402-guard
- 源码仓库：git+https://github.com/base-buzz/paystage.git
- npm 页面：https://www.npmjs.com/package/@paystage/x402-guarded-client

## 历史版本号

- 当前版本：0.1.0

- 0.1.0-canary.113
- 0.1.0-canary.114
- 0.1.0-canary.115
- 0.1.0-canary.116
- 0.1.0-canary.125
- 0.1.0-canary.129
- 0.1.0-canary.130
- 0.1.0-canary.133
- 0.1.0-canary.134
- 0.1.0-canary.135
- 0.1.0-canary.136
- 0.1.0-canary.137

## 获取地址

- npm 安装：`npm install @paystage/x402-guarded-client`
- npm registry：https://registry.npmjs.org/@paystage/x402-guarded-client
- Node 要求：>=20
