# pii-safe-db-mcp

> 标签: aadhaar, audit-log, claude, data-governance, data-masking, dpdp, dpdp-act, gdpr, gstin, llm, mcp, model-context-protocol, mysql, mysql-mcp, pan, pii, postgres, postgres-mcp, postgresql, privacy, sql-ast, upi

## 简介

MCP server for MySQL & PostgreSQL that masks PII before it reaches the LLM, with SQL AST policy enforcement (no sensitive columns in WHERE/JOIN/GROUP BY/ORDER BY), table allowlists, audit logging and Indian PII recognisers. Read-only by design.

## 官网

- 官网：https://github.com/aqibsidd/pii-safe-db-mcp#readme
- 源码仓库：git+https://github.com/aqibsidd/pii-safe-db-mcp.git
- npm 页面：https://www.npmjs.com/package/pii-safe-db-mcp

## 历史版本号

- 当前版本：0.3.0

- 0.0.0-stage
- 0.1.0
- 0.2.0
- 0.3.0

## 获取地址

- npm 安装：`npm install pii-safe-db-mcp`
- npm registry：https://registry.npmjs.org/pii-safe-db-mcp
- Node 要求：>=18
