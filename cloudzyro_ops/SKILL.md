---
name: cloudzyro_ops
display_name: Cloudzyro AI 云平台
description: Cloudzyro AI 云平台（cloudzyro.com）：平台介绍、注册登录经验、免费额度、连接方式。触发：cloudzyro.com、Cloudzyro AI 云平台。
---

# Cloudzyro AI 云平台

## 平台是做什么的、能干什么
面向 AI Agent 的云平台：Build 提示词生成网站/应用、Deploy 托管部署、Computers 给 Agent 的 Linux 云电脑。能干：AI 建站、部署站点、MCP 连接让 AI 工具操作。

## 注册登录经验（2026-12-20 实测，free-cloud-host-mcp 为 2026-12-19）
注册：Google 注册登录，未绑卡未付费，未创建资源。控制台 console.cloudzyro.com，Personal Workspace，Billing 显示无卡。

## 免费额度
免费：Build Free £0 forever 每月50 credits、每天最多15、首24小时最多5、首次构建免费，可发布 cloudzyro.app 子域名绑自有域名；Deploy Personal 免费可商用，20站点、25GB带宽、150分钟构建、空闲休眠。Computers 48小时试用需绑卡，未启动（免费规则不绑卡）。

## 连接方式
连接：MCP https://api.cloudzyro.com/mcp ，JSON {"mcpServers":{"cloudzyro":{"type":"streamable-http","url":"https://api.cloudzyro.com/mcp"}}}。Codex: codex mcp add cloudzyro --url https://api.cloudzyro.com/mcp 后 codex mcp login cloudzyro 选工作区。连接页控制台 connect-ai，可连 Claude/ChatGPT/Cursor/Codex。

## 通用规则
- 只用免费版，不绑卡、不付费、不选绑卡试用；要付费先停下汇报。
- 密码/API key 走安全卡，不发聊天、不写进技能、不推 GitHub。
- 状态汇报先核实后台，不只看邮件。

## 未验证项
MCP 实际连通、Computers 上线时间未验证。
