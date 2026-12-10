---
layout: default
title: 技术点 · 2026-11-30
date: 2026-11-30 23:30:00 +0800
---

## wb-cn（WB 国内版）

> 数据源：无

（该 Agent 当天日志中未检出此类段落）

## wb-intl（WB 国际版）

> 数据源：D:\workspace\workbuddyai\2026-11-29-20-16-02\.workbuddy-ai\memory\2026-11-30.md, D:\workspace\workbuddyai\2026-11-30-16-21-42\.workbuddy-ai\memory\2026-11-30.md

## 01:15 FlyTV 切换到精简版订阅（6个直链可播站点）
- 用户确认把当前102站点配置换成 D://HDDownload//flytv_playable_sites.json（6个直链站点）。
- 按红线先备份并 cmp 逐字节校验通过：configs.json.bak_20261130_0112（183B）、flytv_good_sites.json.bak_20261130_0112（32302B）。
- 切换方式：FlyTV 自身接口 GET /api/config/select?url=D:/HDDownload/flytv_playable_sites.json，运行中的引擎立即重载，无需重启；返回 siteCount=6、active=true。接口会把新配置插到列表首位并保留旧配置（旧102站点配置仍在列表里，可随时切回）。
- 已验证 /api/sites 恰好6个：采集之王、csp_xml_无尽、drpy_js_网易公版影像、drpy_js_哔哩影视、drpy_js_酷6网、drpy_js_网易公版影像_2。
- configs.json 落盘首项 id=5 指向精简版，已把空 name 补成「实测直链可播(6个)」便于界面辨认。
- 回滚：调 /api/config/select?url=D:/HDDownload/flytv_good_sites.json 即可切回102站点；或用 .bak_20261130_0112 文件恢复。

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