---
layout: default
title: 技术点 · 2026-12-21
date: 2026-12-21 23:30:00 +0800
---

## wb-cn（WB 国内版）

> 数据源：D:\AI work\workbuddy\2026-11-13-16-50-18\.workbuddy\memory\2026-12-21.md, D:\AI work\workbuddy\automation-2026-12-03-19-03-18\.workbuddy\memory\2026-12-21.md

## 2026-12-21 11:00 电动轻客筛选自动任务
- 目标文件 D:/AI work/workbuddy/2026-12-03-16-58-09/电动车轻客筛选结论.md 纯追加 8 行（166→174），备份 .bak-20261221_1100。
- SearXNG 仍不可用转 WebSearch 兜底；新达标 1（奇瑞 DELIVAN V5，工信部 414 批 3200×1775×2010mm / 68.78–97.44kWh / 2C 20 分钟），累计达标 3 款；新淘汰 1（重汽先锋官V EV 36 分钟≈0.83C）；更新 3 条（江铃 E途顺、五菱扬光L 换电版、长安跨越星光 51.52kWh 版）。
- 进度备份：进度/进度_20261221_1100.md

## 2026-12-21 11:05 美团每日自动领券
- init 正常；get-token 返回 NO_TOKEN（连续第 14 天登录过期），按规则终止，未调用 issue
- 进度文件：进度/进度_20261221_1105.md

## wb-intl（WB 国际版）

> 数据源：D:\workspace\workbuddyai\2026-12-21-10-39-11\.workbuddy-ai\memory\2026-12-21.md, D:\workspace\workbuddyai\automation-2026-12-02-13-55-27\.workbuddy-ai\memory\2026-12-21.md

## DSH 模型配置迁移包（Windows → Debian 13）
- 从本机 `C:\Users\Administrator\.dsh` 导出 DSH 桌面版自定义模型配置，打包给 Debian 13 那台机器导入。
- 模型配置实际位置（重要）：不在 settings.yaml（本机只有一堆 .bak），而在 `~/.dsh/profiles/web/cordis.patch.yml`，密钥在 `~/.dsh/.credentials.yaml` 的 `refs`。
- patch 里模型相关的 3 个 bundle（第 38-552 行）：`llm-pi-ai`（providers，9 个提供商约 60 模型）、`subagent-model-selection-settings`、`agent-default-model`（默认 teleai/Xing4.1-Preview）。
- 密钥按 `apiKeyEnv: WB_KEY_x` 引用，模型用到 9 个 key：2/4/6/10/16/18/19/20/21。
- 产出目录：`dsh-models-export/`（README.md + cordis-models.patch.yml + credentials.yaml）和 `dsh-models-export.zip`，位于本工作区根目录。README 是给 Debian 那边 AI 看的导入说明（按 bundle id 合并，不要整文件覆盖）。
- 用户偏好：这类跨机器配置迁移，要写一份"给对端 AI 看"的 README。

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