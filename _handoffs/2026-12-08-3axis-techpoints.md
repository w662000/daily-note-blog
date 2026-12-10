---
layout: default
title: 技术点 · 2026-12-08
date: 2026-12-08 23:30:00 +0800
---

## wb-cn（WB 国内版）

> 数据源：D:\AI work\workbuddy\2026-12-08-11-00-55\.workbuddy\memory\2026-12-08.md, D:\AI work\workbuddy\2026-12-08-11-51-51\.workbuddy\memory\2026-12-08.md

## 模型雷达清单清理（用户拍板）
- 依据：speed_daemon 336 轮 + modality_probe 数据。SenseNova 平台问题四件套：限流(429003/insufficient_quota)、模型下架(model is not found code 5)、参数不兼容(kimi-k3 只收 temperature=1)、200-but-empty 静默失败。
- models.json 69→59，删 10 条：SenseNova sensenova-6.7-flash-lite；NVIDIA NIM z-ai/glm-5.2、moonshotai/kimi-k2.6、nvidia/nemotron-3-nano-30b-a3b、nvidia/nvidia-nemotron-nano-9b-v2、z-ai/glm-5-3-flash；Agnes-AI 全家 4 条(2.5-pro-alpha/image-2.1-flash/video-v2.0/2.5-flash)。
- 用户指令同删：Loomy 全家、Agnes-AI 全家、glm-4.1v-thinking-flashx——其中 Loomy/Groq/BazaarLink/NIM 大部分在 11-16 清理时已删（history.jsonl 是 8 月起累计数据，扫描会现"僵尸"条目，以 models.json 实际为准）。
- 备份：models.json.bak-20261208_1211、config.json.bak-20261208_1211（workbuddy 根目录 / model-speed-radar）。
- config.json skip_models 连根拔 step-3.7-flash；保留 sensenova-6.8-flash-lite（在用）、@cf 系列（11-14 用户指令排除）。
- 清理脚本留存：model-speed-radar/_cleanup_20261208.py。
- SenseNova 剩余：deepseek-v4-flash（间歇可用，429 率高）、sensenova-u1-fast（从未实测，待补测）。

## SenseNova 收敛为单模型（用户指令）
- **重大纠错**：daemon 实际读 `C:/Users/Administrator/.workbuddy/models.json`（config.json 第3行 models_json 覆盖），不是 `D:/AI work/workbuddy/models.json`！上一轮清理改错了文件（C 盘 38 条 live，D 盘是旧副本 69→59 白干，已同步成一致）。
- C 盘 SenseNova 6 条 → 只留 sensenova-6.8-flash-lite，删 deepseek-v4-flash/deepseek-flash/sensenova-6.8-flash/kimi-k3/glm-5.3；38→33 条。
- config.json skip_models 放出 sensenova-6.8-flash-lite（25→24）——它之前躺在 skip 名单里被雷达跳过。
- load_models 每轮重读 models.json（下轮自动生效）；load_config 仅启动时读（skip 改动需重启 daemon 生效，未擅自重启）。
- 备份：C:/Users/Administrator/.workbuddy/models.json.bak-20261208_1223。

## GLM-5.3-Flash 入库 + 8 agent 批量同步（用户指令）
- 实测：glm-5.3-flash 在 open.bigmodel.cn/api/paas/v4 真实存在，推理型模型（max_tokens<2048 时正文为空，全被 reasoning 吃），2048 token 下 2.5s 出正文。supportsReasoning=true 入库。
- WB 源清单 C 盘 models.json 已加（34 条）。
- 8 agent 同步（脚本 model-speed-radar/_sync_glm53flash_20261208.py + _add_cred_autoclaw_20261208.cjs）：
  AutoClaw1.x catalog / LobsterAI sqlite custom_0 / 小浣熊 saved_models_json / DSH cordis / Hermes config / HermesStudio custom:glm-api / Loomy 新 provider glm-api / AutoClaw 国际版（INSERT model_connections 行 + credentials.enc v10 AES-GCM 凭证，route_revision 公式 sha256(["custom-compatible",model,AV(base_url),protocol,credential_version]) 实测 MATCH）。
- ZCode 未安装（无 ~/.zcode），跳过。
- 踩坑：小浣熊 YAML 双引号标量需双层 json.dumps（内层引号转义）；Hermes CRLF 换行用 newline="" 保真；repair.cjs 只对齐不新增，国际版需手动 INSERT。
- 备份：各落点 .bak-20261208_1244/1245 + autoclaw runtime 四件套 .bak-20261208_1250。
- 生效：UI 需重启各 agent；hermes.exe 在跑（写入已完成，重启生效）；未擅杀进程。
- oskey.hex（DPAPI AES key）留在 model-speed-radar/，敏感勿外传。


# 2026-12-08 工作日志

## Xing4.1-Preview（TeleAI 天翼星辰）接入所有 agent

- 用户手动在 WB 国内版 `~/.workbuddy/models.json` 加了 `Xing4.1-Preview`（vendor=Custom, url=https://api-maas.teleai.com.cn/v1, key=sk-Ou78H...）。
- 任务：按格式加 `[TeleAI]` 前缀 → 温和测试 → 同步到其他所有 agent。
- 前缀只进显示名（name/alias/displayName），id 永远是 `Xing4.1-Preview`（skill 红线，进 id 会 400）。
- 官方 T1 文档确认：teleai.com.cn Chat Completions，`Authorization: Bearer` 或 `x-api-key` 二选一；单枪实测 HTTP 200。
- **该模型默认开思考**：小 max_tokens 会被 reasoning 吃光、正文为空，本机统一 contextWindow=131072 / maxTokens=32768。
- 已同步 9 个落点（统一回读 PASS=9 FAIL=0）：WB国内/WB国际/AutoClaw1.x catalog/AutoClaw国际版2.x SQLite+凭证/LobsterAI custom_14/DSH/Hermes/Hermes Studio/小浣熊/Loomy。ZCode 落点不存在跳过。
- AutoClaw 国际版新增连接用 v2 skill 的 route_revision sha256 公式 + credentials.enc v10 AES-GCM（现成 repair.cjs 逻辑），ADD_OK。
- LobsterAI 现成 `lobster_inject.py` 有 bug：槽位解析 `int(k.split('_')[1])` 遇到 `custom_wb45_spark-x2.6` 会崩，最小补丁用 custom_14。
- 教训（用户当场批评）：加载了 v2 skill 后又去读老 skill 425 行、逐个探测落点结构 = 重复造轮子。v2 的 `reuse-tested-scripts.md` 明说先复用现成脚本改常量。以后按 skill 落点表直接写。
- 进度文件：`进度/进度_20261208_1105.md`；批量脚本：`add_teleai_to_agents.py` / `add_teleai_autoclaw2.cjs`。
- 备份齐全（SHA256 校验）：见进度文件。
- 待用户操作：重启各 agent 让 UI 生效；LobsterAI 需手动启动（未擅自拉起 GUI）。

## wb-intl（WB 国际版）

> 数据源：D:\workspace\workbuddyai\2026-10-29-16-13-56\.workbuddy-ai\memory\2026-12-08.md, D:\workspace\workbuddyai\automation-2026-12-02-13-55-27\.workbuddy-ai\memory\2026-12-08.md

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

## zcode（ZCode）

> 数据源：C:\Users\Administrator\.zcode\cli\db\db.sqlite (不存在)

（该 Agent 当天日志中未检出此类段落）