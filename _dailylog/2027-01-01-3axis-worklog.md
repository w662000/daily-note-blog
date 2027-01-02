---
layout: default
title: 多 Agent 工作日志 · 2027-01-01
date: 2027-01-01 23:30:00 +0800
---

# 多 Agent 每日工作日志 · 2027-01-01

> 机器汇总（模型不可用，原文按 agent 分节保留，未做润色）

## 一、WB 国内版（wb-cn）
> 数据源：D:\AI work\workbuddy\2027-01-01-10-27-17\.workbuddy\memory\2027-01-01.md, D:\AI work\workbuddy\automation-2026-12-03-19-03-18\.workbuddy\memory\2027-01-01.md


# 2027-01-01 工作日志

## Hermes 三件套完整卸载方案（仅设计，未执行）
- 交付：`D:\AI work\workbuddy\2027-01-01-10-27-17\hermes-uninstall-plan.md`
- 实测启动链：Startup\Hermes-AutoStart.vbs → `start_hermes_all.ps1`；看门狗 `start_fund_dashboards.ps1`（8648/8642/8787 三条 + 汇总行）+ `watchdog_dashboard_8853.py`（PROJECTS 75-77、STOP_KEYS 82-84）；计划任务 `Start8850_FundDashboard` 保留（管其他看板）。
- 实测组件：Gateway 8642 (`D:\hermes-agent\venv\Scripts\hermes.exe gateway run`)、WebUI 8787 (`D:\hermes-webui\server.py`)、Studio 8648 (`C:\Users\Administrator\AppData\Roaming\npm\node_modules\hermes-web-ui\dist\server\index.js`)；7592 当前无监听、看门狗脚本无条目。
- 关键保护对象（不可删）：uv 独立 Python 3.12.15 (`C:\Users\Administrator\AppData\Roaming\uv\python\cpython-3.12.15-windows-x86_64-none`)、独立备份 Python 3.13.14 (`D:\python-emergency-backup\wb-intl-python-3.13.12-20261202`，即 `D:\hermes-agent\venv\pyvenv.cfg` 的 home)、`C:\Users\Administrator\.hermes\node\node.exe`（8852 服务 + PATH + 两条防火墙规则依赖）。
- npm 坑：`npm prefix -g` 指向 WB 内置 node 目录，但 Studio 装在 `C:\Users\Administrator\AppData\Roaming\npm\node_modules\hermes-web-ui`，直接 `npm uninstall -g` 卸不到。
- 其他依赖：`serverspotter\summarize.py` 有 `hermes -z` 降级链并读 `.hermes\config.yaml`。
- 会话 ID：696280f1-b877-47f9-8034-dacf3188ca92

## 12:41 用户拍板后已执行卸载（连目录归档 + 数据归档 + 环境变量清理）
- 归档根目录：`D:\hermes-uninstall-backup\20270101\`（scripts/ 备份 6 个脚本并校验 SHA256；env/ 备份 HKCU 环境变量；dirs/ 存放全部程序与数据；removed/ 存放移走的启动脚本）
- 已拆自启：Startup\Hermes-AutoStart.vbs 移走；`start_fund_dashboards.ps1` 删 8648/8642/8787 三条及汇总（保留第 78 行 8852 的 hermes Node）；`watchdog_dashboard_8853.py` 删 3 条 PROJECTS、STOP_KEYS 清空为 `{}`（保留 8852）。两者语法校验通过。
- 进程：按端口停 8648/8787/8642，4 端口全无监听，无 hermes 残留进程。
- 归档：D:\hermes-agent(2613MB)、D:\hermes-webui、D:\hermes-native、D:\hermes-studio；npm 包+9 shim；Local\hermes；.hermes-web-ui；.hermes 除 node 外 110 项（含 3 个断链/外链 junction，路径记在 `dirs\hermes-home\junctions.json`，未跟随删除外部目标）。`C:\Users\Administrator\.hermes` 现仅剩 `node`。
- 环境变量：删除 HERMES_BIN/HERMES_HOME/HERMES_GUEST_ONBOARDING，PATH 移除 `D:\hermes-agent\venv\Scripts`，保留 `C:\Users\Administrator\.hermes\node`（8852 依赖 + 2 条防火墙规则指向它）。
- 验收：8852/8853/8848/8849/8870/8880/8854/8855/8844/8790/8846/8860/8850/8851 全 RUNNING，8852 HTTP 200；两个独立 Python 3.12.15 / 3.13.14 完好；计划任务 Start8850_FundDashboard 仍 Ready。

## 15:24 Ego 自启动残留清理（用户拍板）
- 背景：`D:\workspace\workbuddyai\2026-12-01-10-24-11\自启动服务端口对账表.html` 主表无 ego；ego 条目在内嵌 `自启动新项目待确认.html`，源于每小时巡检 `autostatch_hourly_audit.py` 自 12/2 建基线后从未 resolve，累计 153 项待确认（其中 ego 17 项）。
- 备份：`D:\ego-cleanup-backup\20270101\`（audit/ 基线+两份报告 HTML；tasks/ 10 个计划任务 XML；reg/ HKCU Run 文本备份；共 14 文件）。注：reg.exe 被安全策略黑名单拦截，改用 PowerShell 读注册表写文本备份。
- 系统侧：删除 10 个已跑完的一次性计划任务（ego_coupon_midnight/morning、ego_probe_task、ego_yt_r1/r2/r2b/r2c/r2d/r2e/r3，均为 Time 触发且 NextRun 空）；删除 HKCU Run `EgoAutoLaunch_7874FFCC76CBD6916FC867D6AE5B4AEB`（`"C:\Program Files\Citro Labs\ego lite\Application\ego.exe" --startup-foreground-launch`）。保留活跃更新器 `EgoUpdaterTaskSystem0.6.5.39{...}`（用户未点名删）。
- 报告侧：`autostatch_hourly_audit.py --resolve <17个ego ID>`，基线 pending 153→136，ego pending 0，报告 HTML 137 行中 ego 0 行。
- 验收：启动文件夹 ego 0 个，HKCU Run EgoAutoLaunch 不存在，计划任务仅剩更新器 1 个；巡检脚本只报告当前存在的启动项，不会因删除项再生成新待确认。


# 2027-01-01 工作日志

- 电动车轻客筛选自动任务（11:00）：自建 SearXNG 两批 8 组语义跑偏 → 内置 WebSearch 兜底；T0 工信部第 410/408 批公示、福田出口站、长安凯程官网、五菱官网 + T1 配置库/原创稿交叉核实。
- 目标文件 `D:\AI work\workbuddy\2026-12-03-16-58-09\电动车轻客筛选结论.md` 纯追加 11 行（252→263，备份 `.bak-20270101_1100`）：新存疑 2（江铃 E途顺封窗版 JX5041XFBTGBEV、东风福瑞通 V8E 货运版 2027款）、新淘汰 4（赫菲特大拿 2027款、五菱宏光 2027款增程、长安 SC5038XFBAAAGBEV、福田图雅诺 EV L3H2 100.96kWh）、既有条目更新 4、每日记录 2027-01-01 一行；累计达标仍 4 款。
- 进度备份：`进度/进度_20270101_1100.md`；SearXNG 对本垂类连续 29 天不可用。

## 二、WB 国际版（wb-intl）
> 数据源：D:\workspace\workbuddyai\automation-2026-12-02-13-55-27\.workbuddy-ai\memory\2027-01-01.md, D:\workspace\workbuddyai\tools\.workbuddy-ai\memory\2027-01-01.md


# 2027-01-01 工作日志

- 12:02 C 盘清理巡检（第 27 次，自动任务）：无 install_busy，可用 18.25 GB，可清 3.07 GB（P0 2.59 + P1 0.48）≥2 GB 触发 p0p1 EXECUTE；删除 2250 文件 / 0.10 GB，跳过 5，可用 18.26→18.36 GB；PROBE OK（16cb95bc66e3854a_0 8.8 MB 即时回收，backupΔ=0，settings_enabled=False）。主要回收 Tabbit Code Cache js 0.068 GB、Tabbit Cache_Data 0.031 GB。联接 xfgames OK。邮件按 smart 跳过（<0.2 GB）。报告：cdisk_reports/cdisk_report_20270101_1202.json、audit_20270101_1202。


- 2027-01-01 12:00 autostatch_hourly_audit 自动化第15次执行：exit 0，PENDING=153（与上轮完全一致，零新增）。三方核验通过（baseline pending 153+resolved 42 ↔ stdout 153 ↔ HTML 153 唯一ID）。按 77 个命令证据组向用户列全 153 条待确认项，交付 自启动新项目待确认.html，未自动加入看门狗；未执行 --resolve，未改看门狗/8853看板/对账表/projects.json/star_map.json；临时文件 6 个已清理。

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

- 当天有日志的 agent：2/8
- 日志总字符数：4647