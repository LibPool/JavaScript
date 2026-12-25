# mm_persist

> 标签: cache, flush, mm_data, mm_infra, mm_mod, persist, 持久化, 攒批落库

## 简介

统一持久化存储层：缓存经 mm_state_store 获取，持久化经 mm_sql 写入键值表，按读写频率推导先缓存后持久或先持久后缓存，并提供定量、定时、缓存过期前落库与定时快照四种落库时机

## 官网

- 源码仓库：git+https://gitee.com/qiuwenwu91/mm_persist.git
- npm 页面：https://www.npmjs.com/package/mm_persist

## 历史版本号

- 当前版本：5.2.1

- 1.1.2
- 1.1.3
- 1.1.4
- 2.0.0
- 4.0.0
- 4.0.1
- 4.0.2
- 5.0.0
- 5.1.0
- 5.1.1
- 5.2.0
- 5.2.1

## 获取地址

- npm 安装：`npm install mm_persist`
- npm registry：https://registry.npmjs.org/mm_persist
- Node 要求：>=18.0.0
