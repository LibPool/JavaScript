# mm_npc_script

> 标签: conversation, dialog, mm_mod, mm_npc_script, npc, npc-script, sandbox, script, session, vm, 会话, 对话, 脚本

## 简介

NPC 脚本运行时（冒险岛 NPCScriptManager 的同构实现）：每个玩家一个会话，脚本用 sendNext / sendSelect / sendGetNumber / sendOk 把对话压进队列，玩家操作以 action(mode, type, selection) 递回驱动脚本续跑，status 记录进度，dispose 收尾；脚本在 vm 沙箱内执行——不给 require / process、每次调用带超时、队列有上限，cm 的角色操作与对话方法拼成同一个对象且只暴露白名单，Cm 以

## 官网

- 源码仓库：git+https://gitee.com/qiuwenwu91/mm_npc_script.git
- npm 页面：https://www.npmjs.com/package/mm_npc_script

## 历史版本号

- 当前版本：1.0.1

- 0.0.0-stage
- 1.0.0
- 1.0.1

## 获取地址

- npm 安装：`npm install mm_npc_script`
- npm registry：https://registry.npmjs.org/mm_npc_script
