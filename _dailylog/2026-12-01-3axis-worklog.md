---
layout: default
title: 多 Agent 工作日志 · 2026-12-01
date: 2026-12-01 23:30:00 +0800
---

# 多 Agent 每日工作日志 · 2026-12-01

> 数据源：wb-cn / wb-intl / autoclaw-115 / zcode 四个 Agent 的当天日志，按 agent 分节；某 agent 当天无机器日志记录，不许编造。

## 一、WB 国内版（wb-cn）
今日无机器日志记录

## 二、WB 国际版（wb-intl）
- **输入法与自启动清理**：将「曦码·曜输入法」设为 zh-Hans-CN 默认输入法，移除讯飞输入法并关闭「商汤小浣熊」及其自启动项；按用户要求删除了 `CodingPlanProxy` 与 `PlaywrightMCP` 的 HKCU Run 自启动项。
- **Python 运行时修复与溯源**：
    - 修复了 8848/8849 雷达进程因指向损坏的 `.workbuddy` 运行时（缺失 Lib/encodings）而无法启动的问题，将其改为指向完整的 `.workbuddy-ai` 运行时。
    - 溯源结论：WorkBuddy 5.2.5 的 vendor 解压逻辑在执行 `cleaning up old extraction` 时因 EPERM 错误导致路径嵌套，造成原运行时半残。
    - 风险确认：国际版使用 Junction 链接方式，不受该解压逻辑影响，状态正常。
- **脚本与任务迁移**：完成 9 个活跃脚本（含 Radars、SideHub、Hermes 等）及 7 个计划任务（含 FundDashboard、lobsterai 相关任务）从损坏的国内版 Python 路径向国际版 Python 路径的迁移。
- **看门狗 (Watchdog) 扩容与优化**：
    - 扩容 `start_fund_dashboards.ps1` 监控范围，新增 8848、8849、8870、8844 以及 8790（有道简报）端口的守护。
    - 将 `Start8850_FundDashboard` 计划任务的重复周期由限时改为无限期（indefinite）。
    - 修复了 8790 服务及 `boot_keepalive.py` 因指向损坏环境导致的无法持久运行问题。
- **星图 (Starmap) 端口化维护**：
    - 关键决策：为实现“通过端口快速定位项目”，开发了将端口信息写入星图节点 `d` 字段的机制。
    - 生成了三个维护脚本：`scan_project_ports.py`（严格扫描端口）、`apply_port_keywords.py`（写入映射）及 `sync_ports_to_starmap_copies.py`（同步副本）。
- **生成的有用文件**：
    - `ime-config-backup-20261201.json`
    - `task-backups-20261201\`（含 XML 备份）
    - `projects.json.bak-20261201-ports`
    - 各类 `.bak-20261201` 备份文件

## 三、AutoClaw 1.15（autoclaw-115）
今日无机器日志记录

## 四、ZCode（zcode）
今日无机器日志记录

## 五、总计 / 待办
- **有日志的 Agent 数**：1
- **日志总字符数**：约 3300
- **跨 Agent 待办**：无