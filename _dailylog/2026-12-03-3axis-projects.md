---
layout: default
title: 项目流 · 2026-12-03
date: 2026-12-03 23:30:00 +0800
---

## wb-cn（WB 国内版）

> 数据源：D:\AI work\workbuddy\2026-12-03-16-58-09\.workbuddy\memory\2026-12-03.md

## 找回新能源车选型文档（Tabbit / 豆包）
- 用户要找回以前连续问 Tabbit 和豆包"哪些新能源车符合要求"时保存的文档，限定 D 盘。
- 已定位：`D:\06_下载\HDDownload\` 下 11 份相关文件（6 个 tabbit_* Markdown、3 个 tabbit-table CSV、选车.pdf、选房车.pdf），时间跨度 2026-07-07 至 2026-10-05，需求从二手燃油床车演变为纯电网红床车（60度+/2C+/外放电/双人纵躺/横宽1.4m+）。
- 选车.pdf 与选房车.pdf 为图片版 PDF，本机无 OCR 引擎；元数据 `/Title (tabbit_*` 确认是 Tabbit 导出，非豆包。
- 豆包侧未发现 D 盘独立选车文档；`ai\分享对话-豆包.png` 是买房建议，与车无关。
- 详细清单与可复现命令见 `D:\AI work\workbuddy\2026-12-03-16-58-09\进度\进度_20261203_1705_找新能源车选型文档.md`。

## wb-intl（WB 国际版）

> 数据源：D:\workspace\workbuddyai\2026-12-01-17-08-40\.workbuddy-ai\memory\2026-12-03.md, D:\workspace\workbuddyai\2026-12-03-11-32-15\.workbuddy-ai\memory\2026-12-03.md

## github-project-finder skill 从方案到落地分发

**成果**：新建 skill `github-project-finder` v1.0.0，已分发到 8 个 agent（绿灯 8/8 通过）。

**位置**：
- 源头（WB 国际版）：`C:\Users\Administrator\.workbuddy-ai\skills\github-project-finder\`
- 结构：`SKILL.md` + `scripts/find.py` + `references/边界说明.md`
- 已分发：wb-cn / wb-intl / au / au-intl / zcode / lobsterai / loomy / raccoon

**做法**：双路召回 —— GitHub 三路查询（name/topic/readme）+ 用户自建 SearXNG 清单挖掘，合并去重后按 活跃度/命中路径/star对数/许可 打分。

**11 个真实需求实测，修了 10 个 BUG**。最重要的几个坑（都写进 SKILL.md 了）：

1. **中文 + `in:name,description` 会让 `stars:`/`pushed:` 限定符整个失效** —— 返回 0 星项目。中文必须拆词、不带 `in:`、客户端兜底过滤。
2. **中文 `in:readme` 按单字匹配** —— 搜"房源"召回做饭指南（10万星）。中文禁用 readme 路。
3. **泛词毁召回** —— "管理/监控/商品/免费"会让电商系统 mall（8.5万星）排第一。内置 30 词 STOPWORDS。
4. **相关性校验不能硬删** —— Immich（12万星，desc 纯英文）被中文关键词判成不相关删掉，误杀比噪音严重。改三态：命中+6 / 不命中−20 / 判断不了0。
5. **star 必须对数刻度** —— 线性分档下 12万星和 4千星只差 4 分。

**不可修复的固有局限**（别再花时间调参）：
- 同义词无法自动扩展（talebook 写"个人书库"、CasaOS 写"Personal Cloud"）
- 中文项目常用英文命名（firefly-iii、Immich 中文搜不到）
- "找清单"和"做决策"不是检索问题（free-for-dev 14万星搜不到，留学选校 GitHub 没有）

**分发踩坑**：`sync_skill.py --to primary` 在源为 WB 国际版时会报 WinError 32（源=目标，自己复制自己）。解法：`--to` 明确列 6 个目标跳过 wb-intl，再手动 `cp -r` 补 wb-cn，然后跑冒烟测试确认 8/8。

**产出文档**：`D:\AI work\workbuddy\2026-12-03-20-36-43\进度\` 下 11 份（9 份需求结果 + 四方案裁决 + 工具边界说明）。

## github-project-finder v1.2.0：3号 回归又打出 6 个洞（同日第三轮）

3号 拿 10 个 case 打 v1.1，确认桥接是真胜利（电子书 calibre/koreader 全回来、pdf2md 6/6），
但打出 v1.1 新引入的洞。**最重要的一个是 P0：`docker 容器 监控 面板` 里电商系统 mall（8.5万星）排第 2。**

**根因是我自己加的那行** `if norm(bridge[0][0]) in text: return 1.0` —— bridge[0][0] 是"容器"，
mall 描述写"Docker容器化部署"，只是部署方式说明就白拿满分。

**v1.2 六条修复**：
1. **环境词 + 目标词**（核心）：`容器/服务器/nas/docker/k8s` 是"在哪儿跑"，不是"要什么"。
   同时存在环境词和目标词时，目标词必须命中，否则判 0 → mall 出局。
2. 中文描述命中不再给 1.0，改成参与位置加权；无 topic 背书时封顶 0.5；
   用户已写英文原词时中文词降为修饰权重。
3. 双词短语改**不带引号的 AND**（加引号只认严格相邻，docker monitoring 一条召不回）。
4. `gh_meta` 补洗 NOASSERTION —— BUG14 只修了 gh_search，SearXNG 路漏了，
   实测 KHunter 白拿 8 分（87.4 vs 79.4）。**文档写了规则、代码只实现一半**。
5. 英文 words 过滤 `len>=3` + EN_STOP —— `to` 命中 "Towards"，TradingAgents 靠这个混过 readme 门。
6. 冷门自动放宽：过滤后不足 5 条 → 不限星数 + 近 24 月重算。
   korean grammar 3→34 条（0 星的正确答案浮出）、watchlist 0→52 条。
7. 相关度 tier 折进分数（+12/0/−10）+ 输出加「相关」列 —— 之前 tier 当排序键导致
   「分」列不单调（68 排在 85 前面，看着像 bug）。
8. is_awesome 加 `cheat sheet`/`a collection of`/词边界 `\blist of\b`。

**验证**：docker监控 2/6→4/6（mall 消失）；pdf2md TradingAgents 消失；korean 0星答案浮出；
其余 13 个 case 全部无回退（照片备份/电子书/服务器监控/找房/A股/闲鱼/记账/电子相册/NAS/tui/password manager）。

**方法论**：三轮下来，我自己测出的都是"实现 bug"，agent 独立回归打出的都是"我没想到的组合"
（跨语言、环境词+目标词、冷门星数）。**每轮改完必须重跑全量 case**，
这轮我自己就两次把 Immich/mall 弄反了。

**分发**：8 端全 1.2.0（find.py 35109 字节），绿灯 8/8 GREEN 无漂移。
wb-cn 旧版备份 `github-project-finder_bak_20261203_2320`。

## github-project-finder v1.3.0：照 3号 参考实现重写放宽逻辑（同日第四轮）

用户问"升级到 1.2 了吗"时，v1.2.0 已分发过；但读完 3号 的 `github_find_v2.py`
后发现自己 v1.2 的两个修复是错的，补成 v1.3.0 并重新分发。

**BUG 23（我自己引入）**：v1.2 的"自动放宽"只在已召回池子里重筛，
但低星项目被 `stars:>100` 挡在 GitHub 那边，从来没进池子——等于没放宽。
且触发判据用召回池总数，池子被 readme 垃圾填满 → 永不触发。
修法：召回包成 `do_recall(min_star)` 可重跑；分级 `//5 → //20 → 完全去掉 star 限定`
（`stars:>1` 挡掉 0 星项目，最后一级必须去掉限定符）；触发改用过滤后结果数。
验证：watchlist --top 8 从 5 → 56 条，0 星答案浮出。

**BUG 24**：readme 全用引号短语，3-4 词英文需求几乎必然 0 命中（从 OR 过召回翻到过严格）。
修法：2 词用引号短语（精确），3 词以上用不带引号的 AND；desc 校验仍卡 0.3。

**验证**：照片备份/电子书/docker监控/找房/服务器监控/pdf2md/闲鱼 全部无回退。

**分发**：8 端全 1.3.0（find.py 35340 字节），绿灯 8/8 GREEN，跨端实跑通过。
wb-cn 旧版备份 `github-project-finder_bak_20261203_2345`。

## autoclaw-115（AutoClaw 1.15）

> 数据源：C:\Users\Administrator\.openclaw-autoclaw\workspace\memory\2026-12-03.md

## 每日收盘任务（自动化 698f5ddf…）
- 15:35 静默运行 `daily_zt_job.py`，15:42 完成，退出码 0。
- `D:\workspace\stock\stocks.db` 增量更新：新增 0 行，总 2914339 行，最新日 2026-12-03（覆盖重写 15582 行；主库与 workspace 副本为同一实体文件，跳过复制）。
- 涨停 88 家 / 炸板 27 家 / 炸板率 23.5%；最高 6 板（常山北明 000158），梯队 6板×1、3板×1、2板×12、1板×74。
- 生成 `涨停天梯/今日涨停天梯.html`（旧版存档为 涨停天梯_261201.html），并更新 `选股/实时选股监控.html`。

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