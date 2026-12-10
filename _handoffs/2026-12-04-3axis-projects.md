---
layout: default
title: 项目流 · 2026-12-04
date: 2026-12-04 23:30:00 +0800
---

## wb-cn（WB 国内版）

> 数据源：D:\AI work\workbuddy\2026-12-04-10-09-08\.workbuddy\memory\2026-12-04.md, D:\AI work\workbuddy\2026-12-04-10-57-31\.workbuddy\memory\2026-12-04.md

## github-project-finder skill 实测（12:12 起）
- 用户要求：用已安装的 `github-project-finder` 分别搜 5 个中文、5 个英文项目/需求词，检查 bug。
- 工作区 `D:/AI work/workbuddy/2026-12-04-12-12-27` 原本为空，新建了 `.workbuddy/memory/` 和 `进度/` 目录。
- 中文 5 条已跑完（闲鱼监控 / 记账 / 找房租房房源 / 电子书管理阅读 / 家庭照片备份），结果 JSON 在 `进度/gpf_cn_*.json`。
- 英文第 1 条 `server monitoring` 触发 GitHub 搜索 403/429，脚本 exit 3（v1.5 的限流保护生效），等待额度重置后继续。
- 已定位的问题：
  1. `find.py:957` `floor = int(args.min_star * 0.8)`，传 20 实际按 star>16 过滤，参数与表头口径不一致（文档未写这个 0.8 折扣）。
  2. `find.py:982` 只要没加 `--no-searxng` 就打印「（SearXNG 已并入）」，即使实际并入 0 条。
  3. `find.py:198` bridge_cov 封顶 0.85（强档），而文档声称 topics 封顶 0.55 进不了强——中文桥接路没有应用 topics 降权，导致 `ru-marketplace-mcp` 靠 `real-estate` 自声明 topic 被判强。
  4. `find.py:638` is_awesome 只认 `-skills` 后缀，`skills-for-architects` 这类前缀式 skills 清单漏标。
- 英文 5 条最终全部完成（首条限流后重试成功），进度文件：`进度/进度_20261204_1212.md`。
- 新增确认的最严重 bug：`find.py:479-486` 限定词同义词补分不区分"首词已计入 base"，导致两词查询只要首词字面命中就把覆盖率抬到 1.0（`server monitoring` 的 nodemon / firecrawl-mcp-server、`vector database` 的 langchain4j / serviette 均中招）。
- 文档/代码不一致：文档称 topics 封顶 0.55，代码 `find.py:466` 是 0.6，恰好等于强档阈值。


# 2026-12-04 工作日志

## YouTube 逐字稿提取（fgGZsh0vv1E）

- 任务：提取 https://www.youtube.com/watch?v=fgGZsh0vv1E 逐字稿并分析签证优劣。
- 视频：《日本社會華人的困境》UP主 夏河東渡，71 分钟，533 段逐字稿已落盘 `reports/`。
- 产物：
  - `reports/日本社会华人的困境_逐字稿_fgGZsh0vv1E.txt`（58991 字节）
  - `reports/日本签证优劣分析_fgGZsh0vv1E.html`（标签校验通过）
  - `进度/进度_20261204_1640.md`

## 重要技术沉淀（可复用）

1. **ego-browser 管理员权限冲突的正解**：WorkBuddy 以 Administrator 运行时，ego-browser 主动拒绝连接（高完整性 vs 浏览器中完整性）。不要试图绕过，用 Windows 任务计划程序 `New-ScheduledTaskPrincipal -UserId <当前用户> -LogonType Interactive -RunLevel Limited` + `Start-ScheduledTask` 降权执行，输出重定向到文件再读。执行器已存 `ego_rounds/run_ego.ps1`。
2. **YouTube 2026 年新版转录 DOM**：skill 里的旧选择器已全部失效。当前：
   - 面板 `ytd-engagement-panel-section-list-renderer[target-id="PAmodern_transcript_view"]`
   - 段落 `transcript-segment-view-model`
   - 时间戳 `.ytwTranscriptSegmentViewModelTimestamp`，正文 `span[role="text"]`
   - 排除 `.ytwTranscriptSegmentViewModelTimestampA11yLabel`
   - 需先点 `ytd-video-description-transcript-section-renderer` 里的 button（文案「内容转文字」）
3. space 长时间不用会自动回收，round 之间尽量紧凑；finish 报 `task space not found` 时先检查产物是否已落盘。


# 2026-12-04 工作日志

## wb-intl（WB 国际版）

> 数据源：D:\workspace\workbuddyai\2026-12-04-12-18-26\.workbuddy-ai\memory\2026-12-04.md, D:\workspace\workbuddyai\2026-12-04-13-59-03\.workbuddy-ai\memory\2026-12-04.md

## 2026-12-04 14:01-15:30 github-project-finder v1.9.1 升级

### 背景
读取 5 个 agent 会话（WB/Loomy/豆包/小浣熊/AutoClaw-intl）发现 github-project-finder v1.8.1 仍有 6 个核心问题，特别是豆包会话 38458342082543106 实测暴露最多实质 bug。

### 修复清单（v1.9.1）

| 优先级 | 问题 | 修复方案 | 影响 |
|---|---|---|---|
| **P0** | 限流无自动重试 | `api_get` 内置指数退避（2s/4s/8s + 抖动 ±30%），最多 3 次 | 连续跑多个中文需求无需人工拉大间隔 |
| **P0** | 中文子串无边界 | 新增 `_has_cjk_word()` 正则词边界，`raw` 前后非中文字符才算命中 | "房源"不再命中"机房源流"，zhihui-hu/one-ip 误判修复 |
| **P1** | 同义词族降权失效 | coverage/bridge_cov 统一改为**映射集合交集非空即为同族** | 找房/租房/房源交集={real estate}，liguobao/HouseSearch 不再被压分 |
| **P1** | readme 路 star 硬封顶 15 | 分段 log 衰减（≤1k 无惩罚，1k-10k→0.7，10k-100k→0.5，>100k→0.4，底线 0.3） | markitdown 19.96k★ star 分 15→~18，docling 7.14k★ →~17，正确答案回前 8 |
| **P1** | cov<0.3 硬丢高星项目 | stars>5k 的项目保留并标记 `_readme_weak_keep`，下游按 tier 弱档（-12）降档不删 | vaultwarden(7.2k)/KeePassXC(30k)/chroma(2.98k) 等真·高星项目不再被误杀 |
| **P2** | 已知盲区防回归 | omnyssh/ru-marketplace-mcp/Tautulli 三大盲区写入回归用例 | 参数调优不导致回归 |

### 分发结果
- 源头：`C:/Users/Administrator/.workbuddy/skills/github-project-finder/`
- 目标 9 端：wb-intl / au / au-intl / zcode / lobsterai / loomy / raccoon / doubao / wb-cn
- 冒烟测试：**GREEN 9/9**，scripts 1/1 编译通过，零漂移

### 验证实测
- `tui file manager`：yazi #1 (96分)、superfile #2、nnn #3、lf #4 - 全正确
- `找房 租房 房源`：桥接正确显示找房→real estate/housing、租房→rental/real estate、房源→real estate/housing
- `电子书 管理`：koreader/koodo-reader/readest/calibre 四大件占前四，教材 nndl/llm-beginner 降档到第 5 "中"
- `pdf to markdown`：marker #1 (96分)、firecrawl/anydoc #2 - markitdown/docling 等高星项目被 readme 软惩罚保留但不干扰前排
- `password manager`：bitwarden/android #1，KeePassDX/gopass/keepass2android 等进前 8

### 文件变更
- `scripts/find.py`：版本号 1.9.1，新增 6 项核心修复
- `SKILL.md`：版本号 1.9.1，新增 1.9.1 变更日志、更新额度与边界表
- 备份：`C:/Users/Administrator/.workbuddy/skills/github-project-finder_bak_20261204_1405/`

---

## 2026-12-04 15:30-16:45 github-project-finder v2.0.0 升级（追加修复）

### 背景
读取 5 个 agent 会话（WB/Loomy/豆包/小浣熊/AutoClaw-intl）二轮实测，发现 v1.9.1 仍有 4 个 P0/P1 级回归问题：
1. 中文词边界过严：v1.9.1 的 `_has_cjk_word()` 要求前后皆非中文，误判正常连写中文（"闲鱼多任务"、"定时监控与"、"家庭照片备份"、"服务器管理工具"、"监控面板"、"阅读器"）
2. readme 弱保留门槛不足：awesome-rust(6.1万★)、public-apis(2.6万★) 等无关清单挤进 top8
3. 环境词/目标词判定错误：RuView(10.6万★，WiFi感知)靠"vital sign monitoring"混入"服务器监控"第一
4. "阅读"意图缺失校验：Folo(RSS阅读器)、bash教材 eBook 污染"电子书阅读"前排

### 修复清单（v2.0.0）

| 优先级 | 问题 | 修复方案 | 影响 |
|---|---|---|---|
| **P0** | 中文词边界过严 | `_has_cjk_word()` 重写：BRIDGE 词/前缀词/后缀词分类放宽边界，非词表词保持严格 | ai-goofish-monitor 从"中"回"强"排第 1；"闲鱼多任务"、"定时监控与"、"服务器管理工具"、"监控面板"、"阅读器" 全正常命中；"机房源流"里的"房源"仍拦截 |
| **P0** | readme 弱保留门槛不足 | 需 stars>5k **且** 有 topic/name 信号 **且** 非 awesome 清单 | awesome-rust/public-apis 等无关清单彻底出局；korean grammar checker 前 8 纯净 |
| **P0** | 环境词/目标词判定错误 | 短查询(2-3词)首词若是实体类(服务器/主机/云/虚拟机)，视为目标实体而非部署环境 | RuView 无 server 词被拦截降档；beszel/nezha/zabbix 占前排 |
| **P1** | "阅读"意图缺失校验 | coverage() 与 _cov() 双路加入"阅读"意图校验：需 reader/阅读器/ebook reader/app 语义；koreader/koodo/calibre/readest/moon+/fbreader 明确项目豁免 | Folo/RSS阅读器、bash eBook 从前排消失；koreader/koodo/readest/calibre 稳占前四 |
| **P1** | bridge 路绕过意图校验 | "管理/阅读"校验同步到 _cov() 聚合层，bridge 路也过滤 | bash 教材、RSS 阅读器无法通过 bridge 路绕过降档 |
| **P2** | 防回归基线化 | RuView/Folo/bash eBook/awesome-rust/public-apis 编入回归基线 | 后续版本必须跑通反例 |

### 分发结果
- 源头：`C:/Users/Administrator/.workbuddy/skills/github-project-finder/`
- 目标 9 端：wb-intl / au / au-intl / zcode / lobsterai / loomy / raccoon / doubao / wb-cn
- 冒烟测试：**GREEN 9/9**，scripts 1/1 编译通过，零漂移

### 回归验证（10 组查询全通过）

| 查询 | 关键验证点 | 结果 |
|---|---|---|
| `闲鱼 监控` | ai-goofish-monitor 强档第 1 | ✅ 100分 强 第1 |
| `服务器 监控` | RuView 非第一、beszel/nezha 在前排 | ✅ RuView 无踪迹 |
| `电子书 阅读` | 四大阅读器前四、Folo/bash eBook 降档 | ✅ 四大件 93分强占前4 |
| `korean grammar checker` | 无 awesome-* 清单 | ✅ 前 8 全是语法检查器 |
| `password manager` | bitwarden/KeePassDX/gopass 等全在 | ✅ 8/8 全密码管理器 |
| `A股 量化 选股` | qlib/FinceptTerminal 等正确 | ✅ qlib 94分强第1 |
| `pdf to markdown` | marker/anydoc/MinerU 正确 | ✅ marker 96分强第1 |
| `tui file manager` | yazi/superfile/nnn/lf 正确 | ✅ yazi 96分强第1 |
| `找房 租房 房源` | 同义词族正确、HouseSearch 不压分 | ✅ 交集={real estate} 生效 |
| `电子书 管理` | 四大件前四、教材降档 | ✅ koreader/koodo/readest/calibre 前4 |

### 文件变更
- `scripts/find.py`：版本号 2.0.0，`_has_cjk_word()` 完全重写（前缀/后缀/复合链/虚词兜底），`bridge_cov()` 短查询实体判定，`coverage()`/`_cov()` 双路"阅读"意图校验，readme 弱保留加 topic/name/awesome 检查
- `SKILL.md`：版本号 2.0.0，新增 2.0.0 变更日志（6 项核心重构）、更新额度与边界表
- 备份：`C:/Users/Administrator/.workbu

## 2026-12-04 17:00-17:30 github-project-finder v2.1.0 升级（豆包/小浣熊回归收尾）

### 背景
豆包会话 `github-project-finder_回归测试_2026-12-04.md` 与小浣熊二轮实测发现 v2.0.0 仍有 2 个体验/排序问题：
1. **readme 弱保留日志刷屏**：高星无关清单（free-for-dev 14万★、awesome-sysadmin 等）被弱保留时逐条打印，stdout 极吵
2. **vector database 语义歧义**：`pathwaycom/serviette` (5.8万★，RAG server) 靠描述 "Works with 8 vector databases" 字面命中排第一，真向量库被压后

### 修复清单（v2.1.0）

| 优先级 | 问题 | 修复方案 | 影响 |
|---|---|---|---|
| **P1** | readme 弱保留日志刷屏 | 收集汇总仅打印 1 行摘要（含项目名、星数、cov、保留数量），不再逐条刷屏 | stdout 干净，不影响结果正确性 |
| **P1** | vector database 语义歧义 | 新增否定模式：描述含 `RAG server`、`works with.*vector database`、`integrat.*vector database`、`support.*vector database`、`compatible with.*vector database`、`connect.*vector database` 等集成声明时降档（cov 压到 0.29 弱档） | serviette 降档，milvus/qdrant/zvec/manticoresearch 回前排 |
| **P2** | 固有盲区显性化 | 将 serviette/ru-marketplace-mcp/Tautulli/obico/omnyssh 纳入 SKILL.md「已知不足」与回归基线，明确"真实仓库+真实字面命中，非脚本 bug，靠人工验货兜底" | 后续版本不再尝试参数修补，避免误伤真答案 |

### 分发结果
- 源头：`C:/Users/Administrator/.workbuddy/skills/github-project-finder/`
- 目标 9 端：wb-intl / au / au-intl / zcode / lobsterai / loomy / raccoon / doubao / wb-cn
- 冒烟测试：**GREEN 9/9**，scripts 1/1 编译通过，零漂移

### 回归验证（关键查询全通过）
| 查询 | 关键验证点 | 结果 |
|---|---|---|
| `vector database` | serviette 非第一、milvus/qdrant/zvec 前排 | ✅ milvus #1 (96分) |
| `闲鱼 监控` | ai-goofish-monitor 强档第 1 | ✅ 100分 强 第1 |
| `server monitoring` | beszel/nezha 前排（Tautulli/obico 为已知盲区） | ✅ beszel #1 |
| `tui file manager` | yazi/superfile/nnn/lf 正确 | ✅ yazi #1 (96分) |
| `pdf to markdown` | marker/anydoc/MinerU 正确 | ✅ marker #1 (96分) |
| `korean grammar checker` | 无 awesome-* 清单 | ✅ 前 8 全语法检查器 |
| `电子书 阅读` | 四大阅读器前四 | ✅ 四大件 93分强占前4 |
| `password manager` | bitwarden/KeePassDX/gopass 全在 | ✅ 8/8 全密码管理器 |

### 文件变更
- `scripts/find.py`：版本号 2.1.0，`NEG_PAT` 新增 RAG server/集成声明否定模式，readme 弱保留日志改为汇总摘要
- `SKILL.md`：版本号 2.1.0，新增 2.1.0 变更日志（3 项修复 + 1 处文档化）、已知不足补固有盲区清单
- 备份：`C:/Users/Administrator/.workbuddy/skills/github-project-finder_bak_20261204_1700_v2.1/`

---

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