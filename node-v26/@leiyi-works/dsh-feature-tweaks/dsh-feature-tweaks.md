# @leiyi-works/dsh-feature-tweaks

> 标签: auto-restart, cleanup, deepseek-harness, dsh, dsh-plugin, tmpdir, tweaks, ui

## 简介

feature-tweaks 0.11.15：修「重启后自动唤醒」的一处漏判——最后一条助手消息写「重启回来后你说一声」时，旧正则要求「重启」后紧跟「完/好/之后/以后/后/了」，「回来」在中间所以没命中，启动后不会发「已重启，请继续」。现在 RESTART_ASK_PATTERNS 的时间词也接受「回来 / 回来后 / 回来之后 / 回来以后」；其余判定、窗口、上限和提示文案不变。 feature-tweaks 0.11.14：新增「会话行只留『⋯』」开关（功能微调 → 界面，默认开）——隐藏左侧会话列

## 官网

- 官网：https://gitee.com/leiyi-works
- npm 页面：https://www.npmjs.com/package/@leiyi-works/dsh-feature-tweaks

## 历史版本号

- 当前版本：0.11.15

- 0.7.19
- 0.7.2
- 0.7.20
- 0.7.3
- 0.7.4
- 0.7.5
- 0.7.6
- 0.7.7
- 0.7.8
- 0.7.9
- 0.8.0
- 0.9.0
- 共 58 个版本，完整清单见 npm registry。

## 获取地址

- npm 安装：`npm install @leiyi-works/dsh-feature-tweaks`
- npm registry：https://registry.npmjs.org/@leiyi-works/dsh-feature-tweaks
- Node 要求：>=20
