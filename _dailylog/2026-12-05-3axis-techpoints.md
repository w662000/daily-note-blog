---
layout: default
title: 技术点 · 2026-12-05
date: 2026-12-05 23:30:00 +0800
---

## wb-cn（WB 国内版）

> 数据源：D:\AI work\workbuddy\2026-12-05-13-06-34\.workbuddy\memory\2026-12-05.md

## 豆包蓝窗排查与方案A落地（16:00–16:55）
- 蓝色 PowerShell 闪窗元凶实锤：计划任务 `Doubao-SessionArchive`（每 15 分钟，sync.ps1 调控制台 python.exe），v3 采集器 100ms 轮询在 15:41:00.772 抓到 Visible=true。两个任务（含 -Logon）已禁用，定义备份在 `备份/bak_20261205_1624_doubao_tasks/`。
- 豆包会话直读方案（方案A）已落地并分发 9 端：
  - `agent-session-id` v3 加 doubao reader（`.sessions` 目录名即 ID，实时读）
  - `agent-session-reader` doubao 改直读 C 盘原始轨迹，D 盘归档降级 fallback
  - 新增 `find_session_by_topic.py` 主题反查（词频打分给候选，agent 语义判断）
  - sync_skill.py 分发 8 目标全 OK，冒烟 9/9 GREEN
- 关键事实：豆包界面标题本地拿不到（IndexedDB 无 title）；豆包无常驻指令注入点，尾标只能触发式；原始轨迹与归档字节级一致。
- 分发前备份：`备份/bak_20261205_1648_skill分发前/`（sync_skill.py 实际没有备份动作，注释与实现不符）。
- 进度文件：`进度/进度_20261205_1655_方案A豆包直读分发9端.md`

### 面板最近 3 轮监控 + 自动更新（20:31）
- `定时任务总览.html` 加"最近 3 轮"监控列（绿/红/灰圆点+tooltip+失败筛选+健康统计卡），数据由 `refresh_runs.py` 采集（WB 两版 automation_runs / LobsterAI lobster_scheduled_task_runs / au-intl scheduled_occurrences，全只读）。
- 已知失败规律：换 NIM 模型（12-05 14:38）前的失败是旧 auto 路由限流，之后全成功；LobsterAI 换模型后无新运行，待周一 12-07 盘中验证。
- 自动更新：refresh_runs.py 加 `--loop N` 常驻模式 + 原子写入（tmp+os.replace）+ 单实例锁（refresh_runs.lock + pid_alive，防双开实测通过）；HTML 加 meta refresh 300s；采集器用 pythonw 跑（无窗口），日志 `refresh_runs.log`。开机自启：HKCU Run 项 `TaskRadarAutoRefresh`（pythonw + --loop 10），撤销用 Remove-ItemProperty。
- 修复：JS 正则 `/` 未转义致圆点不渲染；同名任务跨平台串数据（匹配限定 data-agent 同平台内）；sync_skill.py 注释称有备份实际无，分发前手动备份 8 端旧版。
- 进度文件：`进度/进度_20261205_2031_面板自动更新.md`

## 定时任务面板加"最近 3 轮"监控（17:11–17:22）
- `定时任务总览.html` 加每行 3 圆点（绿=成/红=败/灰=无记录）+ 健康统计卡 + "最近 3 轮有失败"筛选；刷新脚本 `refresh_runs.py`（重跑即更新）。
- 数据源：WB automation_runs（毫秒）、LobsterAI lobster_scheduled_task_runs（started_at 是 ISO-UTC 字符串不是毫秒）、au-intl scheduled_occurrences。
- 踩坑：JS 正则未转义 `/` 炸全脚本（node --check 抓出）；JSON 块必须插在主 script 前；同名任务跨平台串数据 → section data-agent 限定同平台匹配。
- 换模型验证结论：WB 两版 14:38 切换后全成功；LobsterAI 换 NIM 后尚无新运行记录（最后 12-04 10:26 全 429），下交易日盘中验证；au-intl 11-30 succeeded，下次 12-07。

## wb-intl（WB 国际版）

> 数据源：无

（该 Agent 当天日志中未检出此类段落）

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