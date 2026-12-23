---
layout: default
title: 技术点 · 2026-12-22
date: 2026-12-22 23:30:00 +0800
---

## wb-cn（WB 国内版）

> 数据源：D:\AI work\workbuddy\automation-2026-12-03-19-03-18\.workbuddy\memory\2026-12-22.md

## 2026-12-22 11:40 电动轻客筛选自动任务
- 目标文件 D:/AI work/workbuddy/2026-12-03-16-58-09/电动车轻客筛选结论.md 纯追加 11 行（174→185），备份 .bak-20261222_1140，diff 删除 0 行。
- SearXNG 两批 8 组仍语义跑偏，转 WebSearch 兜底；新达标 0（累计 3 款）、新存疑 3（DELIVAN V3、安徽瑞中领胜V100 旅居车、湖北三环 V550）、新淘汰 2（金琥 M9 内高 1642；长江6号/开瑞X7 微卡车型不符）。
- 重要收获：T0 上汽大通官网 2026 款大拿V1L 配置表 PDF 明确货厢内部尺寸 3103×1704×1675mm，此前「官方未公布内高」作废，硬伤差 25mm 维持淘汰。
- 进度备份：进度/进度_20261222_1140.md

## wb-intl（WB 国际版）

> 数据源：D:\workspace\workbuddyai\automation-2026-12-20-13-53-26\.workbuddy-ai\memory\2026-12-22.md, D:\workspace\workbuddyai\tools\.workbuddy-ai\memory\2026-12-22.md

## 12:06 C 盘清理巡检（第 18 次，自动任务）
- 无 install_busy；可用 20.88 GB，可清 3.31 GB ≥2 GB → 触发顺手清 p0p1，退出码 0。
- 删除 1935 文件 / 0.73 GB（去重核对 0.727 GB），跳过 15；可用 20.89 → 21.60 GB，净增 0.71 GB。
- 联接巡检 xfgames -> D:\GameData\xfgames 正常；P2 未动；无增长告警/异常；邮件已发。
- 报告：cdisk_reports/cdisk_clean_audit_20261222_1206.jsonl / _summary.json，日志已追加 cdisk_clean_log.md。


# 2026-12-22 工作日志

- AutoClaw 每日签到（定时任务）：国内版 +200（连签 2 天，余额 123800）；国际版 access token 过期，带 device_id 续期后领签到卡 +300（连签 2 天）。修复 `D:/AI work/workbuddy/scripts/daily_autoclaw.py`：国际版凭据行增加 device_id、运行前自动预续期（`_pre_refresh_intl`）。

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

> 数据源：C:\Users\Administrator\.dsh\sessions

（该 Agent 当天日志中未检出此类段落）