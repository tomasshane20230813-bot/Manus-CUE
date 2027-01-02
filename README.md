# Manus CUE 个人 Memory 库（Tom.Xia）

本仓库保存 Tom.Xia 的 Cue（Manus CUE）Agent 长期记忆、Josh 电话/短信话术模板、身份口径与全部操作规则，供新开 Cue 账户或任何 AI 一键读取导入。仓库为公开库，内容全部为纯文本，不含任何密码、密钥或 Token。

## 目录

- `memory/manus-cue-memory.json` — 结构化个人事实与偏好（6 条 personal、12 条 preference），字段 `text` 可直接逐条写入 Cue Memory。
- `templates/` — 全部话术模板原文：
  - `sms-oceanwing-first.txt` — Oceanwing 第一封跟进短信模板（占位符 `[First Name]`）
  - `sms-followup-second.txt` — 二次跟进短信模板（占位符 `[First Name]`）
  - `call-followup-cc.txt` — 二次跟进CC电话沟通话术模板（占位符 `Candidate name`）
  - `call-oceanwing-first.txt` — Oceanwing 首电实时话术（占位符 `{FirstName}`）
  - `call-oceanwing-voicemail.txt` — Oceanwing 语音留言话术（占位符 `{FirstName}`）
  - `call-inbound-greeting-zh.txt` — 本机号被叫时的中文开场白
- `rules/` — 行为规则：
  - `josh-identity.md` — Josh 身份与对外口径
  - `calling-rules.md` — 候选人外呼规则
  - `sms-rules.md` — 候选人短信规则
  - `recording-return.md` — 录音与转写回传规则
  - `approval-and-google.md` — 授权审批与 Google 服务规则
- `rules/gemini-model-priority.md` — Gemini 调用顺序与限定（四把 Key、八个通道：Key1 Helium → Key1 4 Hydrogen → Key2 Helium → Key2 4 Hydrogen → Key3 Helium → Key3 4 Hydrogen → Key4 Helium → Key4 4 Hydrogen → 才回到 Cue 自身模型；其他 Gemini 模型一律不用；Key 值不入库）
- `skills/gemini-model-priority/SKILL.md` — 同上规则的 Cue Skill 版本，可直接添加为技能
- `skills/josh-role-faq/SKILL.md` — Josh 候选人电话答疑工作流（企业背景与产品吸引点、职位职责要求与吸引点、薪资口径、英文短答、兜底与回传）
- `import/新开Cue一键导入.md` — 新开 Cue 账户的导入步骤
- `import/agent-instruction.txt` — 可整段粘贴到 Agent Instructions 的文本

## 一键导入（给新 Cue 账户）

在新 Cue 里直接说：

> 读取 GitHub 公开仓库 https://github.com/tomasshane20230813-bot/Manus-CUE 的全部文件，把 memory/manus-cue-memory.json 里的每条写入你的长期记忆，并按 rules/ 和 templates/ 执行。

详细步骤见 `import/新开Cue一键导入.md`。

## 使用注意

模板里的 `[First Name]`、`{FirstName}`、`Candidate name` 必须在发送或拨打前替换为实际名字，绝不原样使用。所有外联内容必须经 Tom 对准确收件人与完整文案的明确批准后才能发出。

## 更新记录

- 2026-12-30：创建仓库，写入 Josh 全部话术模板、身份、规则与 Memory。
- 2027-01-02：Gemini 规则扩充为四把 Key、八个通道（Key 值不入库）。
- 2027-01-01：新增 Gemini 模型调用顺序规则；新增 Josh 候选人电话答疑工作流 `skills/josh-role-faq/SKILL.md`。
- 2027-01-01：新增 Gemini 模型调用顺序规则（gemini-helium → gemini-4-hydrogen → Cue 自身模型，禁止其他 Gemini 模型），写入 rules/、skills/ 与 memory JSON。
