# ygc-dsh-sync

> 标签: backup, deepseek-harness, dsh, dsh-plugin, plugin-manifest, sidebar, skill-sync, sync, workspace-sync

## 简介

DSH 同步插件：侧边栏图形化面板（工作区 / 插件 / 技能 / 设置）。2.2.9：改本机名＝把现有特征文件夹原地改名（旧<名>-<特征值> → 新<名>-<特征值>），不再在新名下另建一个空壳，旧文件夹连同 workspaces/plugins/skills 整格保留；同步根相同才改，改名后 FEATURE.json、PLUGINS.json / PLUGINS.md、各存档 ARCHIVE.json 的身份字段当场刷新；目标特征文件夹已存在、巡检进行中或改名失败时回退旧名并返回 409，不新建、不

## 官网

- npm 页面：https://www.npmjs.com/package/ygc-dsh-sync

## 历史版本号

- 当前版本：2.2.9

- 1.7.0
- 2.0.0
- 2.1.0
- 2.1.1
- 2.1.2
- 2.2.3
- 2.2.4
- 2.2.5
- 2.2.6
- 2.2.7
- 2.2.8
- 2.2.9

## 获取地址

- npm 安装：`npm install ygc-dsh-sync`
- npm registry：https://registry.npmjs.org/ygc-dsh-sync
- Node 要求：>=20
