# @leiyi-works/dsh-cloud-sync

> 标签: backup, cloud-sync, deepseek-harness, dsh, dsh-plugin, ssh

## 简介

cloud-sync 0.16.17：修两个长期存在、平时不显眼但会咬人的同步缺陷。① 会话日志墓碑里的 id 原来只登记裸 uuid，而 pull 的 projcache / session 日志拦截键带 session- 前缀，两处比较永远不命中；新机 known 为空时会把已删会话残留的投影缓存当新文件拉回，出现「只有标题、没有正文」的幽灵。现在两种写法都登记，孤儿 projcache 不再落到新机。② mergeArchiveState 现在过滤超过 30 天的 unarchive 记录（与 pr

## 官网

- npm 页面：https://www.npmjs.com/package/@leiyi-works/dsh-cloud-sync

## 历史版本号

- 当前版本：0.16.17

- 0.16.14
- 0.16.15
- 0.16.16
- 0.16.17
- 0.16.2
- 0.16.3
- 0.16.4
- 0.16.5
- 0.16.6
- 0.16.7
- 0.16.8
- 0.16.9
- 共 288 个版本，完整清单见 npm registry。

## 获取地址

- npm 安装：`npm install @leiyi-works/dsh-cloud-sync`
- npm registry：https://registry.npmjs.org/@leiyi-works/dsh-cloud-sync
