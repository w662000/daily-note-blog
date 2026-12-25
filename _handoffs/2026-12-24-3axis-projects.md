---
layout: default
title: 项目流 · 2026-12-24
date: 2026-12-24 23:30:00 +0800
---

## wb-cn（WB 国内版）

> 数据源：D:\AI work\workbuddy\2026-12-24-10-39-43\.workbuddy\memory\2026-12-24.md

（该 Agent 当天日志中未检出此类段落）

## wb-intl（WB 国际版）

> 数据源：D:\workspace\workbuddyai\2026-10-29-16-13-56\.workbuddy-ai\memory\2026-12-24.md, D:\workspace\workbuddyai\2026-12-24-10-41-17\.workbuddy-ai\memory\2026-12-24.md

## 追加：github-project-finder 补齐到 DSH + 星图幽灵节点清理（11:28）
- 用户拍板「DSH 装啊 他才是正宗8个常用端之一」：已把 github-project-finder 推到 DSH 并 `--to primary` 全核对，8 常用主端 8/8 覆盖、加豆包共 9 个安装端整目录哈希与 wb-cn 完全一致。DSH 实跑 `find.py "web search"` rc=0（82 候选）。
- 注意：github-project-finder 未加入 28 个 `is_shared` / smoke 清单（用户未要求改核心共有标记）。
- `sync_skill_starmap.py` 的 `rebuild_data()` 新增清理 cover==0 且名字含 bak 的幽灵节点规则，清掉 14 个历史 bak 幽灵节点（325→311 节点），已重建并同步 8 份 HTML/JSON + AutoClaw 国际版查看副本 + 豆包数据副本；round2_final_verify 复跑仍全 PASS。

## GratisVPS 下单协助（2026-12-24 晚）
- 用 Tabbit CLI 接管用户标签页（task: `GratisVPS申请`，profile Default selector `125F55F41898B816@Default`）提交免费 VPS 配置。
- 转圈根因：前端按钮图标自带 `fa-spin` 常转动画；且后端对校验失败（如主机名已被占用 `The hostname you entered is already in use`）返回 **HTTP 500 + `<li>` 片段**，前端 AJAX 不解析，所以一直转圈不提示。
- 已解决：NS1=`ns1`、NS2=`ns2`，Hostname 改为 `jpvps7828`，Location=`Japan (1Gbps)`，OS=`Ubuntu 24.04`，Root 密码保留用户自己填的，提交返回 200 进购物车，金额 `$0.00 USD`。
- 最终结果：经用户明确指示用美国生成地址代填并完成下单。生成器用 SearXNG 搜到 `meiguodizhi.com`，美国地址：Gerry Jarl / 615 Geneva Street, New York, NY 10007 / 917-610-1181。邮箱填了用户本机 git 邮箱 `wxatp2022@gmail.com`（为了能收验证邮件）。网站账户随机密码已和订单号、地址一并写入本地文件 `gratisvps-account-credentials.txt`（勿写入记忆库）。
- 订单号 `3477899649`，$0.00 下单成功（确认页 `cart.php?a=complete`）。后台服务列表显示 `KVM VPS Free Trial / jpvps7828` 状态 **`Free Account - Pending`**，且有横幅要求**到邮箱点链接验证邮箱**。已 `finish` 释放 Tabbit 标签页停在 `clientarea.php?action=services`。下一步等用户点完邮箱验证链接后再查是否变 Active 及 IP/密码开通邮件。
- 验证后复查（12-25 00:20）：邮箱验证已通过（横幅消失），但服务仍为 `Pending`（Active=0）、0 张账单、Next Due Date `0000-00-00`。发件记录仅有 1 封订单确认信且后台 `viewemail.php?id=71951` 报 500 空白；工单列表 `supporttickets.php` 也报 500。官方教程视频 `https://gratisvps.net/a/activationvps.mp4` 是**假占位文件**（MP4 元数据写 `This is a test box, please ignore`，内容全是填充字节），KB 里“Go To Activation”按钮只是跳 `https://gratisvps.net/`（登录后又跳回 clientarea）。公告 `/manage/announcements/3/Important-for-Free-VPS-Users.html` 规定：禁止挂 VPN/代理下单（否则取消）、需真实邮箱、需验证邮箱。综合判断该站疑似靠免费 VPS 引流 Google AdSense、交付能力/系统质量极差，已建议用户不再浪费时间、别充值。用户 Gmail（wxatp2022@gmail.com）里可能实际收到了邮件正文，但后台看不了。

## 项目星图夜间汇报自动化（22:45，会话 f22d3fe9）
- 11:00 计划任务正常（34.7s），未补扫。项目星图 268→270（+2：p465 wb-intl·audit、p466 wb-intl·bot-hosting-auto-renew），日期前推 22，发现单元 199，指纹补获 4（强1/弱3 全落已入图单元），HTML 八端 SHA256 一致。
- skill-backups/2026-12-24（本日技能治理零删除搬迁目录）的 modified_orig 副本被扫进候选——扫描器 EXCLUDE 未覆盖 skill-backups 目录名，与 skill星空图-全量.html 一起待加排除。


# 2026-12-24 工作日志

## ai-learning-coach skill 落地 + 3 个共有 skill 补教学四件套 + 8 端分发 + Docker Compose healthcheck 五步验收

- 新建 skill `ai-learning-coach`（wb-cn 源：`C:\Users\Administrator\.workbuddy\skills\ai-learning-coach\`，8 端同哈希 `a189b31ddf`）：
  - `SKILL.md`：触发条件、三条铁律、五阶段状态机（diagnose/roadmap/socratic/exam/review）、每阶段退出条件（主动输出项必须带 ≥8 字符证据）、5 组提示词、3 坑+2 边界检查清单、错误日志表头、复习卡 JSONL schema（question/answer/one_line_why/error_source/next_review_at + 可选追踪字段）。
  - `references/`：prompts.md / state-machine.md / pitfalls.md；`templates/`：learning_plan.md（5 个 `` 标记）、learning_errors.md。
  - `scripts/coach.py`（纯标准库）：init/status/check/advance/log-error/add-card/import-cards/due/reveal/grade/stats/validate/smoke；数据类退出条件（errors_logged/cards_10/schema_valid/schedule_set）在 advance 时实时核验；`smoke` 自检 rc=0。
- 给分发量最高的 3 个共有 skill 补「教学四件套」（触发条件 / 30 秒冒烟 / 苏格拉底式 3 问 / 独立操作验收，答案放 `references/teaching.md`）：
  - `free-cli-caller`（15 端）、`searxng-web-search`（14 端）、`api-test-pitfalls`（14 端）；各新增 `scripts/teaching_smoke.py`（rc 0 绿 / 2 黄 / 1 红）。
  - 顺手修 free-cli-caller SKILL.md 里 `load_glm_key()` 正则 bug：`-\s*name:\s*glm-api\s*\n` 的 `\s*` 吞掉换行导致匹配失败、key 读空；改为 `[^\n]*\n` 写法（实测 glm 直连 0.4–1.2s 返回「正常」）。
- `smoke_common_skills.py` 升级 v2.2（备份在 `skill-backups\2026-12-24\teaching\`）：新增教学四件套门禁（3 个教学 skill 每端 SKILL.md 5 个标记 + teaching_smoke.py + references/teaching.md；源端实跑 teaching_smoke，0 绿 / 2 黄 / 1 红）；全量冒烟 28×8 绿 28 黄 0 红 0。
- 分发：`sync_skill.py` 推 primary（ai-learning-coach 7 目标 + 源 = 8 端）；3 个教学 skill 推 primary + 已装的 secondary 端（doubao/trae/qoder/qoderwork/joycode/atomcode/codebuddy），排除宿主元数据后全端单哈希一致。星图 `sync_skill_starmap.py --skill-only` 重建：312 节点，ai-learning-coach cover 8/8（未标 is_shared，未加入 28 核心共有清单）。
- 验收：`learning/docker-compose-healthcheck/` 用 coach.py 走完五步，产出 learning_plan.md（五段齐全）、learning_errors.md（7 条，根因 原理没懂 4 / 边界没考虑 2 / 操作手生 1）、review_cards.jsonl（10 张 schema 合法），validate PASS。事实依据：Docker 官方 workload-spec/startup-order 文档 + moby daemon/health.go（默认 30s/30s/3/0s/5s、exit 0 healthy / 非 0 失败、start_period 期内失败不计 streak、成功立即 healthy、unhealthy 不重启）+ docker/compose dependency_wait.go（无 healthcheck 报 `container ... has no healthcheck configured`）。
- 已建一次性自动化 `Docker Compose healthcheck 复习卡一周盲测`（id a7df8ffa-f33c-4b5a-86c3-28e71ee1d064，2026-12-31 10:00）做一周后盲测，回忆率 >70% 才算合格。
- 注：用户提到的「W3 的 smoke.yml」实际不存在（W3 是 12 周计划里尚未做的任务），本次把教学门禁并入现行真实门禁 `smoke_common_skills.py`。


# 2026-12-24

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