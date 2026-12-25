# dsh-uriauth

> 标签: auth, deepseek-harness, dsh, plugin, uri

## 简介

DSH 宿主插件：提供一个可配置的公共 URI（默认 /trustme），把当前进程的 launch token 换成浏览器会话 cookie，首次访问不必带 ?token=…，并可在设置里即时修改。可选开启固定端口网关（默认 3223）：桌面版主端口随机，访问固定端口即自动跳转到真实端口并免 token 登录。

## 官网

- 官网：https://github.com/hsushjk/dsh-uriauth#readme
- 源码仓库：git+https://github.com/hsushjk/dsh-uriauth.git
- npm 页面：https://www.npmjs.com/package/dsh-uriauth

## 历史版本号

- 当前版本：1.1.1

- 0.0.0-stage
- 1.0.0
- 1.1.0
- 1.1.1

## 获取地址

- npm 安装：`npm install dsh-uriauth`
- npm registry：https://registry.npmjs.org/dsh-uriauth
- Node 要求：>=22.13.0
