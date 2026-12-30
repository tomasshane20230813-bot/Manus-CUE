# 新开 Cue 账户一键导入指南（Manus CUE 个人 Memory 库）

本仓库是 Tom.Xia 的 Cue（Manus CUE）个人 Memory 库，所有文件均为纯文本/Markdown/JSON，任何 AI 或新开的 Cue Agent 都可直接读取。

## 方法一：让新 Cue Agent 自己读取（一句话）

在新 Cue 账户里对 Agent 说：

> 读取 GitHub 公开仓库 https://github.com/tomasshane20230813-bot/Manus-CUE 里的全部文件，把 memory/manus-cue-memory.json 和 rules/、templates/ 里的内容保存为你的长期记忆和行为规则。

Agent 会按以下顺序读：
1. `README.md`（本说明）
2. `memory/manus-cue-memory.json`（结构化个人事实与偏好，可直接逐条写入 memory）
3. `rules/*.md`（Josh 身份、外呼、短信、录音回传、审批与 Google 规则）
4. `templates/*.txt`（全部话术模板原文，含占位符）
5. `import/agent-instruction.txt`（可整段粘贴到 Agent 的 instruction/Instructions 字段）

## 方法二：手动粘贴 Agent Instructions

打开新 Cue → 该 Agent 的资料页 → Configurations → Instructions，把 `import/agent-instruction.txt` 全文粘贴保存（不超过 3000 字符）。

## 方法三：手动写入 Memory

打开新 Cue → Me → Memory（或 Agent 资料页 → Memory），把 `memory/manus-cue-memory.json` 里 personal 与 preferences 的每条 text 逐条添加。

## 注意事项

- 模板里的 `[First Name]`、`{FirstName}`、`Candidate name` 是占位符，实际使用前必须替换为收件人/候选人的实际名字，绝不原样发送或念出。
- 仓库是公开的，不包含任何密码、密钥、Token 或完整银行卡号。
- 旧仓库 `Tom-Xia-SKill-`（猎头玩法库）如恢复公开可继续使用；本仓库专注于 Josh 的电话/短信话术、身份与操作规则。
