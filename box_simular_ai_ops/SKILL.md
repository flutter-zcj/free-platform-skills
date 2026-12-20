---
name: box_simular_ai_ops
display_name: Simular Box 云电脑 MCP
description: Simular Box 云电脑 MCP（box.simular.ai）：平台介绍、注册登录经验、免费额度、连接方式。触发：box.simular.ai、Simular Box 云电脑 MCP。
---

# Simular Box 云电脑 MCP

## 平台是做什么的、能干什么
给 AI 智能体用的云电脑：云端 Linux 桌面+Chrome+shell，通过 MCP 远程驱动。不是模型 API 网关，没有 OpenAI 兼容 chat 接口，模型由客户端带入，credits 计 box 使用时长。能干：让 Codex/ChatGPT 远程操作云端电脑浏览、跑命令。

## 注册登录经验（2026-12-20 实测，free-cloud-host-mcp 为 2026-12-19）
注册：Google/Apple/GitHub/邮箱（magic link），新账号自动 free plan、无需绑卡，显示 3000 credits 起步。

## 免费额度
免费：free plan，3000 credits；时长计费细则以控制台为准。

## 连接方式
连接：远程 MCP https://mcp.box.simular.ai/mcp （Streamable HTTP，OAuth）。JSON: {"mcpServers":{"box":{"type":"streamable-http","url":"https://mcp.box.simular.ai/mcp"}}}。CLI: npx @simular-ai/box connect / doctor。Codex config.toml 写 [mcp_servers.box] url 后 codex mcp login box。ChatGPT 开 Developer Mode 加自定义连接器填 MCP 地址 OAuth。个人密钥在 box.simular.ai/keys 创建，Bearer 头。不要把 box 写成 Codex model provider。

## 通用规则
- 只用免费版，不绑卡、不付费、不选绑卡试用；要付费先停下汇报。
- 密码/API key 走安全卡，不发聊天、不写进技能、不推 GitHub。
- 状态汇报先核实后台，不只看邮件。

## 未验证项
实际在 Codex/ChatGPT 连通未确认；credits 消耗速率未验证。
