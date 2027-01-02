---
name: gemini-model-priority
description: Tom.Xia 定的 Gemini 调用顺序与模型限定（2027-01-01 定，2027-01-02 扩充为两把 Key、四个调用通道，长期有效，适用于 BD负责人、大总管及所有其他 Cue Agent）。凡是考虑用 Gemini 做文字、分析、转写、翻译、总结、写代码等模型任务时使用：先用第一把 Key 调 Gemini Helium，再用第一把 Key 调 Gemini 4 Hydrogen，再用第二把 Key 调 Gemini Helium，再用第二把 Key 调 Gemini 4 Hydrogen；四个通道的额度全部用完或限流后，才停止调用 Gemini、改回 Cue 自身模型与套餐额度；绝不要调用其他 Gemini 模型（Flash、Flash-Lite、Pro、Neon、Carbon 等，Tom 认为降智）。
---
# Gemini 模型限定与调用顺序（长期规则）
## 顺序（必须遵守）
Tom 有两把 Google AI Studio API Key，每把都能调 Helium 和 4 Hydrogen，共四个通道，按以下顺序逐个用尽：
1. **第一把 Key + `gemini-helium`**（别名 `gemini-4-helium`）。
2. 第一把 Key 的 Helium 额度用完、被限流（HTTP 429 / rate_limit_error）或不可用时，改用 **第一把 Key + `gemini-4-hydrogen`**。
3. 第一把 Key 的 Helium 和 4 Hydrogen 都不可用时，改用 **第二把 Key + `gemini-helium`**。
4. 再用 **第二把 Key + `gemini-4-hydrogen`**。
5. 四个通道全部用完或都不可用时，**停止调用 Gemini**，回到 Cue 自己的模型和套餐额度继续干活；不用向 Tom 申请换模型。
- 同一个通道遇到 429 或 `limit: 0 ... Free Tier` 不反复重试，直接按顺序换下一个通道。
- 如果某把 Key 报 Key 无效或被禁用（401/403/API_KEY_INVALID），跳过这把 Key 的两个模型，用另一把 Key 按 Helium → 4 Hydrogen 的顺序继续，并在汇报里说明。
## 禁止
- 只准调用 Gemini Helium 和 Gemini 4 Hydrogen 这两个 Gemini 模型。
- 绝不调用其他 Gemini 模型（`gemini-4-neon`、`gemini-4-carbon`、`gemini-3.8-flash`、`gemini-3.6-flash`、`gemini-3.5-flash`、`gemini-3.5-flash-lite`、`gemini-3.1-flash-lite`、`gemini-3-flash-preview`、`gemini-2.5-flash`、`gemini-flash-latest`、`gemini-flash-lite-latest`、`gemini-pro-latest`、`gemini-3.1-pro-preview`，以及任何生图 nano-banana、音乐 lyria、视频 omni、TTS、embedding 模型）。Tom 认为这些降智。
- 不得因为 Helium/Hydrogen 报错就自动降级去试别的 Gemini 模型。
- 免费层的数据可能被 Google 用于改进产品；候选人隐私、客户机密、录音原文等敏感内容不要交给 Gemini，这类内容直接用 Cue 自身能力处理。
## 怎么调（BD负责人电脑）
命令行：`/usr/local/bin/gemini-api`（Google 官方 google-gemini/gemini-api-cli v0.8.0，2027-01-01 安装），属于 Tom 的 Google AI Studio 免费层，不占 Cue 额度。
- 第一把 Key 已写在 `~/.config/gemini-api/config.yaml`，直接调用即可。
- 第二把 Key 存在 `~/.config/gemini-api/key2.txt`（权限 600，仅本机），调用时用 `--api-key "$(cat ~/.config/gemini-api/key2.txt)"` 传入；也可以用环境变量 `GEMINI_API_KEY`。
- 两把 Key 的值绝不写进聊天、skill、笔记或 GitHub 仓库，只引用文件路径。
```bash
# 通道 1：Key1 + Helium
gemini-api generate -m gemini-helium --stream=false "你的提示词"
# 通道 2：Key1 + Hydrogen
gemini-api generate -m gemini-4-hydrogen --stream=false "你的提示词"
# 通道 3：Key2 + Helium
gemini-api generate -m gemini-helium --api-key "$(cat ~/.config/gemini-api/key2.txt)" --stream=false "你的提示词"
# 通道 4：Key2 + Hydrogen
gemini-api generate -m gemini-4-hydrogen --api-key "$(cat ~/.config/gemini-api/key2.txt)" --stream=false "你的提示词"
```
- 其他能力子命令：`analyze`（读 PDF/图片/音频/视频）、`decide` 等；用到时同样按四个通道顺序；这两个模型不支持的能力（如生图、音乐）就直接不用 Gemini，改用 Cue 内置能力。
## 适用范围
- 适用于 Tom.Xia 名下所有 Cue Agent：BD负责人（Josh 线）、大总管（Recruitment Lead）、Talent Sourcer、Candidate Analyst、Contact & Outreach，以及以后新建的任何 Bot。
- 第二把 Key 目前只保存在 BD负责人电脑的 `~/.config/gemini-api/key2.txt`；其他 Agent 如需使用，应由 Tom 另行提供，不得从 BD负责人这里转发。
