---
layout: default
title: 项目流 · 2026-12-23
date: 2026-12-23 23:30:00 +0800
---

## wb-cn（WB 国内版）

> 数据源：D:\AI work\workbuddy\2026-12-23-10-49-03\.workbuddy\memory\2026-12-23.md, D:\AI work\workbuddy\2026-12-23-15-37-52\.workbuddy\memory\2026-12-23.md

## 查最新可用免费节点（clash-node-check skill，18:00-18:16）
- 用户「查最新可用」= `clash-node-check` 触发词（之前误判为免费模型，已纠正）。按 skill v1.2.0 七步完整实测。
- 结果：33 候选 / 24 下载成功；最优 zhuhaiuk/free-nodes（clash 29 / v2ray 25 节点，TCP 10/10，GitHub 提交 0 天前，同仓双格式同源直链）。
- 本次转换站实测与历史不同：`sub.ops.ci` 双向 empty 不可用；`convsub.com`、`subconverters.com` 仅 to_clash=clash-ok 单向；转换生成 1 条通过 0 条，故尽量用原生/同源直链。
- 官网 clash-verge.github.io 旧路径 `uploads/2026/12/0-20261223.yaml` 等 3 天全 404；Atom 时效大量失败时改用 GitHub 官方 REST `pushed_at`（未触发限流）。
- 产物：`reports/免费节点订阅报告_20261223.html`（自校验 PASS，署名 workbuddy国内版）、`node_check_tmp/final_results.json` 等；进度 `进度/进度_20261223_1816_免费节点订阅报告.md`。


# 2026-12-23 工作日志

## YouTube 视频逐字稿与职业前景报告（16:09–16:18）
- 视频 `wgFd8sp-8cM`（小船《AI正在淘汰一大批工作，却让这5种人的身价暴涨10倍》）逐字稿经 NoteGPT 老 v2 免登录接口取回 58 段约 7269 字；产出 `transcript_wgFd8sp-8cM.txt` 与 `职业前景总结_邪风报告.md`（含 6 组数字 T0/T1 核查）。

## 澳洲Henry「8个无聊行业」逐字稿、总结与能力匹配（16:34–16:40）
- 视频 `Jmk6fdksG4s`（频道「澳洲Henry」，27分38秒）字幕经 NoteGPT 老 v2 接口一次取回 19 段 custom 段落稿 / 约 9360 字；产出 `transcript_Jmk6fdksG4s.txt` 与 `澳洲Henry_8个无聊行业_逐字稿总结与能力匹配报告.md`，进度备份 `进度/进度_20261223_1635.md`。
- 结论：8 个赛道中仅第 8 个「AI 服务 / AI 落地」适合用户且已在路上（对应 FDE 12 周路线）；其余 7 个为海外线下牌照/身份/重资产门槛。给出 3 个基于现有资产的可打包服务（AI 落地体检+试点、自动化流水线月度托管、MCP/Agent 定制交付）与 30 天最小行动。
- 核查纠偏：麦肯锡 88% 属实但「80% 无法落地」口径混用；Shopify「2/3」实为 29%；GFL 员工数官方财报为 over 15,000 非 2 万多；Allan Draper 案例查不到一手出处；除虫 5–10x 估值仅适用高订阅平台级。

## 李厂长「五步打造 AI 学习系统」逐字稿、总结与落地方案（16:58–17:05）
- 视频 `ezpYYR1DMoE`（频道「李厂长来了」，24分24秒）仅有 en_auto 英文自动轨，55 段 / 27242 字符；产出 `transcript_ezpYYR1DMoE.txt` 与 `李厂长_五步AI学习系统_总结与落地方案.md`，进度备份 `进度/进度_20261223_1700.md`。
- 核查：83%/71%/40%/61% 精确对应 Roediger & Karpicke (2006) Psychological Science 17(3):249–255 实验 2（T1）；补「两组总时长不等」边界。
- 落地结论：不新开学习线、不新开第 4 个服务包；五步法嵌进 FDE 12 周路线（每周 learning_plan/learning_errors/review_cards 三件套）、做成 `ai-learning-coach` skill 走 8 端分发、并嵌入包 C 培训包与包 A 客户内训（交付最后一公里）。报告内附 5 组可直接复制的中文提示词与 30 天排程。


# 2026-12-23 工作日志

## wb-intl（WB 国际版）

> 数据源：D:\workspace\workbuddyai\2026-10-29-16-13-56\.workbuddy-ai\memory\2026-12-23.md, D:\workspace\workbuddyai\2026-12-23-15-30-31\.workbuddy-ai\memory\2026-12-23.md

## # 2026-12-23
- 用户申请了 Bot-Hosting.net 免费套餐（256MB RAM / 25% CPU / 512MB 盘 / 1部署 / 每4天手动续期），想部署代理节点、一键部署。
- 调研结论：首选 GitHub `KJGX66F/bot-hosting-vless`（501 stars，Node.js 脚本拉 sing-box 1.9.3 + cloudflared 临时隧道，监听 `SERVER_PORT`，路径 `/vless-ws`）。坑：config.json 里默认 uuid 是 `"你的uuid"` 字符串不会自动替换；每次重启 trycloudflare 域名会变；二进制改名 `web`/`npm-runner` 规避进程名检测。可用免费域名 `xxx.apps.bot-hosting.cloud`（转发到 SERVER_PORT）做 VLESS+WS+TLS 省去 CF Worker。
- 规则风险：法律条款 /legal 5.1 未直接禁个人代理，但官方文档 /docs/rules/what-is-not-allowed 禁“转发他人流量的代理/VPN服务”（陌生人流量、转售算违规），自用相对低风险，公开分享/多人用有封号风险。自动检测看进程名和出站连接数/目标。
- 4天续期：到期前3天解锁续期按钮，逾期暂停+3天宽限期后删数据。
- 用户选定 UUID `acd75bdf-0e28-471f-b756-2d342a8f99a5`，节点备注名 `uucloud`。已基于 KJGX66F 打包定制版到 `D:\workspace\workbuddyai\2026-12-23-22-36-17\bot-hosting-vless-uucloud.zip`（预填 UUID、支持 `UUID` 和 `PUBLIC_DOMAIN` 环境变量、节点名带 uucloud，启动即打印直连链接）。Bot-Hosting 官方 API 前缀 `https://bot-hosting.net/api/v1`，Bearer `bhk_` key 在 `https://bot-hosting.net/dash/developer` 创建。
- 已通过官方 API 完成部署并实测连通：deployment id `e3bb38f6-74fc-44f1-af51-14d0b224f309`，名称 `uucloud-node`，节点机 `fi22`（赫尔辛基，IP 157.180.7.37，公网端口 25023），固定域名 `https://uucloud.apps.bot-hosting.cloud`（slug 别名，canonical 为 `ghl564xtig.apps.bot-hosting.cloud`），已设环境变量 `UUID` 和 `PUBLIC_DOMAIN`。`https://uucloud.apps.bot-hosting.cloud/vless-ws` 和 `http://157.180.7.37:25023/vless-ws` 均从本机外部测试返回 `101 Switching Protocols`（WS 握手成功）。trycloudflare 临时隧道域名外部测试不通/不稳，仅作附带。续期每 4 天手动一次（到期前 3 天按钮解锁）。注意 PS5.1 的 `Get-Content -Raw` 返回 PSObject 带 PSDrive 属性，转 JSON 前必须 `[string][IO.File]::ReadAllText(...)`。
- 排障：uucloud-IP 非加密直连在 v2rayN 测延迟失败，根因是本地 Xray 26.10.10 硬限制 `vless without TLS or other encryption is prohibited unless the server address is a private IP or domain`（填域名解析到公网 IP 也拒），不是端口不通（curl 测 157.180.7.37:25023 仍 101）。用户主力用第一条 `uucloud`（`uucloud.apps.bot-hosting.cloud:443` TLS，正常），非加密直连备用可走 sing-box 客户端内核（1.14.3 支持）。v2rayN 路径 `D:\Program Files\v2rayN-windows-64-desktop\v2rayN-windows-64\`。
- 自动续期双保险（用户选定“flankeling 加固版云端 + 本机浏览器/定时检查”）：
  - 官方规则 T0（`bot-hosting.net/docs/guides/renew-free-subscription`）：手动续期在左侧「账单」`https://bot-hosting.net/dash/billings` → Renew free plan → Bot check → Renew for 4 days。剩余 ≤3 天开放（约续完 1 天后可再续），逾期停机+3天宽限期后删数据。官方明确拒绝脚本续期（`Automatic renewals are not allowed`），`bhk_` API key 不能续期。
  - 云端：新建私有仓库 `https://github.com/w662000/bot-hosting-auto-renew`（本机 gh 登录账号 `w662000`），代码来自 `flankeling/Auto-Renew-Bothosting-Secure`（SHA `f9f0f2e`），已修原版“失败也 return 0 假成功”bug（改成失败 `sys.exit(1)`），cron 改为 UTC `0 23,11 * * *`（北京每天 07:00、19:00）。待填 Secrets：`EMAIL`、

## YouTube 视频逐字稿 + 报告（menDmZMest4，松小鼠呀《9个暴利不露脸赛道》）

- 产出：
  - `reports/逐字稿_9个暴利不露脸赛道_menDmZMest4.txt`（全文逐字稿）
  - `reports/报告_9个不露脸AI赚钱赛道.html`（深色卡片风拆解报告）
- 网络坑（重要，下次复用）：
  - 本机 env 里 `HTTP_PROXY/HTTPS_PROXY` 值是垃圾字符串 `X`，requests 会解析失败，必须先清空。
  - 端口 7897（Clash）已不在监听；只有 10808（v2ray）在监听，但出口 IP 与直连相同（111.91.31.39），**不是有效翻墙代理**。
  - 直连 YouTube 网页能拿 200，但 player 响应是 `LOGIN_REQUIRED`（请登录确认不是机器人）；youtube-transcript-api、yt-dlp（多 player_client）、ego 浏览器（Profile 2 未登录）全部撞同一堵墙。
  - **最终可行路线：WebFetch 访问 `https://youtubetotranscript.com/transcript?v=<ID>`**（该站服务端渲染，且 WebFetch 走的是另一条出口 IP，不受本机 IP 封禁影响），让模型原样返回全文，再落盘。
- 经验：YouTube 逐字稿任务顺序 → L1 字幕接口（清空 env 代理）→ yt-dlp → WebFetch youtubetotranscript.com（本机 IP 被 bot 墙拦时的最快解法）→ ego 浏览器（需登录态，本次无效）。


# 2026-12-23 工作日志

## 10:50 星图每日扫描汇报（自动化 9585354d）

- 今天无扫描记录且昨晚 23:00 轮缺失（第 3 次），已补跑 run_daily_star_scan.py（uv 独立 Python，23s，编排全绿）。
- 节点 256→257（+p453 [G] 2026-12-22-11-40-52，wb-cn，58 产物）；边 273；星座 9；日期前推 6；弱信号 10 单元全落已入图单元；候选 36；单元 187；HTML 双端 SHA256 一致（f3f269fafa5fa71a）。
- 计划任务异常升级：近 9 次计划触发 6 次异常（23:00 轮 12-14/12-18/12-22 三次缺失 + 11:00 轮 12-05/12-20 失败 + 12-22 未触发），建议排查触发器/睡眠。


# 2026-12-23 工作日志

## 12:01 C 盘清理巡检（第 19 次，自动任务）
- 无 install_busy；可用 20.51 GB，可清 3.12 GB ≥2 GB → 触发顺手清 p0p1，退出码 0。
- 删除 4074 文件 / 0.44 GB（去重核对 0.441 GB），跳过 5；可用 20.51 → 20.96 GB，净增 0.45 GB。
- 联接巡检 xfgames -> D:\GameData\xfgames 正常；P2 未动；无增长告警/异常；邮件已发。
- 报告：cdisk_reports/cdisk_clean_audit_20261223_1201.jsonl / _summary.json，日志已追加 cdisk_clean_log.md。

## autoclaw-115（AutoClaw 1.15）

> 数据源：无

（该 Agent 当天日志中未检出此类段落）

## au-intl（AutoClaw 国际版）

> 数据源：无

（该 Agent 当天日志中未检出此类段落）

## lobsterai（LobsterAI）

> 数据源：无

（该 Agent 当天日志中未检出此类段落）

## loomy（Loomy）

> 数据源：无

（该 Agent 当天日志中未检出此类段落）

## raccoon（办公小浣熊）

> 数据源：无

（该 Agent 当天日志中未检出此类段落）

## dsh（DSH）

> 数据源：C:\Users\Administrator\.dsh\sessions\--D-AI~0020work-deepseekharness--\session-21e8ed6b-1cea-4482-ba21-73dfc042a748\session.v4.jsonl.zstd

（该 Agent 当天日志中未检出此类段落）