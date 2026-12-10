---
layout: default
title: 项目流 · 2026-11-28
date: 2026-11-28 23:30:00 +0800
---

## wb-cn（WB 国内版）

> 数据源：无

（该 Agent 当天日志中未检出此类段落）

## wb-intl（WB 国际版）

> 数据源：D:\workspace\workbuddyai\2026-11-28-12-23-45\.workbuddy-ai\memory\2026-11-28.md, D:\workspace\workbuddyai\2026-11-28-13-29-43\.workbuddy-ai\memory\2026-11-28.md

## Inkstone 自托管笔记复刻（17:30~ 进行中）

- 目标：复刻 shuaiplus/inkstone，域名 `blog.780.de5.net`，把 slg.de5.net（越南主机 dataonline.vn 的 WordPress blog）三轴文章全量迁入，并建立持续同步。
- **方法论纠正**：用户明确要求「定位历史项目先查项目星图」，已写入用户级 MEMORY.md（starmap-locator skill）。本次先查星图确认了 slg 发布体系（p57/p154）与实际凭证位置。
- 源码：fork 到 `github.com/w662000/inkstone`，本地 `D:/workspace/workbuddyai/2026-11-28-17-30-04/inkstone`。部署配置已提交并 push（commit 520b032）。
- CF 资源：D1 `inkstone-db`（id 4c0c2d81-3aba-4325-867c-479fb4223c14）；KV `inkstone-files`（d9eabd97cb6e4a248a2be621e56c6fd9）、`inkstone-oauth`（56f16ec7b9864570b095db0fedef386f）。账号 wxatp2022@gmail.com / 26c96cfb91f45e14a836f37f17b467e5，zone 780.de5.net。
- 部署：Node v24（Hermes 自带 `C:/Users/Administrator/.hermes/node/node.exe`，系统 node 是 v22 不满足项目 engines ^24.15.0）。`npm run build:kv` → `npx wrangler deploy --config dist/inkstone/wrangler.json`。域名绑定经 CF API 确认 enabled=true、cert 已签发。
- **cron 坑（T0）**：Free 账号全账户最多 5 个 cron 触发器，原项目默认 `["0 * * * *","15,45 * * * *"]` 报 10072（qa 1 + webmon 1 + youdao-brief 2 已占 4）。合并为单个 `*/15 * * * *` 后部署成功。注意：routes 必须放在生成 JSON 顶层，vite 插件会把 TOML 里 `[assets]` 后的 routes 嵌进 assets 子段，需手工修正 dist/inkstone/wrangler.json。
- 额度账（T0 官方 2026-11）：Workers Free 10万请求/天；D1 Free 写 10万行/天、读 500万行/天、存储 5GB、最多 10 库；KV 写 1000/天（只存附件/OAuth，笔记正文走 D1）。767 篇纯文本导入估算几万行写入，安全。
- 文章：`slg_posts/` 767 篇（工作日志151/项目流270/技术点346，比 11-26 日志的 344 又多 2 篇——印证需持续同步）。WP REST API 全量分页 + html2text 转 MD，脚本 `scripts/fetch_slg_posts.py`。
- 导入：`scripts/import_to_inkstone.py`，owner 账号 `inkstone`（密码存 `inkstone_owner_credentials.json`，勿外泄）。Inkstone API 要点：非 GET 请求必须带 `X-Inkstone-Client: 1`；note id 必须匹配 `/^[0-9a-hjkmnp-tv-z]{26}$/`；POST /api/notes 带 id 即幂等，PATCH 需先 GET 拿 rev。
- 自动化：已建 `56ea48d7-ea14-4fab-a5a9-bfc43ca45e94`「Inkstone 笔记库 · slg 三轴增量同步（每日 06:30）」，跑 `scripts/sync_slg_to_inkstone.py`，单次写上限 100 篇。
- **本机网络坑**：代理 `127.0.0.1:7062` 对新建 Worker 域名（blog.780.de5.net / *.workers.dev）间歇性返回 502，直连 CF Anycast IP 也被环境挡。导入脚本靠 4 次重试扛，速度降到约 12 篇/分钟。部署本身走 wrangler+代理正常。
- **完成状态（19:20）**：全量导入 DONE `created=765 skipped=2 failed=0 total=767`。D1 共 769 篇（767 导入 + 2 起始笔记），1 个用户。新版同步脚本验证：重跑 `created=0 skipped=767 needs_update=0 failed=0`，幂等生效、文章均已最新。
- 修过的坑：`sync_slg_to_inkstone.py` 的 needs_update 用旧 key 格式 `slg000013` 查台账，实际 key 是 26 位 ID，导致误报 767 篇待更新；改为 import `note_id()` 生成正确 key 后归零。
- 源数据质量：767 篇里 6 篇（早期 autoclaw-2026-08-07/12/13 及其技术点版）含源站遗留 mojibake（U+FFFD），本地 MD 与线上 D1 一致，忠实保留未擅自改写。
- 验证：MCP 端点正常——`/.well-known/oauth-authorization-server` 返回 200（scopes notes:read/write/trash），`/mcp` 未授权返回 401 + Bearer 挑战。
- 登录

## 用户五点批评后的返工（20:10~21:00）

用户指出 5 个问题并要求修复：①定位项目要先查星图（已记）②找到项目后没深挖——三轴 md 原件就在本地，我却绕道 WordPress 抓取回转 ③6 篇 mojibake 要用本地正常文档重发 ④Inkstone 发布要并入四端发布，不另起新定时任务 ⑤兜底也要并入 4 端 failover。

- **三轴 MD 原件真身**：`D:/AI work/daily-note-blog/_dailylog/`（工作日志 127 篇）+ `_handoffs/`（技术点 322 + 项目流 276 篇）；四端发布脚本：`D:/AI work/workbuddy/handoff/` 下 handoff_flow.py（项目流）、techpoint_flow.py（技术点）、slg_blog_publish.py（SLG 落点）、publish_daily_summary.py（工作日志）；slg_blog_publish.py 的 AXIS_SOURCE 即源文件映射。
- **新建 `inkstone_publish.py`**（handoff 目录）：本地 MD 原件直发 Inkstone，G1~G5 幂等（G1 游标全量对账 + G2 标题三级归一判重[原题/norm/aggressive 去轴词] + G3 默认 20 篇熔断 + G4 inkstone_ledger.jsonl 台账 + G5 audit 只读报告）。判重解决两类标题差异：WP EN DASH/弯引号排版 + 「交接文档 · autoclaw-工作日志-2026-08-08」vs WP「autoclaw-2026-08-08」。三轴 dry-run 验证：techpoint 322 全跳过、handoff 276 全跳过、dailylog 119 跳过 + 5 真缺失。
- **并入发布链路**：techpoint_flow.py publish 加第 7 步调 inkstone（axis=techpoint）；handoff_flow.py publish 加 _run_inkstone()（axis=handoff）；dailylog 轴由 failover 补发命令覆盖。均已 py_compile + dry-run 验证。
- **failover automation（6920caf0）prompt 已更新**：核验加三轴 audit 命令，补发加 inkstone_publish.py sync 命令，写明限流 429 处理与「绝不从 WP 抓取回转」。
- **撤销独立 automation** 56ea48d7（每日 06:30）已删除。
- **6 篇 mojibake 全部修复（远端验证 bad=0）**：13/17/390/393 用本地正常原件 PATCH；18/398 源头是 AutoClaw memory/2026-08-13.md「前 23 行 UTF-8 + 后 92 行 GBK」混合编码，按行拆字节 utf-8→gb18030 解码无损还原（方法已记入用户级 MEMORY.md）。注意 WP 站上这 6 篇仍是坏的，Inkstone 是唯一干净副本。
- **dailylog 补发 5 篇**（2026-11-23~27，WP 站也没有）：sync --axis dailylog 成功；复跑 0 写入验证幂等；audit：remote_notes=774、techpoint 台账 346 条、missing 0；legacy 台账 767 条已合并进 inkstone_ledger.jsonl（轴名英文化）。
- **密码事件**：20:39 用户编辑器误改凭据文件把 24 位随机密码覆盖，用户要求改成他设的新密码。旧密码明文已丢，走「本地 scrypt(N=16384,r=8,p=5) 算新 hash → 备份旧 hash 到 inkstone_password_hash_backup_20261128_2050.txt → wrangler d1 execute UPDATE users」完成，新密码 API 登录 200 验证通过。教训：dry-run 每次都登录会撞登录限流（约 12 次/10 分钟），429 必须退避等待严禁循环试探；Inkstone 直接改 hash 需与其 scrypt 算法完全一致。
- all_notes 统计口径 bug（归一 key 计入篇数 → 2127 虚高）已修：真实笔记列表与判重 lookup 分离，audit remote_notes=774 正确。
- 备份：改动前 techpoint_flow.py / slg_blog_publish.py 已备份至 `handoff/_bak_inkstone_20261128_2012/`（diff 校验一致）。inkstone_publish.py 落在 workbuddy 目录（无 git），如需入库后续处理。

## 曦码热词库挂载（5000 高频词）

- 词库：`%APPDATA%\xime\rime\hotwords.dict.yaml`（5000 条，权重 1138~424548，原是曦码 ext 词库提取的高频词；已在 `.registry.yaml` 的 local.files 里登记）。
- **踩坑：不要用 `translator/packs` 挂载**。试过 `pinyin_simp.custom.yaml` 里 `translator/packs/+: hotwords`，部署后 `hotwords.table.bin` 只有 3.5K 空表，日志 5000 条全部 `dropping entry ... invalid syllable`。原因是 packs 编译用的音节表不对 + 内置 schema 里 `user_simp` 空引用（`neither pack source file user_simp.dict.yaml nor a prebuilt table exists`）干扰。补占位词典/prism 缓存也没救，已全部撤销。
- **正确做法：`import_tables` 并入主词典**。改 `pinyin_simp.dict.yaml` 头部 `import_tables:` 加一行 `- hotwords`（与内置 `- pinyin_simp_ext` 并列）。该文件在 `.registry.yaml` 的 builtin.files 里，**必须同步更新其 sha256**（旧 f41b82a1… → 新 ceeb15a8…），否则曦码启动会还原。
- 验证：部署后 `build/pinyin_simp.table.bin` 从 11318780 → 11370952 字节（+52K），日志 `dropping entry` 归零。用户实测高频词（我觉得/是一个）与冷门词（欧米茄/苏亚雷斯/阿尔萨斯/西南大学/用户画像）均能出候选，确认生效。
- 备份：`pinyin_simp.dict.yaml.bak_20261128_1355`、`.registry.yaml.bak_20261128_1356`、`pinyin_simp.custom.yaml.bak_20261128_1340`。
- 残留（无害）：部署日志仍报 `user_simp` 空引用（内置 schema 写死）和 `pinyin_simp.userdb/LOCK` 占用（服务运行中），均不影响使用。
- 网上开源词库调研：《现代汉语常用词表（第2版）》GitHub `ProMax-Ultra/chinese-words`（9 星，2026-07 更新，有带拼音 txt）可作备选，但与现有热词大量重复、按词表顺序非真实词频，未采用。


# 2026-11-28 工作日志

## autoclaw-115（AutoClaw 1.15）

> 数据源：无

（该 Agent 当天日志中未检出此类段落）

## zcode（ZCode）

> 数据源：C:\Users\Administrator\.zcode\cli\db\db.sqlite

（该 Agent 当天日志中未检出此类段落）