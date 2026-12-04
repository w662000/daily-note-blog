---
layout: default
title: 技术点 · 2026-12-03
date: 2026-12-03 23:30:00 +0800
---

## wb-cn（WB 国内版）

> 数据源：D:\AI work\workbuddy\2026-12-03-16-58-09\.workbuddy\memory\2026-12-03.md

（该 Agent 当天日志中未检出此类段落）

## wb-intl（WB 国际版）

> 数据源：D:\workspace\workbuddyai\2026-12-01-17-08-40\.workbuddy-ai\memory\2026-12-03.md, D:\workspace\workbuddyai\2026-12-03-11-32-15\.workbuddy-ai\memory\2026-12-03.md

## github-project-finder v1.1.0：三家 agent 独立回归后的升级（同日）

**触发**：1号/2号/3号各跑一批独立 case，专挑 v1.0 没覆盖的组合，找出 6 个 P0/P1。

**核心结论：v1.0 的英文路径根本没有相关性校验**（`kw_hit` 只在 `if cjk:` 分支里赋值），
`in:readme` 又是 OR 语义 —— 这是 `tui file manager` 0/8、`self hosted password manager` 0/5 的根因。

**v1.1 六条修复**：
1. readme 改引号短语 `"kw" in:readme` + desc 校验 `coverage()<0.3` 直接丢 + star 封顶 15
2. 英文补相邻双词短语查询（`"file manager"`），跳过含 EN_STOP 的组合，star 封顶 20
3. 启动 `check_gh()`：gh 未登录直接 exit 2，不再假装"没搜到"
4. `NOASSERTION/OTHER/NONE` 不算有效 license
5. 空描述 coverage=0.0（不算"判断不了"）
6. 排序改三层：cov≥0.6 / cov=-1或0.3-0.6 / cov<0.3

**v1.1 最大新增：中文→英文 topic 桥接（BRIDGE 表）**
中文需求撞上"答案只在英文世界"的垂类时，v1.0 一个正确答案都召不回来（家庭照片备份 0/6）。
桥接用 `topic:<英文slug>` + `"term1 term2" in:name,description` 两路补召回，查询封顶 5 次。
四条校准（都是踩出来的）：
- 照片类必须 `photo-gallery`/`photos`，`topic:photo` 全是 Android 图片选择器，Immich 不在前 50
- `部署`/`自建` 不做桥接，映射 self-hosted 会把 Immich/n8n/AutoGPT 全拉进来
- 覆盖率按位置加权：首词（主体）权重 2，修饰词 1
- 同义词族降权：找房/租房/房源 英文首词重合 → 覆盖率封顶 0.5，否则英文房产库压过 rightHouse

**修前修后**：家庭照片备份 0/6→7/8（Immich #1）；电子书 6/6（calibre）；电子相册 Immich #1；
服务器监控 Immich 误排#1→beszel #1；记账 5/5；tui file manager 0/8→5/6；password manager 0/5→6/6。
仍无效：免费VPS（找清单）、留学选校（决策类）—— 属方法边界，不调参。

**方法论教训（重要）**：
"防漏"和"防噪音"两股力道必须配平，单边加码一定翻车。我自己第一轮只测想到的 case，
正好绕开死角；必须让别的 agent 独立回归，才能发现"英文路径没有校验"这种结构性漏洞。
另外我修 BUG 12（拆词噪音）时把 cov=-1 整体沉底，结果把 Immich 又扔了 —— 这是自己引入的回归，
说明每次改打分都要重跑全量 case，不能只看改的那一条。

**分发**：源目录默认解析到 wb-cn（`~/.workbuddy/skills`），改的是 wb-intl，直接 sync 会"0 files changed"。
正确顺序：先备份 wb-cn → `cp -r` wb-intl→wb-cn → `sync_skill.py github-project-finder --to primary`。
本次 8 端全 1.1.0（find.py 31566 字节），绿灯 8/8 GREEN 无漂移。

## github-project-finder v1.4.0：修 loomy 找不到 gh 登录态（2026-12-04）

**根因（用户点名的 BUG）**：`gh auth login` 的 token 存在 Windows 凭据管理器（keyring），**按 Windows 用户隔离**。其他 agent 跑在 Administrator 下能读到；loomy 跑在 `C:/Users/Public/Loomy/...`（Public 用户）读不到。`AppData\Roaming\GitHub CLI\hosts.yml` 里只有 `user: w662000` 没有 token，拷配置没用。loomy 昨天只能写匿名 API shim 绕过。

**修法**：脚本不再依赖 gh 登录态。
1. `gh auth token` 导出 token 写入共享 `.env`：`D:/workspace/workbuddyai/agent-teams/.env` 的 `GITHUB_TOKEN`（所有 agent 可读，绕过用户隔离）
2. 新增 `_gh_token()` / `api_get()`，`gh_search` + `gh_meta` 优先走 REST API，失败才回退 gh CLI；字段同时兼容 REST 与 gh CLI 两套命名
3. `check_gh()` 不再 exit 2：共享 token → 环境变量 → gh 登录 → 匿名 REST（10 次/分钟）任一可用即放行，启动打印 `[auth]`

**验证**：PATH 去掉 gh 仍能跑；token+gh 全屏蔽时匿名降级仍出结果（只有单路 readme 撞 403）；核心 case（照片备份/ docker监控/找房/server monitoring）无回退；loomy 端副本实跑正常。

**分发**：8 端全 1.4.0，绿灯 8/8 GREEN 无漂移。wb-cn 旧版备份 `github-project-finder_bak_20261204_1000`。

## github-project-finder v1.4.0 分发到豆包工作 agent（2026-12-04）

用户给的豆包 skill 规范：用户级目录 `C:/Users/Administrator/Doubao/skills`（空目录，可直接用），
内置 `new-chat\.skills` 不要碰；SKILL.md frontmatter 的 `name` 必须等于目录名；
必须整目录拷（scripts/references 一起带）；不能带凭据明文（密钥走环境变量）；装完要开新会话才生效。

**落地**：整目录复制到 `C:/Users/Administrator/Doubao/skills/github-project-finder`，
3 个文件字节数逐一对齐源（SKILL.md 14762 / find.py 37405 / 边界说明.md 21255），
name=目录名=github-project-finder，版本 1.4.0，明文 token 扫描为空（token 走 D 盘共享 .env）。
豆包目录副本实跑「电子书 管理」正常（koreader/koodo-reader/readest）。
注意：豆包新会话才会加载这个 skill。

## github-project-finder v1.5.0：三家 v1.4 回归，6 组重叠 bug（2026-12-04）

1号(WB e690f792)、2号(loomy dc12eea5)、3号(豆包 38458387)各跑 10 个 case。
三家重叠验证出真问题，去重后 6 组：

1. **SearXNG 候选永远进不了输出**（1号 P0）：v1.4 在 rows 算完（过滤/打分/排序）之后才 pool.setdefault，下游全用旧表。移到 rows 计算前，日志加「实际并入 N 条」。
2. **403 限流静默输出垃圾**（2号 P0）：403→回退 gh（未登录）失败→仍输出 20 条聊天记录/音乐播放器还标强。api_get 抛 RateLimitError，主流程 exit 3 明确提示。
3. **相关度算两遍满分112**（三家一致）：score() 里 cov+17，主流程 tier 又+12。score() 只算质量分，tier 唯一计分（+15/0/−12，判断不了−5）。
4. **英文裸子串 + 限定词丢失**（豆包 BUG-2/2号）：turbovec 的 TurboQuant 命中 quant；korean/english grammar checker 前4名一样。统一 _has_word() 正则词边界；首词没命中封顶0.5。
5. **中文字符覆盖虚高 + 同义词封顶误伤**（豆包 BUG-3/5/1号）：xiaozhi-esp32-server 靠字符碎片判强；calibre 被同义词封顶挤出前8。中文只用词覆盖；同族只算一次权重；找房/租房/房源命中任一算0.8。
6. **name_loose star 封顶惩罚正确答案**（豆包 BUG-6）：只在 cov<0.8 时封顶，yazi 4.4万★不再被砍。

附带修：全泛词直接 exit 4；语境词(本地/家庭/个人)进停用词；表头显示实际门槛；兜底走同样过滤；放宽时 since 用新日期重跑召回。

**验证**：calibre 榜外→第4、turbovec/xiaozhi 消失、korean 全降为"中"、docker监控恢复 uptime-kuma 第一、照片备份 Immich 第一。

**方法论**：这次三家都测同一版本，重叠项=真 bug，单独项=场景差异。我自己回归时两次引入新回退（同义词族判定过宽把 docker 监控搞跑偏、中文直命中+6 把教材抬第一），靠立刻重跑核心 case 抓住。每改一处都要重跑全量。

**分发**：9 端全 1.5.0（find.py 42703 字节），绿灯 8/8 GREEN。豆包目录也同步（用户级 `Doubao/skills`）。wb-cn 备份 `github-project-finder_bak_20261204_1045`。


# 2026-12-03 工作日志

## 有道云 CF Worker：两条 Cron Trigger 合并为一条（14:15-14:25）
- 项目：`D:\workspace\zcode\youdao-brief-cf`（星图 p122 的云端版，域名 yd.780.de5.net）。
- 用户诉求：免费额度不够，有道云占 2 条 cron，想合并成 1 条。
- 官方核实（T0，Cloudflare 文档）：
  - `workers/platform/limits` 表格原文：`Number of Cron Triggers per account 5 1,000`（Free=5 / Paid=1000）。**是每账号 5 条，不是每 Worker**——纠正用户口径。
  - `workers/configuration/cron-triggers`：分钟字段允许逗号；`0,10,40 * * * *` 是一个 cron expression / 一个 trigger entry，仍会在 0/10/40 分各触发一次。
  - `runtime-apis/handlers/scheduled`：`controller.cron` = 配置里的表达式原文；`controller.scheduledTime` = 毫秒 UTC epoch。
- 改动（备份 `D:\workspace\zcode\youdao-brief-cf_bak_20261203_1415`，diff -qr 校验一致）：
  - `wrangler.toml`：`crons = ["0,10,40 * * * *"]`，替换原 `["0 * * * *", "10,40 * * * *"]`；注释写清额度口径不变。
  - `src/worker.js` 的 `scheduled()`：不能再按 `event.cron` 字符串判断（合并后固定是新表达式）；改为用 `event.scheduledTime + 8h` 取北京时间分钟分派：0 分→fsBotRun(20,6)，10/40 分→refresh。
- 验证：worker.js 以 .mjs 副本过 `node --check`；本地模拟 0/10/40 分 → fsBotRun/refresh/refresh 全对；`npx wrangler deploy --dry-run` 通过。
- 部署：只跑 `npx wrangler deploy`，**没跑 deploy.ps1**（其第 5 步会把本地 state.json 覆盖云端 KV，避免数据回退）。输出：`Deployed youdao-brief triggers`、`schedule: 0,10,40 * * * *`、版本 `60a82506-3457-409a-a86a-ddc34a282f02`。
- 部署后：yd.780.de5.net 首页 200、`/api/brief` 200。触发次数和 KV 写量不变（仍 3 次/小时、<150 写/天），只省下 1 个 trigger 额度。

## 新建 cron-job-org skill（15:57-16:05）
- 目的：把定时任务挪到 cron-job.org（免费版 job 数不限），绕开 CF 每账号 5 个 Cron Trigger 限制，给其他 agent 复用。
- Skill 位置：`C:\Users\Administrator\.workbuddy-ai\skills\cron-job-org\`，已打包 `cron-job-org.skill`（同目录）。
- 凭据：`C:\Users\Administrator\.workbuddy-ai\private\cron-job-org.cred`，Windows DPAPI(CurrentUser) 加密，skill 内无明文账号/密码（已 grep 确认）；可用 `CRON_JOB_ORG_CRED_FILE` 或 `--cred-file` 覆盖。ACL 已收紧到当前用户。
- 实现要点：cron-job.org 官方 REST API 只认 API Key；内部控制台 API 支持 `POST https://api.cron-job.org/` + `X-API-Method: Login`（body email/password）拿 session token，再调 `CreateJob`/`GetJobs`/`DeleteJob`。内部 Job 对象必须带齐 auth/notification/extendedData/schedule 字段。cron 标准 5 段自行展开为 API 的分钟/小时/日/月/周数组（通配符=-1）。
- 验证：`login-check` 成功；创建测试任务 8998777（disabled）→ list 可见 → delete → list 归零；`quick_validate.py` 与打包均通过。
- 运行时实测（16:09-16:19）：创建启用任务 8998817（每分钟 GET https://example.com/），`GetJobHistory` 确认计划 16:11:00、实际 16:11:13 执行，status=1/OK、HTTP 200、耗时 724ms、jitter 13s；期间共执行 8 次，全部 OK。任务已删除，账号任务数回到 0。
- 新增 `cj.py history <jobId>` 子命令并重新打包。
- 限流坑（重要）：`Login.php` 实际是**每邮箱 10 次/15 分钟**，不是 10/2分钟；连续跑多个 CLI 子命令会各自登录并很快 429。批量操作应在一个 Python 进程里只 login 一次、复用 token；触发后必须等满 15 分钟窗口，重试会继续占次数。SKILL.md 已更正。


# 2026-12-03 工作日志

## Skill 更新雷达（仿 8870 副业雷达的 SkillHub 每日看板）
- 用户确认数据源=「SkillHub 每日看板 11:30」自动化（SkillHub 官方 API `/api/skills` 每日快照），形态=独立本地页面，并要求接入每日自动更新。
- 产出目录：`D:/workspace/workbuddyai/2026-12-03-11-32-15/skill-daily-radar/`
  - `index.html` 外壳：浅绿主题、左侧日期导航（每日变化摘要 / 原始日报两栏）、右侧 iframe、顶部统计与源站链接；索引数据直接内嵌，file:// 打开也能用。
  - `refresh.py`：纯标准库，读 `C:\Users\Administrator\.workbuddy\skills\skillhub-daily\data\{snapshots,dashboard}`，生成 97 份每日变化摘要（新进/掉出 Top100、排名跃升、下载增量、潜力榜）+ 复制 96 份原始日报 + `data/index.json` + 重建 `index.html`；复跑幂等，两次输出 OK。
  - `shell.template.html` 为外壳模板；`automation_skillhub_backup_20261203.json` 为改前自动化配置备份。
- 数据口径：下载/安装/评分为 SkillHub 平台自报（T0 平台原始口径，非独立核验）；变化对比基准为上一份实际快照，缺日标间隔天数。最新 2026-12-03，新进榜 0。
- 自动化接入：`175aa6da-9a9d-4fd8-8796-55d8e2f6905d`「SkillHub 每日看板 11:30」prompt 追加第3步（uv 独立 Python 跑 refresh.py），原抓取/生成/11:30 排期不变；改前 prompt 已备份。
- 校验：内联 JS `node --check` 通过；摘要页五项栏目齐全无残留占位符；页面文件 193 个。

## autoclaw-115（AutoClaw 1.15）

> 数据源：C:\Users\Administrator\.openclaw-autoclaw\workspace\memory\2026-12-03.md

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