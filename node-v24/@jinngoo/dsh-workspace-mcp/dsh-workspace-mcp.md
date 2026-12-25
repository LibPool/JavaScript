# @jinngoo/dsh-workspace-mcp

> 标签: deepseek, deepseek-harness, dsh, dsh-plugin, mcp, model-context-protocol, workspace

## 简介

DSH Bundle：工作区级 MCP 配置。每个会话启动时读取该会话工作区根下的 .dsh/mcp.json，把声明的每个 MCP 服务器挂成 agent 作用域的 MCP client，工具以 mcp__<serverName>__<tool> 出现在该会话。无需为每个项目新建 profile。

## 官网

- 官网：https://github.com/Jinngoo/dsh-workspace-mcp#readme
- 源码仓库：git+https://github.com/Jinngoo/dsh-workspace-mcp.git
- npm 页面：https://www.npmjs.com/package/@jinngoo/dsh-workspace-mcp

## 历史版本号

- 当前版本：0.1.1

- 0.0.0-stage
- 0.1.0
- 0.1.1

## 获取地址

- npm 安装：`npm install @jinngoo/dsh-workspace-mcp`
- npm registry：https://registry.npmjs.org/@jinngoo/dsh-workspace-mcp
- Node 要求：>=22
