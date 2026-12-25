# dsh-voice-clone

> 标签: deepseek-harness, dsh, dsh-plugin, dubbing, duration-estimate, lexicon, narration, pronunciation, script, segmentation, tts-plan, voice, 分镜, 旁白, 配音

## 简介

配音工作流内核：把一段稿子拆成可配音的段（中英标点都切、超长句再切、单段上限可配），按「中文 4.5 字/秒 + 英文 2.6 词/秒」估算时长并给出误差带，按本地单价累加成本（读不到单价标 unknown，绝不填 0），做一致性检查（语速 / 数字读法 / 专有名词 / 标点停顿 / 中英混排 / 全角半角 / 括号内容），并按目标总时长反推语速与需要删减的字数。**不生成音频**：没有 TTS、没有网络调用，到 plan/check 为止。 | DSH plugin that is the pre-s

## 官网

- npm 页面：https://www.npmjs.com/package/dsh-voice-clone

## 历史版本号

- 当前版本：0.1.0

- 0.0.0-stage
- 0.0.1
- 0.1.0

## 获取地址

- npm 安装：`npm install dsh-voice-clone`
- npm registry：https://registry.npmjs.org/dsh-voice-clone
- Node 要求：>=22
