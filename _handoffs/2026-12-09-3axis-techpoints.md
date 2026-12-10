---
layout: default
title: 技术点 · 2026-12-09
date: 2026-12-09 23:30:00 +0800
---

## wb-cn（WB 国内版）

> 数据源：D:\AI work\workbuddy\2026-12-09-14-07-35\.workbuddy\memory\2026-12-09.md, D:\AI work\workbuddy\2026-12-09-14-46-57\.workbuddy\memory\2026-12-09.md

## 技术要点
- 本工作区 Python 用 uv 独立环境：战功表/.venv/Scripts/python.exe（已装 openpyxl）；系统独立 python 在 C:/Users/Administrator/AppData/Roaming/uv/python/cpython-3.12.15-windows-x86_64-none/python.exe
- jfif 截图本质是 PNG，工具读不了 .jfif 扩展名，复制成 .jpg/.png 即可读。
- 纯标准库 PNG 裁剪放大脚本：战功表/crop_png.py（无 PIL 时用）。

## 14:15 涨停回调严选池数量差异排查（家机 8844 vs 云端 zt.780.de5.net）
- 结论：两端严选池口径不一致，云端少三道过滤：`back_days>=2`、反弹≤10%、接近涨停不追。gap 的 +1 映射（本地{3,5,6,7} -> 云端{4,6,7,8}）是 09-22 已修过的正确映射，不是本次根因。
- 实测快照 14:11：本地 CANDS=18 / ALLPOOL=116；云端 pool.json entries=116、静态严选=22；云端多 4 只：002290 禾盛新材、603955 灵动股份（反弹>10% / 接近涨停被本地剔除），002957 科瑞技术、600498 烽火通信（back_days=1 被本地剔除）。
- 待修位置：`cf_worker/dashboard.html` 严选过滤（约313-321行）和 `cf_worker/worker.js` codes 过滤（约229-238行），需补三条同口径过滤；`publish_site.py` 字段已够，不用改。
- 详细进度：`进度/进度_20261209_1415.md`。

## wb-intl（WB 国际版）

> 数据源：D:\workspace\workbuddyai\2026-12-09-10-34-10\.workbuddy-ai\memory\2026-12-09.md

## 定时任务雷达（新项目，v1 已跑通）

- 位置：`D:\AI work\workbuddy\task_radar\`（ASCII 路径，方便 VBS 自启）
  - `radar_core.py` 数据核心：读 WB 库 → 按 rrule 展开计划时刻 → 与实际运行逐槽对账
  - `serve_8880.py` 本地服务（127.0.0.1:8880）：静态页 + `/api/days`、`/api/radar`、`/api/sources`，20s 缓存，日志在 `logs/radar.log`
  - `index.html` 页面：左侧日期（30 天健康度）+ 右侧任务汇总表，行可展开逐次明细，支持 `?date=&open=&bad=1` 深链
  - `start.bat` / `stop.bat` / `TaskRadar-AutoStart.vbs`（VBS 已纯 ASCII 化并放入 Startup）
- 数据源：`C:\Users\Administrator\.workbuddy-ai\workbuddy.db` 的 `automations` / `automation_runs` 表（只读，WAL 下 mode=ro 可用）
- 判定规则：跑通=正常、success=0=失败（会翻译 failure_code/reason_code）、超计划 90 分钟无记录=漏跑、90 分钟内=待确认、PAUSED=已暂停不计漏跑、当天零运行记录=「无记录」
- rrule 展开是自研的（无 dateutil），anchor 取 next_run_at 回退，支持 DAILY/WEEKLY/MONTHLY/HOURLY + INTERVAL/BYDAY/BYMONTHDAY/BYHOUR/BYMINUTE
- 样式参考 `D:\AI work\workbuddy\2026-11-17-01-21-22\副业综合站`（8870 副业雷达，绿色 paper 主题）
- 下一步：`radar_core.SOURCES` 里追加其他 agent 的库/配置即可接入（目前仅 WB 国际版；本机 .hermes 有 sqlite，其他 agent 多为 json 配置）

## 接入自启 + 看门狗（同日下午）

- 自启：`TaskRadar-AutoStart.vbs` 已复制到 `shell:startup`（纯 ASCII，与 SideHub-AutoStart.vbs 同套路）
- 看门狗 8853 两处配置已改（均先备份 `.bak-20261209-add8880`）：
  - `C:\Users\Administrator\.openclaw-autoclaw\workspace\scripts\watchdog_dashboard_8853.py` 的 `PROJECTS` 加 `(8880, '定时任务雷达', ...serve_8880.py, 'uv Python 3.12.15 (WB自动化对账)')`
  - `start_fund_dashboards.ps1` 的 `$dashboards` 加 8880 条目 + 头部注释 + 结尾 Log 行
- 看门狗热重载：`POST http://127.0.0.1:8853/api/start {"port":8853,"action":"restart"}`（不杀进程），现监控 17 项全绿
- 实测链路：暂停(8880) → 一键拉起 → 11 秒恢复；11:00:48 计划任务自己把 8880 拉起过一次（旧的手工进程已死，说明只有计划任务拉起的才持久）
- `serve_8880.py` 加了端口占用自检：已在监听就静默退出，避免 VBS 与看门狗同时拉起产生双实例

## 联盟战功榜（截图转表格）

- 位置：`D:\workspace\workbuddyai\2026-12-09-10-34-10\联盟战功榜\`
  - `build_merit.py` 数据源（62 行硬编码，来自 D:\HDDownload 16 张截图逐行核对）+ 生成 HTML/CSV
  - 产物：`联盟战功榜.html`（可排序/搜索）、`联盟战功榜.csv`（UTF-8 BOM，Excel 直接开）
- 关键结论：截图只有 62 人，联盟实际 138 人；贡献排名覆盖 69–138，缺号 70-74/76/78/79，1–68 完全没截到 → 战功 2,302,602 以上还有约 76 人没在截图里
- 数据规律：童话系 16 人、龍系 11 人；在线 4 人（权日日夜夜、龍丨星神阿哈、童话丨暗蝶、童话丨剑七夜）；官职仅 大都督(童话丨暗蝶)、西城太守(爱妃)
- 技术备忘：`.jfif` 不能被 ViewImage 读，改扩展名为 `.jpg` 即可；本机 uv python 无 PIL / openpyxl

## 联盟战功榜 · 合并 137 人（同日下午）

- 用户补来 `D:\HDDownload\联盟成员名单_75人.xlsx`（19 张截图去重，贡献排名 1–79），与之前 62 人（69/75/77、80–138）**排名零重叠**，合并后 137 人，仅缺贡献排名 9
- 脚本换成 `联盟战功榜\build_rank.py`（SHOT_ROWS 62 + XLSX_ROWS 75，按名称去重、按战功重排），输出同名 HTML/CSV（新增 阵营 列，截图侧无阵营数据填「—」）
- 关键数字：战功合计 449,285,005；榜首 龍丨天天 16,859,462（副盟主）；盟主 童话丨雨轩 8,859,831 排第 8；前 10 占 23.8%
- 阵营分布（仅 75 人那批有）：王 55、衡 10、诡 6、霸 4
- 两批快照时间不同（在线 13 vs 16），战功非同一时刻，已在页面标注；xlsx 原作者标注 童话丨剑ヒ / 廿日 / 米災罱 三个名字可能识别有误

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