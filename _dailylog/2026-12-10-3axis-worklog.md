---
layout: default
title: 多 Agent 工作日志 · 2026-12-10
date: 2026-12-10 23:30:00 +0800
---

# 多 Agent 每日工作日志 · 2026-12-10

> 机器汇总（模型不可用，原文按 agent 分节保留，未做润色）

## 一、WB 国内版（wb-cn）
> 数据源：D:\AI work\workbuddy\.workbuddy\memory\2026-12-10.md, D:\AI work\workbuddy\2026-12-10-00-04-50\.workbuddy\memory\2026-12-10.md


# 2026-12-10 工作日志

## 4 端发布脚本升级：zcode → DSH（已完成）
- 用户拍板：DSH 深度解压 zstd 取当天对话原文；四脚本+列车注释全改、全留 .bak。
- 改动 5 文件（均在 `D:\AI work\workbuddy\`，备份后缀 `.bak_20261210_1035_zcode2dsh`）：
  `multi_agent_sources.py`（新增 dsh_daily()，collect 第8平台 zcode→dsh，zcode_daily 保留兼容不再调用）；
  `generate_daily_summary.py`（--multi prompt/fallback 从写死 4 agent 改动态 8 agent）；
  `publish_3axis_extra.py`（兜底分节动态化，修掉"写死4节丢后4平台"的 bug）；
  `backfill_daily_4ends.py`（补总结加 --multi 与三轴同口径）；`publish_train.py`（注释口径）。
- 依赖：zstandard 0.26.0 装入列车固定 Python(cpython-3.12.15) via `uv pip install --python <py> --break-system-packages zstandard`，pythonw 可 import，未改列车配置。
- DSH 数据源结论：无逐日 memory，走 `~/.dsh/sessions/*/*/session*.jsonl.zstd`，zstd 流式解压 + mtime 粗筛 + 逐行 time 精筛北京时间当天；对话在 user/message 与 assistant/message 的 content[]；projcache.json 数据陈旧(8月)不可用。
- 验证：5 脚本 py_compile 通过；dsh_daily 12-07 采到 69 条对话 47320 字符；prompt 生成 8 节+总计；三轴 --dry 正常；zcode 无实际调用残留。
- ⚠️ 既有问题（未修，非本次范围）：论坛脚本 `bbs1org-deploy/publish_worklog_to_forums.py` 缺 `Crypto` 依赖，今天列车日志已报，属独立故障。
- 进度详情：`进度/进度_20261210_1040_4端发布脚本zcode换DSH.md`

## 论坛 Crypto 修复 + 三个 FAIL 步骤排查（12:40 完成）
- 用户拍板装库+查三步骤。`uv pip install --python <固定3.12.15 py> --break-system-packages pycryptodome`（4.7.0），python.exe/pythonw.exe 均验证 import OK。
- step6_forums 与 step0c 的 FAIL **同源**：都是缺 Crypto。三轴 md 其实已生成成功，崩在 `publish_3axis_extra.py:235` import 论坛模块。装库后 importlib 精确复现通过；单跑论坛 `--date 2026-12-09` 正常跑完（WAF cookie 解出、两边已存在跳过、未重复发帖）。
- step1_handoff_publish FAIL 600s：从 12-03 起连续 8 天超时（12-01/02 OK 时收件箱为空）。根因是外层列车给 600s，内层 `cmd_publish` 第5步 `_run_youdao_5th()` 单给 900s，内层超时>外层必被掐断；另有 5 篇 handoff 积压，每篇论坛 MCP 12次重试×(45s+退避)。
- step3_youdao FAIL 1800s：从 12-01 起连续 10 天超时。upload_youdao.py 扫描范围过大（techpoint 目录几百篇 Hermes 外文文档残留逐篇读+算中文占比），100s 受控诊断只过 88 个文件还没进 CLI 阶段。
- 发现设计缺陷：`handoff_flow.py` 的 `--dry-run` 也会启动有道上传（第5步不受 dry_run 控制）。
- **未改任何脚本代码**，只装了依赖；step1/step3 修法待用户拍板。进度：`进度/进度_20261210_1240_论坛Crypto修复与三步骤超时排查.md`

## 方案 2+3+4 落地（13:20 完成，用户拍板「2＋3＋4」）
- 备份后缀 `.bak_20261210_1257_youdao_split`（3 脚本）。
- **诊断纠错**：①论坛 MCP 端点健康，首次探测拿 WAF 页是我 UA 写错（漏 KHTML），网络层不用改；②有道慢不在本地扫描（1.1s），真瓶颈是云端 `list` 接口故障——单次 61.6s 返回 `MCP error -32001: Request timed out`，`search` 仅 3.9s 正常。
- 改动：`upload_youdao.py` 加头部8KB内容采样预筛（按文件名筛会误伤：134个纯外文文件名里60/60标题含中文）+ `run_list()` 识别 list 故障立即降级到 search 兜底；`handoff_flow.py` 的 `_run_youdao_5th()` 改 Popen 异步（900s同步→异步，输出 `handoff/youdao_5th_async_YYYYMMDD.log`）；`publish_train.py` step3 移到 ASYNC_STEPS 用新增 `run_async()` 后台跑（输出 `logs/youdao_async_YYYYMMDD.log`），step1 timeout 600→1800。
- 验证：3 脚本 py_compile 过；列车同步12步+异步1步结构正确；run_list 本次1.8s正常（云端间歇故障，健康时零回归）。
- 待观察：下次列车 step1 不再600s FAIL、step3_async 秒级OK；有道异步日志最终跑完情况。
- 进度：`进度/进度_20261210_1320_方案234_有道拆分与超时修复.md`

## 有道触发点去重（13:30，用户拍板"只去重不新建定时任务"）
- 问题：拆分后一趟列车拉起 2 个有道进程（step1 内 _run_youdao_5th + step3_async），一天 4 个并发有 search 限流风险。
- 决策：只留列车级 step3_youdao_async（每天必跑、不受收件箱空影响、日志独立），不新建独立调度器（用户选"暂不确定"）。
- 改动（bak 后缀 `.bak_20261210_1325~1328_dedup`）：handoff_flow.py 停 cmd_publish 第5步调用；techpoint_flow.py 停第5步 _call_venv(upload_youdao)。publish_3axis 只 import 函数非触发点未动。
- 验证：py_compile 过、dry-run 不再启动有道、全链路仅剩 1 个可执行触发点。有道每天 2 次（早晚班车）。


# 2026-12-10 工作日志

## 00:09 AMD Token Factory 免费模型导入 WB 自定义模型
- 目标：`C:\Users\Administrator\.workbuddy\models.json`（WB 自定义模型，API key 明文）。
- 判定：AMD 中国站 Radeon Cloud → Token Factory，`/v1/models` 返回 16 个模型全属免费池，`free` 字段恒 false 不可作为筛选依据（实测 + 官方文档 amd-aim.github.io/radeon-cloud-docs + llmpricing.dev/p/amd 交叉核对）。
- 操作：Qwen4-35B-A3B 的 name 加 `[AMD]` 前缀、vendor 改 AMD（id/url/key 不动）；另导入 15 个 AMD 模型。总数 35→50，AMD 系列 16 条。
- 校验：备份 `备份/models_20261210_000854.json.bak`（SHA256 一致）；回读无前缀 id/无重复；单次 chat/completions 实测 Qwen4-35B-A3B HTTP 200 正常返回。
- 坑/注意：Clef/d3/d3-flash 是 decision 路由端点非对话模型（已按要求导入）；Qwen4 官方 vision=true 但用户手设为 supportsImages=false，本次未擅改；WB UI 需重启才生效。
- 产物：`进度/进度_20261210_0009_AMD模型导入.md`、`进度/import_amd_models.py`、`进度/amd_models_raw.json`。

## 00:18 用户修订：删 3 端点 + Qwen4 开图片
- 删 `Clef`/`d3`/`d3-flash`（decision 路由端点非对话模型）。按连根拔红线，除从 models.json 删，还在 `import_amd_models.py` 加 `EXCLUDE` 集合 + `SKIP-EXCLUDED` 分支，防重跑复活。
- Qwen4-35B-A3B `supportsImages` false→true，补 `caps.image=true`。
- 校验：50→47 条，AMD 16→13，无重复/无前缀 id；带图实测 HTTP 200、image_tokens=64、答对红色。
- 备份 `备份/models_20261210_001810.json.bak`；修订脚本 `进度/patch_amd_models.py`。

## 二、WB 国际版（wb-intl）
> 数据源：D:\workspace\workbuddyai\2026-12-09-23-39-39\.workbuddy-ai\memory\2026-12-10.md, D:\workspace\workbuddyai\2026-12-10-13-47-26\.workbuddy-ai\memory\2026-12-10.md


# 2026-12-10 工作日志

## 发布列车多端错乱排查（只读，未改任何代码）

排查对象：`D:\AI work\workbuddy\publish_train.py` + 4 端发布链路。

### 已确认事实

1. **重复发文（内容级错乱，12-05~12-09 连续 5 天）**
   - `publish_3axis_extra.py` 的 `build_articles()`（约 116-140 行）设计上"工作日志轴优先复用日报"：`{日期}_每日工作总结.md` 存在时，worklog 轴直接等于日报全文。
   - 实测 `daily-note-blog/_dailylog/YYYY-MM-DD-3axis-worklog.md` 与 `YYYY-MM-DD-daily-summary.md` 正文 diff 为空（仅 frontmatter 标题不同）；Gridea `YYMMDD多Agent工作日志.md` 正文首行是 `# 每日工作总结 · ...`。

2. **两个 Python 解释器导致论坛端行为不一致**
   - 计划任务 `WB_publish_train_2315` / `WB_publish_train_retry_1020` 用 uv python `cpython-3.12.15`，该环境 pycryptodome 直到 **12-10 12:27** 才装上 → step0c 在 import 论坛模块时 `ModuleNotFoundError: No module named 'Crypto'`，论坛端 12-02~12-10 九天没收到三轴。
   - 兜底自动化用 `binaries\python\envs\default\Scripts\python.exe`（有 Crypto）→ 10:05 论坛兜底能发，但发的是**原始 memory 日志**，不是三轴。

3. **调度撞车**
   - 23:15 计划任务（含 step7 gridea_auto_sync）与自动化 `Gridea 自动同步（23:15）` 同刻 render+push 同一仓库。
   - 10:00 补总结 / 10:05 论坛兜底 / 10:15 有道兜底 / 10:20 列车 / 11:05 四端 failover 巡检，65 分钟内 5 个任务碰同一批仓库。

4. **早班晚班同一天发两遍**
   - step0 用 `SUMMARY_DATE`（早班=昨天），step0c 用 `TODAY`（两班都是今天）。早班发的是残缺稿，晚班博客/Gridea 覆盖成日报版，论坛/有道按标题幂等跳过 → 各端定格在不同版本。

### 历史成败
- step3 有道：11-18 起连续 FAIL（23 天），靠 10:15 自动化兜着。
- step0c：12-02 起 9 天 FAIL；step1 handoff：12-03 起 8 天 FAIL（600s 超时）。
- 12-10 早班 13 步只有 7 步 OK。

### 待办（等用户拍板）
- 工作日志轴是否该等于日报（要不要恢复 8 平台分节原文）。
- 统一解释器（把 pycryptodome 装到 uv python，或列车改用托管 venv）。
- 关掉重复的 23:15 Gridea 自动化。
- step0c 是否改按 SUMMARY_DATE 走。

---

## 14:00-14:20 修复（用户拍板"修服下"）

### 已改代码
1. `publish_3axis_extra.py`
   - 新增 `AXIS_COLLECTION = {"worklog": "_dailylog", "projects": "_handoffs", "techpoints": "_handoffs"}`
     → 博客板块路由：日志板块只放工作日志，项目流/技术点归项目板块。
   - `build_articles()` 删掉「日报存在就复用日报」分支 → 工作日志轴 = 8 平台按 agent 分节合并原文。
     验证：2026-12-09 dry 出 6016 字符真日志（原 6977 字符是日报）。
   - 模块 docstring 端映射同步更新。
2. `publish_train.py`
   - step0c 的 `--date` 从 `TODAY` 改为 `SUMMARY_DATE`（早班=昨天/晚班=今天），
     消除「早班发当天残缺稿、晚班覆盖不了已发端」的同日双版本问题。

### 已改数据
- 博客仓库 `daily-note-blog`：53 个 `*3axis-projects.md` / `*3axis-techpoints.md`
  从 `_dailylog/` git mv 到 `_handoffs/`，commit `3adb42f` 已 push。
- 线上验证：/handoffs/ 已出现「项目流·日期 / 技术点·日期」；/dailylog/ 已无这两个标题。

### 已改调度
- 自动化 `Gridea 自动同步`：23:15 → **03:00**（原与列车 step7 同分钟抢同一 output 仓库）。
- 自动化 `发布_failover巡检`：11:05 → **11:40**（原与 10:20 早班列车尾部重叠）。

### 未做（待用户决定）
- 历史 23 天「多Agent工作日志」正文 == 每日工作总结（只有 11-30/12-01/12-02 三天正常）。
  源日志都还在（11-20 可生成 13533 字符），但补正会造成博客与论坛/有道历史不一致。
- 6/8 平台（autoclaw-115/au-intl/lobsterai/loomy/raccoon/dsh）多数日期日志为 0 字符，待查。

## 14:40 修正：主机非 24 小时开机，任务不得晚于 23:30

用户明确：主机基本 23:30-24:00 关机，**任何定时任务都不能落在 23:30 之后**（03:00 那种等于没有兜底）。

- Gridea 自动同步：03:00 → **09:50**（早于 10:20 早班列车，接住昨晚被掐断未渲染的部分）。
- 实测发现：晚班列车 23:15 起跑，12-03~12-09 每天都是 **23:57-00:00 才写出 SUMMARY**（12-09 拖到 00:00），正好贴关机窗口。
  → 晚班本质是"跑不完就靠次日 10:20 早班 retry"，这也解释了 retry 任务的存在。
- 待用户决定：要不要把晚班从 23:15 提前到 22:45，留出跑完的余量。

## 14:45-15:05 晚班提前 + 超时治理

### 调度
- 计划任务 `WB_publish_train_2315` → 改名 `WB_publish_train_2245`，触发 22:45:00（+45s 随机延迟）。
  用 Export-ScheduledTask → 改 StartBoundary → Register 新名 → Unregister 旧名，设置全保留。
- 早班 retry 10:20 不变。

### 耗时归因（34 次运行实测均值）
| 步骤 | 平均 | 最大 |
|---|---|---|
| step3_youdao | **1800s（100% 撞满超时，从未成功）** | 1805 |
| step1_handoff | 230s | 600 |
| step4_sync_logs | 86s（×2 次） | 606 |
| step0c | 109s | 1202 |
| 其余 | <40s | — |
→ 真正发稿约 7 分钟，30-40 分钟里绝大部分是"死等卡死进程"。

### 根因
1. `upload_youdao.py` 每次全量扫 `_dailylog`(163) + `_handoffs`(648×2 轴)，逐篇调 CLI 查重（2-5s/篇）→ 必然超时。
2. `handoff_flow.py` 内嵌有道同步（内层 timeout 900 > 列车 step1 的 600）→ step1 天天被掐断。
3. `subprocess.run(timeout=)` 超时后子进程输出全丢 → 日志只有 TimeoutExpired，看不到卡点。

### 改动
1. `upload_youdao.py`：新增 `youdao_ledger.json` 本地台账 + `SINCE_DAYS=14` 增量窗口（`--all` 可全量）。
   实测：待处理 800+ → 22 篇（16 WB + 6 AutoClaw），扫描 57s。
2. `publish_train.py`：`run()` 重构为 Popen + 实时落盘 `logs/steps/YYYY-MM-DD_stepX.log`
   + `STALL_SECONDS=300` 卡死看门狗（连续 300s 无新输出即 kill）+ 硬超时兜底。
   已用 4 条路径验证：正常 OK / 打印后卡死 8s 被杀且保留部分输出 / 全静默卡死 / 非零退出。
3. Gridea 兜底自动化 prompt 里的旧任务名同步更正。

## 15:00-15:20 Inkstone 三轴全发排查与修复

### 排查结论（用户问"11-15 之前是三轴全发，现在搞不清"）
- `inkstone_publish.py` 支持三轴：dailylog(工作日志) / handoff(项目流) / techpoint(技术点)，
  但 `--axis` 只接受单值，且**日常只有两个调用方各发一轴**：
  handoff_flow → `--axis handoff`；techpoint_flow → `--axis techpoint`；**dailylog 轴没人发**。
- dailylog 轴的 163 条全靠 11:40 的 failover 巡检补跑。
- 更糟：handoff 收件箱为空时 step1 直接退出，连 handoff 轴也漏。
- 台账实测：dailylog 163 / handoff 299 / techpoint 368 = 830 条。
- 代码注释佐证"11-15 之前"：11-28 之前只扫 `_handoffs`，项目流停在 11-15、技术点停在 11-17（当时用户指出过）。

### 改动
1. `inkstone_publish.py`
   - 新增 `--axis all`（三轴一次过，**共用一次登录**，避免连登 3 次触发 429）。
   - `AXIS_PATTERN` 补 `*-3axis-projects.md` / `*-3axis-techpoints.md` 到 `_handoffs` 根
     —— 今天上午搬家后原规则扫不到新文件，属我自己引入的回归，已修。
   - 串轴修复：handoff 轴的 `*-handoff-*.md` 误捞 5 篇 techpoint 文档（同一篇会在两个文件夹各建一份），
     现以 techpoint 优先排除。
2. `slg_blog_publish.py`：同一套 AXIS_SOURCE/PATTERN，同步补 `_handoffs` 根 + 同样的串轴排除。
3. `publish_train.py`：新增 `step2b_inkstone_all`（`sync --axis all --trigger train`，硬超时 900s），
   列车变 13 个同步步骤 + 1 异步。

### 验证
- 桩件验证 `--axis all`：1 次登录，依次跑 工作日志 136 篇 / 项目流 299 篇 / 技术点 348 篇，每轴独立 20 篇熔断。
- 真机登录未验成：本 shell 走沙箱代理，访问 blog.780.de5.net SSL 握手超时，需今晚列车实跑确认。


# 2026-12-10

## LobsterAI 三个日报定时任务停用（重复链路清理）

- 排查结论：12-09 两个任务失败 = `Scheduled task timed out`（300s / 600s），**不是 429、不是模型失效**（同模型 glm-5.3-flash 的 15:55 任务 16.5s 成功）。
- 根因：LobsterAI agent 任务与 Windows 计划任务 `lobsterai_cloud_daily`（`cloud_daily.py auto`，14:45/15:30/15:55）**完全重复**。12-09 两份 update_daily.py 同时抢腾讯数据源，耗时从 12-08 的 7m13s 拖到 13m36s，agent 那份 600s 超时。
- 14:45 任务另有个体问题：脚本 2s 跑完，但 agent 花 4 分钟翻历史样例排版，且 `read cloud_notify.py` 未带 offset，反复读第 1 行，始终读不到第 72 行 `compose_tail`。
- 已执行：`enabled=0` + `state_json.nextRunAtMs=null` 停用
  - d0363f9b 主线尾盘潜伏-14:45
  - 1499da3c 每日涨停天梯-15:30
  - f575030f 主线收盘报告-15:55
- 备份：`C:\Users\Administrator\AppData\Roaming\LobsterAI\lobsterai.sqlite.bak-disable3-20261210_0025`（sqlite backup API 一致性快照）
- 保留唯一链路：Windows 任务 `lobsterai_cloud_daily` → `project/cloud_daily.py auto`，状态机 `.cloud_daily_state.json`，日志 `project/logs/cloud_daily.log`。
- 保留的 LobsterAI 任务：`人生指南-每周更新存档`（周一 10:00，无重复）。
- 注意：LobsterAI 桌面端 UI 有内存缓存，停用后需刷新任务页或重启应用才显示为关闭。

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
- 日志总字符数：10670