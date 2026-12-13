---
layout: default
title: 技术点 · 2026-12-13
date: 2026-12-13 23:30:00 +0800
---

## wb-cn（WB 国内版）

> 数据源：D:\AI work\workbuddy\2026-12-13-14-12-44\.workbuddy\memory\2026-12-13.md, D:\AI work\workbuddy\2026-12-13-15-44-07\.workbuddy\memory\2026-12-13.md

## 第二个视频 RWV5x7EeKiA 提取（遇 IP 封禁，走通 L2 变体）
- 视频：「Ben桑日本漫谈」《40+还能重启精彩人生吗？》（约16分钟，读书+带货）。
- 产物：`RWV5x7EeKiA_逐字稿_时间戳.txt`、`RWV5x7EeKiA_逐字稿_简体.txt`（489段）、`RWV5x7EeKiA_视频总结.md`。
- **踩坑与解法（重要，复用）**：① youtube-transcript-api 报 `RequestBlocked`（YouTube 封出口IP），非"无字幕"，不能降 ASR；② yt-dlp 直接跑报 "Sign in to confirm you're not a bot"；③ 解法=`yt-dlp --skip-download --write-subs --write-auto-subs --sub-langs "zh.*,en.*" --js-runtimes "node:<managed node路径>"`，node 用 `C:/Users/Administrator/.workbuddy/binaries/node/versions/22.23.4-6/node`（PATH 里有 node v22.23.4），成功拉到 zh-TW.vtt；④ 后续翻译字幕请求撞 429 但主字幕已到手；⑤ 手动抓 timedtext 签名 URL 返回 HTTP200 body=0（签名绑IP/会话），此路不通，别浪费时间。
- 环境新增：managed python 3.13.12 已装 yt-dlp 2026.12.12、opencc-python-reimplemented 0.1.7（简繁转换）。
- 本机代理：10808 可用；7897 失效；带浏览器 UA 抓 YouTube 页才含 captionTracks。


# 2026-12-13 工作日志

## v2rayN 批量测速全 -1 排查（15:44-15:58）

用户现象：v2rayN 批量测速全部 -1，怀疑测速端口段(10000+)被占用，但浏览器/看视频正常。

### 结论：不是端口占用，是节点配置 + 测速目标链路问题
可信度标注：源码/本机实测=T0，网络经验文章=T1。

### 关键证据链（T0）
1. 测速端口机制（v2rayN V7.25.6 源码 2dust/v2rayN）：
   - `AppManager.GetLocalPort(protocol) = socks端口 + (int)protocol`
   - `EInboundProtocol.speedtest = 21`
   - 测速端口 `= Utils.GetFreePort(10808 + 21 + QueueNum) = 10829 + 队列号`
   - 批量测速用 configTest{guid}.json 临时配置，每个节点分配一个 10829+ 的本地 socks 口
2. 本机实测 10829-10900 段完全空闲（0 连接），没有被任何服务占用 → 端口占用假设不成立
3. Windows 保留端口段只有 50000-50059，动态临时端口 49152-65535，不含 10829 段
4. GUI 日志 guiLogs/2026-12-12.txt：测速失败全是 `OperationCanceled` + `CreateConnectTimeoutException`(HttpConnectionPool 连接超时)，无 `address already in use`
5. 日志明确告警：Xray 26.2.6+ 拒绝 `AllowInsecure 已启用但无证书` 的节点连接
6. 节点库 guiNDB.db：3665 节点中 557 个 AllowInsecure=true；StreamSecurity: tls 2734/reality 353/空 578
7. 本机同时跑 3 套代理：v2rayN/xray(10808,10812)、clash-verge(8889)、verge-mihomo(7897)，系统代理指向 127.0.0.1:10808
8. 测速目标：SpeedTestUrl=cachefly.cachefly.net/10mb.test，PingTestUrl=cp.cloudflare.com/generate_204，超时 10s

### 真正原因排序
- 主因：测速目标域名(cachefly/cloudflare)在国内链路超时 → DownloadDataAsync4Speed 超时取消 → 所有节点显示 -1（节点本身能上网所以是假象）
- 叠加：557 个 AllowInsecure 节点被 Xray 26.2.6+ 拒绝；多代理软件并存抢系统代理

### 修复方向（未执行，等用户确认）
- 换测速地址(用国内可达的)，加大 SpeedTestTimeout
- 关掉 clash-verge/verge-mihomo 只留 v2rayN
- 处理 AllowInsecure 节点(补 TLS/证书或移除)

### 会话ID
wb|7b99bc51-99df-41b8-8169-69c585920bb8

---

## 16:26 追加：排查流程固化为 skill
- 新建用户级 skill：`C:\Users\Administrator\.workbuddy\skills\v2rayn-speedtest-diagnose\`
  - `SKILL.md`：触发词"v2测速失败检查/测速全是-1/批量测速-1"等，内置判断框架+判据表+修复动作
  - `scripts/diagnose.py`：一键只读诊断脚本（uv 独立 Python 跑），7 分区输出，已实测通过
- 测速端口公式(源码 T0)：测速端口 = GetFreePort(socks端口 + 21 + 队列号)，本机 10808+21=10829 起
- 脚本踩坑已修：端口扫描改一次性拉全量(原逐个循环超时60s)、PowerShell 中文输出强制 UTF8
- 复诊观察：12-13 日志 OperationCanceled 增至 18 次，SpeedTestUrl 已被改成 1mb.test（用户自行尝试）
- 用法：`uv python .../diagnose.py`，可加 --v2root / --port-span 参数

## wb-intl（WB 国际版）

> 数据源：D:\workspace\workbuddyai\automation-2026-12-02-13-55-27\.workbuddy-ai\memory\2026-12-13.md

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

## dsh（DSH）

> 数据源：C:\Users\Administrator\.dsh\sessions\--D-AI~0020work-deepseekharness--\session-532e25db-34e2-407c-b45c-6ec71229f98a\session.v4.jsonl.zstd, C:\Users\Administrator\.dsh\sessions\--D-AI~0020work-deepseekharness--\a9930a34-122d-4a18-8487-6b75113187d4\session.v4.jsonl.zstd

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

Current DeepSeek Harness Web GUI URL: "http://127.0.0.1:50993".
</system-reminder>
  - [用户] <system-reminder>
A skill is a reusable set of task-specific instructions. The following skills are available in this session:

<available_skills>
- `agent-session-id`: 读取 10 个常用 agent（WB 国内/国际版、AutoClaw 国内/国际版、ZCode、LobsterAI、Loomy、办公小浣熊、豆包、DSH）的当前/最近会话 ID，并要求 agent 在每次对话答复结尾追加这个会话 ID 标记（如【WB#a1b2c3d4】）。触发词：会话ID、session id、读取会话ID、答复结尾加ID、加会话标识、你是哪个会话、trace 会话。加载本 skill 后，本会话内每条答复结尾都必须追加会话 ID 标记。
- `agent-teams-model-allocation`: DSH agent-teams 团队的 T1-T4 标准模型分配方案 + 无插件 agent 的团队编排协议（v2）。当用户要创建 agent-teams 团队、问"T1-T4 用什么模型"、"团队怎么分配模型"、"标准版/升级版团队"、要求"建团队跑任务""团队看板/流程图/进度"时加载本 skill。含标准版/升级版分配、可直接粘贴 DSH 的提示词、无插件环境下的 staged 编排流程（roster→DAG→审批→HTML 看板→派发→状态回写→汇总）、备选轮换表与禁用名单。
- `api-test-pitfalls`: 本机两个实测踩坑红线：(1) Windows Git Bash 里 curl 直传中文参数会按 GBK 发给远端，中文 API 测试必须用 Python/Node；(2) SearXNG 的 engines= 参数带未启用引擎名会静默回退到全部已启用引擎。凡在本机做带中文参数的 API 测试、调搜索引擎/搜索 API、或发现"结果与查询词对不上/引擎质量差得诡异"时必读。
- `autoglm-browser-agent`: Intelligent browser automation agent that can perform any task requiri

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

Approval prompts are disabled in this session: actions that require approval are rejected automatically — do not request sandbox escalation (do not set `sandbox_permissions`).

You are a subagent delegated by agent "lead".
Your name is "agent-9".
The root agent of your collaboration tree is "lead".

To message other agents, use send_message({ agent: "<agent-name>", message: "..." }).
When you finish, use send_message to send a self-contained result to the agent that delegated you. Message any agent as soon as a finding changes what it should do next; sending a message does not end your turn.
Use list_agents({}) to find your collaborator agents and their names.

Delegation depth for `subagent`: current 1, maximum 1, remaining levels 0. Do not call `subagent` at this depth; carry out the work directly.

Delegation depth for `subagent_fork`: current 1, maximum 1, remaining levels 0. Do not call `subagent_fork` at this depth; carry out the work directly.

You are a delegated subagent: your permission scope was fixed when you were started and cannot be widened from inside this session — operations that require approval are rejected automatically. When the task needs access beyond that scope, do not retry the denied operation; state the limitation in your reply so the delegating agent can handle it. Messages from other agents begin with "Agent <name> sent a message:". Other user messages come from the human user, who reads this conversation directly. You can still message other agents to coordinate, but answer the human user in your reply.

Current DeepSeek Ha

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

Approval prompts are disabled in this session: actions that require approval are rejected automatically — do not request sandbox escalation (do not set `sandbox_permissions`).

You are a subagent delegated by agent "lead".
Your name is "agent-7".
The root agent of your collaboration tree is "lead".

To message other agents, use send_message({ agent: "<agent-name>", message: "..." }).
When you finish, use send_message to send a self-contained result to the agent that delegated you. Message any agent as soon as a finding changes what it should do next; sending a message does not end your turn.
Use list_agents({}) to find your collaborator agents and their names.

Delegation depth for `subagent`: current 1, maximum 1, remaining levels 0. Do not call `subagent` at this depth; carry out the work directly.

Delegation depth for `subagent_fork`: current 1, maximum 1, remaining levels 0. Do not call `subagent_fork` at this depth; carry out the work directly.

You are a delegated subagent: your permission scope was fixed when you were started and cannot be widened from inside this session — operations that require approval are rejected automatically. When the task needs access beyond that scope, do not retry the denied operation; state the limitation in your reply so the delegating agent can handle it. Messages from other agents begin with "Agent <name> sent a message:". Other user messages come from the human user, who reads this conversation directly. You can still message other agents to coordinate, but answer the human user in your reply.

Current DeepSeek Ha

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

Approval prompts are disabled in this session: actions that require approval are rejected automatically — do not request sandbox escalation (do not set `sandbox_permissions`).

You are a subagent delegated by agent "lead".
Your name is "agent-8".
The root agent of your collaboration tree is "lead".

To message other agents, use send_message({ agent: "<agent-name>", message: "..." }).
When you finish, use send_message to send a self-contained result to the agent that delegated you. Message any agent as soon as a finding changes what it should do next; sending a message does not end your turn.
Use list_agents({}) to find your collaborator agents and their names.

Delegation depth for `subagent`: current 1, maximum 1, remaining levels 0. Do not call `subagent` at this depth; carry out the work directly.

Delegation depth for `subagent_fork`: current 1, maximum 1, remaining levels 0. Do not call `subagent_fork` at this depth; carry out the work directly.

You are a delegated subagent: your permission scope was fixed when you were started and cannot be widened from inside this session — operations that require approval are rejected automatically. When the task needs access beyond that scope, do not retry the denied operation; state the limitation in your reply so the delegating agent can handle it. Messages from other agents begin with "Agent <name> sent a message:". Other user messages come from the human user, who reads this conversation directly. You can still message other agents to coordinate, but answer the human user in your reply.

Current DeepSeek Ha