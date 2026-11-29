---
layout: default
title: 技术点 · 2026-11-29
date: 2026-11-29 23:30:00 +0800
---

## wb-cn（WB 国内版）

> 数据源：无

（该 Agent 当天日志中未检出此类段落）

## wb-intl（WB 国际版）

> 数据源：D:\workspace\workbuddyai\2026-11-28-17-30-04\.workbuddy-ai\memory\2026-11-29.md

## 00:10 三轴日结 31 篇补发其余端核查与 WP 补齐
- 结论：Gridea/论坛(bbs1org+phpBB)/有道云/GitHub 博客源四端本来就有全部日结（step0c publish_3axis_extra.py 每日 OK，11-14~11-28 逐日核验）；唯独 slg.de5.net WordPress 从未收过日结。
- WP 补发：slg_blog_publish.py 打同款多源目录补丁（AXIS_SOURCE/PATTERN 多根 + _flat 模式扁平化 + discover_docs zip roots×patterns），--since 2026-11-14 补发项目流 16 + 技术点 15 = 31 篇（id 27521~27551），回读校验通过。备份 _bak_inkstone_20261128_2012/slg_blog_publish.py.bak_before_3axis_0010。
- 链路缺口修复：handoff_flow 此前无 WP 落点（techpoint_flow 只发 techpoint 轴）→ 新增 _run_slg_wordpress() 第 7 落点（--axis handoff，best-effort），今后项目流日结自动进 WP。selftest 通过。
- WP 站有间歇 Cloudflare 525（源站 SSL 握手失败），脚本自带重试可扛。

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