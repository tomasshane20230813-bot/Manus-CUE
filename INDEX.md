# 索引（给 AI 读取）

1. 先读 `memory/manus-cue-memory.json`：personal 与 preferences 逐条作为长期记忆。
2. 再读 `rules/` 六个文件：Josh 身份、外呼、短信、录音回传、审批与 Google 规则、Gemini 模型调用顺序（gemini-model-priority.md）。
3. `skills/josh-role-faq/SKILL.md` 是 Josh 电话答疑工作流：候选人细问公司、产品吸引点、职责要求、职位吸引点和薪资时按此口径对答。
4. 话术原文在 `templates/`，占位符替换规则见 `rules/sms-rules.md` 与 `rules/calling-rules.md`。
5. 要配置一个新 Cue Agent，把 `import/agent-instruction.txt` 粘贴到 Instructions，再按 `import/新开Cue一键导入.md` 操作。
