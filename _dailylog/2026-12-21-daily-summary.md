---
layout: default
title: 每日工作总结 · 2026-12-21
date: 2026-12-21 23:30:00 +0800
---

# 每日工作总结 · 2026-12-21

## 一、今日完成事项

1. **电动轻客筛选更新（国内版自动任务）**：SearXNG 检索不可用，自动切 WebSearch 兜底完成本轮筛选。新达标 1 款（奇瑞 DELIVAN V5，工信部第 414 批，货厢 3200×1775×2010mm、68.78–97.44kWh、支持 2C 快充约 20 分钟），累计达标 3 款；新淘汰 1 款（重汽先锋官V EV，快充 36 分钟约 0.83C 不达标）；另更新 3 款车型数据（江铃 E途顺、五菱扬光L 换电版、长安跨越星光 51.52kWh 版）。结论文件纯追加 8 行，改动前已自动备份。
2. **DSH 模型配置迁移包制作（国际版）**：把 Windows 本机 DSH 桌面版的自定义模型配置完整导出打包，供 Debian 13 那台机器导入。涉及 3 个模型 bundle（`llm-pi-ai` 约 9 个提供商近 60 个模型、`subagent-model-selection-settings`、`agent-default-model` 默认 teleai/Xing4.1-Preview）、9 个 API 密钥引用（WB_KEY 2/4/6/10/16/18/19/20/21），产出迁移目录 + zip 压缩包，并写好给 Debian 侧 AI 看的导入说明 README。
3. **DSH Linux 版调研**：官方仓库只有 Windows 安装包（NSIS exe），Debian 装不了；调研确认第三方图形封装 `dsh-tauri/deepseek-harness-desktop`（3715★，deb/AppImage，glibc 2.35 上限）可用，另备选 `lencx/Minke`；用户已在 Debian 13 装好 dsh-tauri 版。
4. **Gridea 博客早间兜底同步成功**：连续 9 天（12-12～12-20）push 网络故障后首次成功，脚本自动探测出口已从失效的 Clash 7897 切换为 v2ray-10808，9 天积压的本地提交一并推上远端，博客恢复更新（列表 68 页 / 归档 14 页渲染正常）。
5. **例行巡检**：自启动巡检第 212 次，PENDING=122 与此前批次零差异、无新增，报告页面已重新生成。
6. **美团每日领券**：token 连续第 14 天登录过期（NO_TOKEN），按既定规则自动终止任务。
7. **有道云 G5 重复副本对账（第 4 轮）**：仍处熔断跳过状态（重建流程缺 youdao_final_state.json），只读未动云端，无告警。

## 二、关键决策 / 注意事项

1. **DSH 模型配置的真实位置（重要纠错）**：不在 `settings.yaml`（本机该文件只剩一堆 .bak），而在 `~/.dsh/profiles/web/cordis.patch.yml`（模型相关 3 个 bundle 在第 38-552 行）；API 密钥在 `~/.dsh/.credentials.yaml` 的 `refs` 段，按 `apiKeyEnv: WB_KEY_x` 引用。以后做 DSH 配置迁移别再找错文件。
2. **跨机器配置迁移约定（用户偏好）**：迁移包必须带一份"给对端 AI 看"的 README；导入方式按 bundle id 合并，**不要整文件覆盖**。
3. **代理出口切换生效**：7897（Clash 残留）确认已死，v2ray-10808 成为可用出口；12-21 起 Gridea、同步脚本等发布链路 push 恢复正常，无需再手动覆盖代理。
4. **美团领券任务终止**：连续 14 天 NO_TOKEN 触发自动终止规则，属按规则退出，非故障。
5. SearXNG 持续不可用，WebSearch 兜底链路再次验证可用。
6. 当天 8 个 Agent 中 6 个（AutoClaw 1.15 / AutoClaw 国际版 / LobsterAI / Loomy / 办公小浣熊 / DSH）无日志记录，实质工作集中在 wb-cn、wb-intl 两端。

## 三、生成的有用文件

| 文件/目录 | 路径 | 用途 |
|---|---|---|
| dsh-models-export/ | D:\workspace\workbuddyai\2026-12-21-10-39-11\dsh-models-export\ | DSH 模型配置迁移包（README.md + cordis-models.patch.yml + credentials.yaml） |
| dsh-models-export.zip | D:\workspace\workbuddyai\2026-12-21-10-39-11\dsh-models-export.zip | 迁移包压缩版，直接传 Debian 13 导入 |
| 电动车轻客筛选结论.md | D:\AI work\workbuddy\2026-12-03-16-58-09\电动车轻客筛选结论.md | 电动轻客筛选结论（12-21 追加 8 行，含同轮备份 .bak-20261221_1100） |
| 进度_20261221_1105.md | D:\AI work\workbuddy\2026-11-13-16-50-18\进度\进度_20261221_1105.md | 美团领券任务进度备份 |
| 自启动新项目待确认.html | D:\workspace\workbuddyai\2026-12-01-10-24-11\自启动新项目待确认.html | 第 212 次巡检报告（PENDING=122） |
| 2026-12-21_每日工作总结.md | D:\AI work\workbuddy\2026-12-21_每日工作总结.md | 本总结 |

## 四、待办 / 风险

1. **有道云 G5 对账熔断待用户决策**：已连续 4 轮（11-30 / 12-07 / 12-14 / 12-21）跳过，三个选项——① 恢复重建以产出 youdao_final_state.json；② 改脚本跳过条件为直接对账；③ 下线该对账任务。需用户拍板。
2. **美团领券已终止**：如仍需自动领券，须重新登录获取 token 后重启任务。
3. **SearXNG 不可用待修**：多项自动任务的检索兜底都靠 WebSearch 顶着。
4. **6 个 Agent 无日志**：若并非已停用，需排查这些 Agent 的日志采集是否正常落盘。
5. **DSH Linux 封装为第三方项目**：dsh-tauri 版有 glibc 2.35 上限，后续 Debian 侧升级或 DSH 官方出 Linux 版时注意替换。
