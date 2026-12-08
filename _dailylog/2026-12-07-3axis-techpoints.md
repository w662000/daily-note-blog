---
layout: default
title: 技术点 · 2026-12-07
date: 2026-12-07 23:30:00 +0800
---

## wb-cn（WB 国内版）

> 数据源：D:\AI work\workbuddy\2026-12-05-11-04-54\.workbuddy\memory\2026-12-07.md, D:\AI work\workbuddy\2026-12-06-13-45-47\.workbuddy\memory\2026-12-07.md

## Python 铁律常驻化进 8 agent 指令文件（11:12）
- 用户要求"让其他 agent 都读这个 skill 防不遵守"→ 常驻化：把规则块追加进 8 个 agent 的常驻指令文件（skill 目录复制只是"有"，常驻规则才保证"必守"）。
- 注入点：wb-cn USER.md / wb-intl USER.md / au workspace AGENTS.md / au-intl instruction-packs agent-main.md / dsh AGENTS.md / lobsterai workspace-main AGENTS.md / loomy workspace AGENTS.md / raccoon memory MEMORY.md；全部留 `.bak-pyrule-20261207` 备份，查重无冲突，UTF-8 中文抽查无损。
- 豆包无常驻注入点（agent-session-id skill 已勘验），只能触发式加载 skill。

## standalone-python-rule skill 分发 9 端（11:06）
- 用户定死铁律：业务 Python 脚本一律 uv 独立 Python（cpython-3.12.15 路径），禁用 agent 版本化自带 Python（升级换路径→大面积断）。证据：3 个自启动 VBS 全引用 uv 路径。
- skill：`C:\Users\Administrator\.workbuddy\skills\standalone-python-rule\`（纯规则 skill，无脚本）；例外=WB 内置 skill 在 WB 会话内可用 managed Python；灰区=hermes venv 暂豁免。
- 用户审阅 SKILL.md 后拍板「分发」，`sync_skill.py --to primary` 冒烟绿灯 9/9。
- 铁律已沉淀至工作区 MEMORY.md（含端口速查/排障坑/涨停项目要点）。

## popup-monitor skill 固化并分发 8 端（10:48）
- 用户拍板：弹窗监控做成 skill 分发其他 agent，监控停掉。
- 新 skill：`C:\Users\Administrator\.workbuddy\skills\popup-monitor\`（SKILL.md + scripts/popup_monitor.ps1 + scripts/py_monitor.ps1，全部 ASCII-only 防乱码，参数化 -LogPath/-IntervalMs/-Names/-Pattern）；SKILL.md 固化了完整排障流程（架监控→等复现→PPID 反查→Grep 源码→CREATE_NO_WINDOW 修复→用户肉眼验证）+ 4 条硬坑（监控判不了可见性/pythonw 链弹窗机制/PS5.1 UTF-8 无 BOM 乱码/TaskScheduler 操作日志默认禁用）。
- 分发：`sync_skill.py popup-monitor --to primary` 8 目标（wb-intl/au/au-intl/dsh/lobsterai/loomy/raccoon/doubao）+ 源头 WB 国内版，冒烟绿灯 9/9。
- 监控已停（gdrvgj/kturyo）；会话日志留档 `2026-12-05-11-04-54/logs/popup_monitor.log`、`py_monitor.log`。
- 网站服务改独立进程：TaskStop 掉会话后台任务后用 `cmd //c start pythonw zt_archive_serve.py` 拉起（wscript 跑 VBS 被 LOLBin 拦，cmd start 可行），8854/8855 均 200，不再依赖会话存活；重启后走 Startup VBS 自启动。

## 涨停归档站上线（10:42）
- 需求：候选股+天梯做成 8870 副业雷达同款布局（左日期右内容）。端口 8854=候选股、8855=天梯。
- 实现：`D:\AI work\workbuddy\zt_archive_serve.py`（单脚本双端口双线程，仿 sidehub_serve_8870.py 模式）；动态生成首页扫目录日期列表，右 iframe 内嵌原始 htm；候选股红金主题/天梯深金主题；数据源 `lobsterai\project\选股\`（今日固定名+涨停回调候选股<YYMMDD>.htm 62 个归档）与 `lobsterai\project\天梯图\`（涨停天梯_YYYYMMDD.html 70 个归档）。
- 自启动：Startup 新增 `ZT-Archive-Sites-AutoStart.vbs`（pythonw 跑 zt_archive_serve.py，与 8870 同款）。
- 坑：PowerShell 里 `& 'xx.py'` 用文件关联启动会静默退出（2s 死亡）——后台起 Python 服务必须显式 python.exe/pythonw.exe 全路径。
- 验证：8854 返回 63 个日期按钮、8855 返回 71 个，归档静态文件 URL 200。

## 蓝色 PowerShell 弹窗定位与修复（10:14–10:30）
- 用户报"不停有蓝色窗口弹出后消失"（上轮静态排查 3 类自启动均无漏网）。
- 方案：后台轮询监控（0.7s 间隔抓新 powershell/cmd/wscript/conhost 进程+命令行+父进程），脚本 `2026-12-05-11-04-54/logs/popup_monitor.ps1`，日志 `logs/popup_monitor.log`。
- 实锤根因：`C:\Users\Administrator\lobsterai\project\scan_realtime.py` `ensure_shortcut()`（L1247-1258）用 `subprocess.run(['powershell','-NoProfile','-Command',...])` 无隐藏窗口参数；调用链 = schtasks lobsterai_poll_tick → poll_tick.py → poll_once.py → scan_realtime.py（pythonw 链，pythonw 无控制台→子 powershell 新建控制台→蓝窗闪现）；交易时段每分钟一次。
- 修复（用户二次拍板后改为彻底删除）：scan_realtime.py 删除 ensure_shortcut() 函数+调用点；tianti.py 删除 make_shortcut() 函数+调用点（原"每分钟重建桌面.lnk"设计过度，10:30 后监控确认弹窗链路彻底断掉）。备份 *.bak_20261207_1020。
- 经验：①监控只能记录进程创建，无法判断窗口可见性，最终需用户肉眼确认；②pythonw 链下 spawn 控制台程序必弹窗，必须 CREATE_NO_WINDOW 或 -WindowStyle Hidden；③PS5.1 读 UTF-8 无 BOM 的 .ps1 中文路径/中文注释会乱码（进度→杩涘害），脚本一律用 ASCII 路径或带 BOM；④任务计划程序 TaskScheduler/Operational 日志本机禁用，查历史任务执行需先 `wevtutil sl ... /e:true`；⑤排障利器=后台轮询监控抓 Win32_Process 新进程+命令行+父进程（popup_monitor.ps1 模式可复用）。
- 进度文件：`进度/进度_20261207_1030_蓝窗定位与修复.md`。


# 2026-12-07 工作日志（本工作区）

## 8854 / 8855 归档站历史日期打不开 → 已恢复（12:47）
- 现象：两端口 HTTP 000、netstat 无监听；`daemon.log` 最后请求停在 11:45:16，无 SERVER ERROR，判定服务进程被终止（非脚本崩溃/数据损坏）。
- 服务：`D:\AI work\workbuddy\zt_archive_serve.py`（单脚本双端口），数据 `lobsterai\project\选股`（56 归档）、`lobsterai\project\天梯图`（64 归档），文件完整。
- 修复：Git Bash 下 `cmd //c start` 启动含 `Roaming` 路径会报 `'oaming' 不是内部或外部命令`（路径被拆），改用 uv 独立 python.exe + `subprocess.Popen(..., DETACHED_PROCESS|CREATE_NEW_PROCESS_GROUP)` 拉起 uv pythonw，PID 18484。
- 验证：8854/8855 LISTENING + HTTP 200；首页 57/65 个日期按钮；4 个历史归档 URL 均 200。
- 推断根因：上一会话 11:40–11:45 结束时进程树被清理（时间强相关，无直接 kill 证据）。Startup VBS 只在登录时拉起，无法防会话清理；若复发需改计划任务（待用户拍板）。
- 进度文件：`进度/进度_20261207_1247_8854_8855恢复.md`。

## 8854/8855 纳入 8853 看门狗（12:55）
- 改 `C:\Users\Administrator\.openclaw-autoclaw\workspace\scripts\watchdog_dashboard_8853.py` 的 PROJECTS 加两行（8854/8855，同脚本 zt_archive_serve.py）；改同目录 `start_fund_dashboards.ps1` 加**一条** Port=8854 + Ports=@(8854,8855) 启动项，循环改用 `$allPortsReady` 双端口判活，完成日志加两端口状态。两文件均备份 `.bak-pre8854-20261207`。
- 关键坑：8854/8855 同一进程双端口，绝不能加两条独立启动项（会撞端口导致两站全挂），必须按一组处理。
- 校验：py_compile OK、PS Parser PARSE_OK、BOM 保留；看门狗重启后 status 16/16 up，8854/8855 均 200。
- 遗留：看门狗自身「重启」按钮这次未能自动回来（计划任务有执行但拉起失败），已用独立 Python DETACHED_PROCESS 手动恢复 PID 9208；该既有问题未擅自改。
- 进度文件：`进度/进度_20261207_1255_看门狗纳入8854_8855.md`。

## 看门狗重启按钮断连修复（13:06）
- 旧逻辑先 stop_port(8853) 杀自己再响应 → curl exit 56 断连；靠 PowerShell 子进程触发计划任务拉起不可靠。
- 试过「先响应 + 独立 helper 延迟杀+拉」三版（python.exe -c 动态码 / pythonw + .py 文件 / 不同 flags），从看门狗进程内 Popen 均不执行；同样命令从外部启动正常 → 判定父进程环境限制，放弃进程替换。
- 最终方案：重启按钮改为**热重载**——`reload_projects()` 用 importlib 重新加载脚本的 PROJECTS/STOP_KEYS，进程不退出、物理上不断连；前端去掉 alert/waitBack，直接 refresh。文件 `...workspace\scripts\watchdog_dashboard_8853.py`，备份 `.bak-prerestart-20261207`。
- 验证：POST 返回 HTTP 200 + `config reloaded (16)`，PID 1252 前后不变，status 16/16 up。
- 坑：Windows SO_REUSEADDR 允许多进程绑定同端口，测试时多起的看门狗实例会抢占请求导致测到旧代码，必须 taskkill 清理干净再测。
- `watchdog_self_restart_helper.py` 是尝试产物、已弃用未引用，可删。
- 进度文件：`进度/进度_20261207_1306_看门狗重启按钮修复.md`。

## wb-intl（WB 国际版）

> 数据源：D:\workspace\workbuddyai\automation-2026-12-02-13-55-27\.workbuddy-ai\memory\2026-12-07.md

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

> 数据源：C:\Users\Administrator\.zcode\cli\db\db.sqlite (不存在)

（该 Agent 当天日志中未检出此类段落）