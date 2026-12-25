# dsh-report-builder

> 标签: csv, data-report, deepseek-harness, dsh, dsh-plugin, json, jsonl, markdown, markdown-report, provenance, report, report-builder, traceable, verification, 可回溯, 报告生成, 数据报告

## 简介

数据报告，每个数字可回溯：从本地 CSV/JSON/JSONL 生成 Markdown 或 CSV 报告，每个数字后面带 [src: 文件:行号 或 字段路径]；取不到的字段留空并标 missing，绝不编造；aggregate 给公式与 n=，除零返回 null；check 反向把报告里的数字逐个回查，找不到的列成 unverified。不联网、不查库、不装依赖。 | Traceable data reports: build Markdown/CSV from local CSV/JSON/JSONL

## 官网

- npm 页面：https://www.npmjs.com/package/dsh-report-builder

## 历史版本号

- 当前版本：0.1.0

- 0.0.0-stage
- 0.0.1
- 0.1.0

## 获取地址

- npm 安装：`npm install dsh-report-builder`
- npm registry：https://registry.npmjs.org/dsh-report-builder
- Node 要求：>=22
