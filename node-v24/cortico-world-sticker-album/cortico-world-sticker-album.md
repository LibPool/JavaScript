# cortico-world-sticker-album

> 标签: coopanion, cortico, cortico-world, qq, stickers, world

## 简介

表情相册 0.7.5（目前仅在 qqbot 端测试过）：表情是说话方式，不是一张要评论的图。有标签的表情换信成一行「[表情]（动作，语气）」，图不进上下文；附件晚到按元数据判断，超时先推「图下载慢」、附件到了补一行标签（都不带图）；没标签的表情只报一行、行尾递一张库里的候选并写明不是他这张，她回完话再单独递图打标；打标任务带来源消息号、只标本次 blob 的几张，同批有他的新消息时延后到下一轮、先让他回话。打标签时按图片真实格式自动存进 incoming/ 进选图池。找图按动作/语气分档（cue 只排序，

## 官网

- 官网：https://github.com/YearDouble/cortico-world-sticker-album#readme
- 源码仓库：git+https://github.com/YearDouble/cortico-world-sticker-album.git
- npm 页面：https://www.npmjs.com/package/cortico-world-sticker-album

## 历史版本号

- 当前版本：0.7.5

- 0.0.0-stage
- 0.1.0
- 0.6.7
- 0.6.8
- 0.7.5

## 获取地址

- npm 安装：`npm install cortico-world-sticker-album`
- npm registry：https://registry.npmjs.org/cortico-world-sticker-album
- Node 要求：>=22
