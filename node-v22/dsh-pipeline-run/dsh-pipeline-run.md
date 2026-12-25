# dsh-pipeline-run

> 标签: artifact, build, ci, deepseek-harness, dsh, dsh-plugin, fail-fast, hash, no-shell, pipeline, test, 流水线, 编排

## 简介

本地流水线：步骤用 JSON 声明，按依赖顺序执行内置动作白名单（nodeSyntax / testRun / fileExists / jsonValid / noMatch / hashMatch），无 shell 透传；每步给 artifactHash，默认 fail-fast，allowFail 只降级不吞，依赖环给环路径，失败指出第一个断掉的断言（期望 vs 实际）。零运行时依赖，含 CLI。 | Local CI orchestration that doesn't lie: declarat

## 官网

- npm 页面：https://www.npmjs.com/package/dsh-pipeline-run

## 历史版本号

- 当前版本：0.1.0

- 0.0.0-stage
- 0.1.0

## 获取地址

- npm 安装：`npm install dsh-pipeline-run`
- npm registry：https://registry.npmjs.org/dsh-pipeline-run
- Node 要求：>=22
