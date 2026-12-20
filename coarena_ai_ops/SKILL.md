---
name: coarena_ai_ops
display_name: Coarena AI 模型竞技场 API
description: Coarena AI 模型竞技场 API（coarena.ai）：平台介绍、注册登录经验、免费额度、连接方式。触发：coarena.ai、Coarena AI 模型竞技场 API。
---

# Coarena AI 模型竞技场 API

## 平台是做什么的、能干什么
Coasty 旗下 frontier AI arena / computer-use benchmark 与模型排行榜（Y Combinator 背景）：Computer、Phone、Code、Multi-agent 任务、Leaderboard、Benchmarks、Model API。能干：免费调部分模型 API、看模型排行。

## 注册登录经验（2026-12-20 实测，free-cloud-host-mcp 为 2026-12-19）
注册：只有 Google 登录，未绑卡未付费，未创建 API Key。账号页 coarena.ai/account，API 页显示 Free，余额 $0。

## 免费额度
免费：文档称33个模型、免费模型每天免费（平台承担），充值 credits 解锁全部且无每日上限；限速30次/分、并发2，每日00:00 UTC重置，具体数值未显示。

## 连接方式
连接：密钥页 coarena.ai/account/api/keys 创建 key；OpenAI兼容 OPENAI_BASE_URL=https://coarena.ai/api/v1 POST /v1/chat/completions；Anthropic兼容 ANTHROPIC_BASE_URL=https://coarena.ai/api ；查额度 GET /api/v1/limits。

## 通用规则
- 只用免费版，不绑卡、不付费、不选绑卡试用；要付费先停下汇报。
- 密码/API key 走安全卡，不发聊天、不写进技能、不推 GitHub。
- 状态汇报先核实后台，不只看邮件。

## 未验证项
2026-12-20 Model API 维护关闭（maintenance_mode），实际调用未验证；恢复后再建 key 测试。
