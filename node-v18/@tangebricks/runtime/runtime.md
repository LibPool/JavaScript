# @tangebricks/runtime

> 标签: JavaScript

## 简介

In a durable run (a Workflow), each node executes inside its own engine step, and the engine does the retrying. `stepPolicyFor(manifest, { idempotent })` in `src/step-policy.ts` derives the step's `retries` and `timeout` from what the node declares:

## 官网

- 官网：https://github.com/tangebricks/tangebricks#readme
- 源码仓库：git+https://github.com/tangebricks/tangebricks.git
- npm 页面：https://www.npmjs.com/package/@tangebricks/runtime

## 历史版本号

- 当前版本：0.6.0

- 0.0.0-stage
- 0.6.0
- 0.6.0-rc.2
- 0.6.0-rc.3

## 获取地址

- npm 安装：`npm install @tangebricks/runtime`
- npm registry：https://registry.npmjs.org/@tangebricks/runtime
