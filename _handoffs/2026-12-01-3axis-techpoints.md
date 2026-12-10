---
layout: default
title: 技术点 · 2026-12-01
date: 2026-12-01 23:30:00 +0800
---

## wb-cn（WB 国内版）

> 数据源：无

（该 Agent 当天日志中未检出此类段落）

## wb-intl（WB 国际版）

> 数据源：D:\workspace\workbuddyai\2026-12-01-10-24-11\.workbuddy-ai\memory\2026-12-01.md, D:\workspace\workbuddyai\2026-12-01-15-43-29\.workbuddy-ai\memory\2026-12-01.md

## 输入法切换与讯飞关闭
- 将「曦码·曜输入法」（TIP `{5C1E4D8A-F3B2-4A7E-9CD1-2A3B4C5D6E7F}`）设为 zh-Hans-CN 默认输入法；微软拼音保留为第二顺位。
- 从用户输入法列表中移除讯飞输入法（TIP `{B722B5D7-0C4C-4933-A7B9-DF8C91F2C643}`）。
- 删除 HKCU Run 中的 `iFlyInput` 自启动项。
- 用户确认后，关闭「商汤小浣熊」并删除其 HKCU Run 自启动项 `electron.app.商汤小浣熊`（它会反复拉起 iFlyInput.exe）。
- 备份文件：`D:\workspace\workbuddyai\2026-12-01-10-24-11\ime-config-backup-20261201.json`。
- 遗留：iFlyInput.exe 被已加载 TSF 的现存进程反复拉起；需注销/重启 Windows 才能彻底消失，重启后因自启动与输入法列表已清理，预期不再回来。

## 修复 8848/8849 雷达进程
- 根因：三个启动器都指向 `C:\Users\Administrator\.workbuddy\binaries\python\versions\3.13.12\pythonw.exe`，该运行时缺失 Lib/encodings，进程起来即死；改为 `.workbuddy-ai` 下完整运行时。
- 已改文件（均先备份 `.bak-20261201`）：
  - `C:\Users\Administrator\.openclaw-autoclaw\workspace\scripts\start_radars.bat`
  - `D:\AI work\workbuddy\model-speed-radar\start.bat`
  - `D:\AI work\workbuddy\model-rate-limit-radar\start.bat`
- 当前 8848 PID 8360、8849 PID 3076 均 LISTENING，HTTP 200；由后台持有任务 WrqIlm 保持（会话内有效），下次登录由 Startup 的 Radars-AutoStart.vbs 按修好的路径拉起。

## `.workbuddy` Python 运行时被破坏的溯源
- 结论：不是人工删除，是 WorkBuddy 5.2.5 自带 vendor 解压逻辑在 2026-12-01 10:39:59 搞坏的。
- 证据：`C:\Users\Administrator\.workbuddy\logs\vendor-extract.log`：11-30 10:24 与 12-01 10:14 均为 "python: already extracted"；12-01 10:39:58.441 `AppStartup.log` 有一次 CLI 启动；10:39:59.077 "python: cleaning up old extraction..."，10:39:59.087 WARN `rmSync failed (non-fatal): EPERM ... DLLs\libcrypto-3-x64.dll`，随后 "extracting python.zip (45.60 MB)"。
- 后果：根目录 `3.13.12\` 的 Lib 等被删，DLL 因占用删不掉；zip 顶层是 `python/`，新完整运行时被解压到嵌套 `3.13.12\python\`，根目录只剩 python.exe/DLLs 无 Lib → 根目录 python.exe 报 "Failed to import encodings module"。10:42:57 ensureAll 见 `.extracted` 标记又判 "already extracted"，坏状态固化。
- 嵌套 `3.13.12\python\python.exe` 实测可用；启动器已改指向独立的 `.workbuddy-ai` 运行时规避。
- 源码证据（WorkBuddy 5.2.5 `D:\Program Files\WorkBuddy\resources\app.asar`）：`VendorExtractor.ensureOne()` 对 `managed=true` 资产硬编码 `extractDir = os.homedir()/.workbuddy/binaries/<name>/versions/<version>`；`needsExtraction()` 为真时 `fs.rmSync(extractDir,{recursive:true,force:true})`，EPERM 被 catch 成 non-fatal 继续；解压后 `stripSingleTopLevelDir()` 要求目录内只剩单个顶层目录，否则跳过。python.zip 顶层是 `python/`，残留 DLL 导致 entries>1 → 跳过扁平化，完整运行时落在嵌套 `python/`，根目录半残。python 资产配置 `managed:true, verifyPath:"python.exe"`。

## 全自启动项目迁移到国际版 Python
- 审计范围：HKCU/HKLM Run+RunOnce、Startup 文件夹（含 .lnk 解析）、209 个计划任务、服务。服务无 Python 依赖。
- 国内版 Python 分两种：`versions\3.13.12\python(w).exe`（已半残）和 `envs\default\Scripts\pythonw.exe`（pyvenv.cfg home 指向半残 base，实测同样报 encodings 错误）。相关脚本经检查全部只用标准库，直接改用国际版 base pythonw 即可，无需复制国内版 env 的 511MB site-packages。
- 已改 9 个活跃脚本（均留 `.bak-20261201`）：Radars 三启动器（先前已改）+ Startup 的 `SideHub-AutoStart.vbs`、`WB-DailyCombo-AutoStart.vbs` + `start_hermes_all.ps1`、`start_zt_boards.ps1`、`start_fund_dashboards.ps1`、`start-proxy-hidden.vbs`。
- 已改 7 个计划任务（XML 备份在 `task-backups-20261201\`）：FundDashboard_8850/8851、lobsterai_cloud_daily、lobsterai_holdsrv_logon、WB_publish_train_2315/retry_1020、YoudaoBrief-AutoStart。
- 复核：活跃启动项与计划任务中 `.workbuddy\binaries\python` 残留 0；py_compile 14 个脚本通过；3 个 ps1 解析 0 错误。改动在下次登录/任务触发时生效，未强行重启现有任务。

## 自启动项取舍
- 按用户要求删除 HKCU Run 的 `CodingPlanProxy`（原指向 `start-proxy-hidden.vbs`，AtomGit CodingPlan 本地代理 :18999）；项目目录与脚本文件未删。删除前值已记入本日志，端口 18999 当时无监听。
- PlaywrightMCP（8931）：国际版 `mcp.json` 未引用，端口只有 LISTEN 无 established 客户端；国内版 `.mcp.json` 走 1241 聚合代理（由 WB国内版自身进程托管），无直接证据依赖 8931。结论：对国际版非必需；已按用户要求删除 HKCU Run `PlaywrightMCP` 并停掉 2 个 node 进程（8931 已无监听），VBS/CMD 文件保留可回滚。
- FundDashboard 三层重复：① Startup `Dashboards-AutoStart.vbs` → ps1；② 任务 `Start8850_FundDashboard`（开机 + 每 5 分钟重复 1 天）→ 同一个 ps1，幂等查端口，实际是看门狗（LastRun 13:26 result=0，日志连续"已在运行，跳过启动"）；③ 任务 `FundDashboard_8850/8851` 开机直接跑 app.py、不查端口，LastRun 10:41 result=1（当时还是坏掉的国内版 python）。
- 已按用户要求禁用第 ③ 层：`FundDashboard_8850`、`FundDashboard_8851` 均由 Ready 改为 Disabled（未删除，XML 备份在 `task-backups-20261201\`）；保留 ② 看门狗（Ready）+ ① 启动文件夹快捷方式。禁用后 8850/8851/8852 三个端口仍正常 LISTENING。

## 看门狗扩容 + 8870 恢复
- 修改 `C:\Users\Administrator\.openclaw-autoclaw\workspace\scripts\start_fund_dashboards.ps1`（备份 `.bak-20261201-watchdog`）：`$dashboards` 增加 8848（speed_daemon.py）、8849（ratelimit_daemon.py）、8870（sidehub_serve_8870.py），均用国际版 pythonw；日志改为按端口命名 `daemon_$port.log` / `daemon_$port.err.log`，避免覆盖雷达原有 daemon.log。
- 8870 挂掉根因：它不是 WorkBuddy/Windows 定时任务，只有 Startup 的 `SideHub-AutoStart.vbs`；今早自启时该 VBS 还指向坏掉的国内版 Python（13:00 才改成国际版，未重跑）。
- 手动跑一次看门狗后 8848/8849/8850/8851/8852/8870 全部 LISTENING，8870 HTTP 200（PID 16004）。
- 注意：看门狗的重启重复是 Boot + 每 5 分钟、持续 P1D，24 小时后不再巡检，直到下次开机。若要 7×24 常驻监控需再改任务重复设置（未擅自改）。

## 看门狗 indefinite + 8844 接入
- 按用户要求把 `Start8850_FundDashboard` 的 Boot 触发器重复周期从 `PT5M/P1D` 改为 `PT5M` 且 Duration 为空（indefinite），StopAtDurationEnd=false；任务仍 Ready。备份 XML：`task-backups-20261201\Start8850_FundDashboard-before-indefinite.xml`。
- 看门狗脚本再次备份 `.bak-20261201-watchdog2`，新增 8844 条目：AppDir=`C:\Users\Administrator\lobsterai\project`，Exe=国际版 pythonw，Arg=`hold_sync_server.py`（单进程同时提供 8765 API + 8844 静态页）。
- 发现 `boot_keepalive.py`（任务 `lobsterai_holdsrv_logon` 调用）内部 PYW 仍指向坏掉的国内版 Python，已改为国际版并备份 `.bak-20261201`。
- 8844 首次由工具会话内直接运行 ps1 启动后随会话退出而死；改为 `Start-ScheduledTask -TaskName Start8850_FundDashboard` 在任务调度上下文中拉起，持久存活。最终 8844/8765/8848/8849/8850/8851/8852/8870 全部 LISTENING，8844 与 8765/api/hold 均 HTTP 200。

## 8790 有道收藏简报接入看门狗
- 用户提示 8790 是「有道云笔记收藏笔记本地版」。星图用数字 8790 查不到（关键词只匹配节点名/描述/路径/平台），改用「有道」命中 4 个项目，其中 p122 `ZCode 有道简报 youdao-brief` 路径 `D:\workspace\zcode\youdao-brief` 即 8790 服务。教训：星图查项目用业务名而非端口数字。
- 服务结构：`server.py`（ThreadingHTTPServer，8790，纯标准库 + 本地 store/ydn/classify）+ 后台每 60 分钟刷新有道收藏笔记；数据源 `D:\Program Files\youdaonote-cli\youdaonote.exe`。
- 挂掉根因：项目里两个手动/备选启动器 `start_server.cmd`、`YoudaoBrief-AutoStart.vbs` 仍指向坏掉的国内版 `envs\default\Scripts\pythonw.exe`；计划任务 `YoudaoBrief-AutoStart` 虽已在之前迁移到国际版，但 12-01 10:42 那次触发 result=1（登录触发 + IgnoreNew，进程已退出），无进程守着。
- 已改：`start_server.cmd`、`YoudaoBrief-AutoStart.vbs` 的 Python 路径改为国际版 pythonw（备份 `.bak-20261201`）；看门狗 `start_fund_dashboards.ps1` 备份 `.bak-20261201-watchdog3` 后新增 8790 条目（国际版 pythonw + server.py），更新头部注释与汇总日志。py_compile 5 个脚本通过，ps1 解析 0 错误。
- 通过 `Start-ScheduledTask -TaskName Start8850_FundDashboard` 拉起；8790 PID 1344 LISTENING、HTTP 200（LEN 20663），命令行确认是 `.workbuddy-ai` 国际版 pythonw。看门狗日志 14:21:11 记录 `[8790] 守护就绪`，汇总行 9 端口全 RUNNING。
- 最终端口状态：8844/8765/8848/8849/8850/8851/8852/8870/8790 全部 LISTENING。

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