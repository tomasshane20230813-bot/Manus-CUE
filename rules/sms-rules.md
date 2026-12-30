# 候选人短信规则

- 只发给 Tom 明确授权的人选和号码；同一个人选有多个号码时，每个号码各发一条、逐条发送，不群发。
- 每条短信使用 Tom 批准的模板原文（见 templates/），只把占位符替换成收件人的实际 first name。
- 每条发送后如实记录成功/失败；某条失败也继续下一条，不重复发送。
- 一条短信一次请求；保留 card_ref 作为发送凭证。
- 模板清单：
  - Oceanwing 第一封跟进短信：templates/sms-oceanwing-first.txt
  - 二次跟进短信（提到最新 LinkedIn 消息和最近两封邮件）：templates/sms-followup-second.txt
- 收到退订（STOP 等）即停止联系。
