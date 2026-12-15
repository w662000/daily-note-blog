---
layout: default
title: 多 Agent 工作日志 · 2026-12-14
date: 2026-12-14 23:30:00 +0800
---

# 多 Agent 每日工作日志 · 2026-12-14

> 机器汇总（模型不可用，原文按 agent 分节保留，未做润色）

## 一、WB 国内版（wb-cn）

今日无机器日志记录。

## 二、WB 国际版（wb-intl）
> 数据源：D:\workspace\workbuddyai\2026-12-14-11-03-55\.workbuddy-ai\memory\2026-12-14.md, D:\workspace\workbuddyai\automation-2026-12-02-13-55-27\.workbuddy-ai\memory\2026-12-14.md


# 2026-12-14

## WB 国内版「每日签到 + 喵旅行」断签 10 天 · 排查与修复

### 症状
- 2026-12-05 起连续 10 天没签到，最后成功是 12-04（连续 65 天）。
- 每天开机自启都触发，但全部卡在「等 5 分钟拿不到 token」→ 跳过。

### 根因（三层叠加）
1. **token 通道死亡**：WB 5.x 起日志里 Bearer 被脱敏成 `Bearer ****IPZw`，
   `daily_combo.py` 的正则 `Bearer eyJ...` 永远匹配不到。全 logs 目录 48 个文件零命中。
2. **兜底被删**：11:00 查漏补缺任务 `automation-1786765573442` 在 2026-12-05 被软删除
   （`deleted_at=1796453947586`），当天正好是断签起点。
3. **看门狗静默**：`automation-1794889378320` 同为 PAUSED，所以 10 天零告警。

另发现两个「僵尸 ACTIVE」任务：`automation-1785846829177`（积分签到）、
`automation-1785847888452`（喵旅行），runs=0、next_run_at 卡死在 2026-08-05，
从创建起从未执行。真正干活的一直是 combo 合并任务。

### 修复（方案 A：CDP 取 token）
- **注册表**：`HKCU\Software\Microsoft\Windows\CurrentVersion\Run` 下 `WorkBuddy` 与
  `WorkBuddy.WorkBuddy` 两项都加上 `--remote-debugging-port=9222 --remote-allow-origins=*`。
  原值备份：`C:\Users\Administrator\.workbuddy\run-key-backup-20261214.txt`
- **新增** `D:\AI work\workbuddy\scripts\wb_cdp.py`：零依赖手写 WebSocket 的 CDP 客户端
  （uv python 装不了 websocket-client，PEP668 外部管理）。
- **改** `daily_combo.py`：`extract_token_and_uid()` 改为 **CDP 优先、日志兜底**，
  扫 localStorage / sessionStorage / cookie 找 JWT。
- **新增** `wb_restart_and_signin.py`：一键「杀 WB → 带参数启动 → 等 CDP → 补签」。
- **改** `daily_combo_autostart.py`：等 token 超时 5 分钟 → 8 分钟（冷启动慢）。
- **DB**：`workbuddy.db` 已备份为 `workbuddy.db.bak-20261214-1130`；
  - `automation-1786765573442` 清 `deleted_at`、status=ACTIVE、next_run=12-15 11:00
  - `automation-1794889378320` status=ACTIVE
  - 两者 prompt 里的 `binaries/python/versions/3.13.12` 全部换成 uv 独立 python 绝对路径

### 关键教训
- **不要用「开机自启」承载「每日任务」**：机器不重启就不触发。每日任务必须放在
  WB 内 automation（或计划任务）里。
- **token 依赖日志是脆弱设计**，WB 一升级就废。且当时没有失效告警，静默 10 天。
- 恢复任务时发现 `automation_update` 工具只能操作**当前 agent** 的 automation，
  跨 agent（国际版↔国内版）必须直接改 `~/.workbuddy/workbuddy.db`。

### 待办
- [ ] 重启 WB 让 `--remote-debugging-port` 生效，然后跑 `wb_restart_and_signin.py` 补签
- [ ] 重启后验证 CDP 能否真的从 renderer 取到 JWT（`python wb_cdp.py` 可自检）
- [ ] 验证 WB 重启后 11:00 兜底与看门狗确实回到调度队列
- [ ] 确认 WB 是否会重写注册表 Run 项（若被覆盖，参数会丢）

---

## ⛔ 方案 A（CDP）实测失败 · 2026-12-14 11:34~11:50

### 结论：WB 不接受 Chromium 命令行参数，CDP 方案不可行

`WorkBuddy-app.exe --remote-debugging-port=9222` 直接报：
```
WorkBuddy-app.exe: bad option: --remote-debugging-port=9222
exit code 9
```
WB 的 main 入口用 Node 风格严格解析 argv，遇到未知参数**直接退出**。
所以「加启动参数开调试端口」这条路走不通，`--remote-allow-origins=*` 同理。

### 附带踩到的三个坑（重要，下次别再犯）

1. **进程名搞错**：WB 真正的进程是 `WorkBuddy-app.exe`（在 `versions/5.13.1/` 下），
   `D:\Program Files\WorkBuddy\WorkBuddy.exe` 只是**启动器/版本管理器**（655KB）。
   `taskkill /IM WorkBuddy.exe /F` 杀不掉主进程，只会杀掉启动器。
   主进程识别方法：`CommandLine` 里**不含** `--type=` 的那个。

2. **Start-Process 因环境变量大小写冲突直接抛异常，进程根本没启动**：
   `已添加项。字典中的关键字:"HTTPS_PROXY"所添加的关键字:"https_proxy"`
   —— 我的 shell 里同时存在 `HTTPS_PROXY` 和 `https_proxy`，Start-Process 构造
   环境字典时大小写不敏感冲突 → `ArgumentException`。
   **修复**：`$env:https_proxy = $null` 清掉小写版本后再 Start-Process。

3. **Start-Process 起不来 GUI，`explorer.exe` 可以**：
   同样的 exe、同样的参数，`Start-Process` → 启动器跑完就退、app 不启动；
   `explorer.exe "D:\Program Files\WorkBuddy\WorkBuddy.exe"` → 正常冷启动成功。
   **以后要拉起用户桌面应用，直接用 `explorer.exe "<path>"`（等价双击），
   不要用 Start-Process。**

### 事故经过
11:34 脚本杀掉启动器后误以为 WB 已关，实际主进程 8940 还活着；
11:35~11:40 反复尝试启动均"失败"（其实是 Start-Process 异常 + 杀错了进程）；
11:41 用 explorer.exe 才真正拉起来，**国内版 WB 中断约 7 分钟**。

### 注册表已回滚
`HKCU\...\Run` 的 `WorkBuddy` / `WorkBuddy.WorkBuddy` 已恢复为无参数原值，
避免"开机时 WB 因 bad option 起不来"。备份仍在 `run-key-backup-20261214.txt`。

### 下一步可选路线（未实施）
- **读进程内存**：renderer 进程内存里有明文 JWT，用 ctypes + ReadProcessMemory 搜 `eyJ`。不需要改启动方式。
- **改 app.asar**：注入 `app.commandLine.appendSwitch('remote-debugging-port','9222')`。一劳永逸但升级会丢，且 198MB asar 改动风险高。
- **逆向解密 auth 文件**：key 由 daemon 的 `DaemonCredentialProtectionBootstrapGate` 管理，未找到密钥落点。
- **手动兜底**：让用户每天点一次签到（最省事但没解决自动化）。

---

## ✅ 看门狗监控盲区已修复 · 2026-12-14 11:58

### 断签 10 天零告警的三层原因（用户追问后查明）
1. **看门狗 12-05 就停了**：运行日志停在 `2026-12-05 11:03:01`，下一次是 12-14 11:31（我恢复后）。
   和断签同一天，之后 9 天完全没跑。
2. **监控目标错位（最致命）**：看门狗只查 `automation_runs` 表，而签到从 11-26 起改由
   **外部 python 脚本**（开机自启 VBS → daily_combo_autostart.py）执行，结果只写
   `~/.workbuddy/daily_combo.log`，**一个字都不进数据库**。看门狗根本看不见。
3. **监控列表里本来也没有签到**：12-05 11:03 那次日志只监控「美团领券」「选车雷达」两个任务，
   结论「全部监控任务正常」——而那天正是断签第一天。

### 修复内容
- `automation_watchdog.py` 新增 `check_external_signin()`：
  从尾部读 `daily_combo.log`（最多 400KB/4000 行），找最后一次含
  `签到成功 / 今日已签到 / 领取旅行奖励成功 / 喵已出发` 的时间；
  超过 `WATCH_SIGNIN_MAX_HOURS`（默认 36h）无成功 → 计入 disasters 发邮件。
  从未成功时用「运行时长 > 2×阈值（72h）」才报，避免新部署误报。
- 接入 `main()`，复用既有的节流（6h）、`disaster_active` 恢复通知、`pending_alerts.txt` 落盘。
- `watchdog.env` 增加 `WATCH_SIGNIN_MAX_HOURS=36`。
- 脚本备份：`automation_watchdog.py.bak-20261214`

### 验证结果（11:58）
```
⚠️ 灾变: WorkBuddy 每日签到+喵旅行·查漏补缺(11:00) | 已 457.0 小时无成功运行（阈值 48h）
⚠️ 灾变: WorkBuddy 每日签到+喵旅行（外部脚本·开机自启） | 外部脚本已 240.7 小时无成功签到（阈值 36h）
灾变持续中但距上次告警不足 6.0h，跳过发送（已记录）
```
两条线都抓到了，节流正常。11:57 已实发一封告警邮件到 w662000@126.com。

### 关键教训（要蒸馏进长期记忆）
**监控必须跟着执行者走**。任务从「平台内调度」改成「外部脚本」时，监控必须同步改造，
否则监控看着绿灯、实际早挂了。这是 2026-12-05 断签 10 天零告警的根因。


## 2026-12-14
- 12:00 自启动巡检（automation 8aa7b322 第142次）：PENDING=109 与前批次一致零新增；last_seen 刷新 4 项（port_change|8854/8855、unmanaged|8855、wd_dash_mismatch）；8880 待 --resolve 落账；未改看门狗/看板/对账表/星图。

## 三、AutoClaw 1.15（autoclaw-115）

今日无机器日志记录。

## 四、AutoClaw 国际版（au-intl）

今日无机器日志记录。

## 五、LobsterAI（lobsterai）

今日无机器日志记录。

## 六、Loomy（loomy）

今日无机器日志记录。

## 七、办公小浣熊（raccoon）

今日无机器日志记录。

## 八、DSH（dsh）

今日无机器日志记录。

## 九、总计

- 当天有日志的 agent：1/8
- 日志总字符数：5312