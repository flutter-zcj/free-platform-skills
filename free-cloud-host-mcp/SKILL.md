---
name: free-cloud-host-mcp
display_name: 免费云主机MCP连接
description: 免费云主机MCP连接（prized.dev 等）：平台介绍、注册登录经验、免费额度、连接方式。触发：prized.dev 等、免费云主机MCP连接。
---

# 免费云主机MCP连接

## 平台是做什么的、能干什么
免费云主机 + MCP 连接汇总：开通免费云主机并通过官方 MCP 让 AI 操作主机（跑命令、读写文件、暂停/恢复）。代表平台 Prized。能干：跑后端、定时任务、虚拟桌面、AI远程运维。

## 注册登录经验（2026-12-20 实测，free-cloud-host-mcp 为 2026-12-19）
注册：Prized 只有 Google/GitHub 登录，新账号送$30额度不用绑卡；Google验证可能要手机点是+数字。选 Nano 2核2G 40G磁盘 3个月免费，空闲30分钟自动暂停。创建API key选 Full access + No expiry永久（默认90天不要选，Rotate不改有效期）。

## 免费额度
免费：$30赠送额度，Nano 3个月免费，暂停只收磁盘费；创建/唤醒花额度操作前确认。每晚定时关机省额度。

## 连接方式
连接：官方 MCP @prized/mcp，JSON {"mcpServers":{"prized":{"command":"npx","args":["-y","@prized/mcp"],"env":{"PRIZED_API_KEY":"<key>"}}}}。16指令：list_boxes/create_box/run_on_box/write_box_file/read_box_file/pause_box/resume_box 及沙盒系列。验证 initialize 后 list_boxes。key存本地0600文件，不要发聊天/推仓库。

## 通用规则
- 只用免费版，不绑卡、不付费、不选绑卡试用；要付费先停下汇报。
- 密码/API key 走安全卡，不发聊天、不写进技能、不推 GitHub。
- 状态汇报先核实后台，不只看邮件。

## 未验证项
原 free-cloud-host-mcp 技能文件本地未找到，本技能据2026-12-19 Prized实测经验重建；其他免费主机平台 MCP 差异未汇总验证。
