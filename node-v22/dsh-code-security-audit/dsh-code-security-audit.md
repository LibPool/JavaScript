# dsh-code-security-audit

> 标签: deepseek-harness, dsh, dsh-plugin, evidence, findings, sast, secret-scanning, security, security-audit, static-analysis, supply-chain, 代码安全, 静态扫描

## 简介

只读静态安全体检（DSH 插件 + 零依赖 CLI）：按 14 条写死规则扫插件/仓库里的危险写法（eval、child_process、动态 import、硬编码凭据、http://、rejectUnauthorized:false、原型污染…），每条发现带 file:line + 打码证据 + 修法；支持 .security-audit-ignore 与内联抑制且抑制留痕；没扫到文件时返回 no_files_scanned，不假装通过。 | Read-only static security audi

## 官网

- npm 页面：https://www.npmjs.com/package/dsh-code-security-audit

## 历史版本号

- 当前版本：0.1.0

- 0.0.0-stage
- 0.0.1
- 0.1.0

## 获取地址

- npm 安装：`npm install dsh-code-security-audit`
- npm registry：https://registry.npmjs.org/dsh-code-security-audit
- Node 要求：>=22
