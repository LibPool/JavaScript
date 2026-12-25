# mm_battle

> 标签: battle, cooldown, element, mm_battle, mm_mod, rpg, state, troop, turn-based, 回合制, 战斗, 敌群

## 简介

回合制战斗引擎：敌群与目标选择、普通攻击与技能、技能冷却（绝对时间戳，可跨战斗）、多段、暴击、元素倍率、状态施加与回合结算、怪物技能与 Boss 狂暴、逃跑、奖励与掉落判定；data / logic 以注入方式提供，不写玩家存档、不广播事件，输出 outcome 由调用方落地，因此可复用于终端游戏、网页游戏与自动验收脚本

## 官网

- 源码仓库：git+https://gitee.com/qiuwenwu91/mm_battle.git
- npm 页面：https://www.npmjs.com/package/mm_battle

## 历史版本号

- 当前版本：1.1.1

- 0.0.0-stage
- 1.1.0
- 1.1.1

## 获取地址

- npm 安装：`npm install mm_battle`
- npm registry：https://registry.npmjs.org/mm_battle
