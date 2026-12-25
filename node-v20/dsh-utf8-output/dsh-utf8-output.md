# dsh-utf8-output

> 标签: cp936, deepseek, deepseek-harness, dsh, dsh-plugin, encoding, gbk, mojibake, subprocess, utf8, windows

## 简介

Fix garbled (GBK/CP936/GB18030) output from DSH host subprocesses on Windows by re-decoding collected bytes before they reach the agent. 修复 Windows 下 DSH 子进程 GBK/CP936 输出乱码：在字节被解码前接管，重新按实际编码解码。

## 官网

- 官网：https://github.com/TLEWA/dsh-utf8-output#readme
- 源码仓库：git+https://github.com/TLEWA/dsh-utf8-output.git
- npm 页面：https://www.npmjs.com/package/dsh-utf8-output

## 历史版本号

- 当前版本：0.3.0

- 0.0.0-stage
- 0.1.0
- 0.1.1
- 0.2.0
- 0.3.0

## 获取地址

- npm 安装：`npm install dsh-utf8-output`
- npm registry：https://registry.npmjs.org/dsh-utf8-output
- Node 要求：>=20.3
