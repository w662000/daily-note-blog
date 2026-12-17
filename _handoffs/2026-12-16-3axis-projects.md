---
layout: default
title: 项目流 · 2026-12-16
date: 2026-12-16 23:30:00 +0800
---

## wb-cn（WB 国内版）

> 数据源：D:\AI work\workbuddy\2026-12-15-20-12-53\.workbuddy\memory\2026-12-16.md

## 10:45 复盘 loomy 的两版打分（国际版 89 / 国内版 69）
- loomy 评价：差距集中在自主闭环（3 vs 10）和交付成色（4 vs 9，debug 包不能覆盖安装）。
- 我独立核实 debug 签名问题：GitHub Actions 每次全新 runner、无固 debug.keystore → AGP 随机生成 → 签名不同 → Android 拒绝覆盖安装。T1（OpenWhispr commit 49642fa、prompt-float、stow、onestar、kyocera-pomodoro 多源一致），未找到 Google 官方直述，不标 T0。
- 我认：① 第一轮把 push 丢回用户（态度）② debug 包（知识盲区，比偷懒更该补）③ 产物只验 PK 头没验 badging/签名/对齐 ④ 纯网址壳用 Capacitor 是杀鸡用牛刀（4MB vs 38KB）。
- 我保留意见：loomy 第9步给 9 分称流水线是"可持续资产"——产出的包不能覆盖安装，资产价值打折，修好签名前不该满分。
- 体会的元问题：遇事先套成熟框架而非想最小所需；执行串行等而非并行重叠。
- 复盘文件：`进度/进度_20261216_1045_复盘loomy打分.md`。待用户拍板是否修正式签名。

## 14:22 新任务：Buddy Note APK（五源标签 + 免登录）
- 需求：APK 名 Buddy Note，顶部「Buddy Note v1.0.0」，横向滑标签 Gridea/SLG WP/Inkstone/bbs1org/phpBB，点击 WebView 加载对应网址；SLG WP 和 Inkstone 要免登录（默认管理账号）。
- 五网址（一手）：Gridea=https://towertop.kdns.fr/ ，SLG WP=https://slg.de5.net/ ，Inkstone=https://blog.780.de5.net/ ，bbs1org=https://w662002.my-place.us/ ，phpBB=https://w662002.my-place.us/AIblog/。
- 凭据一手路径：SLG WP=`D:/workspace/autoclaw_zai/wp-kb/config.json`（wzatp2022 + app_password，仅 REST API 有效）；Inkstone=`D:/workspace/workbuddyai/2026-11-28-17-30-04/inkstone_owner_credentials.json`（inkstone/williamstone）。
- 实测登录机制：Inkstone `POST /api/auth/login` + header `X-Inkstone-Client: 1` → 200 + `__Host-inkstone_session` cookie（90天）→ 可免登录。SLG WP 开 Force Login，应用密码 `-u` 访问前台仍 302、POST wp-login 失败（只有 test cookie），REST API 却 200 → **应用密码进不了前台，需真实后台密码**。本地+历史会话都搜过，无真实密码。
- 工具链现成：国际版 `D:/workspace/workbuddyai/2026-12-15-20-14-14/android-build/toolchain`（无需重下 568MB）。
- 状态：待用户定 SLG 方案（给真实密码 / 应用密码做内置阅读页 / 保持手动登录），其余四端无阻塞。
- 用户选 SLG 方案：用应用密码做内置阅读页（不给真实密码）。
- 完成：`buddy-note-apk/dist/BuddyNote-v1.0.0.apk`（46KB，正式签名 v2+v3，非 debuggable，自绘便签图标）。
  - MainActivity：顶部标题 + 横向五标签 + WebView；Inkstone 后台 POST 登录注入 `__Host-inkstone_session` cookie 免登录；SLG 用应用密码 + 浏览器 UA 调 REST 渲染内置阅读页。
  - 关键坑：SLG 的 `/wp-json/wp/v2/posts` **必须带浏览器 UA** 否则 WAF 401（发布脚本一直带 UA 所以正常）；应用密码 users/me 200 但前台/wp-login 进不去。
  - 用 NetCheck.java（同 App 的 HttpURLConnection 栈）实测两条链路均 200，非仅 curl。
  - 工具链复用国际版 568MB 目录（绝对路径，junction 没建成）；凭据明文内置 APK（README 已警示勿外发）；未真机实测。
- 进度文件：`进度/进度_20261216_1422_BuddyNote APK.md`（完成）。

## 16:03 Buddy Note v1.0.1 重新生成
- 应用户要求升版到 1.0.1：versionCode 2→3、versionName 1.0.0→1.0.1、顶部可见标题改 "Buddy Note v1.0.1"、build.sh VERSION_NAME、README 全部同步。
- 用户诉求只有"1.0.1版"，我按一致性把可见标题也升了（否则界面 1.0.0 却叫 1.0.1 会矛盾）。
- 构建+验证通过：dex 仅含 "Buddy Note v1.0.1"（无 1.0.0），content 布局 (IIF) 首参 iconst_m1(-1=MATCH_PARENT)，v2/v3 签名有效。
- 产物：dist/BuddyNote-v1.0.1.apk（46,294 字节，2026-12-16 16:03）。旧 v1.0.0 包保留可回退。

## wb-intl（WB 国际版）

> 数据源：D:\workspace\workbuddyai\2026-12-15-20-14-14\.workbuddy-ai\memory\2026-12-16.md, D:\workspace\workbuddyai\automation-2026-12-02-13-55-27\.workbuddy-ai\memory\2026-12-16.md

## WB 国内版 APK vs 国际版 APK 对比分析

- 需求：对比 WB 国内版（会话 4c155496）为观云天气生成的 APK 与本会话（8ca3d09a）APK 的体积差异原因、流程优劣，产出可转发给国内版的报告。
- 国内版产物：`D:/AI work/workbuddy/2026-12-15-20-12-53/weather-apk/output/app-debug.apk`，4,121,109 B（3.93 MB），Capacitor 8.7.1 + Gradle + GitHub Actions 云端 assembleDebug，debug key 签名、debuggable=true、默认 Capacitor 蓝 X 图标/启动图、包名 com.w662000.weather、targetSdk 36、6 个 dex/5007 类/46138 方法引用（主 dex）。
- 国际版产物：`观云天气-v1.0.0.apk` 38,013 B（37 KB），手写 aapt2+javac+d8+zipalign+apksigner 零依赖壳，自签 release key v2+v3、非 debuggable、自绘图标、包名 com.guanyun.weather、targetSdk 34、1 dex/10 类/147 方法。
- 体积差 108× 主因：Kotlin+AndroidX 全家桶（~3.2MB 压缩）+ debug 不裁剪 + 默认模板资源（0.74MB）；报告：`APK对比-WB国内版vs国际版.md`（工作区根目录）；拆包原始数据在 `wb_apk_dump/`。
- 结论：小/快/可控/可发版 → 国际版方案优；工程化/可扩展/跟进新系统 → 国内版 Capacitor+CI 路线优。给国内版 4 条改进：换图标启动图、release 签名+shrink、补断网页/外链/状态栏、真机验证。

## 11:00 自启动巡检（automation 8aa7b322）
- autostatch_hourly_audit.py 第 164 次执行，exit 0，PENDING=112（与 12-15 起完全一致，零新增）。
- 本轮刷新 last_seen：port_change|8870、unmanaged|8855、wd_dash_mismatch 到 11:01:05；8855 仍不在看门狗。
- 已交付 自启动新项目待确认.html；未 resolve，未改任何受保护文件。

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