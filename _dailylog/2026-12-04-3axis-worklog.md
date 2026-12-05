---
layout: default
title: 多 Agent 工作日志 · 2026-12-04
date: 2026-12-04 23:30:00 +0800
---

# 每日工作总结 · 2026-12-04

> 说明：2026-12-04 当晚 23:30 的总结任务未产出（`_dailylog/` 无 12-04 三轴稿，记忆目录也无 12-04.md），本篇于 12-05 上午由兜底任务依据当日 12 个会话目录中的 15 份进度文件重建。当天主线是「github-project-finder 一天连跑 6 轮回归测试」。

## 一、今日完成事项

**主线一：github-project-finder 从 v1.4 一路测到 v2.2.0（全天 6 轮）**

1. 上午先用 v1.4 跑中英文各 5 例回归，10 条全部跑通，抓到 9 个问题：最狠的是「SearXNG 搜到的仓库被丢掉」（代码先算结果表、后写入候选池，顺序反了），其次是兜底路径绕过所有过滤、表头宣称的星数门槛和实际过滤门槛对不上、单字中文关键词全丢。
2. 改用 v1.5 复测同一批用例，逐条核对 9 个 bug 的修复状态：修好 4 个（表头门槛、中文覆盖虚高、文档额度声明等），2 个未修（放宽触发取决于 `--top`、BRIDGE 表外词静默忽略），1 个修出反向问题（单字中文从「全判强」变成直接退出、提示「过滤泛词后没有实义词」更容易误导）。
3. 下午连做 v1.6、v1.8.1/v1.9.1、v2.1.0、v2.2.0 四轮。关键进展：
   - v1.6：`tui file manager` 从原来第 7 名跃到 yazi 第 1，六个结果全是真 TUI 文件管理器——这是当天最明显的一次质量提升。
   - v1.6 同时暴露两个「宣称修好实际没修好」的：SearXNG 结果打印「降档保留」但下一行 `continue` 把项目丢了（日志说保留、实际扔掉），以及「管理」意图降档只写在中文词覆盖逻辑里、bridge 那条路完全没写，导致纯阅读器 koreader 靠 bridge 拿到 93 分排第一。
   - v1.9.1 为了修中文「房源→机房源流」的子串误判，把中文词边界改得极严，结果「闲鱼多任务」里的「闲鱼」都判不出来，`闲鱼 监控` 的头号正确结果 ai-goofish-monitor 反而掉到第 6 判「中」。这是当天影响最大的一个 bug（P0）。
   - v2.2.0 改成「实体词必需 + 动作词全命中」双门槛后，「服务器 监控」的假强消失，beszel / nezha 回到前二。
4. **反复踩到同一个工程坑**：`Skill` 工具会自动加载 `github-project-finder_bak_20261204_1405`、`_bak_20261204_1440_v2.0` 这些备份目录里的旧 SKILL.md（备份目录没把 SKILL.md 改名为 `.bak`），导致「说是 v1.9.1 / v2.2.0，实际读的是 v1.8.1 文档」。当天测试一律绕过 Skill 工具、直接指定正式版 `scripts/find.py` 路径。
5. 附带一条操作教训：连续跑 4 个中文用例就会打满共享 token 的 30 次/分钟额度（中文桥接 + 元数据消耗更重），后面用例撞 403/429。脚本的限流保护本身是对的（exit 3、不输出残缺结果、自动退避 1.9s 恢复），够用但要留 60–90 秒间隔。

**主线二：跨 agent 会话工具补齐**

6. 新建 `agent-session-reader` skill：此前 `agent-session-id` 只能拿会话 ID 不能读正文，这次能按 ID 读 8 个 agent 的会话内容，8/8 实测通过。过程中修了一个真 bug——Loomy 的 `part` 表没有 `sequence` 列（只有 `time_created`），跟 ZCode 不同构，首轮直接报 `no such column: sequence`，改成按时间排序后通过。
7. 随后把豆包也纳入，扩到 9 端：豆包会话归档在 `D:/workspace/doubao/<日期>/<会话ID>/`（计划任务每 15 分钟刷新），实测短会话 8 条、长会话 17 条都能读出。9 端脚本 SHA256 完全一致，绿灯闸 9/9 通过。
8. 另外整理了一份「教新模型用 agent-session-id」的教学文本，内容包括：完整 36 位 UUID 不能截短、8 个 agent 代号对照、尾标格式、以及这个 skill 只能读「最近更新的 ID」、读不了指定 ID 正文的诚实边界。

**主线三：SenseNova 双雷达报告**

9. 把测速雷达 336 轮历史 + 限速雷达第 7 轮 + 一次官方 API 轻量拉取三方交叉，结论很直接：**当下 SenseNova 没有一个模型稳定可用**，根因是账号级 TPM 配额被打满（`RateLimitExceeded.EndpointTPMExceeded`），换模型解决不了。
10. 历史最好的两个：sensenova-6.8-flash-lite 真实请求成功率 77.6%（10–11 月数据）、GLM-5.2 61.1%（已下架）。Kimi-K3 的 72 轮全失败是因为温度参数硬约束（必须 `temperature=1`），不是限流。
11. 重新拉了官方免费清单：6 个模型全部在 `tokenplan` 公测免费档，其中 `sensenova-u1.6-lite`（文生图）是本地 models.json 还没登记的新模型；本地还挂着一个 `deepseek-v4-flash`，跟官方现在的 `deepseek-flash` id 对不上，需要确认是否已失效。

**主线四：零散但实用的几件事**

12. YouTube 逐字稿 + 日本签证优劣分析：提取了「日本社會華人的困境」71 分钟视频的 533 段逐字稿（58991 字节），并对视频里提到的签证说法逐条核实。几条重要纠正：经管签证资本金 500 万→3000 万日元属实（2025-10-16 施行）；但「须雇 2 名以上正式社员」是错的，官方是「至少 1 名」；「永住每年在日超 180 天」查不到官方依据，疑为中介口径。
13. Loomy 配置修复：先后解决了三件事——dots 模型 provider 丢失（从 capture-bak 逐字复用写回）、启动弹窗「配置损坏」（真因是 21:19 写入的 `custom-nvidia-nim` provider 完全不符合 Loomy schema，把 `modelProviders` 改回 `[]` 后校验通过）、NVIDIA NIM 按 schema 重做并恢复 `[NVIDIA NIM]` 前缀名。最后用户确认「都有了」，闭环。
14. 顺手把 dots 补进了 Loomy 的可见模型列表——搞清了 Loomy 模型列表读的是 `~/.loomy/config.json` 的 `modelProviders`，而不是 harness 的 `opencode.json`，这是之前 dots 在 UI 里看不到的根因。

## 二、关键决策 / 注意事项

1. **中文词边界不能一刀切严控**。v1.9.1 为了修「房源→机房」子串误判，要求词前后必须是非中文字符，结果正常连写中文（「闲鱼多任务」「实时监控面板」）全部判不出主体词，中文垂类相关性集体降级。这是一个典型的「过度纠正」，后续修 bug 要先想清楚误伤面。
2. **备份目录必须把 SKILL.md 改名为 `.bak`**，否则 Skill 工具会把备份当 skill 加载。当天连续 4 轮都栽在这一点上，最后只能手写绝对路径绕开。这是环境层的坑，不改代码解决不了。
3. **日志说「保留」不等于真保留**。v1.6 的 BUG A 是典型的「打印了保留文案，下一行 continue 就丢了」，看日志永远发现不了，必须查 JSON 结果里到底有没有这条。验证以结构化输出为准，不以日志为准。
4. **多雷达 + 官方 API 三方交叉比单看一个雷达可靠**。SenseNova 的结论之所以站得住，是因为测速雷达、限速雷达、单次实请求三个独立证据都指向 TPM 配额耗尽。
5. **不为了让结果好看去改基准**。github-project-finder 测试全程只读、没动正式代码（除了各版本作者自己更新）；SenseNova 只发 1 次 chat 请求验证，没做多模型连发轰炸，避免污染诊断。
6. **Loomy 的密钥不写明文**。Loomy 用 Electron `safeStorage`（Windows 上是 DPAPI + AES-GCM）落 `~/.loomy/secrets/<id>.enc`，provider 里只写 `credentialRef`。这次照这个机制做，没图省事塞 `apiKey` 字段（塞了会校验失败——就是那个「配置损坏」弹窗的来源）。
7. **YouTube 官网 DOM 又变了**。旧选择器 `engagement-panel-searchable-transcript` / `ytd-transcript-segment-renderer` 已失效，现在是 `PAmodern_transcript_view` + `transcript-segment-view-model`，且要排除无障碍标签类名，否则时间戳会重复。

## 三、生成的有用文件

| 文件 / 目录 | 路径 | 用途 |
|---|---|---|
| github-project-finder v1.4 测试产物 | `D:\AI work\workbuddy\2026-12-04-10-09-08\github-finder-test\` | 9 个 bug 的原始日志与 run_cases.sh |
| v1.5 测试产物 | `D:\AI work\workbuddy\2026-12-04-10-57-31\github-finder-test-v15\` | 9 个 bug 的逐条修复状态核对 |
| v1.6 测试产物（12 组） | `D:\AI work\workbuddy\2026-12-04-11-32-30\github-finder-test-v16\` | .out/.err/.json 全套 + run_cases_v16.sh |
| v1.9.1 / v2.1.0 测试日志 | `2026-12-04-14-20-33\进度\`、`2026-12-04-15-22-03\进度\` | BUG-A/B/C 定位、bridge_cov 回归证据 |
| v2.2.0 测试 JSON（10 组） | `D:\AI work\workbuddy\2026-12-04-15-51-48\进度\` | zh1_xianyu.json 等 10 个结构化结果 |
| agent-session-reader skill | `C:\Users\Administrator\.workbuddy\skills\agent-session-reader\`（SKILL.md + scripts\read_session.py） | 按会话 ID 读 9 端 agent 会话正文 |
| agent-session-id 教学文本 | `D:\AI work\workbuddy\2026-12-04-13-13-19\进度\教学_会话ID_skill_20261204_1343.md` | 给新模型上手该 skill 的可复制说明 |
| SenseNova 双雷达报告 | `D:\AI work\workbuddy\2026-12-04-15-05-35\进度\进度_20261204_1507_SenseNova双雷达报告.md` | 逐模型成功率、官方免费清单、建议 |
| YouTube 逐字稿 | `D:\AI work\workbuddy\2026-12-04-16-25-13\reports\日本社会华人的困境_逐字稿_fgGZsh0vv1E.txt` | 533 段 58991 字节，全片覆盖 |
| 日本签证优劣分析 HTML | `D:\AI work\workbuddy\2026-12-04-16-25-13\reports\日本签证优劣分析_fgGZsh0vv1E.html` | 逐条核实表 + 可信度标注 |
| Loomy 配置备份（多份） | `C:\Users\Administrator\.loomy\config.json.bak-20261204_214149-pre-fix` 等 | 每次改动前的可回滚副本 |
| Loomy 密钥文件 | `C:\Users\Administrator\.loomy\secrets\provider-custom-nvidia-nim.enc`、`provider-custom-dots.enc` | DPAPI 加密的 provider 密钥 |

## 四、待办 / 风险

1. **github-project-finder 备份目录改名**：`_bak_20261204_1405/SKILL.md`、`_bak_20261204_1440_v2.0/SKILL.md` 仍会抢加载，需要改成 `SKILL.md.bak`。用户当天没拍板，明天可再确认。
2. **两个疑似排序问题待定**：「电子书 阅读」里「在线阅读」字面放行让教材仓库进强档；「pdf to markdown」里 PDF/Markdown 并列列举没降档。都属于非确定性 bug，需用户决定是否修。
3. **23:30 定时任务当天完全没跑**：12-04 既无三轴稿也无 daily-summary，这已是 12-02、12-03 之后的第三天连续异常（12-02 空壳、12-03 整段未执行、12-04 三轴全无）。建议直接核查 23:30 聚合任务的触发状态，不能一直靠第二天兜底。
4. **SenseNova 待办**：`sensenova-u1.6-lite` 要登记进 models.json（文生图类）；`deepseek-v4-flash` 是否失效需实测，若失效要四处一起清（models.json + 两个雷达 skip 清单）。
5. **Kimi-K3 若要用必须显式传 `temperature=1`**，否则一定 code 3 失败。
6. **Loomy**：dots 与 NIM 已在 UI 正常显示，但若重启后又丢，说明启动时有模板同步覆盖 `config.json`（12-02 那次就是这么丢的），要查 `loomy-config.json` / `.loomy-template-sync-version`，不要再盲目重写。
7. **agent-session-id 未加豆包**：本次只给 reader 加了，ID 目前需从会话底部标记或 INDEX.md 里取。
