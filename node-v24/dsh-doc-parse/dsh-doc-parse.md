# dsh-doc-parse

> 标签: deepseek-harness, docx, dsh, dsh-plugin, office, ooxml, parser, pptx, xlsx, xml, zero-dependency, zip, 文档解析

## 简介

零依赖解析 DOCX / XLSX / PPTX 的 DSH 插件（+ 零依赖 CLI）：手写 ZIP 解析（EOCD → 中央目录 → 本地头 → zlib.inflateRawSync）与按标签扫描的最小 XML，不装 jszip / adm-zip / fast-xml-parser。动作：parse（段落/标题/表格/单元格，每项带 part + index 可回溯）、outline（标题层级 / 工作表清单 / 每页标题）、tables（二维数组）、meta（元数据）。空文档报 empty_do

## 官网

- npm 页面：https://www.npmjs.com/package/dsh-doc-parse

## 历史版本号

- 当前版本：0.1.0

- 0.0.0-stage
- 0.0.1
- 0.1.0

## 获取地址

- npm 安装：`npm install dsh-doc-parse`
- npm registry：https://registry.npmjs.org/dsh-doc-parse
- Node 要求：>=22
