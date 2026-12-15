---
layout: default
title: 每日工作总结 · 2026-12-14
date: 2026-12-14 23:30:00 +0800
---

# 每日工作总结 · 2026-12-14

## 一、今日完成事项

- **揪出 WB 国内版断签 10 天的三层根因**：每日签到 + 喵旅行从 12-05 起连续 10 天没签到（此前已连续 65 天），今天彻底查清原因——① WB 5.x 升级后日志里登录令牌被脱敏，签到脚本的正则永远匹配不到；② 11:00 的查漏补缺兜底任务在 12-05 被软删除；③ 看门狗任务也处于暂停状态，所以 10 天里一条告警都没发过。
- **看门狗监控盲区已修复**：查明看门狗只盯着数据库里的任务运行记录，而签到从 11-26 起改由外部 Python 脚本执行、结果只写本地日志不进数据库，监控完全看不见。给 `automation_watchdog.py` 新增了对外部签到日志的检查逻辑（36 小时无成功签到即触发邮件告警），并验证两条灾变告警线都能正确抓到、告警邮件已实发。
- **尝试 CDP 取令牌方案并确认不可行**：给 WB 加 Chromium 调试参数启动会直接报错退出（WB 主入口不接受未知参数），该路线判定死亡；注册表启动项已回滚为无参数原值，避免开机起不来。
- **恢复被删的兜底任务**：把被软删除的 11:00 查漏补缺任务和暂停的看门狗任务都恢复为 ACTIVE，同时把任务里的过期自带 Python 路径全部换成 uv 独立 Python 绝对路径；数据库改前已备份。
- **12:00 自启动巡检（第 142 次）**：待处理项 109 与前批一致零新增，刷新 4 项 last_seen，未改看门狗/看板/对账表/星图。

## 二、关键决策 / 注意事项

- **「开机自启」不能承载「每日任务」**：机器不重启就不触发，每日任务必须放在 WB 内 automation 或系统计划任务里——这是断签 10 天的制度性根因之一。
- **监控必须跟着执行者走**：任务从平台内调度改成外部脚本执行时，监控必须同步改造，否则监控看着绿灯、实际早挂了。这条教训已要求蒸馏进长期记忆。
- **WB 进程识别坑**：真正的主进程是 `versions/5.13.1/` 下的 `WorkBuddy-app.exe`，`WorkBuddy.exe` 只是启动器；`taskkill /IM WorkBuddy.exe` 杀不掉主进程。识别方法：命令行里不含 `--type=` 的那个。
- **拉起桌面 GUI 应用用 `explorer.exe "<路径>"`**（等价双击），不要用 PowerShell 的 Start-Process——后者会因环境变量大小写冲突（HTTPS_PROXY vs https_proxy）直接抛异常，且启动器模式拉不起主程序。
- **令牌依赖日志是脆弱设计**：WB 一升级就废且无失效告警。后续可选路线（读进程内存 / 改 app.asar / 逆向解密 auth 文件 / 手动兜底）均未实施，待定。
- **automation_update 工具只能操作当前 agent 的任务**：跨 agent（国际版↔国内版）恢复任务必须直接改 `~/.workbuddy/workbuddy.db`。

## 三、生成的有用文件

| 文件/目录 | 路径 | 用途 |
|---|---|---|
| wb_cdp.py | D:\AI work\workbuddy\scripts\wb_cdp.py | 零依赖 CDP 客户端，可自检能否取到 JWT |
| wb_restart_and_signin.py | D:\AI work\workbuddy\scripts\wb_restart_and_signin.py | 一键「杀 WB→带参数启动→等 CDP→补签」（CDP 路线已判死，脚本留存备查） |
| automation_watchdog.py（改） | D:\AI work\workbuddy\scripts\automation_watchdog.py | 新增外部签到监控 check_external_signin()，原版备份 .bak-20261214 |
| daily_combo.py（改） | 签到脚本 | extract_token_and_uid() 改为 CDP 优先、日志兜底 |
| run-key-backup-20261214.txt | C:\Users\Administrator\.workbuddy\run-key-backup-20261214.txt | 注册表 Run 项原值备份 |
| workbuddy.db.bak-20261214-1130 | 数据库备份 | 改 automation 表前的完整备份 |

## 四、待办 / 风险

- [ ] 重启 WB 验证（若仍走 CDP 路线）能否从 renderer 取到 JWT——当前方案 A 已判死，需从四条备选路线中拍板：读进程内存 / 改 app.asar / 逆向 auth 文件 / 手动兜底。
- [ ] 验证 WB 重启后 11:00 兜底任务与看门狗确实回到调度队列（next_run 已设 12-15 11:00）。
- [ ] 确认 WB 是否会重写注册表 Run 项（若被覆盖，参数会丢）。
- [ ] 断签 10 天期间的签到积分/奖励损失未回补，补签是否补积分待观察。
- [ ] 僵尸 ACTIVE 任务（积分签到、喵旅行，runs=0 且 next_run_at 卡死在 2026-08-05）尚未清理，容易误导排查。

---
> 本总结由 10:00 离线兜底任务基于 12-14 三轴稿（wb-intl memory 日志）重建，原分节格式已备份为 `2026-12-14_每日工作总结.md.bak_agentformat_20261215`。
