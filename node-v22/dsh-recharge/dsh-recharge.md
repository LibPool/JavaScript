# dsh-recharge

> 标签: deepseek-harness, dsh, dsh-plugin, hmac, idempotent, offline, order, payment, recharge, signature, state-machine, topup, wallet, 充值, 幂等, 签名, 虾盘云, 订单

## 简介

离线充值订单内核：create 生成带 HMAC-SHA256 签名的订单（金额只认整数分、默认 15 分钟过期），verify 校验回调并幂等推进 pending→paid→refunded 状态机，status 查状态，refund 只生成退款意图；篡改金额或订单号、过期回调、非法状态跃迁都会被拒，签名密钥只进内存。 | Offline recharge order kernel for DeepSeek Harness: HMAC-SHA256-signed orders (integer cent

## 官网

- npm 页面：https://www.npmjs.com/package/dsh-recharge

## 历史版本号

- 当前版本：0.1.0

- 0.0.0-stage
- 0.0.1
- 0.1.0

## 获取地址

- npm 安装：`npm install dsh-recharge`
- npm registry：https://registry.npmjs.org/dsh-recharge
- Node 要求：>=22
