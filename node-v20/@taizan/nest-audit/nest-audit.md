# @taizan/nest-audit

> 标签: JavaScript

## 简介

审计（蓝图 §4.8）：@Audit() 装饰器 + 拦截器自动记录、AuditService.record/recordPlatform 手动补充（事务/cron/队列）、请求体脱敏（复用 @taizan/nest-core 的 redact）、租户域 AuditLog / 平台域 PlatformAuditLog 双表、写失败不吞并计数到 /health 的 auditFailures。

## 官网

- 源码仓库：https://github.com/pt21014/taizan-saas.git
- npm 页面：https://www.npmjs.com/package/@taizan/nest-audit

## 历史版本号

- 当前版本：0.1.0

- 0.0.0-stage
- 0.1.0

## 获取地址

- npm 安装：`npm install @taizan/nest-audit`
- npm registry：https://registry.npmjs.org/@taizan/nest-audit
