---
layout: default
title: 多 Agent 工作日志 · 2026-12-21
date: 2026-12-21 23:30:00 +0800
---

# 多 Agent 每日工作日志 · 2026-12-21

> 机器汇总（模型不可用，原文按 agent 分节保留，未做润色）

## 一、WB 国内版（wb-cn）
> 数据源：D:\AI work\workbuddy\2026-11-13-16-50-18\.workbuddy\memory\2026-12-21.md, D:\AI work\workbuddy\automation-2026-12-03-19-03-18\.workbuddy\memory\2026-12-21.md


## 2026-12-21 11:00 电动轻客筛选自动任务
- 目标文件 D:/AI work/workbuddy/2026-12-03-16-58-09/电动车轻客筛选结论.md 纯追加 8 行（166→174），备份 .bak-20261221_1100。
- SearXNG 仍不可用转 WebSearch 兜底；新达标 1（奇瑞 DELIVAN V5，工信部 414 批 3200×1775×2010mm / 68.78–97.44kWh / 2C 20 分钟），累计达标 3 款；新淘汰 1（重汽先锋官V EV 36 分钟≈0.83C）；更新 3 条（江铃 E途顺、五菱扬光L 换电版、长安跨越星光 51.52kWh 版）。
- 进度备份：进度/进度_20261221_1100.md


## 2026-12-21 11:05 美团每日自动领券
- init 正常；get-token 返回 NO_TOKEN（连续第 14 天登录过期），按规则终止，未调用 issue
- 进度文件：进度/进度_20261221_1105.md

## 二、WB 国际版（wb-intl）
> 数据源：D:\workspace\workbuddyai\2026-12-21-10-39-11\.workbuddy-ai\memory\2026-12-21.md, D:\workspace\workbuddyai\automation-2026-12-02-13-55-27\.workbuddy-ai\memory\2026-12-21.md


# 2026-12-21 工作日志

## DSH 模型配置迁移包（Windows → Debian 13）
- 从本机 `C:\Users\Administrator\.dsh` 导出 DSH 桌面版自定义模型配置，打包给 Debian 13 那台机器导入。
- 模型配置实际位置（重要）：不在 settings.yaml（本机只有一堆 .bak），而在 `~/.dsh/profiles/web/cordis.patch.yml`，密钥在 `~/.dsh/.credentials.yaml` 的 `refs`。
- patch 里模型相关的 3 个 bundle（第 38-552 行）：`llm-pi-ai`（providers，9 个提供商约 60 模型）、`subagent-model-selection-settings`、`agent-default-model`（默认 teleai/Xing4.1-Preview）。
- 密钥按 `apiKeyEnv: WB_KEY_x` 引用，模型用到 9 个 key：2/4/6/10/16/18/19/20/21。
- 产出目录：`dsh-models-export/`（README.md + cordis-models.patch.yml + credentials.yaml）和 `dsh-models-export.zip`，位于本工作区根目录。README 是给 Debian 那边 AI 看的导入说明（按 bundle id 合并，不要整文件覆盖）。
- 用户偏好：这类跨机器配置迁移，要写一份"给对端 AI 看"的 README。

## DSH/Linux 环境调研（同日）
- 用户仓库 `w662000/dsh-desktop` 只有 Windows 版（NSIS exe），Debian 装不了。
- GitHub 查到可用 Linux 图形 DSH 封装：`dsh-tauri/deepseek-harness-desktop`（deb/AppImage，3715★，glibc 2.35 上限）、`lencx/Minke`（deb/rpm/AppImage）。用户已在 Debian 13 装 dsh-tauri 版。
- Nix 方案：`DataEraserC/nur-packages` 的 lobsterai-dsh-unwrapped/wrapper（个人 NUR 仓库，0 star）。


- 17:45 自启动巡检（automation 8aa7b322 第212次）：exit 0，PENDING=122 与此前批次零差异，零新增；报告 D:/workspace/workbuddyai/2026-12-01-10-24-11/自启动新项目待确认.html 已重新生成并交付。未自动加入看门狗，未执行 --resolve。

## 三、AutoClaw 1.15（autoclaw-115）

今日无机器日志记录。

## 四、AutoClaw 国际版（au-intl）

今日无机器日志记录。

## 五、LobsterAI（lobsterai）

今日无机器日志记录。

## 六、Loomy（loomy）

今日无机器日志记录。

## 七、办公小浣熊（raccoon）

今日无机器日志记录。

## 八、DSH（dsh）

今日无机器日志记录。

## 九、总计

- 当天有日志的 agent：2/8
- 日志总字符数：2082