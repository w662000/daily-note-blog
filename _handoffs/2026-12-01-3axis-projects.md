---
layout: default
title: 项目流 · 2026-12-01
date: 2026-12-01 23:30:00 +0800
---

## wb-cn（WB 国内版）

> 数据源：无

（该 Agent 当天日志中未检出此类段落）

## wb-intl（WB 国际版）

> 数据源：D:\workspace\workbuddyai\2026-12-01-10-24-11\.workbuddy-ai\memory\2026-12-01.md, D:\workspace\workbuddyai\2026-12-01-15-43-29\.workbuddy-ai\memory\2026-12-01.md

## 安装 favicon-picker skill（仅国际版本机）
- 用户要求：在 WB 国内版技能目录找绘制图标的 skill，只复制到国际版目录，不分发。
- 定位：`C:\Users\Administrator\.workbuddy\skills\favicon-picker`（触发词「设计图标/画图标/做个图标/favicon」，多候选 SVG 并列供选后落地 favicon）。国际版原先没有。
- 操作：整体复制到 `C:\Users\Administrator\.workbuddy-ai\skills\favicon-picker`，含 SKILL.md + references/icon-candidates.md；cmp 校验两文件逐字节一致，源目录未改。未做 8 端分发（用户明确要求不分发）。
- 用它给看门狗看板 8853 画图标：出了 5 候选（守护盾牌/监控雷达/心跳脉冲/循环巡检/状态矩阵），用户选 **方案5 状态矩阵**（3×3 九宫格点，呼应监控的 9 个项目，青色 #0F6E56）。
- 落地：`C:\Users\Administrator\.openclaw-autoclaw\workspace\scripts\favicon.svg`（64×64），base64 内联注入看板脚本 PAGE 的 head（用 data URI 而非文件引用，绕开简易 HTTP handler 的 SVG MIME 问题）。重启看板 PID 8248，验证页面含 data:image/svg+xml;base64、状态 9/9。提醒用户 Ctrl+F5 强刷才显示新 favicon。

## 8844 涨停回调候选股页面加图标
- 页面源文件：`C:\Users\Administrator\lobsterai\project\选股\涨停回调候选股.htm`（93KB，深色主题盘中实时监控，由 hold_sync_server.py 的 WebHandler 静态托管 WEB_ROOT=选股/，端口 8844）。
- 用 favicon-picker 出 4 候选（涨停红烛/回调研磨/候选星标/K线机会），用户选 **方案4 K线机会**（红绿 K 线 + 上升趋势箭头，遵循 A 股红涨绿跌）。
- 落地：`选股\favicon-kline.svg`（64×64），base64 内联注入 htm 的 `<head>`；页面先备份 `.bak-20261201-favicon`。通过 HTTP 验证 200、图标存在、base64 可解码（SVG 609 字节）。提醒 Ctrl+F5 强刷。

## 8852 A股市场情绪看板加图标
- 页面源文件：`D:\AI work\workbuddy\2026-11-12-23-22-49\live.html`（Node 服务 server_8852.js 把 `/` 映射到 LIVE_PAGE=live.html）。
- 用 favicon-picker 出 4 候选（情绪温度计/情绪脉搏/红绿氛围/情绪仪表），用户选 **方案1 情绪温度计**（温度计+刻度，直译市场情绪冷热，红色 #E24B4A）。
- 落地：`favicon-thermo.svg`（64×64），base64 内联注入 live.html 的 head；先备份 `.bak-20261201-favicon`。HTTP 验证 200、图标存在、base64 可解码（SVG 527 字节）。提醒 Ctrl+F5 强刷。

## 用 A/B/C 计划分析"18 天 10 个出海站"案例（用户提供原文）
- 原文落盘 `source_case_18days_10sites.md`（T0 载体 / 作者自述 T1），引用自本地 8790 有道简报服务。
- A 计划（六顶思考帽+RACI）：并行派白帽/绿帽黄帽/黑帽三子 agent，落盘 `A_white_facts.md`（12 环节/全部数字/16 条事后归因/3 项外部核实，仅 IndexNow T0 核实成功）、`A_green_methods.md`（五件套方法论）、`A_black_risks.md`（16 项风险矩阵+替代解释）。蓝帽主 agent 汇总。
- B 计划（Cynefin+WIP+MoSCoW）：`B_suitability.md`。判据=突发需求+当天上线+数天证伪+不碰红线；WIP 单线1/跨线≤3；推荐 Pet Meme Video Maker 做 C 模拟。
- C 计划（PDCA+SMART+5W1H+风险矩阵+5Whys+A3，走 multi-agent-pdca）：调查员 `C_investigator.md` → 规划员 `C_planner_v1.md` → 红队 `C_critic.md`（17 漏洞/8 P0，判 v1 不得进 Do）→ 主 agent 修订 `C_plan_final_v2.md`（8 P0 全销项，红队复审 PASS + 2 项新矛盾已修）→ 执行员 `C_simulation.md`（纸面模拟 D0-D7、漏斗 200→1 单、净额 −$79.16 模拟值、1 单不放大、5Whys 定位阈值时间错配）。
- 总报告 `agent_plan_router_report.md`，已 present_files 打开。
- **重要边界**：C 全程纸面模拟，未注册域名/未花钱/未部署/未开店；所有模拟数字标注"模拟假设值，非真实观测"；Trends 引号规则与 Waffo 换脸禁令均标未核实，不得当事实。

## 关键结论（供后续复用）
- 该案例可复用内核：多源交叉筛选 → 硬门槛打分 → 当天上线最小可售产物 → 上线前写死止损 → 真实付款验证 → 单单不放大。
- 必须丢弃的叙事："认真不值钱/早就是一切"——被作者自身数据反证（出单的 3 个梗站全是晚进场、同行 5-9 家），且把"选词工具 bug 漏掉大词"错归因为"认真无用"。
- 三条纪律：写止损线、流量先证伪、一店一站。
- T0 核实要点：IndexNow 只推变动 URL、不支持 Google、200≠收录；GSC"已发现未抓取"是正常状态、数据需数天显现（3 天硬止损会误杀）；TikTok 服务仅供私人非商业使用。

## 用户纠正：账要按"模板是资产"算 + 报告改人话版（16:54）
- 用户明确纠正：$139 模板是终身买断、项目不限的工具资产，不是一次性烧掉的成本；把模板剥离后他实际是赚钱的（$115.84 − $30 找词 − $26 模型 = +$59.84，另留 10 站 + 终身模板 + 跑通的收款流程）。之前"未回本"的口径错了，已在人话版报告里改过来，并注明其自身工时未计入。
- 用户嫌原报告"太AI化、都是术语"，要求按人话重写，重点重新捋四件事：怎么找到项目 / 怎么落地 / 怎么快速迭代 / 跑通后怎么做矩阵；另要求四类适用项目每类举一例。
- 产出 `报告_人话版_18天出海站.md`（保留原 `agent_plan_router_report.md` 作证据链，不覆盖）。人话版明确：作者跑通后其实踩刹车转长期词，并未"验证成功后复制同类站"；10 站是边跑边试的矩阵，不是放大矩阵——区分其实际动作与我的推演。
- 四个例子：宠物梗视频站（猫狗照片做跳舞梗）、老照片修复上色站、按场景分类的 AI Agent 目录站、图片压缩到指定 KB 的长尾工具站。例子均标注为演示，搜索量需自行查证。
- 写法偏好（用户明确）：大白话、结论先行、少术语；涉及数字标属性；不把作者自述升格为事实；未核实项继续标未核实。


# 2026-12-01 工作日志（22:23 新会话）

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

## zcode（ZCode）

> 数据源：C:\Users\Administrator\.zcode\cli\db\db.sqlite

（该 Agent 当天日志中未检出此类段落）