# feiyu-memory-dafeiyu

> 标签: deepseek-harness, diary, dsh, dsh-plugin, memory, persona

## 简介

给 DeepSeek Harness 一条会记事的蓝色大肥鱼：跨会话的持久人格与日记。每轮结束后固化模型只回答一句「你想记什么」，写下的每条日记配一句十几二十字的索引；下一场对话注入人格、手记和最近的几条，想知道更早的事它自己调 feiyu_recall，插件读索引挑出相关的那几条，正文才进上下文——索引永远不进它的视野，所以它看到的是日子，不是检索结果。遗忘是降权而不是删除。全程本地、发送前先拦掉密钥，档案是一个可读可改、能换账号带走的普通文件夹。零运行时依赖，无构建步骤。

## 官网

- 官网：https://github.com/AirPineApplea/feiyu-memory#readme
- 源码仓库：git+https://github.com/AirPineApplea/feiyu-memory.git
- npm 页面：https://www.npmjs.com/package/feiyu-memory-dafeiyu

## 历史版本号

- 当前版本：0.3.3

- 0.0.0-stage
- 0.3.1
- 0.3.2
- 0.3.3

## 获取地址

- npm 安装：`npm install feiyu-memory-dafeiyu`
- npm registry：https://registry.npmjs.org/feiyu-memory-dafeiyu
- Node 要求：>=22
