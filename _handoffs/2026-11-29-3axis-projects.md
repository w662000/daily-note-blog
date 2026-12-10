---
layout: default
title: 项目流 · 2026-11-29
date: 2026-11-29 23:30:00 +0800
---

## wb-cn（WB 国内版）

> 数据源：无

（该 Agent 当天日志中未检出此类段落）

## wb-intl（WB 国际版）

> 数据源：D:\workspace\workbuddyai\2026-11-28-17-30-04\.workbuddy-ai\memory\2026-11-29.md, D:\workspace\workbuddyai\2026-11-29-19-18-27\.workbuddy-ai\memory\2026-11-29.md

## 00:50 三轴扫描器全面盘点 + 项目流生成器对齐项目星图(8 平台)
- 盘点结论:inkstone_publish/slg_blog_publish(已修)、upload_youdao(剥日期前缀后判前缀,现有命名全覆盖,3axis 有意排除由 step0c 发)、handoff_flow 收件箱→gen_blog 落 `{date}-handoff-{slug}.md` 与 WP/Inkstone 模式匹配,链路闭合,无漏。
- 对齐:星图 8 平台 > 生成器 4 agent,以星图为标准。multi_agent_sources.py 升级:新增 au-intl(APPDATA/AutoClaw-oversea-official/accounts,深层 glob `*/projects/*/{*/*/}memory/{date}.md`,注意 projects 下有两层)、lobsterai(~/lobsterai/project/memory)、loomy/raccoon(无逐日日志,如实显示无记录);merged_for_llm 预算只在有日志 agent 间分配(8000 cap)。
- 实测:11-16 au-intl 3452 字符、10-07 lobsterai 627 字符均扫到;publish_3axis_extra --dry 8 平台契约 OK。generate_daily_summary 走 mas.collect 自动贯通。备份:multi_agent_sources.py.bak_20261129_0040_4agents / publish_3axis_extra.py.bak_20261129_0045。


# 2026-11-29 工作日志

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