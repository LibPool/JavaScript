# @capyclaw/skills-service

> 标签: JavaScript

## 简介

可选 standalone 技能 HTTP 聚合服务：按套件清单 provides.skills 声明发现技能包（不限套件），聚合 SKILL.md 内容经 HTTP 暴露（GET /healthz、/skills、/skills/:name）。技能标准路径是 skillProvider@1 进程内注册（DSH 原生 SkillRegistry）；本服务默认不启用，仅显式配置 broker skills.url 时经 ctx.skillsHttp 瘦客户端访问。

## 官网

- 官网：https://github.com/Maple496/capyclaw/tree/main/C/packages/capyclaw-skills-service#readme
- 源码仓库：git+https://github.com/Maple496/capyclaw.git
- npm 页面：https://www.npmjs.com/package/@capyclaw/skills-service

## 历史版本号

- 当前版本：0.2.7

- 0.0.0-stage
- 0.1.0
- 0.1.1
- 0.1.2
- 0.1.3
- 0.1.4
- 0.2.2
- 0.2.3
- 0.2.4
- 0.2.5
- 0.2.6
- 0.2.7

## 获取地址

- npm 安装：`npm install @capyclaw/skills-service`
- npm registry：https://registry.npmjs.org/@capyclaw/skills-service
- Node 要求：>=18
