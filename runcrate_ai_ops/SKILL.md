---
name: runcrate_ai_ops
display_name: runcrate.ai（未成功/无免费）
description: runcrate.ai（未成功/无免费）（runcrate.ai）：未成功，失败原因与重试条件。触发：runcrate.ai。
---

# runcrate.ai（未成功/无免费）

## 状态：未成功（2026-12-20）
明确标识：注册/登录未成功，不要当作已开通。

## 平台是做什么的
AI 模型 API 聚合：112个模型，Text/Vision/Image/Video/Speech/Transcription/Embeddings，OpenAI兼容 API。

## 失败原因与经验
未成功：邮箱注册提交、验证邮件已点，随后密码登录被拒；改 Google 登录回调报错 Error creating identity，提示邮箱已有账号需原方式登录。登录未完成。不要重置密码除非用户明确同意，不要绑卡付费。

## 免费额度
无免费：没有免费大模型、免费额度、注册赠送或试用，112模型全收费，最低充值$10。按免费规则不充值不推进。

## 连接方式
API Base https://api.runcrate.ai/v1 ，Key 在 Dashboard→Keys 创建（格式 rc_live_ 前缀，值不记录）。代表价格以官网为准。

## 通用规则
- 只用免费版，不绑卡不付费；密码/key走安全卡，不推GitHub。

## 未验证项
登录完成路径、模型实际调用未验证。
