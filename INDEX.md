# 索引（给 AI 读取）

1. 先读 `memory/manus-cue-memory.json`：personal 与 preferences 逐条作为长期记忆。
2. 再读 `rules/` 六个文件：Josh 身份、外呼、短信、录音回传、审批与 Google 规则、Gemini 模型调用顺序（gemini-model-priority.md）。
3. 话术原文在 `templates/`，占位符替换规则见 `rules/sms-rules.md` 与 `rules/calling-rules.md`。
4. 要配置一个新 Cue Agent，把 `import/agent-instruction.txt` 粘贴到 Instructions，再按 `import/新开Cue一键导入.md` 操作。
