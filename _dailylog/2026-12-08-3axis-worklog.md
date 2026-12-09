---
layout: default
title: 多 Agent 工作日志 · 2026-12-08
date: 2026-12-08 23:30:00 +0800
---

# 每日工作总结 · 2026-12-08

## 一、今日完成事项

1. **模型雷达清单大扫除（用户拍板）**：依据测速 336 轮和探测数据，删掉了 10 条不可用/冗余模型（SenseNova 劣质款、NVIDIA NIM 三条、Agnes-AI 全家 4 条等），模型清单从 69 条瘦到 59 条。删前已做备份。
2. **SenseNova 收敛成单模型，并揪出一个大乌龙**：发现测速程序实际读的是 C 盘的配置，不是 D 盘的——之前清理 D 盘等于白干。纠正后把 C 盘 SenseNova 从 38 条减到 33 条（只留还在用的 sensenova-6.8-flash-lite），两份配置已同步一致。
3. **GLM-5.3-Flash 新模型入库并同步 8 个 Agent**：实测该模型确实存在（推理型，小 token 下正文会被"思考"吃光，已按此配置），批量写入了 AutoClaw、LobsterAI、DSH、Hermes、小浣熊、Loomy 等 8 个落点，全部带备份。
4. **TeleAI 天翼星辰 Xing4.1-Preview 接入 9 个落点**：先在 WB 国内版实测通过（HTTP 200），再统一加 [TeleAI] 显示前缀批量同步到 9 个落点，回读校验 9 通过 0 失败。
5. **WB 国际版两条自动化正常运转**：项目星图每日扫描节点从 229 增到 235（新增 6 个，无漏收）；自启动小时巡检第 66 次执行正常，4 项状态刷新。
6. **修好"曦码·曜"输入法两个失灵问题**：减号/等号翻不了候选页、Shift 切不了中英文。前两轮改配置没治好，第三轮找到真正根因——输入法服务进程 winxime-server.exe 根本没在运行（改配置纯属白改）。改用"计划任务"方式拉起服务（避免随工具会话退出被回收），问题解决。

## 二、关键决策 / 注意事项

- **重大纠错：配置文件有"真假副本"**。speed_daemon 读的是 `C:/Users/Administrator/.workbuddy/models.json`（config.json 第 3 行覆盖了路径），`D:/AI work/workbuddy/models.json` 只是旧副本。以后改模型清单必须动 C 盘那份。
- **推理型模型统一加大 token**：GLM-5.3-Flash 和 Xing4.1 默认开思考，max_tokens 太小会导致正文为空，本机统一配 contextWindow=131072 / maxTokens=32768。
- **模型前缀只进显示名**：[TeleAI] 前缀只写 name/alias/displayName，id 永远保持 `Xing4.1-Preview` 不变——前缀进了 id 会直接 400 报错。
- **方法论教训（用户当场指出）**：加载了 v2 skill 后又去翻老 skill、逐个探测落点结构，属于重复造轮子。v2 skill 的 `reuse-tested-scripts.md` 明确要求先复用现成脚本改常量。
- **敏感文件**：`oskey.hex`（DPAPI AES key）留在 model-speed-radar/ 目录，勿外传。
- **输入法修复的关键判断**：症状全齐（候选框失灵/Shift 失效/托盘菜单消失/回退微软拼音）但配置本身没错时，先查服务进程是否存活，别急着改配置。
- 遗留问题连续多日未处理：`skill星空图-全量.html` 已连续第 9 天处于候选状态未加 EXCLUDE；`C:\Users\Administrator\.zcode\v2` 数据源持续缺失。

## 三、生成的有用文件

| 文件/目录 | 路径 | 用途 |
|---|---|---|
| 模型清单清理脚本 | D:\AI work\workbuddy\model-speed-radar\_cleanup_20261208.py | 删除 10 条冗余模型的可复现脚本 |
| GLM-5.3-Flash 同步脚本 | D:\AI work\workbuddy\model-speed-radar\_sync_glm53flash_20261208.py | 8 个 Agent 批量入库 GLM-5.3-Flash |
| AutoClaw 凭证脚本 | D:\AI work\workbuddy\model-speed-radar\_add_cred_autoclaw_20261208.cjs | AutoClaw 国际版凭证写入（AES-GCM） |
| TeleAI 批量同步脚本 | D:\AI work\workbuddy\add_teleai_to_agents.py、add_teleai_autoclaw2.cjs | Xing4.1-Preview 同步 9 落点 |
| 上午进度备份 | D:\AI work\workbuddy\2026-12-08-11-00-55\进度\（4 份） | 模型清理/Xing4 评分全过程记录 |
| 下午进度备份 | D:\AI work\workbuddy\2026-12-08-13-51-14\进度\（4 份） | 曦码输入法三轮诊断与修复记录 |
| 配置备份 | C:\Users\Administrator\.workbuddy\models.json.bak-20261208_1223 等 | C 盘模型清单改前快照（各落点另有 .bak-20261208_* 系列） |
| 星图每日报告 | D:\workspace\workbuddyai\2026-10-29-16-13-56\（自动化产出） | 12-08 项目星图扫描与巡检结果 |

## 四、待办 / 风险

- **各 Agent 需重启才能让模型变更和 UI 生效**（GLM-5.3-Flash、Xing4.1、SenseNova 清理三项都涉及）；LobsterAI 需用户手动启动，助手不可擅自拉起 GUI。
- 测速 daemon 的 skip_models 改动要重启 daemon 才生效（本轮未擅自重启）；SenseNova 剩余 deepseek-v4-flash 间歇可用（429 率高）、sensenova-u1-fast 从未实测待补测。
- 输入法服务是靠计划任务拉起的，需观察是否长期稳定；若再出现"托盘菜单消失"优先查 winxime-server.exe 是否存活。
- 星图三项遗留待处理：skill星空图-全量.html 加 EXCLUDE、lobsterai 选股缺节点、.zcode\v2 数据源缺失。
- 当天 23:30 聚合任务只产出了「多 Agent 分节」格式日志、未推送博客/语雀源，本总结为 12-09 兜底重建（原文件已备份为 2026-12-08_每日工作总结.md.bak_agentformat_20261209）。
