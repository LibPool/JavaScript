# @leiyi-works/dsh-auto-restart

> 标签: auto-restart, deepseek-harness, dsh, dsh-plugin, restart, windows

## 简介

自动重启 0.3.37：修「同一次插件变化连发两份重启请求，看门狗把应用连杀连拉两次」——tick 加防重入 + 派发前二次校验（草稿检查最长等 2.5s，之前期间另一轮 tick 会重复派发），看门狗重启完成后丢弃「早于本次启动」的过期请求。装/更插件后自动重启 DSH 并回到原会话：检测 profile 插件文件变化，一直等所有会话空闲且最近活动安静，由常驻后台看门狗（登录自启、不碰 WMI）或 WMI 守护先杀主进程再拉起（可最大化窗口），带冷却、试运行、日志和右侧原生侧边栏面板。

## 官网

- npm 页面：https://www.npmjs.com/package/@leiyi-works/dsh-auto-restart

## 历史版本号

- 当前版本：0.3.37

- 0.3.32
- 0.3.33
- 0.3.34
- 0.3.35
- 0.3.36
- 0.3.37
- 0.3.4
- 0.3.5
- 0.3.6
- 0.3.7
- 0.3.8
- 0.3.9
- 共 53 个版本，完整清单见 npm registry。

## 获取地址

- npm 安装：`npm install @leiyi-works/dsh-auto-restart`
- npm registry：https://registry.npmjs.org/@leiyi-works/dsh-auto-restart
- Node 要求：>=20
