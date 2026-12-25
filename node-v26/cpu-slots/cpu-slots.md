# cpu-slots

> 标签: agents, cpu, jobserver, linux, node-test, semaphore, slots, test-runner, timeout, vitest

## 简介

Machine-wide CPU slots for test runners: each test file waits for a slot before its clock starts, so several suites at once queue instead of timing out. Linux; a no-op elsewhere.

## 官网

- 官网：https://github.com/cevek/cpu-slots#readme
- 源码仓库：git+https://github.com/cevek/cpu-slots.git
- npm 页面：https://www.npmjs.com/package/cpu-slots

## 历史版本号

- 当前版本：0.1.1

- 0.0.0-stage
- 0.1.0
- 0.1.1

## 获取地址

- npm 安装：`npm install cpu-slots`
- npm registry：https://registry.npmjs.org/cpu-slots
- Node 要求：>=22
