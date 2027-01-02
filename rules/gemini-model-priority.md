# Gemini 模型调用顺序与限定（Tom.Xia 2027-01-01 定，2027-01-02 扩充为四把 Key、八个通道，长期有效）

适用于 Tom.Xia 名下所有 Cue Agent：BD负责人（Josh 线）、大总管（Recruitment Lead）、Talent Sourcer、Candidate Analyst、Contact & Outreach，以及以后新建的任何 Bot。

## 顺序（四把 Key × 两个模型 = 八个通道，逐个用尽）
Tom 有四把 Google AI Studio API Key，每把都能调 Helium 和 4 Hydrogen：
1. Key1 + `gemini-helium`（别名 `gemini-4-helium`）。
2. Key1 的 Helium 用完或被限流（429 / limit: 0）时，用 Key1 + `gemini-4-hydrogen`。
3. Key1 的两个模型都不可用时，用 Key2 + `gemini-helium`。
4. 再用 Key2 + `gemini-4-hydrogen`。
5. 再用 Key3 + `gemini-helium`。
6. 再用 Key3 + `gemini-4-hydrogen`。
7. 再用 Key4 + `gemini-helium`。
8. 再用 Key4 + `gemini-4-hydrogen`。
9. 八个通道全部用完或不可用时，才停止调用 Gemini，回到 Cue 自身模型和套餐额度继续，不需要再请示。
- 某把 Key 报无效或被禁用（401/403/API_KEY_INVALID）时，跳过它的两个模型，用下一把 Key 继续，并在汇报里说明。
- 同一通道遇 429 不反复重试，直接换下一个通道。

## 禁止
- 只准调用 Gemini Helium 和 Gemini 4 Hydrogen 这两个 Gemini 模型。
- 绝不调用其他 Gemini 模型（Flash、Flash-Lite、Pro、Neon、Carbon、生图 nano-banana、音乐 lyria、视频 omni、TTS、embedding 等），Tom 认为这些降智；也不要因为前两个报错就自动降级去试它们。
- 免费层数据可能被 Google 用于改进产品，候选人隐私、客户机密、录音原文等敏感内容不喂 Gemini。

## 调用方式（BD负责人电脑）
- 命令：`/usr/local/bin/gemini-api`（google-gemini/gemini-api-cli v0.8.0，2027-01-01 安装）。
- Key1 在 `~/.config/gemini-api/config.yaml`，Key2 在 `~/.config/gemini-api/key2.txt`，Key3 在 `~/.config/gemini-api/key3.txt`，Key4 在 `~/.config/gemini-api/key4.txt`（均为 BD负责人电脑本机文件，权限 600）。四把都是 Tom 自己的 Google AI Studio 免费层，不占 Cue 额度。
- Key 的值绝不写进聊天、skill、笔记或 GitHub 仓库，只引用文件路径；Key2、Key3、Key4 目前只在 BD负责人电脑上，其他 Agent 如需使用应由 Tom 另行提供。
- 例：
  - `gemini-api generate -m gemini-helium --stream=false "提示词"`
  - `gemini-api generate -m gemini-4-hydrogen --stream=false "提示词"`
  - `gemini-api generate -m gemini-helium --api-key "$(cat ~/.config/gemini-api/key2.txt)" --stream=false "提示词"`
  - `gemini-api generate -m gemini-4-hydrogen --api-key "$(cat ~/.config/gemini-api/key2.txt)" --stream=false "提示词"`
  - `gemini-api generate -m gemini-helium --api-key "$(cat ~/.config/gemini-api/key3.txt)" --stream=false "提示词"`
  - `gemini-api generate -m gemini-4-hydrogen --api-key "$(cat ~/.config/gemini-api/key3.txt)" --stream=false "提示词"`
  - `gemini-api generate -m gemini-helium --api-key "$(cat ~/.config/gemini-api/key4.txt)" --stream=false "提示词"`
  - `gemini-api generate -m gemini-4-hydrogen --api-key "$(cat ~/.config/gemini-api/key4.txt)" --stream=false "提示词"`
- 实测免费层可用的其他 Gemini 模型（Flash、Flash-Lite、3.8 TTS 等）按本规则一律不用。
