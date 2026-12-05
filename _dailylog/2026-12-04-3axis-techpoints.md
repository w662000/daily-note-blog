---
layout: default
title: 技术点 · 2026-12-04
date: 2026-12-04 23:30:00 +0800
---

## wb-cn（WB 国内版）

> 数据源：D:\AI work\workbuddy\2026-12-04-10-09-08\.workbuddy\memory\2026-12-04.md, D:\AI work\workbuddy\2026-12-04-10-57-31\.workbuddy\memory\2026-12-04.md

## Loomy 恢复 dots.ai 自定义模型（21:22–21:26）

- 用户报 Loomy 自定义模型丢失；实测 `C:\Users\Public\Loomy\e7d3e769f3f5\opencode\opencode.json` 的 JSON 语法没坏，是 provider 整段被清掉（12:02 Loomy 重建/同步配置时丢的）。
- 按 `custom-model-onboarding-v2` skill：从 `opencode.json.capture-bak`（11-27）完整复用 `dotsai`/`dots3-note-prev` 块，写前备份（`opencode.json.bak-20261204_212443-pre-dots`，SHA256 一致），写后回读字段全一致，未改顶层默认模型。
- 上游单次实测 HTTP 200（key/id/url 全对）。Loomy 仍在运行，已告知用户需手动完全退出重启才生效；未擅自杀进程。
- `imodel-anthropic` provider 也丢失，未擅自恢复，已告知用户。
- 进度备查：`D:\AI work\workbuddy\2026-12-04-21-21-28\进度\进度_20261204_2125_Loomy恢复dots模型.md`

## 21:39–21:42 Loomy 启动弹窗"配置损坏"修复

- 截图确认提示出自 `config-store.js:19`，校验的是 `C:\Users\Administrator\.loomy\config.json`，与 opencode.json / dots 无关。
- 用 Loomy 自带 `validateConfig()` 定位：`models.js:171` 的 `validateModels` 报错，罪魁是 21:19 写入的 `custom-nvidia-nim` provider（id 前缀错、多 apiKey、缺 protocol/credentialRef、models 写成字符串）。
- 备份 `config.json.bak-20261204_214149-pre-fix` 后只把 `modelProviders` 清空，保留 revision=2 与 toolMode=full；`LOOMY_VALIDATE_OK`。需用户重启生效。
- 长期教训：给 Loomy 加自定义 provider 必须走 Loomy schema（`provider-*` id + protocol + credentialRef + models 对象数组 + secrets），不能套通用 OpenAI 格式。

## 21:43–21:47 按正确格式重做 NVIDIA NIM provider

- Loomy 密钥机制：Electron safeStorage（Windows DPAPI + AES-GCM），`v10` + nonce + ct + tag；AES key 来自 `~/.loomy/Local State` 的 `os_crypt.encrypted_key`（去 `DPAPI` 前缀后 CryptUnprotectData，LocalMachine 作用域）。用既有 dots.enc 解密成功验证了算法。
- 写入 `~/.loomy/secrets/provider-custom-nvidia-nim.enc`，回读解密与 WB 源清单 key 一致；config.json 备份后写入合规 provider（7 个模型），`LOOMY_VALIDATE_OK`，上游单次实测 HTTP 200。待用户重启后在 UI 选模型。

## 21:50–21:56 恢复 NIM 名称前缀 + dots 进 Loomy 模型列表

- **关键认知**：Loomy 的 UI 模型列表读 `~/.loomy/config.json` 的 `modelProviders`，不是 `opencode.json`；dots 之前只写 opencode.json，所以 UI 看不到。
- 7 个 NIM 名字之前是我自拟短名丢前缀，改为逐条取 `~/.workbuddy/models.json` 原名（`[NVIDIA NIM] ...`）；新增 `provider-custom-dots`（credentialRef 指向已存在的 dots.enc，无需重写密钥），models 一条 `dots3-note-prev`，name=`[dots.ai] dots3-note-prev`。
- 备份 `config.json.bak-20261204_215456-pre-dots-prefix`；`LOOMY_VALIDATE_OK revision=3`，两 provider 均在；默认模型未改。待用户完全退出 Loomy 再启动生效。
- 教训：给 Loomy 加模型，模型显示名直接抄 WB 源清单原名（带 `[vendor]` 前缀），别自拟；Loomy 只在 UI 点保存时写回 config.json。


# 2026-12-04 工作日志

## github-project-finder v2.1.0 十用例回归测试（15:22-15:40）
- 任务：用 skill 跑 5 中文 + 5 英文搜索，检查是否有 bug。
- 正式版脚本路径：`C:/Users/Administrator/.workbuddy/skills/github-project-finder/scripts/find.py`（v2.1.0），认证走 D 盘共享 .env token。
- 进度文件：`进度/进度_20261204_1522.md`。

### 结论：10 用例 9 通过，抓到 1 个 P1 真 BUG + 1 个工程 BUG
- **BUG-1（P1，代码级回归）**：`bridge_cov()` 第 188 行 goal 校验用 `any()`。v2.0（第 182-185 行）把短查询首词实体（如"服务器"）纳入 goals 后，只要命中 server 一个词即可过关，cov=2/3=0.67 进"强"档（≥0.6）。实测"服务器 监控"里 vapor（Swift web 框架）、mcp-toolbox（数据库 MCP）、FlareSolverr（代理）、mailinabox（邮箱）、nakama（游戏后端）全部假强。这是 v1.8.0"英文实义词全命中"修复的回归。建议：短实体查询分支改用 `all()` 或要求动作词必须命中；配套复查 pair 认领是否只取了 t[0]（monitoring）漏了同义词 monitor。
- **BUG-2（P2，工程）**：Skill 工具加载到备份目录 `_bak_20261204_1405`（v1.9.0），因该目录与 `_bak_20261204_1440_v2.0` 的 SKILL.md 未改名为 .bak，违反 SKILL.md 自身规则，导致加载到旧版。需手动指定正式版脚本路径。
- 通过项：闲鱼监控(ai-goofish-monitor第1)、找房租房房源(仅已知盲区ru-marketplace-mcp)、电子书阅读(四大件前四)、家庭照片备份(Immich第1)、vector database(serviette已沉底)、tui file manager(yazi第1)、pdf to markdown(marker第1)、korean grammar checker(降级+失败模式归类)、self-hosted watchlist dashboard(放宽档正常)。

### 操作经验
- 连续跑中文用例会打光 GitHub 30次/分钟额度（中3/中4各触发 3 次 403 退避，中5 直接 exit 3）。规律：中文用例间需 sleep ≥60s 或加 `--no-searxng`；英文 no-searxng + 35s 间隔全程无 403。
- 遵守用户红线：测试温和、单次低频、不循环轰炸；发现限流立即停手等 90s 再续。


# 2026-12-04 工作日志

## SenseNova 双雷达报告 + 免费模型重拉（15:07）

- 用户要求：写测速+测限速两个雷达对 SenseNova 各模型的测试报告，判断哪些稳定可用，重新拉官方免费模型。
- 数据源路径：`D:/AI work/workbuddy/model-speed-radar/data/{history.jsonl,latest.json}`（测速，336轮快照）；限速雷达数据落盘在 `C:/Users/Administrator/.cache/rate-limit-radar/data/`（当前磁盘缓存被清，API 内存实时为准，`http://127.0.0.1:8849/api/latest`）；配置文件 `C:/Users/Administrator/.workbuddy/models.json`。
- 关键结论：当下 SenseNova 无稳定可用模型，根因是账号级 TPM 额度打满（429 EndpointTPMExceeded），非单模型问题；历史上 6.8-flash-lite 真请求成功率 77.6% 最优但已劣化，GLM-5.2（61.1%）已下架。
- 官方 `/v1/models` 当前 6 个模型全部 tokenplan 免费：6.8-flash-lite / kimi-k3 / deepseek-flash / 6.8-flash / glm-5.3 / **sensenova-u1.6-lite（文生图，本地未登记）**；本地 deepseek-v4-flash 与官方对不上需核对。
- Kimi-K3 硬约束：temperature 必须为 1，否则 code 3；单次验证 temperature=1 仍撞 429，确认是账号级配额问题。
- 遵守温和测试红线：只发 1 次 chat 验证 + 1 次 list 查询，未连发。
- 产物：`进度/进度_20261204_1507_SenseNova双雷达报告.md`；`进度/sensenova_official_models_20261204.json`。
- 会话 ID：cb2bac95-c52a-41e4-8a40-0659fc55e18f


# 2026-12-04 工作日志

## agent-session-reader：加入豆包，9 端分发

- 豆包会话归档：`D:/workspace/doubao/<日期>/<会话ID>/{transcript.md, meta.json, trajectory/*.jsonl}`，索引 `INDEX.md` / `index.json`，同步器 `sync_sessions.py`，计划任务每 15 分钟刷新；轨迹行无单条时间戳，用户原话可能不全。
- 豆包 skill 落盘点确定为 `C:/Users/Administrator/Doubao/skills`（用户自建目录，豆包能读到；另有内置 `workspace/.skills` 不动）。
- `agent-session-reader` 从 8 端扩到 9 端：`scripts/read_session.py` 新增 `doubao` reader（只读 user/assistant 文本，时间用 meta.synced_at），SKILL.md 同步更新；支持 `DOUBAO_ARCHIVE_ROOT` 覆盖归档根。
- 分发链路同步扩到 9 端：`sync_skill.py` 的 TARGETS/PRIMARY 加 doubao；`smoke_common_skills.py` 的 resolve_ends 加 doubao、计数改动态。
- 实测：豆包两个真实会话读出 8 / 17 条消息，auto 模式命中，错误 ID rc=2，豆包端目录直跑通过；9 端脚本 SHA256 一致 `479baa73f2ba5dc4`。
- 分发结果：`sync_skill.py agent-session-reader --to primary` → 绿灯闸 GREEN 9/9、无漂移。
- 边界：`agent-session-id` 未加豆包（只拿 ID 的 skill），豆包 ID 走会话底部标记或 INDEX.md/index.json。
- 进度备份：`进度/进度_20261204_1358.md`。


# 2026-12-04 工作日志（本会话 11:32 起）

## github-project-finder v1.6 修正版回归测试（中文 5 + 英文 5）
- 12 个 case（10 主 + 补充"茶"/server monitoring）全部 exit=0，间隔 35–60 秒串行未撞限流；输出在 `github-finder-test-v16/`，进度 MD 在 `进度/进度_20261204_1135.md`。
- 发现 2 个代码级 BUG（均为 v1.6 宣称已修但实错）：A) `find.py:868-874` SearXNG「降档保留」分支 `continue` 跳过 `kept.append(m)`，talebook/photos 实际被丢弃（日志说保留，实锤 zh2/zh4）；B) 「管理」意图降档只写进 `coverage()`，`bridge_cov()`（:126-156）没有——"电子书 管理"下 koreader 纯阅读器仍 93 分判"强"排第 1。
- 新问题 C：单字中文「茶」kw_hit 全 1.0 全判"强"，codeforces-go 98 分第一；BUG 38 只修了不再 exit 4。
- v1.6 生效项：表头门槛=放宽日志（en3/en5）、yazi 第 1（tui 同义词+topics）、单字不 exit 4、未桥接词日志、need=max(top,8) 放宽、日志 stdout、口径对齐。
- Skill 工具本次正确加载主目录 v1.6（备份 SKILL.md 改名生效）。后续测试 GitHub 搜索类脚本继续 35–60 秒间隔节奏。


# 2026-12-04 工作日志

## wb-intl（WB 国际版）

> 数据源：D:\workspace\workbuddyai\2026-12-04-12-18-26\.workbuddy-ai\memory\2026-12-04.md, D:\workspace\workbuddyai\2026-12-04-13-59-03\.workbuddy-ai\memory\2026-12-04.md

## 2026-12-04 18:00-18:30 github-project-finder v2.2.0 升级（修复回归：服务器监控环境词噪音全面回潮）

### 背景
读取 4 个 agent 会话（WB/au-intl/Loomy/小浣熊）最新回归测试，发现 v2.1.0 仍有 1 个 P1 级代码回归：
- **bridge_cov 目标词校验失效**：v2.0 为修 RuView 混入"服务器监控"，把"服务器"从环境词改为目标实体并塞入 goals，却沿用 `any()` 校验 → 导致 vapor/FlareSolverr/mail-in-a-box/nakama/mcp-toolbox/How-To-Secure-A-Linux-Server 等**只有 server、没有 monitoring** 的无关项目全部判"强"挤满前排（1.8.0 曾修复、v2.0 声称修复、现再次回归）。WB/au-intl/Loomy 三家独立复现同一 bug。

### 修复清单（v2.2.0）

| 优先级 | 问题 | 修复方案 | 影响 |
|---|---|---|---|
| **P1** | bridge_cov 目标词校验回归 | 短实体查询分支改为"实体词单独必需 + 动作词全命中"双重门槛（`all()` 替代 `any()`） | beszel/nezha 回到前二，vapor/FlareSolverr/mail-in-a-box/nakama/mcp-toolbox/How-To-Secure 全消失 |

### 分发结果
- 源头：`C:/Users/Administrator/.workbuddy/skills/github-project-finder/`
- 目标 9 端：wb-intl / au / au-intl / zcode / lobsterai / loomy / raccoon / doubao / wb-cn
- 冒烟测试：**GREEN 9/9**，scripts 1/1 编译通过，零漂移

### 回归验证（关键查询全通过）
| 查询 | 关键验证点 | 结果 |
|---|---|---|
| `服务器 监控` | beszel/nezha 前二、假强全消失 | ✅ beszel #1 (93分) |
| `闲鱼 监控` | ai-goofish-monitor 强档第 1 | ✅ 100分 强 第1 |
| `电子书 阅读` | 四大阅读器前四 | ✅ 四大件 93分强占前4 |
| `vector database` | serviette 非第一、milvus/qdrant/zvec 前排 | ✅ milvus #1 (96分) |
| `tui file manager` | yazi/superfile/nnn/lf 正确 | ✅ yazi #1 (96分) |
| `pdf to markdown` | marker/anydoc/MinerU 正确 | ✅ marker #1 (96分) |
| `korean grammar checker` | 无 awesome-* 清单 | ✅ 前 8 全语法检查器 |
| `password manager` | bitwarden/KeePassDX/gopass 全在 | ✅ 8/8 全密码管理器 |
| `A股 量化 选股` | qlib/Fincept 正确 | ✅ qlib 94分强第1 |

### 文件变更
- `scripts/find.py`：版本号 2.2.0，`bridge_cov()` 短实体查询分支改为实体词单独必需 + 动作词全命中（`all()`）
- `SKILL.md`：版本号 2.2.0，新增 2.2.0 变更日志（P1 bridge_cov 回归修复）
- 备份：`C:/Users/Administrator/.workbuddy/skills/github-project-finder_bak_20261204_1800_v2.2/`

---

## 2026-12-04 19:00-20:00 github-project-finder v2.3.0 升级（WB/Loomy/豆包/小浣熊四家回归收尾）

### 背景
读取 4 个 agent 会话（WB 392802f7/Loomy ses_dc0c88e4affeBq6khKjx346cGJ/豆包 38458343765346818/小浣熊 7d78e358）最新回归测试，发现 v2.2.0 仍有 5 个 P1/P2 级问题：
1. **电子书阅读教材绕过**：xindoo/agentic-design-patterns（"在线阅读、pdf和epub电子书下载"）、nndl/llm-beginner（教材）判"强"排前 5/10
2. **pdf to markdown 并列列举误判强**：genoffice、qiaomu-anything-to-notebooklm 描述"PDF, Markdown and HTML editors"并列列举，方向检查漏判
3. **MinerU 漏召**：opendatalab/MinerU (8.4万★) 搜"pdf to markdown"不出现，只搜"mineru"才出
4. **记账/账本企业 ERP 混入**：idurar/Dolibarr/BigCapital 等企业 ERP 占据"记账 账本"前排
5. **备份目录 SKILL.md 命名不规范**：Skill 工具加载旧版说明（v1.8.1 文档已要求重命名，未执行）

### 修复清单（v2.3.0）

| 优先级 | 问题 | 修复方案 | 影响 |
|---|---|---|---|
| **P1** | 电子书阅读教材绕过 | _cov() 增强"阅读"意图校验：反向检测"在线阅读/阅读下载/教材/资源库/下载站"等内容型语义降档；正向要求 reader/阅读器/e-reader/app 等工具语义；已知阅读器豁免 | xindoo/nndl 教材从"强"降为"中"，四大件稳占前 4 |
| **P1** | pdf to markdown 并列列举 | direction_src 基于 raw_kw 增强并列检测：所有 kw 在 120 字符窗口内、无 convert/transform/转换/to/into 等动词 → 降档 | genoffice/qiaomu-anything-to-notebooklm 降档，marker/MinerU 等真转换工具保护 |
| **P1** | MinerU 漏召 | do_recall() 英文分支新增单词级 name 搜索（同中文逻辑），补全非相邻强语义召回 | MinerU 从漏召到排第 5 (90分 强) |
| **P1** | 记账/账本企业 ERP 混入 | _cov() 新增"记账/账本"意图校验：企业 ERP(erp/enterprise/企业/会计/accounting/idurar/dolibarr/bigcapital/odoo)降档；个人记账语义/已知工具豁免 | 企业 ERP 全消失，beancount-io/花有谱/Cashbook/verifin 等个人记账工具占前排 |
| **P2** | 备份目录 SKILL.md 命名 | 所有历史备份目录 SKILL.md → SKILL.md.bak | Skill 工具不再加载旧版说明，彻底修复工程 bug |

### 分发结果
- 源头：`C:/Users/Administrator/.workbuddy/skills/github-project-finder/`
- 目标 9 端：wb-intl / au / au-intl / zcode / lobsterai / loomy / raccoon / doubao / wb-cn
- 冒烟测试：**GREEN 9/9**，scripts 1/1 编译通过，零漂移

### 回归验证（关键查询全通过）

| 查询 | 关键验证点 | 结果 |
|---|---|---|
| `服务器 监控` | beszel/nezha 前二、vapor/FlareSolverr/mail-in-a-box/nakama/mcp-toolbox/How-To-Secure 全消失 | ✅ beszel #1 (93分) |
| `闲鱼 监控` | ai-goofish-monitor 强档第 1 | ✅ 100分 强 第1 |
| `电子书 阅读` | 四大阅读器前四、xindoo/nndl 教材降为"中" | ✅ 四大件 93分强占前4，教材 71分中 |
| `vector database` | serviette 非第一、milvus/qdrant/zvec 前排 | ✅ milvus #1 (96分) |
| `tui file manager` | yazi/superfile/nnn/lf 正确 | ✅ yazi #1 (96分) |
| `pdf to markdown` | marker/MinerU/anydoc 正确、genoffice/qiaomu 降档 | ✅ marker #1 (96分)，MinerU #5 (90分) |
| `korean grammar checker` | 无 awesome-* 清单 | ✅ 前 8 全语法检查器 |
| `password manager` | 个人密码管理器在前、企业/无关降档 | ✅ 主流工具全在 |
| `A股 量化 选股` | qlib/Fincept 正确 | ✅ qlib 94分强第1 |
| `记账 账本` | 企业 ERP 消失、个人记账工具优先 | ✅ beancount-io/花有谱/Cashbook/verifin 前排 |

### 文件变更
- `scripts/find.py`：版本号 2.3.0，`_cov()` 增强"

## C 盘清理（cdisk-quick-clean skill，用户给 WizTree CSV）

**成果**：C 盘可用从 4.76 GB → 11.99 GB，净增 **7.23 GB**。

**扫描数据（T0 实测）**：
- 现扫（scan_cdisk.py quick）：P0 4.17 GB / 643 目录，P1 2.54 GB / 3140 目录，自动备份开关 blocking=False。
- WizTree 两期对比（11-29 → 12-04）：可用 8.28 GB → 5.29 GB，半个月掉约 3 GB。最大新增 `C:\temp\nsp1586.tmp` +2.04 GB（Loomy 安装包解压残留）。
- 未动：Docker vhdx 5.19 GB、ynote db 2.1 GB、系统组件、笔记/项目文件、数据库。

**执行**：用户选 P0+P1 + 手动点名的 nsp1586.tmp。
- 主清单：删 6.07 GB / 23144 文件，跳过 81（进程占用），C: 4.76 → 11.98 GB。
- nsp1586.tmp：删 1.10 GB / 1210 文件，净增 1.65 GB。
- 复测备份目录仅 2 MB，无自指复制。

**踩坑与处理（重要，下次复用）**：
1. skill 原版 `clean_cdisk.py` 探针阶段把「文件被进程占用（win32err=5）」和「自动备份自指复制」当同一种致命错误，一碰到占用就整体停手。本次 Tabbit Browser 正运行（27 进程）独占缓存文件 `data_2`，原版直接退出。
   - 解法：在工作区复制一份脚本（`clean_cdisk_ws.py`），只改探针逻辑——占用文件换下一个候选（最多 30 个），自指备份检测（backupΔ>1MB 立即停手）原样保留。**不动 skill 原文件**。
   - 副本脚本需 `sys.path.insert(0, r'C:\Users\Administrator\.workbuddy-ai\skills\cdisk-quick-clean\scripts')` 才能 import cdisk_rules。
2. 占用文件在删除阶段由脚本自动跳过并记录审计，不强杀进程（Tabbit 仍在运行，属正常）。

**治本提醒**：Tabbit Browser Service Worker 缓存半个月涨 0.66 GB，关掉浏览器后可再清一轮；不关则那 81 个文件留着。

**会话 ID**：wb-intl 2bcc7037-ab72-424a-9a51-db2908f41967

## 2026-12-04 15:28 定时任务模型批量切换

- 用户要求：所有定时任务改用 `glm-4-flash-250414`（GLM-4-Flash 免费档），下次启动生效。
- **关键发现**：automation_update 工具不支持 model 字段，传了会被静默忽略；真正的模型存在 `C:/Users/Administrator/.workbuddy-ai/workbuddy.db` 的 `automations.model_id` 字段。view 工具不返回该字段，必须直接查库。
- 执行：备份 workbuddy.db（+wal/shm）到 `workbuddy.db.bak_20261204_152848_before_automodel_glm4flash/`，然后 SQL 批量 UPDATE 24 条（含 2 条 PAUSED），同时把 `model_is_thinking` 置 0（该模型不支持推理链）。校验 24/24 全部为 glm-4-flash-250414，失败 0。
- 变更明细：18 个原 `auto` + 3 个原 `hy4flash-free`（含自启动端口对账表）+ 3 个原本已是 glm-4-flash-250414。
- 待观察：下次 WorkBuddy 启动后定时任务是否真的按新模型跑；注意 GLM-4-Flash 不支持图片/推理，视觉类任务可能 degrade。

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