---
layout: default
title: 技术点 · 2026-12-20
date: 2026-12-20 23:30:00 +0800
---

## wb-cn（WB 国内版）

> 数据源：D:\AI work\workbuddy\2026-12-20-11-13-24\.workbuddy\memory\2026-12-20.md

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
- 重启后验证（11:35，✅ 通过）：用户 11:28 重启后，查 Win32_Process 发现 3 个 context-mode server 子进程稳定

> …本 Agent 段落已截断，完整版见博客。

## wb-intl（WB 国际版）

> 数据源：D:\workspace\workbuddyai\2026-12-20-12-11-00\.workbuddy-ai\memory\2026-12-20.md, D:\workspace\workbuddyai\2026-12-20-14-06-31\.workbuddy-ai\memory\2026-12-20.md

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
- 20:00 用户要求"清 Edge和

> …本 Agent 段落已截断，完整版见博客。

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

> 数据源：C:\Users\Administrator\.dsh\sessions\--D-AI~0020work-deepseekharness--\session-be6ca22f-1da7-42ad-9b68-ea39c1a0d52e\session.v4.jsonl.zstd, C:\Users\Administrator\.dsh\sessions\--D-AI~0020work-deepseekharness--\session-86f9023d-2f7d-4a36-9818-d3927e59c1e2\session.v4.jsonl.zstd

## - 当日会话 2 个，对话消息 24 条（DSH 会话轨迹原文）：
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

Current DSH file policy: workspace-

> …本 Agent 段落已截断，完整版见博客。