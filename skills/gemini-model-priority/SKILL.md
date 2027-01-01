---
name: gemini-model-priority
description: Tom.Xia 定的 Gemini 调用顺序与模型限定（2027-01-01 起长期有效，适用于 BD负责人、大总管及所有其他 Cue Agent）。凡是考虑用 Gemini 做文字、分析、转写、翻译、总结、写代码等模型任务时使用：先调 Gemini Helium，用完再调 Gemini 4 Hydrogen，两者额度都用完就停止调用任何 Gemini 模型，改回 Cue 自身模型与套餐额度；绝不要调用其他 Gemini 模型（Flash、Flash-Lite、Pro、Neon、Carbon 等，Tom 认为降智）。
---

# Gemini 模型限定与调用顺序（长期规则）

## 顺序（必须遵守）
1. **首选 `gemini-helium`**（等价别名 `gemini-4-helium`）。
2. Helium 额度用完、被限流（HTTP 429 / rate_limit_error）或不可用时，**改用 `gemini-4-hydrogen`**。
3. 两个都用完或都不可用时，**停止调用 Gemini**，回到 Cue 自己的模型和套餐额度继续干活；不用向 Tom 申请换模型。

## 禁止
- 不得调用 Helium、4 Hydrogen 之外的任何 Gemini 模型，包括 `gemini-4-neon`、`gemini-4-carbon`、`gemini-3.8-flash`、`gemini-3.6-flash`、`gemini-3.5-flash`、`gemini-3.5-flash-lite`、`gemini-3.1-flash-lite`、`gemini-3-flash-preview`、`gemini-2.5-flash`、`gemini-flash-latest`、`gemini-flash-lite-latest`、`gemini-pro-latest`、`gemini-3.1-pro-preview`，以及任何生图（nano-banana）、音乐（lyria）、视频（omni）、TTS、embedding 模型。Tom 认为这些模型降智。
- 不得因为 Helium/Hydrogen 报错就自动降级去试别的 Gemini 模型。
- 免费层的数据可能被用于改进 Google 产品；候选人隐私、客户机密、录音原文等敏感内容不要交给 Gemini，这类内容直接用 Cue 自身能力处理。

## 怎么调
命令行：`/usr/local/bin/gemini-api`（Google 官方 google-gemini/gemini-api-cli v0.8.0，2027-01-01 安装；Key 已存在 `~/.config/gemini-api/config.yaml`，属于 Tom 的 Google AI Studio 免费层，不占 Cue 额度）。
```bash
gemini-api generate -m gemini-helium --stream=false "你的提示词"
gemini-api generate -m gemini-4-hydrogen --stream=false "你的提示词"
```
- 其他能力子命令：`analyze`（读 PDF/图片/音频/视频）、`transcribe`、`tts`、`image`、`video`、`music`、`decide`；用到时同样先 `-m gemini-helium`，不行再 `-m gemini-4-hydrogen`；这两个模型不支持的能力（如生图、音乐）就直接不用 Gemini，改用 Cue 内置能力。
- 看到 `Rate limit exceeded ... (limit: 0 ... on Free Tier)` 或 429，就按上面的顺序切换，不要重试同一模型多次。
- 任何情况下都不把 API Key 写进聊天、文件、skill 或仓库。

## 适用范围
- 适用于 Tom.Xia 名下所有 Cue Agent：BD负责人（Josh 线）、大总管（Recruitment Lead）、Talent Sourcer、Candidate Analyst、Contact & Outreach，以及以后新建的任何 Bot。
- 其他 Agent 收到这条规则后，应写入自己的长期记忆或指令，并在每次准备调用 Gemini 前按此顺序选择模型。
