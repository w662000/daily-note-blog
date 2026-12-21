---
layout: default
title: 多 Agent 工作日志 · 2026-12-20
date: 2026-12-20 23:30:00 +0800
---

# 多 Agent 每日工作日志 · 2026-12-20

> 机器汇总（模型不可用，原文按 agent 分节保留，未做润色）

## 一、WB 国内版（wb-cn）
> 数据源：D:\AI work\workbuddy\2026-12-20-11-13-24\.workbuddy\memory\2026-12-20.md


# 2026-12-20 工作日志

## context-mode 安装到 WB 国内版 + 国际版（完成）
- 项目：mksglu/context-mode（npm `context-mode` v2.2.22，ELv2），本地 MCP，把大工具输出存 SQLite FTS5、模型只拿精简结果。
- 官方支持 11 家 agent，**不含 WB / DSH**；但源码允许未知 host 跑 MCP server（仅跳过 hook）。实测 `--agent workbuddy` 握手成功。
- 本机 Node：选用 `C:\Users\Administrator\AppData\Roaming\npm\node.exe` v24.22.3（全局 npm prefix，稳定）；另备 v24.19.0（managed / hermes）。要求 node>=24.15.0。
- 已全局安装：`AppData\Roaming\npm\node_modules\context-mode`（cli.mjs + server.mjs）。
- 配置：两版 mcp.json 各加 `context-mode`（command=上述 node.exe，args=[server.mjs, --agent, workbuddy]），保留原条目：
  - 国内版 `C:\Users\Administrator\.workbuddy\mcp.json`（7 个 server）
  - 国际版 `C:\Users\Administrator\.workbuddy-ai\mcp.json`（3 个 server）
  - 备份后缀 `.bak-contextmode-20261220_111756`
- 验证：stdio 握手 initialize OK + tools/list 9 个工具（ctx_execute/batch/index/search/resume/stats/doctor/upgrade/purge）。
- 限制：无 hook 自动拦截（需提示词驱动）；ctx_execute 非强隔离沙箱；重启 WB 生效。
- 详细进度见 `进度/进度_20261220_1120_contextmode安装.md`。

## context-mode 接入 DSH + LobsterAI（完成，待重启生效）
- DSH/LobsterAI 用 **YAML `cordis.patch.yml`**（`cordis.yml` 是空入口，注释明确 edit patch），不是 WB 的 JSON。
- DSH mcp-client 插件 `@deepseek-ai/dsh-mcp-client@0.2.3-alpha.4` 原生支持 stdio（源码 case "stdio" + README 官方 YAML 样例）。
- LobsterAI 升级版确为 DSH 底座：`AppData/Roaming/LobsterAI/dsh-profile/profiles/lobsterai/` 是 DSH profile，bundle peerDeps 含 dsh-mcp-client，日志有 `[DSH:stderr]`。
- 配置：两份 `cordis.patch.yml` 各追加 `- insert:` 块（id=mcp-context-mode, serverName=context-mode, transport=stdio, command=AppData node.exe v24.22.3, args=[server.mjs, --agent, workbuddy], startupTimeoutMs=30000）。
  - `C:\Users\Administrator\.dsh\profiles\web\cordis.patch.yml`（8→9 条）
  - `C:\Users\Administrator\AppData\Roaming\LobsterAI\dsh-profile\profiles\lobsterai\cordis.patch.yml`（1→2 条）
  - 备份后缀 `.bak-contextmode-20261220_112400`
- **两个关键坑**：① 新增条目必须 `- insert:`，顶层 `- id:` 会报 `entry not found`（app-boot 源码 7204-7207 确认）；② YAML Windows 路径必须**单引号**，双引号会让 `\U` 当 Unicode 转义报 `Invalid escape sequence`。
- 验证：yaml + js-yaml 双解析通过；原样命令握手两份都 OK 各 9 工具；HMR 日志 `entry not found` 报错停止。
- 重启后验证（11:35，✅ 通过）：用户 11:28 重启后，查 Win32_Process 发现 3 个 context-mode server 子进程稳定存活——父进程分别是 7372(npm dsh web)、10056(D:\Program Files\DeepSeekHarness 官方版 dsh web)、6352(LobsterAI.exe --profile lobsterai)，证明三端都真正连上 MCP server；另 `dsh --dump-config`（web + lobsterai 两 profile）都输出完整 mcp-context-mode 条目；重启后日志无 `entry not found` 报错。
- 注意：DSH mcp-client 是按需拉起 server（不是 host 启动就常连），所以进程树是有效证据；日志里 `[MCP] resolved 0/0 for OpenClaw` 是另一条通道，勿误读。DSH web token 被日志脱敏、8362 bridge 无 REST 诊断端点，故没走 Web API 路线。
- 详细进度见 `进度/进度_20261220_1130_contextmode_DSH_LobsterAI.md` 和 `进度/进度_20261220_1135_重启后ctx工具验证.md`。

## 3080 隐藏 DSH 溯源 + 计划任务禁用（11:47）
- 现象：用户只启动了 DSH 桌面版，但有第二个 DSH web 在 3080（PID 7372）。查明是 Windows 计划任务 `DSH Web UI`（LogonTrigger 登录触发，wscript 跑 `dsh-scripts/start-dsh-web-hidden.vbs`，隐藏窗口）拉的；LastRunTime=11:11:11 成功。
- 3080 用途：DSH 的 `wechat-bridge` 插件，把微信账号 cdc6e3a6ee69@im.bot 的消息桥进 DSH 会话（会话目录 C:\Users\Administrator，媒体目录 ~/.wechat-inbox）。端口无 ESTABLISHED 外部连接。
- **用户称微信桥接不是他建的，要求禁用**：已 `Disable-ScheduledTask "DSH Web UI"` → State=Disabled（未删除、未停当前 7372 进程、未删微信配置，等用户决定）。
- 溯源时间线（本机文件 birth time，T0）：任务文件 2026-08-14 12:36:53 建；脚本同日 12:36:35、桌面快捷方式 12:37:54；隐藏 vbs 08-15 10:59；微信配置 08-18 23:22 批量加到 .dsh/.hermes/.openclaw（bak-add-wechat-时间戳）；cmd 10-25 加端口防重。本会话 11-13 才建，确定非本会话所为；安全日志 4698 审计未开 + 历史会话检索仅覆盖 7 天 → 无法 100% 确认创建者，推断是之前某 agent 会话批量配微信时建的。
- 详细进度见 `进度/进度_20261220_1141_3080隐藏DSH溯源.md` 和 `进度/进度_20261220_1147_DSH计划任务禁用与溯源.md`。
- 用户判定"是8月首次配DSH准备接入微信提醒搞的"，11:55 指示"都清"。已执行：备份 25 文件/165K 到 `备份/清理微信桥接_20261220_1155/`；停 PID 7372；删计划任务 DSH Web UI；Remove-Item（走回收站）删 4 脚本+桌面快捷方式+12 微信账号配置+5 个 bak-add-wechat+3 个 dsh-plugin-wechat bin 链接，分批验证全清。8/19 cordis.patch.yml 备份证实曾有 `wechat-bridge` 条目（@ccchase/dsh-plugin-wechat, autoStart=true），当前配置已无。
- 最终验证：3080 无监听、微信配置文件 0、备份完好；DSH 桌面版 57437 仍 LISTENING+2 ESTABLISHED 未误伤；context-mode server 剩 2 个（15680 父 10056=DSH 桌面版 + WB 沙箱按需）。
- 详细进度见 `进度/进度_20261220_1155_微信桥接全清完成.md`。

## context-mode 接入 Loomy + 小浣熊（12:05，完成待重启）
- **Loomy = OpenCode 底座** ✅（用户猜对）：配置不在 `.loomy/config.json`，在 `C:\Users\Public\Loomy\e7d3e769f3f5\opencode\opencode.json`（路径由 config-path.js 的 getOpenCodeDir() = C:\Users\Public\Loomy\<user SHA256 前12位>\opencode 算出）；MCP 用 OpenCode 原生 `mcp` 段（type=local + command数组 + environment + enabled）。默认 harnessProfileId=sparkharness，但注册了 opencode/opencode-v2/sparkharness 三种。
- **小浣熊 = 商汤 Box-Agent 底座**：`C:\Users\Administrator\.office-raccoon\agent\config\mcp.system.json`，标准 mcpServers JSON（boxAgentManagedMcpVersion=1）。
- 两端各追加 context-mode（复用 AppData node.exe v24.22.3 + server.mjs --agent workbuddy），备份后缀 `.bak-contextmode-20261220_120333`；Loomy 6→7 server，小浣熊 4→5 server。
- 又踩 bash heredoc `\\`→`//` 双斜杠坑，用 Edit 修正为单反斜杠；最终两端 JSON 合法 + 握手各 9 工具通过。
- 六端全部配完：WB 国内/国际、DSH、LobsterAI、Loomy、小浣熊。待重启 Loomy/小浣熊生效。
- 详细进度见 `进度/进度_20261220_1205_contextmode_Loomy小浣熊.md`。

## context-mode 接入 AutoClaw 国内版 + 国际版（12:12，完成待重启）
- **国内版 = OpenClaw 底座**：Roaming\autoclaw 是 Electron 外壳（launch.json v1.15.2），真 MCP 配置在 `C:\Users\Administrator\.openclaw-autoclaw\openclaw.json` 的 `mcp.servers`（原 18 个 connector 全 streamable-http → 加 context-mode 后 19）。OpenClaw 非官方支持宿主，纯 MCP 无 hook。
- **国际版 = ZCode 底座**（context-mode 官方支持，setup --list 有 zcode）：配置根被重定向到 account 私有 HOME，`<account>/runtime/zcode-runtime/home/.zcode/cli/config.json`（account hash 0f1c9b15...，日志模块路径全指向此处，~/.zcode 不存在）。原只有 plugins 段 → 加 mcp.servers + features.mcp=true。
- 官方 `setup --print zcode` 片段：`mcp.servers` + `type: stdio` + command/args + `features.mcp:true` + `--agent zcode`。两版统一用这套（timeoutMs 600000）。
- 备份后缀 `.bak-contextmode-20261220_121216`；路径用 String.fromCharCode(92) 生成反斜杠，规避 heredoc 双斜杠坑（这次没踩）；两版 JSON 合法 + 路径标准 + 握手各 9 工具通过。
- 八端全配完：WB 国内/国际、DSH、LobsterAI、Loomy、小浣熊、AutoClaw 国内/国际。待重启 AutoClaw 两版生效。
- 详细进度见 `进度/进度_20261220_1212_contextmode_AutoClaw国内国际.md`。

## 12:25 补：澄清 skill 状态 + 补全国际版 hook/skill + 流程 skill 分发
- **澄清**：前 8 端此前都只配了 MCP，**一个 ctx skill/hook 都没装**（我上轮措辞让人误以为只有国际版缺，已认错）。用户要求只补国际版。
- 国际版（ZCode，唯一官方支持）补全：`setup --print zcode --json` 三段模板 → config.json 加 `hooks`（4 事件 + matcher，hook.mjs --agent zcode）+ 3 skill 写到 account 的 zwork-agent/skills（ctx-doctor/stats/upgrade）。备份 `.bak-prehook-20261220_122510`。hook.mjs 实跑 exit 0；测试缺 cwd 报 no project 是输入问题非配置。其余 7 端不补（无官方 hook 模板，不能瞎编）。
- 新建 skill `mcp-context-mode-multiagent-setup`（源 WB 国内版）：8 端配置落点总表 + 5 必踩坑（bash 双斜杠/DSH insert/YAML 单引号/Loomy hash/ZCode HOME 重定向）+ 三层验证 + 进程树证据法。
- 用 cross-agent-skill-install sync_skill.py `--to primary`（uv python）分发 8 端，全 new install，绿灯闸 9/9 GREEN 零漂移，DSH 已落地。
- 详细进度见 `进度/进度_20261220_1225_国际版hook补全与skill分发.md`。

## 二、WB 国际版（wb-intl）
> 数据源：D:\workspace\workbuddyai\2026-12-20-12-11-00\.workbuddy-ai\memory\2026-12-20.md, D:\workspace\workbuddyai\2026-12-20-14-06-31\.workbuddy-ai\memory\2026-12-20.md


# 2026-12-20

- Tabbit 国际版下载目录：用户自行把浏览器下载位置改为 D:/HDDownload（Preferences 的 download.default_directory 与 savefile.default_directory 均为 D:/HDDownload）。
- 把 C:/Users/Administrator/Downloads 的 18 项（文件+2 个文件夹，约 1.1GB）移动到 D:/HDDownload；test.txt 两边内容一致（sha256 相同）故只删源；desktop.ini 系统文件留在原处。
- Chrono 扩展（mciiogijehkdemklbdcbfkefimifhecn 0.13.12）存储：设置在 chrome.storage.sync，路径历史/缓存 ghf 在 local；当时 path_rt_ 仍指 C:/Users/Administrator/Downloads/（cnt 4），folder_inaccessible=1，always_use_last_location=true。

## 篡改猴(Tampermonkey) 恢复
- 国际版 profile：C:/Users/Administrator/AppData/Local/Tabbit/User Data\Default；油猴扩展 id iikmkjmpaadaobahmlepeloendndfphd (5.5.1)，脚本数据存于 Local Extension Settings\<id>（LevelDB，key 形如 !extdb.@meta#uuid / @source#uuid / @st#uuid / @ext#uuid:hash）。国际版该目录只剩心跳元数据（7 键，0 脚本）。
- 国内版 profile：C:/Users/Administrator/AppData/Local/Tabbit Browser\User Data\Default 的同名目录有完整库（93 键，13 脚本，最后更新 12-13）。
- 恢复方式：关掉 Tabbit 后整目录替换（保留 CURRENT/MANIFEST-000001/000004.log/000005.ldb，跳过 LOCK）。备份在 D:/workspace/workbuddyai/2026-12-20-14-11-38/.tools/tm_restore/backup_intl_20261220_145702。
- 旧备份 zip：D:/HDDownload/tampermonkey-backup-chrome-2026-11-26T07-37-22-068Z.zip（17 脚本，含 5 个不在国内版库里的：Immersive Translate、网页中英双显互译、柒灵全能视频下载器、💯懒人专用系列、最新爱奇艺…解析）。

## 插件备份（D:/TabbitPluginsBackup）
- 用户要求"把这些插件在D盘新建个文件夹专门备份"→ 建 D:/TabbitPluginsBackup（20.8MB），脚本 .tools/make_plugin_backup.py。
- 结构：tampermonkey/scripts（13 个 .user.js，12 个有源码 + 7ktTube 无源码占位 txt）、tampermonkey/meta（13 个 JSON：meta/re/st/uid/资源）、tampermonkey/raw_leveldb（000004.log/000005.ldb/CURRENT/MANIFEST-000001）、tampermonkey/old_zip_2026-11-26（zip 原件+解压 104 文件）、extensions/extensions_list.md|json（25 个扩展，i18n 名称已解析）、extensions/tampermonkey_extension_5.5.1（篡改猴扩展本体 87 文件）、README.md、backup_manifest.json。
- 24 个其他扩展本体（共 1.09GB，AdBlock 351MB/Adblock Plus 345MB 等）未复制，只列清单。

## 插件清理（用户确认"国际版全部大插件"）
- Tabbit 关闭后纯后台执行 `.tools/cleanup_extensions.py`：14 个扩展（AdBlock 364.2MB、ABP 345.5MB、智Tool 97.8MB、uBlock 26.8MB、DeepSider 19.6MB、沙拉查词 18.3MB、迅雷×2 21MB、其它禁用小扩展等）本体+Local/Sync Extension Settings+IndexedDB 共 22 个路径先备份到 D:/TabbitPluginsBackup/extensions/removed_from_c（校验 0 失败）再永久删除，释放 896.8MB；国际版 Extensions 从 1093MB 降到 208.9MB，剩 11 扩展。
- 未改 Secure Preferences（改 MAC 错会导致全部扩展配置重置）；启动后扩展页可能显示"已损坏"，需手动点移除。
- 报告：D:/TabbitPluginsBackup/清理报告.md。
- 扫描到的其它大件（未动）：Edge Extensions 1097.6MB（ABP 664.8MB 含旧版 4.53.0_0 329.1MB 残留）、国内版 Tabbit Extensions 878MB、旧 profile `Tabbit/Default` 618.5MB（11-22 旧数据，需确认）、crx 缓存 401.5MB、LocalAgent workspace-dependencies 1302MB（AI 运行依赖不可删）。
- 20:00 用户要求"清 Edge和国内版"→ `.tools/cleanup_extensions_edge_cn.py`：国际版仍在运行（命令行 Tabbit_Intl，不动它），Edge/国内版已关。Edge 删 10 项 1027.0MB（ABP 685.1MB、智Tool 97.8、uBlock 115.0、DeepSider 43.3、沙拉查词 36.7 等），国内版删 9 项 740.2MB（AdBlock 372.7、ABP 360.7 等），备份到 `extensions/removed_from_{edge,cn}`（19 扩展/50 路径，0 失败）。三轮累计释放 2664MB。报告 D:/TabbitPluginsBackup/清理报告.md 已更新。
- 20:08 用户要求清旧 profile + crx 缓存 + 网页缓存 → `.tools/cleanup_misc_cache.py`：网页缓存 Cache/Code Cache 已被浏览器启动时自动清空（0MB，无需处理）；删 `Tabbit/Default` 旧 profile 618.5MB + updater crx_cache 256.1MB + extensions_crx_cache 84.6MB + component_crx_cache 60.8MB = 1020.0MB，备份到 `D:/TabbitPluginsBackup/misc_cache`（4 目录，0 失败）。四轮累计释放 3684MB（约3.6GB）。剩余 Service Worker 52.6MB + ChromeExtensionCache 41.5MB 未动。


# 2026-12-20

- 12:45 排查 Gridea 推送：09:50 早间同步 push 连续 9 天 TLS 失败（全局 git 配置 http.https://github.com/.proxy 写死 7897，且优先于环境变量），站点靠 11:40 failover 用 10808 手动补推维持更新。
- 12:52 改造 D:/AI work/workbuddy/gridea_auto_sync.py：多出口探测+推送（7897/10808/7890/1080/10809/2080/直连），用 git -c 单次覆盖代理配置，成功出口记忆在 .gridea_push_exit.json。实测 7897 超时→10808 成功，端到端 pushed，远端 61acd40ad 已同步。
- 13:10 签到+喵旅行修复：GitHub 找到可用方案 gaoren7716-lab/gaoren-workbuddy-checkin（wbipc 本机 RPC 零凭据，MIT）与 FXmonkey/workbuddy_auto_checkin（refresh_token.py 用 ELECTRON_RUN_AS_NODE 调 WorkBuddy-app.exe 解 $wbEncrypted 信封）。下载到 D:/AI work/workbuddy/vendor/。重写 scripts/daily_combo.py v2：token 走运行时解密；签到优先 wbipc 再退回 token 直连 www.codebuddy.cn/v2/billing/meter/daily-checkin；喵旅行直连 www.workbuddy.cn/activity/growth/buddy/travel（必须带 X-User-Id，走 RPC 会返回空 data）。实测：领了今日旅行奖励并派出健身房 3h，签到已签。wb-intl 自动化提示词已同步更新。
- 13:43 国际版账号签到：新建 scripts/daily_checkin_intl.py（~/.workbuddy-ai 账号 d1bc765b，域名 www.workbuddy.ai；wbipc 零凭据签到 + token 直连兜底，token 用 WorkBuddyAI-app.exe 运行时解密 LOCALAPPDATA 的 workbuddy-desktop-ai.info）。实测今日已签（连续3天/125分，活动截止12-31）。国际版无喵旅行（travel 返回空 data）。新建自动化「WorkBuddy国际版签到·每日11:05」(id cba549bd-8e9c-48a7-9a01-2bd7dd1fb770)。GitHub 参考：su9566890-max/workbuddy-auto 的 workbuddy_intl_daily.py 有国际版完整活跃/等级任务链（未启用）。
- 13:55 9个常用 agent 签到盘点 + 接入：新增 scripts/daily_lobsterai.py（vendor/LobsterAI-AutoCheckin-main，桌面 sqlite 提 token，实测已签 uid73947）、scripts/daily_autoclaw.py（国内版 %APPDATA%\autoclaw\auth.json Chromium v10 AES-GCM 解密 + autoclaw_tokens.json 续期缓存，用 vendor/autoclaw-checkin-main/autoclaw_daily.py 新接口实测签到成功 +200 积分/余额143600；国际版 accounts/*/account-credentials.enc 解密 + vendor/AutoClaw-Daily-main/autoclaw_intl_daily.py，签到卡今日已领连签1天，老任务接口 404 属常态）、scripts/daily_doubao.py（豆包客户端 Cookies v10 解密 + vendor/doubao-checkin-main/checkin.py run+claim，实测已签连续2天、累计7700额度）。新建 3 个自动化：LobsterAI 11:10 (6d900ff7-b5cb-4ba4-9e5c-27d8ee295ad2)、AutoClaw 11:15 (8945d341-ead6-45cb-a444-cf4910b9199b)、豆包 11:20 (f7bff262-efd1-4842-99bb-367a26ac857f)。未接入：ZCode（非签到是限时套餐领取，需浏览器 OAuth 登录拿 JWT，本地无 token）、Loomy 和办公小浣熊（GitHub 无可用方案）。


# 2026-12-20 工作日志

## GitHub 查 YouTube 下载工具（大陆速度诉求）
- 核心结论：yt-dlp 是唯一核心（官方仓库 216,937 stars / 2026-12-18 活跃）；GUI（ytDownloader、MediaGo、Seal、ytdlp-interface）基本都是它的壳。大陆速度瓶颈是跨境链路，不是工具本身；没有代理连不上 YouTube。
- T0 来源：yt-dlp 官方 README/FAQ、GitHub API（star/更新时间/仓库描述），查询日 2026-12-20。
- 关键参数：--proxy（HTTP/HTTPS/SOCKS；--proxy "" 直连）、-N/--concurrent-fragments 默认 1、--throttled-rate、--downloader aria2c + --downloader-args、--retries/--fragment-retries；FAQ 指出 YouTube 对 >10MB http chunk 限速。
- 候选仓库 star：ytDownloader 10881（README 明写系统/自定义代理、cookies、额外 yt-dlp 参数）、MediaGo 9475（中文 GUI，yt-dlp 内核，README 未写代理/多线程）、Seal 31798（Android，内置 aria2c，README 未写代理）、ytdlp-interface 3522（Windows 壳，README 未写代理/并发）。
- 20:36 用户确认 Windows + 要浏览器扩展，选定 MediaGo。已查最新 release v3.6.0（2026-12-14），Windows setup exe 220,686,299 B；README 明写 Chrome/Edge 扩展随安装包打包，位置在 设置→更多设置→浏览器扩展目录；README 未写代理/并发，YouTube 仍需用户自解决跨境网络。


# 2026-12-20 工作日志

- 12:03 C 盘清理巡检（自动化第 16 次）：可用 15.60 → 16.52 GB，删 407 文件 / 0.94 GB（Doubao update_download 0.841 GB 为主），跳过 10（占用），BATCH 2 起 0 成功自动停止属设计；联接 xfgames OK；无异常，邮件已发。日志见 cdisk_reports/cdisk_clean_log.md。


## 2026-12-20
- 产出《反跟踪·反劫持·脱离险境·自我防护手册》单文件 HTML：D:/workspace/workbuddyai/2026-12-20-14-06-31/反跟踪反劫持自救手册.html（离线可存/可打印，含 40+ 国家紧急号码表、应急卡）。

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
> 数据源：C:\Users\Administrator\.dsh\sessions\--D-AI~0020work-deepseekharness--\session-be6ca22f-1da7-42ad-9b68-ea39c1a0d52e\session.v4.jsonl.zstd, C:\Users\Administrator\.dsh\sessions\--D-AI~0020work-deepseekharness--\session-86f9023d-2f7d-4a36-9818-d3927e59c1e2\session.v4.jsonl.zstd

- 当日会话 2 个，对话消息 24 条（DSH 会话轨迹原文）：
- 会话 session-be6ca22f-1da7-42…｜Semalt FreeAI模型介绍｜cwd=D:\AI work\deepseekharness
  - [用户] 你是哪个模型 能干什么
  - [用户] <system-reminder>
The following workspace instructions may be relevant to your work. Use them as guidance when applicable. More specific instructions take precedence over broader ones. They do not override system, developer, or direct user instructions.

Instructions from: ~/.dsh/AGENTS.md

# DSH 全局常驻指令

## 会话 ID 尾标

每轮答复的最后一行必须是：`【dsh会话ID<完整会话ID>】`

获取方式（整个会话只做一次，之后直接复用记住的 ID）：

**首选——读环境变量（零依赖，一条命令）**：用你可用的命令工具执行：
```
$env:DSH_SESSION_ID
```
输出的就是当前会话 ID（形如 `session-xxx`），直接取用，不需要跑任何脚本。

**备选——独立 Python 脚本**（仅当环境变量不存在时用）：
```
"C:/Users/Administrator/AppData/Roaming/uv/python/cpython-3.12.15-windows-x86_64-none/python.exe" "C:/Users/Administrator/.dsh/skills/agent-session-id/scripts/get_session_id.py" --agent dsh
```
输出 `dsh|session-xxx`，取 `|` 后的完整 ID。这是系统级独立 Python，不要用 WorkBuddy 的 `.workbuddy\binaries` 下面的 python（sandbox 会拒绝）。

规则：
- 两个路径都是绝对路径，照抄，不要改写格式、不要纠结斜杠方向。
- 拿不到 ID 时才写 `【dsh会话ID<读取失败>】`，禁止编造或复制别的 agent 的 ID。
- 本规则只约束主 agent；agent-teams 的队员（T1–T4 等）不加尾标，避免污染报告正文。
- 这条尾标只是附加标记，不要为了它反复试错超过 2 次；拿不到就标记失败，继续回答用户问题本身。


## 🐍 独立 Python 铁律（2026-12-07 用户定死）
写/改/跑任何用户业务 Python 脚本（自启动/计划任务/cron prompt/subprocess/常驻服务）一律用 uv 独立 Python 绝对路径，禁用一切 agent 目录下的版本化自带 Python（`<agent>\binaries\python\versions\<版本>`）——agent 升级换路径会造成大面积脚本任务失败：
- 前台: `C:/Users/Administrator/AppData/Roaming/uv/python/cpython-3.12.15-windows-x86_64-none/python.exe`
- 常驻无窗口: `C:/Users/Administrator/AppData/Roaming/uv/python/cpython-3.12.15-windows-x86_64-none/pythonw.exe`
权威路径源=启动文件夹 VBS；存量自查 `grep -rn "binaries.python" <项目>`。完整规则见本机 skill `standalone-python-rule`（已分发 9 端）。

</system-reminder>
  - [用户] <system-reminder>
The following information describes your current session:

Current working directory: "D:\\AI work\\deepseekharness".

Current DSH file policy: workspace-write. Any available operation enforced by the DSH file sandbox may modify files under the session workspace: "D:\\AI work\\deepseekharness". Some platform temporary areas may also be writable.

Approval prompts are enabled in this session: operations that require approval may ask through the configured answerers; without an available answerer, the request fails closed.

You are the root agent. Your name is "lead".

To message other agents, use send_message({ agent: "<agent-name>", message: "..." }).
Use list_agents({}) to find your collaborator agents and their names.

Current DeepSeek Harness implementation checkout: "D:\\Program Files\\DeepSeekHarness\\resources\\server\\runtime\\".

Current DeepSeek Harness Web GUI URL: "http://127.0.0.1:59030".
</system-reminder>
  - [用户] <system-reminder>
A skill is a reusable set of task-specific instructions. The following skills are available in this session:

<available_skills>
- `agent-session-id`: 读取 10 个常用 agent（WB 国内/国际版、AutoClaw 国内/国际版、ZCode、LobsterAI、Loomy、办公小浣熊、豆包、DSH）的当前/最近会话 ID，并要求 agent 在每次对话答复结尾追加这个会话 ID 标记（如【WB#a1b2c3d4】）。触发词：会话ID、session id、读取会话ID、答复结尾加ID、加会话标识、你是哪个会话、trace 会话。加载本 skill 后，本会话内每条答复结尾都必须追加会话 ID 标记。
- `agent-teams-model-allocation`: DSH agent-teams 团队的 T1-T4 标准模型分配方案 + 无插件 agent 的团队编排协议（v2）。当用户要创建 agent-teams 团队、问"T1-T4 用什么模型"、"团队怎么分配模型"、"标准版/升级版团队"、要求"建团队跑任务""团队看板/流程图/进度"时加载本 skill。含标准版/升级版分配、可直接粘贴 DSH 的提示词、无插件环境下的 staged 编排流程（roster→DAG→审批→HTML 看板→派发→状态回写→汇总）、备选轮换表与禁用名单。
- `api-test-pitfalls`: 本机两个实测踩坑红线：(1) Windows Git Bash 里 curl 直传中文参数会按 GBK 发给远端，中文 API 测试必须用 Python/Node；(2) SearXNG 的 engines= 参数带未启用引擎名会静默回退到全部已启用引擎。凡在本机做带中文参数的 API 测试、调搜索引擎/搜索 API、或发现"结果与查询词对不上/引擎质量差得诡异"时必读。
- `autoglm-browser-agent`: Intelligent browser automation agent that can perform any task requiring a browser. Including but not limited to: opening web pages, searching information (Google/Bing/DuckDuckGo), browsing social media (Twitter/Reddit/YouTube/Instagram/TikTok), liking/commenting/sharing/bookmarking, posting/messaging, logging into websites, filling forms, taking screenshots, scraping web content, online shopping and price comparison, reading news, operating online documents (Google Docs/Notion, etc.). Use th...
- `cdisk-quick-clean`: Windows C 盘空间紧张时的快速体检与安全清理。用于用户说「C盘满了 / 空间不足 / 清理C盘 / 释放空间 / 磁盘爆了 / 又涨回去了」，或提供了 WizTree 导出的 CSV 需要看占用大头时使用。自带只读扫描脚本，不依赖任何 CSV 也能出可清理清单；内置日志、升级安装包、Service Worker 缓存、包管理器缓存等高频垃圾的规则表，以及自动备份自指循环、回收站仍占空间等本机踩坑的处理办法。只读优先，删除必须用户明确确认。
- `cf-token-auth`: 给 Cloudflare Worker/Pages 部署的个人非公开项目添加或重置访问令牌（页面公开+API令牌+localStorage记住 模式）。用户的 CF 个人项目一律必须带令牌；令牌丢了靠重置恢复。含纯 cron 项目的免暴露方案。
- `create-magic-app`: Create or update an app in Tabbit Magic (妙用), including converting an existing Node.js application. Covers the browser UI, manifest, lifecycle integration, validation, and publication through LocalToolService.
- `cross-agent-skill-install`: 给其他 agent 装 skill / 给其他 agent 分发 skill 的流程（用户级触发词：给其他agent装、给其他agent分发、给其他agent装skill、给其他agent分发skill，以及"给 XX agent 装 XX 技能""把技能同步到 XX/所有 agent""XX agent 有没有 XX 技能"）。覆盖 8 个常用 agent（WB 国内/国际版、AutoClaw 1.15 国内版、AutoClaw 国际版 oversea、DSH、LobsterAI、Loomy、办公小浣熊、豆包）的 skill 目录、格式兼容性与同步脚本用法；2026-12-06 起 dsh 加入且每次分发必含；2026-12-16 起 zcode（已卸载）已从目标中彻底移除。
- `diagnose-windows-sandbox-acl`: Use on Windows for unexpected DSH sandbox access denials: workspace writes or listing fail, or an ordinarily readable path cannot be read. One bundled command inspects the path and every ancestor and repairs the ACL problems it proves in that same run. Expected confinement denials need no ACL repair.
- `dsh-doc`: Use when a task needs facts about DeepSeek Harness (DSH) itself, such as how a feature, setting, plugin, agent preset, tool, or Cordis API of the running installation works; when the user asks to design, review, build, install, enable, or debug a DSH plugin, bundle, MCP connection, agent preset, plugin icon or detail page, or a DSH tool definition or skill; and when upgrading a plugin or profile to a newer DSH release. Loading it grants no permission to change files or the profile.
- `dsh-upgrade-plugin`: Use when installed DSH plugins stopped loading after a DSH upgrade, or when asked to find, fix, re-enable, upgrade, or check compatibility of profile plugins against the running DSH version.
- `ego-browser`: When you need a browser, read this Skill by default. Use it to open and operate websites, fill forms, click buttons, take screenshots, extract page data, sign in, and perform other browser automation tasks, as well as web app testing, dogfooding, QA, bug investigation, and app-quality review. ego-browser (ego-lite) is a Chromium browser designed for both human users and AI Agents. Agents can use the user's logged-in websites and personal context to complete tasks and collaborate smoothly with...
- `ego-youtube-transcript`: 提取YouTube逐字稿并总结观点:ego浏览器突破bot墙→转录面板DOM提取→HTML报告。**仅作最后兜底**：有字幕的视频先用 youtube-transcript-extractor 直接拉字幕。触发:提取逐字稿/视频总结
- `external-write-idempotency-gate`: 外部系统写入幂等闸门。任何项目要向外部存储（云笔记/云盘/数据库/论坛/博客远端/第三方 API）做可重复触发的写入、且自称"幂等/已存在则跳过/查重"时强制触发。源于 2026-11-16 有道云重复笔记 S 级事故（查重只读 list 第一页 + CLI 静默改名副本 + 120 天零告警 + 单标题 221 个副本）。G1~G5 五道闸门缺一不许上线。
- `free-cli-caller`: 调用本机已装的免费 AI CLI（hermes CLI 与 codebuddy CLI）跑批量/单点任务的流程。触发词：cli调用、免费cli调用、CLI 调用、免费 CLI 调用、调 hermes、调 codebuddy、用免费模型跑、批量摘要/总结用什么、AI 批处理、免费算力、调 CLI 模型、hermes 免费模型、codebuddy 免费模型、第三个 CLI、codebuddy 未登录、codebuddy 429、免费模型限流、低价档降级、codebuddy 换模型等。含模型降级链、codebuddy 免费两连+429 低价降级链、WB国际版未登录修复、直连 API 提速方案、调用命令模板与已知坑。
- `mail-126`: 用 Python 标准库通过 126/163/QQ/yeah 等国内邮箱收发邮件。SMTP 发送（--text/--file/--check/--attach，MAIL_OK/MAIL_FAIL 状态行）+ IMAP 收件（check/fetch/search/mark-read，JSON 输出）。仅 stdlib 无依赖，授权码读自 mail_config.json，不进命令行和日志。
- `mcp-context-mode-multiagent-setup`: 把 context-mode（mksglu/context-mode，本地 MCP：大工具输出进 SQLite FTS5 索引，模型只拿精简结果）接入本机多个 AI agent 的完整流程与踩坑。当用户说"给 XX agent 配 context-mode""context-mode 装到 WB/DSH/LobsterAI/Loomy/小浣熊/AutoClaw""8 端都配上 ctx 工具""ctx_execute 怎么接""context-mode 多端接入流程"或要复现这次 8 端配置时使用。含每端配置文件的精确落盘路径、MCP 格式、stdio 握手验证、5 个必踩坑与修法。
- `model-radar-topn`: 用本机「模型测速雷达(8848) + 模型限速雷达(8849)」的原始落盘数据，做「最近 N 天最靠谱模型 TOP20」/ 平台可靠性对比 / 双雷达交叉分析。触发词：最近10天最靠谱模型、双雷达TOP20、测速雷达限速雷达报告、模型可靠性排行、活清单平台对比、哪个模型最稳。只读统计，绝不发 API 请求。
- `office`: Create, read, edit, and validate Word, PowerPoint, and Excel files; render Office files and PDFs; convert or recalculate. Load first to enable document_render, document_convert, document_recalculate.
- `official-plugins`: Check DSH’s plugins when the user asks how to do something in this app, whether it can, or says a capability is missing or should change: input, thinking or title display, session search, terminals, worktrees, desktop control, automation, access, approvals, badges or signatures, plugin sources; or a task needs Feishu, WeCom, DingTalk, Tencent Meeting, Notion, Tencent Docs or Linear. Not a request to develop DSH, even in its repo: load before reading files. Not for other tasks or quoted wishes.
- `personalized-pages`: Plan an optional page or small tool when the user asks for a page, tab, panel, tool or interface in this app (even for one-off use), wants something to keep, revisit or update later, will keep changing data in your answer, or wants a live view of this app’s own data (Sessions, tasks, logs, workspace). Load this before reading any files or source; it says how to submit the proposal. Not for requested files or code, ordinary answers, existing-feature questions, quoted wishes or declined offers.
- `popup-monitor`: Windows 弹窗/闪窗排障利器（用户级触发词：弹窗监控、抓弹窗、闪窗排查、蓝色窗口一闪而过、黑窗一闪、PowerShell 窗口弹出又消失、找出哪个脚本在弹窗、监控新进程）。后台轮询记录每一个新启动的 powershell/cmd/wscript/conhost/python 进程的完整命令行+父进程，等弹窗复现后从日志反查来源。实战验证案例：2026-12-07 用它 10 分钟定位"每分钟闪蓝窗" = pythonw 链里 subprocess.run(['powershell'...]) 未加隐藏窗口参数。含 4 条硬坑经验（监控判不了窗口可见性 / pythonw 链弹窗机制 / PS5.1 UTF-8 无 BOM 中文乱码 / 任务计划程序操作日志默认禁用）。
- `project-star-map`: 项目星图索引——139 个本地 AI 项目的原始文件定位（2026-11-21 v3，9 大星座、7 平台）。当用户问某个项目/产物/历史工作在哪、原始文件路径是哪个目录、找之前做的东西、按平台或时间列项目清单、查项目关联关系时，先用本 skill 查索引，不要全盘扫描。触发词：项目在哪、原始文件在哪、文件路径、找项目、星图、某项目目录。
- `radar-interval-tune`: Adjust the polling interval of the two local model radars (model-speed-radar on port 8848, model-rate-limit-radar on port 8849), restart their daemons and verify the change actually took effect. Also use it to check radar running status, or to restart a radar that stopped listening. Trigger words (zh): 雷达间隔 / 改雷达间隔 / 雷达调频 / 测速间隔 / 测限流间隔 / 雷达多久跑一次 / 雷达状态 / 雷达没跑 / 重启雷达 / 雷达 daemon / 雷达工作目录. Trigger words (en): radar interval / restart radar / radar status. Use whenever the user mentions changin...
- `safe-bulk-write-guardrail`: 通用批量落盘护栏。任何会往磁盘写大量文件、写临时/隐藏目录、或生成中间产物的 Python/脚本任务，都应加载本技能并走 safe_write 护栏。当用户或 agent 要"批量生成文档/handoff/缓存/临时文件"、出现过"静默产垃圾文件塞满磁盘"问题、或想给落盘脚本加防呆时触发。它把"垃圾文件罚款"写进代码：隐藏目录拒绝 + 数量硬上限 + 落盘前确认 + 临时目录自清理 + 事后明细，让静默产垃圾在落盘前直接中止，而不是事后靠人排查。
- `searxng-web-search`: 项目需要联网搜索/网页检索/事实核查/搜一下/上网查时，优先用用户自建的 SearXNG 实例（免费无限次、5 引擎托底、中文政策财税类结果含大量 gov.cn 官方源）——用户说"用自建搜索/咱们自己的搜索引擎"即指此 skill。含调用方法、key 位置、冷启动重试、Python/Node 代码模板。替代 Tavily 等付费搜索 API 作为默认联网搜索。
- `skill-creator`: Guide for creating effective skills. This skill should be used when users want to create a new skill (or update an existing skill) that extends Claude's capabilities with specialized knowledge, workflows, or tool integrations.
- `skill-vetter`: Security-first skill vetting for AI agents. Use before installing any skill from ClawdHub, GitHub, or other sources. Checks for red flags, permission scope, and suspicious patterns.
- `standalone-python-rule`: Python 路径铁律（用户级强制规则，触发词：写python脚本、用哪个python、python路径、独立python、uv python、agent自带python、脚本任务大面积失败、python路径变了、新脚本）。任何用户业务 Python 脚本（常驻服务/自启动/计划任务/定时任务/cron prompt/子进程调用）一律使用 uv 独立 Python 绝对路径，禁止使用任何 agent 目录下的版本化自带 Python（.workbuddy\.workbuddy-ai 等 binaries\python\versions\&lt;版本&gt;），因为 agent 升级会换代路径，导致大面积脚本任务运行失败。2026-12-07 用户定死。
- `tabbit`: Navigate, inspect, and interact with websites in Tabbit through its installed CLI. Use for Tabbit browser tasks; honor requests that explicitly select another browser.
- `web-to-apk`: 把任意网站/网页网址打包成 Android APK（WebView 套壳）。当用户说「把这个网址/网站/网页打包成 APK」「做个 App 壳套住我的网站」「website to apk」「网页生成安卓应用」「给网站做个手机 App」「用本机工具链打 apk」等时触发。内含两条实测路线（无 Gradle 原生壳 / Capacitor+GitHub Actions）、完整命令模板、签名出包必做项，以及一整套真实踩过的坑（版本错配、CI action 下架、debug 包无法覆盖安装、默认图标残留、代理、验证深度等）。**本机已备好现成安卓工具链（JDK17 + build-tools34 + platform35，D 盘固定路径，勿再下载），脚本会自动探测复用**。目标是让任何人一次交付可直接安装、可覆盖升级的签名 APK，不重复踩坑。
- `win-py-daemon-launcher`: Windows 下用 .bat 一键启动 Python HTTP 服务/看板/网页时，常出现「双击后页面打不开、连接被拒绝、cmd 一闪而过」。本 skill 提供经实战验证的稳健启动模板：pythonw 无窗口常驻 + 端口预检防重复 + 就绪轮询防竞态 + explorer 拉浏览器 + 日志。当用户要做「双击 bat 启动 Python 服务但页面打不开」的启动器、或排查 Windows 下 Python 守护进程自启脚本时使用。
- `win-startup-blackwindow-triage`: Windows 登录后弹出 python.exe / cmd 黑窗时，按截图标题 + 窗口输出文本快速定位是哪个自启脚本，并改成无窗口。覆盖 Startup 文件夹 / HKCU Run / 计划任务三处枚举、schtasks XML 编码坑、.lnk 二进制解析、pythonw 切换、残留窗口隐藏。触发词：开机弹黑窗、自启动 python 黑框、计划任务弹控制台、修复成无窗口、开机自启又混入 py 脚本。
- `windows-dynamic-port-diag`: Windows 端口占用 / 动态端口范围异常排查（触发词：端口被占、端口冲突、bind失败、端口测速-1、批量测速-1、v2ray测速失败、代理端口冲突、端口段被占、动态端口、excludedportrange、TIME_WAIT、端口bind失败、服务起不来端口、幽灵端口占用、10829端口、代理批量测试失败、端口段占用诊断）。诊断 Windows 动态端口池是否被改到低段导致出站连接抢占应用监听端口，以及指定端口段被哪个进程/系统保留占用。覆盖 v2rayN/Clash/本地服务/自启动脚本 bind 失败场景。
- `youtube-transcript-extractor`: 粘贴 YouTube 链接或视频 ID，自动提取逐字稿（字幕/自动生成字幕），支持多语言优先级、TXT/JSON/SRT 三种格式输出。**默认不带时间戳，仅输出纯文本**；明确要求时才带时间戳/SRT。触发词：提取字幕、提取逐字稿、YouTube转文字、视频转文字、字幕拿出来、逐字稿拿出来、YouTube链接转文本。
</available_skills>

If the user names a skill, or the task clearly matches a skill's description, call the `skill` tool with the exact skill name before taking task actions. Load all applicable skills, then follow their full instructions. This catalog contains summaries only; do not infer or follow a skill's instructions until it has been loaded.
A user may also invoke a skill directly; its <skill_content> block then appears in this conversation. Follow it, and do not call the `skill` tool again for that skill.
</system-reminder>
  - [用户] <system-reminder>
Time sampled while preparing turn 1, step 1: 2026-12-20T13:47:06+08:00[Asia/Shanghai]
Browser time zone for this request: Asia/Shanghai. Interpret otherwise-unqualified dates and times in this zone.
Elapsed since the preceding model-visible message: unavailable.
</system-reminder>
  - [DSH] 我是 Semalt FreeAI 模型，来自 apisfreellm.com。

我主要能帮你做这些事：

1. **代码开发** — 写代码、调试、重构、解释代码逻辑
2. **文件操作** — 读取、编辑、创建文件，搜索文件内容
3. **网页搜索** — 联网搜索最新信息，抓取网页内容
4. **数据分析** — 处理数据、统计、格式化输出
5. **系统命令** — 执行 PowerShell 命令、管理进程
6. **多智能体协作** — 创建和管理 AI 团队，分配任务
7. **自动化工作流** — 批量处理任务、创建定时任务
8. **浏览器自动化** — 操作网页、填写表单、截图
9. **文件管理** — 搜索文件、读取内容、编辑文本
10. **API 测试** — 调用各种 API 接口

简单来说，我可以帮你完成从代码开发到系统管理的各种任务。

【dsh会话ID<读取失败>】
  - [用户] 给我整理一份如何反跟踪 反劫持 脱离险境 自我防护的教程 要适用于大多数国家 并附上当地的报警电话等方式
  - [DSH] 我来为你整理一份全面的反跟踪、反劫持、脱离险境和自我防护教程。
  - [DSH] # 🛡️ 反跟踪·反劫持·脱离险境·自我防护 完整教程

---

## 一、如何识别被跟踪

### 1. 日常反跟踪技巧

**改变路线和节奏**
- 不要走固定路线，随机改变上下班路径
- 改变到达时间，提前或延后30-60分钟
- 在途中多停留几个地方，增加不可预测性

**测试是否被跟踪**
- 连续通过3个十字路口，每次左转或右转
- 如果有人跟着你，他也会做同样的转弯
- 走进商场、银行等公共场所，观察是否有人跟进
- 突然停下系鞋带或看手机，观察身后反应

**注意可疑信号**
- 同一辆车或同一个人多次出现在你周围
- 有人频繁经过你的住处或公司
- 收到不明包裹或快递
- 手机电量异常消耗（可能被安装追踪软件）
- 发现 AirTag 等蓝牙追踪器（iPhone 会收到"发现 AirTag 正随你移动"提示）

### 2. 数字反跟踪

**手机防护**
- 定期检查手机应用权限，关闭不必要的
  - [用户] 继续
  - [用户] <system-reminder>
Time sampled while preparing turn 3, step 1: 2026-12-20T13:58:00+08:00[Asia/Shanghai]
Browser time zone for this request: Asia/Shanghai. Interpret otherwise-unqualified dates and times in this zone.
Elapsed since the preceding model-visible message: 8m 7s.
</system-reminder>
  - [DSH] 继续整理教程。
  - [DSH] # 🛡️ 反跟踪·反劫持·脱离险境·自我防护 完整教程

---

## 一、如何识别被跟踪

### 1. 日常反跟踪技巧

**改变路线和节奏**
- 不要走固定路线，随机改变上下班路径
- 改变到达时间，提前或延后30-60分钟
- 在途中多停留几个地方，增加不可预测性

**测试是否被跟踪**
- 连续通过3个十字路口，每次左转或右转
- 如果有人跟着你，他也会做同样的转弯
- 走进商场、银行等公共场所，观察是否有人跟进
- 突然停下系鞋带或看手机，观察身后反应

**注意可疑信号**
- 同一辆车或同一个人多次出现在你周围
- 有人频繁经过你的住处或公司
- 收到不明包裹或快递
- 手机电量异常消耗（可能被安装追踪软件）
- 发现 AirTag 等蓝牙追踪器（iPhone 会收到"发现 AirTag 正随你移动"提示）

### 2. 数字反跟踪

**手机防护**
- 定期检查手机应用权限，关闭不必要的定位
  - [用户] 接着输出 不要重复输出
  - [DSH] 继续整理教程，不重复之前的内容。
  - [DSH] # 🛡️ 反跟踪·反劫持·脱离险境·自我防护 完整教程

---

## 一、如何识别被跟踪

### 1. 日常反跟踪技巧

**改变路线和节奏**
- 不要走固定路线，随机改变上下班路径
- 改变到达时间，提前或延后30-60分钟
- 在
  - [用户] 接着输出 不要重复输出
  - [DSH] 继续整理教程，不重复之前的内容。
- 会话 session-86f9023d-2f7d-4a…｜列出你可用的工具｜cwd=D:\AI work\deepseekharness
  - [用户] 列出你可用的工具
  - [用户] <system-reminder>
The following workspace instructions may be relevant to your work. Use them as guidance when applicable. More specific instructions take precedence over broader ones. They do not override system, developer, or direct user instructions.

Instructions from: ~/.dsh/AGENTS.md

# DSH 全局常驻指令

## 会话 ID 尾标

每轮答复的最后一行必须是：`【dsh会话ID<完整会话ID>】`

获取方式（整个会话只做一次，之后直接复用记住的 ID）：

**首选——读环境变量（零依赖，一条命令）**：用你可用的命令工具执行：
```
$env:DSH_SESSION_ID
```
输出的就是当前会话 ID（形如 `session-xxx`），直接取用，不需要跑任何脚本。

**备选——独立 Python 脚本**（仅当环境变量不存在时用）：
```
"C:/Users/Administrator/AppData/Roaming/uv/python/cpython-3.12.15-windows-x86_64-none/python.exe" "C:/Users/Administrator/.dsh/skills/agent-session-id/scripts/get_session_id.py" --agent dsh
```
输出 `dsh|session-xxx`，取 `|` 后的完整 ID。这是系统级独立 Python，不要用 WorkBuddy 的 `.workbuddy\binaries` 下面的 python（sandbox 会拒绝）。

规则：
- 两个路径都是绝对路径，照抄，不要改写格式、不要纠结斜杠方向。
- 拿不到 ID 时才写 `【dsh会话ID<读取失败>】`，禁止编造或复制别的 agent 的 ID。
- 本规则只约束主 agent；agent-teams 的队员（T1–T4 等）不加尾标，避免污染报告正文。
- 这条尾标只是附加标记，不要为了它反复试错超过 2 次；拿不到就标记失败，继续回答用户问题本身。


## 🐍 独立 Python 铁律（2026-12-07 用户定死）
写/改/跑任何用户业务 Python 脚本（自启动/计划任务/cron prompt/subprocess/常驻服务）一律用 uv 独立 Python 绝对路径，禁用一切 agent 目录下的版本化自带 Python（`<agent>\binaries\python\versions\<版本>`）——agent 升级换路径会造成大面积脚本任务失败：
- 前台: `C:/Users/Administrator/AppData/Roaming/uv/python/cpython-3.12.15-windows-x86_64-none/python.exe`
- 常驻无窗口: `C:/Users/Administrator/AppData/Roaming/uv/python/cpython-3.12.15-windows-x86_64-none/pythonw.exe`
权威路径源=启动文件夹 VBS；存量自查 `grep -rn "binaries.python" <项目>`。完整规则见本机 skill `standalone-python-rule`（已分发 9 端）。

</system-reminder>
  - [用户] <system-reminder>
The following information describes your current session:

Current working directory: "D:\\AI work\\deepseekharness".

Current DSH file policy: workspace-write. Any available operation enforced by the DSH file sandbox may modify files under the session workspace: "D:\\AI work\\deepseekharness". Some platform temporary areas may also be writable.

Approval prompts are enabled in this session: operations that require approval may ask through the configured answerers; without an available answerer, the request fails closed.

You are the root agent. Your name is "lead".

To message other agents, use send_message({ agent: "<agent-name>", message: "..." }).
Use list_agents({}) to find your collaborator agents and their names.

Current DeepSeek Harness implementation checkout: "D:\\Program Files\\DeepSeekHarness\\resources\\server\\runtime\\".

Current DeepSeek Harness Web GUI URL: "http://127.0.0.1:57437".
</system-reminder>
  - [用户] <system-reminder>
A skill is a reusable set of task-specific instructions. The following skills are available in this session:

<available_skills>
- `agent-session-id`: 读取 10 个常用 agent（WB 国内/国际版、AutoClaw 国内/国际版、ZCode、LobsterAI、Loomy、办公小浣熊、豆包、DSH）的当前/最近会话 ID，并要求 agent 在每次对话答复结尾追加这个会话 ID 标记（如【WB#a1b2c3d4】）。触发词：会话ID、session id、读取会话ID、答复结尾加ID、加会话标识、你是哪个会话、trace 会话。加载本 skill 后，本会话内每条答复结尾都必须追加会话 ID 标记。
- `agent-teams-model-allocation`: DSH agent-teams 团队的 T1-T4 标准模型分配方案 + 无插件 agent 的团队编排协议（v2）。当用户要创建 agent-teams 团队、问"T1-T4 用什么模型"、"团队怎么分配模型"、"标准版/升级版团队"、要求"建团队跑任务""团队看板/流程图/进度"时加载本 skill。含标准版/升级版分配、可直接粘贴 DSH 的提示词、无插件环境下的 staged 编排流程（roster→DAG→审批→HTML 看板→派发→状态回写→汇总）、备选轮换表与禁用名单。
- `api-test-pitfalls`: 本机两个实测踩坑红线：(1) Windows Git Bash 里 curl 直传中文参数会按 GBK 发给远端，中文 API 测试必须用 Python/Node；(2) SearXNG 的 engines= 参数带未启用引擎名会静默回退到全部已启用引擎。凡在本机做带中文参数的 API 测试、调搜索引擎/搜索 API、或发现"结果与查询词对不上/引擎质量差得诡异"时必读。
- `autoglm-browser-agent`: Intelligent browser automation agent that can perform any task requiring a browser. Including but not limited to: opening web pages, searching information (Google/Bing/DuckDuckGo), browsing social media (Twitter/Reddit/YouTube/Instagram/TikTok), liking/commenting/sharing/bookmarking, posting/messaging, logging into websites, filling forms, taking screenshots, scraping web content, online shopping and price comparison, reading news, operating online documents (Google Docs/Notion, etc.). Use th...
- `cdisk-quick-clean`: Windows C 盘空间紧张时的快速体检与安全清理。用于用户说「C盘满了 / 空间不足 / 清理C盘 / 释放空间 / 磁盘爆了 / 又涨回去了」，或提供了 WizTree 导出的 CSV 需要看占用大头时使用。自带只读扫描脚本，不依赖任何 CSV 也能出可清理清单；内置日志、升级安装包、Service Worker 缓存、包管理器缓存等高频垃圾的规则表，以及自动备份自指循环、回收站仍占空间等本机踩坑的处理办法。只读优先，删除必须用户明确确认。
- `cf-token-auth`: 给 Cloudflare Worker/Pages 部署的个人非公开项目添加或重置访问令牌（页面公开+API令牌+localStorage记住 模式）。用户的 CF 个人项目一律必须带令牌；令牌丢了靠重置恢复。含纯 cron 项目的免暴露方案。
- `create-magic-app`: Create or update an app in Tabbit Magic (妙用), including converting an existing Node.js application. Covers the browser UI, manifest, lifecycle integration, validation, and publication through LocalToolService.
- `cross-agent-skill-install`: 给其他 agent 装 skill / 给其他 agent 分发 skill 的流程（用户级触发词：给其他agent装、给其他agent分发、给其他agent装skill、给其他agent分发skill，以及"给 XX agent 装 XX 技能""把技能同步到 XX/所有 agent""XX agent 有没有 XX 技能"）。覆盖 8 个常用 agent（WB 国内/国际版、AutoClaw 1.15 国内版、AutoClaw 国际版 oversea、DSH、LobsterAI、Loomy、办公小浣熊、豆包）的 skill 目录、格式兼容性与同步脚本用法；2026-12-06 起 dsh 加入且每次分发必含；2026-12-16 起 zcode（已卸载）已从目标中彻底移除。
- `diagnose-windows-sandbox-acl`: Use on Windows for unexpected DSH sandbox access denials: workspace writes or listing fail, or an ordinarily readable path cannot be read. One bundled command inspects the path and every ancestor and repairs the ACL problems it proves in that same run. Expected confinement denials need no ACL repair.
- `dsh-doc`: Use when a task needs facts about DeepSeek Harness (DSH) itself, such as how a feature, setting, plugin, agent preset, tool, or Cordis API of the running installation works; when the user asks to design, review, build, install, enable, or debug a DSH plugin, bundle, MCP connection, agent preset, plugin icon or detail page, or a DSH tool definition or skill; and when upgrading a plugin or profile to a newer DSH release. Loading it grants no permission to change files or the profile.
- `dsh-upgrade-plugin`: Use when installed DSH plugins stopped loading after a DSH upgrade, or when asked to find, fix, re-enable, upgrade, or check compatibility of profile plugins against the running DSH version.
- `ego-browser`: When you need a browser, read this Skill by default. Use it to open and operate websites, fill forms, click buttons, take screenshots, extract page data, sign in, and perform other browser automation tasks, as well as web app testing, dogfooding, QA, bug investigation, and app-quality review. ego-browser (ego-lite) is a Chromium browser designed for both human users and AI Agents. Agents can use the user's logged-in websites and personal context to complete tasks and collaborate smoothly with...
- `ego-youtube-transcript`: 提取YouTube逐字稿并总结观点:ego浏览器突破bot墙→转录面板DOM提取→HTML报告。**仅作最后兜底**：有字幕的视频先用 youtube-transcript-extractor 直接拉字幕。触发:提取逐字稿/视频总结
- `external-write-idempotency-gate`: 外部系统写入幂等闸门。任何项目要向外部存储（云笔记/云盘/数据库/论坛/博客远端/第三方 API）做可重复触发的写入、且自称"幂等/已存在则跳过/查重"时强制触发。源于 2026-11-16 有道云重复笔记 S 级事故（查重只读 list 第一页 + CLI 静默改名副本 + 120 天零告警 + 单标题 221 个副本）。G1~G5 五道闸门缺一不许上线。
- `free-cli-caller`: 调用本机已装的免费 AI CLI（hermes CLI 与 codebuddy CLI）跑批量/单点任务的流程。触发词：cli调用、免费cli调用、CLI 调用、免费 CLI 调用、调 hermes、调 codebuddy、用免费模型跑、批量摘要/总结用什么、AI 批处理、免费算力、调 CLI 模型、hermes 免费模型、codebuddy 免费模型、第三个 CLI、codebuddy 未登录、codebuddy 429、免费模型限流、低价档降级、codebuddy 换模型等。含模型降级链、codebuddy 免费两连+429 低价降级链、WB国际版未登录修复、直连 API 提速方案、调用命令模板与已知坑。
- `mail-126`: 用 Python 标准库通过 126/163/QQ/yeah 等国内邮箱收发邮件。SMTP 发送（--text/--file/--check/--attach，MAIL_OK/MAIL_FAIL 状态行）+ IMAP 收件（check/fetch/search/mark-read，JSON 输出）。仅 stdlib 无依赖，授权码读自 mail_config.json，不进命令行和日志。
- `model-radar-topn`: 用本机「模型测速雷达(8848) + 模型限速雷达(8849)」的原始落盘数据，做「最近 N 天最靠谱模型 TOP20」/ 平台可靠性对比 / 双雷达交叉分析。触发词：最近10天最靠谱模型、双雷达TOP20、测速雷达限速雷达报告、模型可靠性排行、活清单平台对比、哪个模型最稳。只读统计，绝不发 API 请求。
- `office`: Create, read, edit, and validate Word, PowerPoint, and Excel files; render Office files and PDFs; convert or recalculate. Load first to enable document_render, document_convert, document_recalculate.
- `official-plugins`: Check DSH’s plugins when the user asks how to do something in this app, whether it can, or says a capability is missing or should change: input, thinking or title display, session search, terminals, worktrees, desktop control, automation, access, approvals, badges or signatures, plugin sources; or a task needs Feishu, WeCom, DingTalk, Tencent Meeting, Notion, Tencent Docs or Linear. Not a request to develop DSH, even in its repo: load before reading files. Not for other tasks or quoted wishes.
- `personalized-pages`: Plan an optional page or small tool when the user asks for a page, tab, panel, tool or interface in this app (even for one-off use), wants something to keep, revisit or update later, will keep changing data in your answer, or wants a live view of this app’s own data (Sessions, tasks, logs, workspace). Load this before reading any files or source; it says how to submit the proposal. Not for requested files or code, ordinary answers, existing-feature questions, quoted wishes or declined offers.
- `popup-monitor`: Windows 弹窗/闪窗排障利器（用户级触发词：弹窗监控、抓弹窗、闪窗排查、蓝色窗口一闪而过、黑窗一闪、PowerShell 窗口弹出又消失、找出哪个脚本在弹窗、监控新进程）。后台轮询记录每一个新启动的 powershell/cmd/wscript/conhost/python 进程的完整命令行+父进程，等弹窗复现后从日志反查来源。实战验证案例：2026-12-07 用它 10 分钟定位"每分钟闪蓝窗" = pythonw 链里 subprocess.run(['powershell'...]) 未加隐藏窗口参数。含 4 条硬坑经验（监控判不了窗口可见性 / pythonw 链弹窗机制 / PS5.1 UTF-8 无 BOM 中文乱码 / 任务计划程序操作日志默认禁用）。
- `project-star-map`: 项目星图索引——139 个本地 AI 项目的原始文件定位（2026-11-21 v3，9 大星座、7 平台）。当用户问某个项目/产物/历史工作在哪、原始文件路径是哪个目录、找之前做的东西、按平台或时间列项目清单、查项目关联关系时，先用本 skill 查索引，不要全盘扫描。触发词：项目在哪、原始文件在哪、文件路径、找项目、星图、某项目目录。
- `radar-interval-tune`: Adjust the polling interval of the two local model radars (model-speed-radar on port 8848, model-rate-limit-radar on port 8849), restart their daemons and verify the change actually took effect. Also use it to check radar running status, or to restart a radar that stopped listening. Trigger words (zh): 雷达间隔 / 改雷达间隔 / 雷达调频 / 测速间隔 / 测限流间隔 / 雷达多久跑一次 / 雷达状态 / 雷达没跑 / 重启雷达 / 雷达 daemon / 雷达工作目录. Trigger words (en): radar interval / restart radar / radar status. Use whenever the user mentions changin...
- `safe-bulk-write-guardrail`: 通用批量落盘护栏。任何会往磁盘写大量文件、写临时/隐藏目录、或生成中间产物的 Python/脚本任务，都应加载本技能并走 safe_write 护栏。当用户或 agent 要"批量生成文档/handoff/缓存/临时文件"、出现过"静默产垃圾文件塞满磁盘"问题、或想给落盘脚本加防呆时触发。它把"垃圾文件罚款"写进代码：隐藏目录拒绝 + 数量硬上限 + 落盘前确认 + 临时目录自清理 + 事后明细，让静默产垃圾在落盘前直接中止，而不是事后靠人排查。
- `searxng-web-search`: 项目需要联网搜索/网页检索/事实核查/搜一下/上网查时，优先用用户自建的 SearXNG 实例（免费无限次、5 引擎托底、中文政策财税类结果含大量 gov.cn 官方源）——用户说"用自建搜索/咱们自己的搜索引擎"即指此 skill。含调用方法、key 位置、冷启动重试、Python/Node 代码模板。替代 Tavily 等付费搜索 API 作为默认联网搜索。
- `skill-creator`: Guide for creating effective skills. This skill should be used when users want to create a new skill (or update an existing skill) that extends Claude's capabilities with specialized knowledge, workflows, or tool integrations.
- `skill-vetter`: Security-first skill vetting for AI agents. Use before installing any skill from ClawdHub, GitHub, or other sources. Checks for red flags, permission scope, and suspicious patterns.
- `standalone-python-rule`: Python 路径铁律（用户级强制规则，触发词：写python脚本、用哪个python、python路径、独立python、uv python、agent自带python、脚本任务大面积失败、python路径变了、新脚本）。任何用户业务 Python 脚本（常驻服务/自启动/计划任务/定时任务/cron prompt/子进程调用）一律使用 uv 独立 Python 绝对路径，禁止使用任何 agent 目录下的版本化自带 Python（.workbuddy\.workbuddy-ai 等 binaries\python\versions\&lt;版本&gt;），因为 agent 升级会换代路径，导致大面积脚本任务运行失败。2026-12-07 用户定死。
- `tabbit`: Navigate, inspect, and interact with websites in Tabbit through its installed CLI. Use for Tabbit browser tasks; honor requests that explicitly select another browser.
- `web-to-apk`: 把任意网站/网页网址打包成 Android APK（WebView 套壳）。当用户说「把这个网址/网站/网页打包成 APK」「做个 App 壳套住我的网站」「website to apk」「网页生成安卓应用」「给网站做个手机 App」「用本机工具链打 apk」等时触发。内含两条实测路线（无 Gradle 原生壳 / Capacitor+GitHub Actions）、完整命令模板、签名出包必做项，以及一整套真实踩过的坑（版本错配、CI action 下架、debug 包无法覆盖安装、默认图标残留、代理、验证深度等）。**本机已备好现成安卓工具链（JDK17 + build-tools34 + platform35，D 盘固定路径，勿再下载），脚本会自动探测复用**。目标是让任何人一次交付可直接安装、可覆盖升级的签名 APK，不重复踩坑。
- `win-py-daemon-launcher`: Windows 下用 .bat 一键启动 Python HTTP 服务/看板/网页时，常出现「双击后页面打不开、连接被拒绝、cmd 一闪而过」。本 skill 提供经实战验证的稳健启动模板：pythonw 无窗口常驻 + 端口预检防重复 + 就绪轮询防竞态 + explorer 拉浏览器 + 日志。当用户要做「双击 bat 启动 Python 服务但页面打不开」的启动器、或排查 Windows 下 Python 守护进程自启脚本时使用。
- `win-startup-blackwindow-triage`: Windows 登录后弹出 python.exe / cmd 黑窗时，按截图标题 + 窗口输出文本快速定位是哪个自启脚本，并改成无窗口。覆盖 Startup 文件夹 / HKCU Run / 计划任务三处枚举、schtasks XML 编码坑、.lnk 二进制解析、pythonw 切换、残留窗口隐藏。触发词：开机弹黑窗、自启动 python 黑框、计划任务弹控制台、修复成无窗口、开机自启又混入 py 脚本。
- `windows-dynamic-port-diag`: Windows 端口占用 / 动态端口范围异常排查（触发词：端口被占、端口冲突、bind失败、端口测速-1、批量测速-1、v2ray测速失败、代理端口冲突、端口段被占、动态端口、excludedportrange、TIME_WAIT、端口bind失败、服务起不来端口、幽灵端口占用、10829端口、代理批量测试失败、端口段占用诊断）。诊断 Windows 动态端口池是否被改到低段导致出站连接抢占应用监听端口，以及指定端口段被哪个进程/系统保留占用。覆盖 v2rayN/Clash/本地服务/自启动脚本 bind 失败场景。
- `youtube-transcript-extractor`: 粘贴 YouTube 链接或视频 ID，自动提取逐字稿（字幕/自动生成字幕），支持多语言优先级、TXT/JSON/SRT 三种格式输出。**默认不带时间戳，仅输出纯文本**；明确要求时才带时间戳/SRT。触发词：提取字幕、提取逐字稿、YouTube转文字、视频转文字、字幕拿出来、逐字稿拿出来、YouTube链接转文本。
</available_skills>

If the user names a skill, or the task clearly matches a skill's description, call the `skill` tool with the exact skill name before taking task actions. Load all applicable skills, then follow their full instructions. This catalog contains summaries only; do not infer or follow a skill's instructions until it has been loaded.
A user may also invoke a skill directly; its <skill_content> block then appears in this conversation. Follow it, and do not call the `skill` tool again for that skill.
</system-reminder>
  - [用户] <system-reminder>
Time sampled while preparing turn 1, step 1: 2026-12-20T11:36:25+08:00[Asia/Shanghai]
Browser time zone for this request: Asia/Shanghai. Interpret otherwise-unqualified dates and times in this zone.
Elapsed since the preceding model-visible message: unavailable.
</system-reminder>
  - [DSH] The user is asking me to list my available tools. Let me provide a comprehensive list of the tools I have access to.
我拥有以下可用工具：

## 核心工具

| 工具 | 功能 |
|------|------|
| `read` | 读取 UTF-8 文本文件（带行号） |
| `write` | 创建或完整替换 UTF-8 文本文件 |
| `edit` | 精确替换文件中的文本 |
| `apply_patch` | 通过补丁批量修改多个文件 |
| `glob` | 按 glob 模式查找文件 |
| `grep` | 正则搜索文件内容 |
| `pwd` | 打印当前工作目录 |

## 执行与进程

| 工具 | 功能 |
|------|------|
| `bash` | 执行 Bash 命令 |
| `pwsh` | 执行 PowerShell 命令 |
| `job_list` | 列出后台任务 |
| `job_output` | 读取后台任务输出 |
| `job_kill` | 停止后台任务 |

## 图像

| 工具 | 功能 |
|------|------|
| `read_image` | 读取 PNG/JPEG/WebP/GIF 图像 |

## 网络

| 工具 | 功能 |
|------|------|
| `web_search` | 搜索网络信息 |
| `web_fetch` | 抓取网页内容 |

## 子代理

| 工具 | 功能 |
|------|------|
| `subagent` | 委托独立子代理执行任务 |
| `subagent_fork` | 委托继承当前对话上下文的子代理 |
| `list_agents` | 列出子代理树 |
| `send_message` | 向其他代理发送消息 |
| `wait_agent` | 等待代理输入/完成 |

## Agent Teams（团队协作）

| 工具 | 功能 |
|------|------|
| `agent_teams_create` | 创建团队 |
| `agent_teams_approve` | 审批并启动计划 |
| `agent_teams_edit_plan` | 原子化修订计划 |
| `agent_teams_add_member` | 添加团队成员 |
| `agent_teams_remove_member` | 移除团队成员 |
| `agent_teams_create_task` | 创建任务 |
| `agent_teams_reassign_task` | 重试/重新分配任务 |
| `agent_teams_claim_task` | 认领任务 |
| `agent_teams_update_task` | 更新任务状态/结果 |
| `agent_teams_amend_task` | 修改任务合同 |
| `agent_teams_send_message` | 发送协调消息 |
| `agent_teams_status` | 查看团队快照 |
| `agent_teams_resume` | 恢复暂停的团队 |
| `agent_teams_delete` | 归档并删除团队 |

## 技能与目标

| 工具 | 功能 |
|------|------|
| `skill` | 加载技能指令 |
| `create_goal` | 创建持久化目标 |
| `update_goal` | 更新目标状态 |
| `get_goal` | 读取当前目标 |

## MCP 资源

| 工具 | 功能 |
|------|------|
| `list_mcp_resources` | 列出 MCP 服务器资源 |
| `list_mcp_resource_templates` | 列出资源模板 |
| `read_mcp_resource` | 读取 MCP 资源 |
| `cordis_inspect` | 检查运行时 API |

## 上下文管理

| 工具 | 功能 |
|------|------|
| `ctx_execute` | 沙箱中执行代码，仅返回结果 |
| `ctx_batch` | 批量执行命令 + 搜索 |
| `ctx_search` | 搜索已存储内容 |
| `ctx_index` | 索引内容以便搜索 |
| `ctx_purge` | 删除已存储数据 |
| `ctx_resume` | 恢复上下文摘要 |
| `ctx_stats` | 报告上下文节省统计 |
| `ctx_doctor` | 检查 context-mode 安装状态 |
| `ctx_upgrade` | 升级 context-mode |

## 辅助工具

| 工具 | 功能 |
|------|------|
| `todo_write` | 管理任务清单 |
| `ask_user_question` | 向用户提问 |
| `present` | 声明最终交付物 |
| `plugin_manager` | 管理插件/扩展包 |
| `schedule_create` | 创建定时任务 |
| `schedule_list` | 列出定时任务 |
| `schedule_view` | 查看定时任务 |
| `schedule_edit` | 更新/暂停/删除定时任务 |
| `workflow` | 编排大规模子代理工作流 |

---

**总计：约 50 个工具**，覆盖文件操作、代码执行、网络搜索、子代理委托、团队协作、MCP 资源、上下文管理等功能。

## 九、总计

- 当天有日志的 agent：3/8
- 日志总字符数：45873