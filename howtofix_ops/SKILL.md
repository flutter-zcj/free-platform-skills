---
name: howtofix_ops
display_name: HowToFix 免费 AI API 网关
description: HowToFix 免费 AI API 网关（howtofix.si）：平台介绍、注册登录经验、免费额度、连接方式。触发：howtofix.si、HowToFix 免费 AI API 网关。
---

# HowToFix 免费 AI API 网关

## 平台是做什么的、能干什么
OpenAI兼容 AI API 网关：一个 key 调 Claude、GPT、Gemini、DeepSeek 等模型，每日签到得免费额度。能干：给 Codex/IDE/应用接免费模型、签到领额度。

## 注册登录经验（2026-12-20 实测，free-cloud-host-mcp 为 2026-12-19）
注册：注册页只有 Discord 继续，无邮箱注册表单；登录页有邮箱密码。Discord新账号曾被永久封禁导致授权失败；后用户用已有 Discord 登录成功。不要注册新 Discord 绕封禁。未绑卡未充值。

## 免费额度
免费：Wallet $0，FreeTier额度$50，付费模型需Wallet余额，FreeTier只能用于免费层模型；分组 Auto/free/vip/pro，Free限额5小时$10/每周$50。每日签到在 dashboard/overview 点签到，已设每日定时任务（成功不打扰失败通知）。

## 连接方式
连接：base_url https://api.howtofix.si/v1 ，鉴权 Authorization: Bearer $HTF_API_KEY；端点 GET /v1/models、POST /v1/chat/completions、POST /v1/messages（Anthropic风格）、/v1/responses。密钥在 howtofix.si/keys 创建（名称/分组/配额/模型限制/IP白名单/过期/RPM/并发）。模型ID带服务商前缀，必须用 /v1/models 返回完整ID。Codex config.toml: model_provider howtofix，[model_providers.howtofix] base_url=https://api.howtofix.si/v1 env_key=HTF_API_KEY wire_api=responses。另有终端 agent HowToCode: npm i -g howtocode。

## 通用规则
- 只用免费版，不绑卡、不付费、不选绑卡试用；要付费先停下汇报。
- 密码/API key 走安全卡，不发聊天、不写进技能、不推 GitHub。
- 状态汇报先核实后台，不只看邮件。

## 未验证项
签到每日到账金额、免费模型清单变化、Codex实际调用未验证；密钥不要发聊天。
