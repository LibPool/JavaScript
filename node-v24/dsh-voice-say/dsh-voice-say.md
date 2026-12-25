# dsh-voice-say

> 标签: asr, breeze-tts, dsh, dsh-plugin, guidance-scale, instructions, tts, voice-clone, voice-design, whisper

## 简介

dsh-voice-say：把一句话合成语音（本机 Breeze TTS 2，离线免费）。上传一段音频就是嗓子——逐字转写可以不用手打，插件用本地 faster-whisper 自动听写（也可自己指定 python / 装识别环境）；主参数两个——instructions（自然语言写「怎么说话」）与 guidanceScale；18 个风格可叠加；音色可存库、可指定 QQ 桥接用哪个嗓子（设了就只认它，文件丢了直接报错不退回默认）。合成前「读音导演」按人设、当下情绪与对话情节重排标点（只动标点不改字）。Q

## 官网

- npm 页面：https://www.npmjs.com/package/dsh-voice-say

## 历史版本号

- 当前版本：0.9.0

- 0.4.0
- 0.5.0
- 0.6.0
- 0.6.1
- 0.6.2
- 0.6.3
- 0.7.0
- 0.7.1
- 0.7.2
- 0.8.0
- 0.8.1
- 0.9.0

## 获取地址

- npm 安装：`npm install dsh-voice-say`
- npm registry：https://registry.npmjs.org/dsh-voice-say
- Node 要求：>=22
