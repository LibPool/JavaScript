# dsh-notice-helper

> 标签: deepseek-harness, dsh, dsh-plugin, flashframe, notification

## 简介

当 DeepSeek Harness 桌面版出现「有待我确认」或主任务完成时：任务栏闪烁 + 提示音 + 右下角置顶卡片。页面半只读观察待确认集合与完成绿点，宿主半优先 Electron flashFrame、回落 koffi/user32 FlashWindowEx + MessageBeep；任务完成按 turn/end 判定成败（子任务静默）；卡片由宿主 spawn 本机 electron.exe 独立窗口渲染（普通卡 8 秒自收、授权卡默认 5 分钟且 0=不收、主题三选一、预热常驻）；缺 ele

## 官网

- 官网：https://github.com/hzzzcyn/dsh-notice-helper#readme
- 源码仓库：git+https://github.com/hzzzcyn/dsh-notice-helper.git
- npm 页面：https://www.npmjs.com/package/dsh-notice-helper

## 历史版本号

- 当前版本：0.14.2

- 0.0.0-stage
- 0.14.2

## 获取地址

- npm 安装：`npm install dsh-notice-helper`
- npm registry：https://registry.npmjs.org/dsh-notice-helper
