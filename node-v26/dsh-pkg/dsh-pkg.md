# dsh-pkg

> 标签: conflict, dedupe, deepseek-harness, dependencies, diagnostics, dsh, dsh-plugin, lockfile, node_modules, npm, peer-dependencies, pkg, 依赖, 冲突

## 简介

依赖冲突治理插件（只读）：why 解释某包为什么装了两份/被谁拉进来，dupes 扫重复模块副本并给体积，conflicts 区分「真 peer 冲突」与「可选 peer 缺失」并查 lock 漂移，fix-plan 只输出可执行建议（命令 + overrides 片段）绝不执行。零运行时依赖，含 CLI。 | Read-only dependency-conflict triage for DSH: explain why a package appears twice and who pulls it

## 官网

- npm 页面：https://www.npmjs.com/package/dsh-pkg

## 历史版本号

- 当前版本：0.1.0

- 0.0.0-stage
- 0.0.1
- 0.1.0

## 获取地址

- npm 安装：`npm install dsh-pkg`
- npm registry：https://registry.npmjs.org/dsh-pkg
- Node 要求：>=22
