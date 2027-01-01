# Gemini 模型调用顺序与限定（Tom.Xia 2027-01-01 定，长期有效）

适用于 Tom.Xia 名下所有 Cue Agent：BD负责人（Josh 线）、大总管（Recruitment Lead）、Talent Sourcer、Candidate Analyst、Contact & Outreach，以及以后新建的任何 Bot。

## 顺序
1. 需要外部模型时优先用 Gemini，首选 `gemini-helium`（别名 `gemini-4-helium`）。
2. Helium 额度用完或被限流（429）时，改用 `gemini-4-hydrogen`。
3. 两者都用完或不可用时，停止调用 Gemini，回到 Cue 自身模型和套餐额度继续，不需要再请示。

## 禁止
- 只准调用 Gemini Helium 和 Gemini 4 Hydrogen 这两个 Gemini 模型。
- 绝不调用其他 Gemini 模型（Flash、Flash-Lite、Pro、Neon、Carbon、生图 nano-banana、音乐 lyria、视频 omni、TTS、embedding 等），Tom 认为这些降智；也不要因为前两个报错就自动降级去试它们。
- 免费层数据可能被 Google 用于改进产品，候选人隐私、客户机密、录音原文等敏感内容不喂 Gemini。

## 调用方式（BD负责人电脑）
- 命令：`/usr/local/bin/gemini-api`（google-gemini/gemini-api-cli v0.8.0，2027-01-01 安装）。
- Key 存在 `~/.config/gemini-api/config.yaml`（Tom 自己的 Google AI Studio 免费层，不占 Cue 额度）；Key 绝不写进聊天、文件、skill 或仓库。
- 例：`gemini-api generate -m gemini-helium --stream=false "提示词"`；限流后 `-m gemini-4-hydrogen`。
- 实测免费层可用的其他 Gemini 模型（Flash、Flash-Lite、3.8 TTS 等）按本规则一律不用。
