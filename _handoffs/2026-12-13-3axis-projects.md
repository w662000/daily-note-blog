---
layout: default
title: 项目流 · 2026-12-13
date: 2026-12-13 23:30:00 +0800
---

## wb-cn（WB 国内版）

> 数据源：D:\AI work\workbuddy\2026-12-13-14-12-44\.workbuddy\memory\2026-12-13.md, D:\AI work\workbuddy\2026-12-13-15-44-07\.workbuddy\memory\2026-12-13.md

## YouTube 逐字稿提取（J1T9RIANruU）
- 用 `youtube-transcript-extractor` skill 提取，中文手动字幕 606 段，视频约 19 分钟。
- 产物：`J1T9RIANruU_逐字稿.txt`（带时间戳）、`J1T9RIANruU_逐字稿_纯文本.txt`（无时间戳）。
- 环境变化（重要）：skill 文档里写的代理 `7897` 已失效（SSL 握手失败），本机当前可用代理是 **10808**（v2ray），curl `www.youtube.com` 返回 200。以后 YouTube 字幕提取直接用 10808。
- 依赖：managed Python 3.13.12 原本没装 `youtube-transcript-api`，已装 1.2.6；安装时 agent 注入的代理会 SSL 报错，需 `env -u HTTPS_PROXY -u HTTP_PROXY ...` 清掉后直连 pypi 才成功。

## 逐字稿总结 + 可复刻性分析
- 产物：`逐字稿总结与可复刻性分析.md`（含视频总结、三方法逐条分析、存疑点表格、可信度分级、落地建议）；配一张 show_widget 评级图。
- 核心结论：方法1低成本试错可复刻性最高（CB Insights 101份复盘：失败首因"没市场需求"42%）；方法2模仿对标仅作入门脚手架，波特《什么是战略》反对当长期战略；方法3让别人占便宜方向对但照搬会烧钱（CB Insights 2025：70%死于钱烧光）。
- 核实到的博主硬伤：把 CB Insights 数据说成"福布斯调查"（出处错配）；edX 数字严重过时（说500种课程，官方现5300+、2021已被2U收购）；战绩数字全为自述无第三方核实；视频后半段是新书引流广告。

## 经验领域复刻报告（第二轮，用户要"哪些领域可复刻"）
- 产物：`视频经验领域复刻报告.md`；配一张 9 类领域 × 3 条经验的适配矩阵图（show_widget HTML）。
- 核心判断：三条经验共享硬前提=边际成本≈0/交付周期短/用户能直接拍板/失败不触发牌照法律后果；本质是"流量在前生意在后"的套利。
- 领域结论：软件/SaaS/内容、知识付费/咨询最适合；消费零售/跨境电商适合模仿对标；重资产制造、药品医疗金融航空三条全不适合；AI高算力不适合免费层（免费用户烧模型成本）。
- 关键硬数据：Kickstarter 全站成功率40-43%、首次发起者仅39%、科技类约24%、漫画约68%、2024桌游80%；freemium转化B2B中位数3-5%优秀8-12%、硬付费墙35天10.7% vs freemium 2.1%；公域到高客单客户整体转化0.05-0.1%。
- 工具坑复现：WebSearch deep 模式可用；该轮未再跑脚本。

## wb-intl（WB 国际版）

> 数据源：D:\workspace\workbuddyai\automation-2026-12-02-13-55-27\.workbuddy-ai\memory\2026-12-13.md

## 2026-12-13 10:49 自启动巡检（第125次）
- autostatch_hourly_audit.py 只读巡检：PENDING=109，与 00:00 批次一致零新增；2 项 last_seen 刷新（unmanaged|8855、wd_dash_mismatch 仅看板 8855）；未自动加看门狗，HTML 报告已交付；未执行 --resolve，未改看门狗/8853看板/对账表/projects.json/star_map.json。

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

> 数据源：C:\Users\Administrator\.dsh\sessions\--D-AI~0020work-deepseekharness--\session-532e25db-34e2-407c-b45c-6ec71229f98a\session.v4.jsonl.zstd, C:\Users\Administrator\.dsh\sessions\--D-AI~0020work-deepseekharness--\a9930a34-122d-4a18-8487-6b75113187d4\session.v4.jsonl.zstd

## 📋 Agent Teams 升级版 — 逐字稿分析计划

### 团队配置（6 人）

| 角色 | 成员 | 模型 | 职责 |
|---|---|---|---|
| **Captain** | 你（我） | dots3-note-prev | 编排、汇总、不直接干活 |
| **T1a 调研** | t1a-researcher | qwen3-30b-a3b-fp8 | 第一轮深度拆解：提取全部方法、论证链、策略 |
| **T1b 调研** | t1b-researcher | nemotron-3.5-lightning | 第二轮交叉验证：核验事实、识别逻辑谬误 |
| **T2 工程** | t2-engineer | minimax-m3.1-flash | 可复刻性评估：SOP、成本、操作步骤 |
| **T3 验证** | t3-verifier | laguna-xs-2.1 | 领域映射：方法→应用领域→落地场景 |
| **T4 评审** | t4-reviewer | mistral-large-4 | 最终报告：可复刻清单 + 领域矩阵 + 行动建议 |

### DAG 依赖图

```
T1a（深度拆解） ──┐
                   ├──→ T2（可复刻性评估）→ T3（领域映射）→ T4（最终报告）
T1b（交叉验证） ──┘
```

### 各阶段产出

1. **T1a**：方法清单 + 论证链 + 案例表 + 策略表
2. **T1b**：事实核验结果 + 逻辑谬误清单 + 伦理边界评估 + 可信度评级
3. **T2**：每条方法的可复刻难度/成本/SOP/最小操作步骤 + 剥离营销话术
4. **T3**：7 大应用领域映射 + 跨领域通用模式 +「逆袭者」实操剧本 + 合规风险
5. **T4**：可复刻清单（排序+评分）+ 不建议清单 + 领域矩阵 + 行动建议

---

**审批后即可启动。** 是否批准这个方案？需要调整什么吗？
  - [用户] The user approved the staged AgentTeams plan "transcript-analysis" from the pre-run review UI.
Approval has committed; the scheduler owns dispatch of the approved team. Do not approve again, recreate the roster, or send messages merely to start assigned tasks.
Acknowledge the approval and handle any reports or user work already pending. Yield only when waiting for members is the remaining action. Their reports will wake you automatically; do not busy-poll status or keep a turn running just to wait.
On a report, inspect the result and coordinate the next necessary action. If work has since been halted, respect that state and resume only on an explicit user request.
  - [用户] <system-reminder>
Time sampled while preparing turn 2, step 1: 2026-12-13T14:33:51+08:00[Asia/Shanghai]
Browser time zone for this request: unavailable. Ask the user to clarify otherwise-unqualified dates and times.
Elapsed since the preceding model-visible message: 11m 25s.
</system-reminder>
  - [DSH] The user has approved the plan. The scheduler will no

> …本 Agent 段落已截断，完整版见博客。