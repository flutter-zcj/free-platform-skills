---
name: altare_gg_ops
display_name: Altare 免费服务器与智能体云
description: Altare 免费服务器与智能体云（altare.gg）：平台介绍、注册登录经验、免费额度、连接方式。触发：altare.gg、Altare 免费服务器与智能体云。
---

# Altare 免费服务器与智能体云

## 平台是做什么的、能干什么
智能体云：应用/机器人/游戏服托管、沙盒与工作站、U3对象存储、KV、Postgres/MySQL/Valkey、Queues、Edge Functions、域名DNS、私有网络、OpenAI兼容 AI 模型 API。能干：免费跑后端/网站/小游戏/定时任务/爬虫。

## 注册登录经验（2026-12-20 实测，free-cloud-host-mcp 为 2026-12-19）
注册登录：Google/Discord 登录，邮箱验证码两步验证每次登录要 code。创建免费应用前要完成移动设备验证（链接手机）或购买额度；启动沙盒要关联 Discord。未绑卡未付费。

## 免费额度
免费 Always Free $0/团队：4GB内存、125%CPU、15GB磁盘、1台服务器（6G要付费）；10GB U3/5桶；1GB KV；Postgres/MySQL各1；Valkey1；Queues3；Edge Functions10；DNS区域5；定时任务5。官方称无到期、空闲不休眠、不用绑卡；条款保留调整免费限额权利，重要数据自备备份。AI模型需API额度或Token Plan，未购买。付费实例（公网IPv4 root SSH VPS）不在免费内。

## 连接方式
连接：控制台 console.altare.gg；沙盒 Ubuntu SSH（地址端口在控制台服务器页，密钥或root密码登录，密码在设置>SSH自行设置）；altr CLI: curl -fsSL https://altare.gg/altr/install.sh | sh ，CLI提供 MCP: altr mcp；AI API https://inference.altare.global/v1（需密钥额度）；应用可从 GitHub/Docker/模板部署。

## 通用规则
- 只用免费版，不绑卡、不付费、不选绑卡试用；要付费先停下汇报。
- 密码/API key 走安全卡，不发聊天、不写进技能、不推 GitHub。
- 状态汇报先核实后台，不只看邮件。

## 未验证项
服务器长期运行稳定性、AI API 免费额度、Discord关联后启动流程细节未完全验证。
