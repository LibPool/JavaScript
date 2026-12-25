# mm_datas

> 标签: dynamic-data, filter, function-calling, game, json-schema, mm_admin, mm_datas, mm_machine, mm_mod, openai, parameters, persistence, pool, populate, query, relation, runtime-pool, schema, state-store, static-data, 实例池, 游戏数据

## 简介

游戏数据表：每张表继承 mm_machine.Mod，表定义见 data/<表名>.data.json，记录从运行路径下的 datas/<表名> 载入内存，可经 mm_sql（jsondb/sqlite）落库；导出 createPool 供运行时按集合读写

## 官网

- 源码仓库：git+https://gitee.com/qiuwenwu91/mm_datas.git
- npm 页面：https://www.npmjs.com/package/mm_datas

## 历史版本号

- 当前版本：8.0.3

- 5.3.4
- 5.3.5
- 6.0.0
- 6.0.1
- 6.0.2
- 7.0.0
- 7.2.0
- 7.3.0
- 7.3.1
- 8.0.1
- 8.0.2
- 8.0.3

## 获取地址

- npm 安装：`npm install mm_datas`
- npm registry：https://registry.npmjs.org/mm_datas
