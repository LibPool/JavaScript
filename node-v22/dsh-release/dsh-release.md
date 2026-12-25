# dsh-release

> 标签: deepseek-harness, dist-tags, dsh, dsh-plugin, gate, npm, publish, release, staged, versioning, 发版, 门禁

## 简介

发版门禁：对一个插件目录跑六道只读检查（版本一致 / 必需文件 / pack 清单干净 / 包名合规 / 零依赖 / README 有定义句与安装命令），给出发布步骤，用 dist-tags 回读判定是否真的上线（staged 就明说没上线），并算下一个版本号。绝不代发、不写任何文件。 | Release gate for DSH plugins: six read-only checks (version consistency, required files, clean npm-pack list,

## 官网

- npm 页面：https://www.npmjs.com/package/dsh-release

## 历史版本号

- 当前版本：0.1.0

- 0.0.0-stage
- 0.0.1
- 0.1.0

## 获取地址

- npm 安装：`npm install dsh-release`
- npm registry：https://registry.npmjs.org/dsh-release
- Node 要求：>=22
