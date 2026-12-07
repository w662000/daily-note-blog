---
layout: default
title: 多 Agent 工作日志 · 2026-12-06
date: 2026-12-06 23:30:00 +0800
---

# 每日工作总结 · 2026-12-06

## 一、今日完成事项

1. **DSH 客户端双升级（全天主线）**：客户端内置内核与系统全局 dsh 都从 0.2.0 升到官方最新 `0.2.3-alpha.4`。新版要求 Node ≥24.22.3（安全修复硬门槛），本机原有两个 Node 全不达标——从 nodejs.org 下载官方 v24.22.3，替换客户端内置 node.exe 和系统 npm 的 node.exe，两侧各装 652 个包，升级后启动验证通过。
2. **agent-teams 插件救活**：旧版 0.1.25 与新内核代码级不兼容（版本豁免救不了），改用官方 0.1.32（12-01 发布，明确支持新内核）。备份后升级，验证 web 启动零报错、契约检查通过。
3. **WB 国内版模型清单同步到 DSH**：先清掉 WB 国内版 10 条 intern-ai 模型（48→38 条、7 厂商），再把 DSH 的模型配置整体替换为 WB 同款（DSH 独有的 9 家小厂商连同约 62 个模型全删），YAML 回读与 dump-config 校验一致。
4. **GLM 模型 max_tokens 修复**：上一步同步脚本漏写了 maxTokens/contextWindow，DSH 走默认 128000 超模型上限，调 GLM 必报"max_tokens 非法"。写补丁脚本给 37 个模型补齐（maxTokens 封顶 32768），校验全绿。
5. **技能分发规则改版**：ZCode 移出常用 agent、DSH 加入，今后分发必含 DSH；顺手把 DSH 缺的 15 个 + 2 个旧版技能全补齐（17/17 校验字节一致，DSH 现有 19 个技能）。
6. **DSH 会话 ID 能力补齐**：给 DSH 端的 agent-session-id 技能加了 `--agent dsh` 读取器（v4），实测能正确读出会话 ID（修了"目录 mtime 不更新"的坑，改为按轨迹文件时间判断）；常驻尾标方案选定 personaPrefix 注入，配置已写、待重启生效。
7. **上午 11:00 failover 兜底巡检**：补齐 12-05 三轴稿 4 端发布（博客 / Gridea / 论坛六帖 / 有道云），Inkstone 复查 audit missing=0；破解 SLG 发布死锁（总篇数恰逢 800 整数倍触发分页 400 bug，运行时补丁解除），补发技术点 + 项目流两篇。

## 二、关键决策 / 注意事项

1. **升级前先备份，且备份名带时间戳**：内置内核、系统内核、旧 Node、插件兼容清单、模型配置等 7 处备份全部落盘（如 `dsh.bak-0.2.0rc2-20261206_135335`），回滚路径明确。
2. **`--allow-scripts` 坑**：该参数不支持 project-scoped 安装（报 EALLOWSCRIPTS），必须写进 `runtime\package.json` 的 `allowScripts` 字段。
3. **better-sidebar 0.28.0 明确放弃**：新版内核没有它依赖的 `./surface` 导出，用户拍板不修，后续别再尝试。
4. **NIM"只找到 1 个模型"真相**：不是同步失败，而是 DSH 的 `subagentModelSelection` Host 白名单默认关闭（只返回父模型）；本次未动白名单，等用户拍板。
5. **智谱 API 实测撞 HTTP 429 限流**：按"限流即停手"红线未重试；另 WB 国内清单外部自己变成了 37 条（缺 Xunfi 之外的变动），非本次操作所致。
6. **DSH 会话目录的 mtime 陷阱**：目录时间停在创建时刻，判断"最近会话"必须看目录内 `session.v4.jsonl.zstd` 的修改时间，否则拿到旧 ID。
7. **SLG 死锁机理**：总篇数每满 100 整数倍，拉满整页后再翻页必报 400 且不在重试名单，audit/sync 全挂；运行时替换 list_all_posts 加"越界=已拿满"分支解决，源码固化待做。

## 三、生成的有用文件

| 文件/目录 | 路径 | 用途 |
|---|---|---|
| DSH 升级全程产物 | `D:\AI work\workbuddy\2026-12-06-13-45-47\_dsh_upgrade\` | 新版 tgz、Node v24.22.3 zip、验证日志、同步/补丁脚本 |
| DSH 客户端升级进度 | `D:\AI work\workbuddy\2026-12-06-13-45-47\进度\进度_20261206_DSH客户端升级.md` | 升级步骤、备份清单、验证结果 |
| NIM 探测问题诊断 | `D:\AI work\workbuddy\2026-12-06-13-45-47\进度\进度_20261206_1533_NIM模型探测问题诊断.md` | 白名单根因分析 |
| 会话 ID 补齐方案 | `D:\AI work\workbuddy\2026-12-06-13-45-47\进度\进度_20261206_1607_DSH会话ID补齐与常驻方案.md` | dsh reader 改动清单 + personaPrefix 方案 |
| 模型同步脚本 | `D:\AI work\workbuddy\2026-12-06-13-45-47\_dsh_upgrade\sync_wb_to_dsh.py`、`patch_maxtokens.py` | WB→DSH 模型镜像 + max_tokens 补丁（均已修复源脚本） |
| agent-teams 调研三件 | `D:\AI work\workbuddy\2026-12-06-13-45-47\DSH-agent-teams插件使用指南.md`、`DSH-agent-teams模型分配报告-T1-T4.md`、`为何DSH有agent-teams而WB和au没有-架构分析.md` | 插件用法、模型分配、架构差异 |
| 昆明租房投资提示词与演示 | `D:\AI work\workbuddy\2026-12-06-13-45-47\DSH提示词_昆明租房投资报告.md`、`进度\agent-teams\kunming-re-invest-demo\` | DSH 多智能体团队示例 |
| 改配置前备份（7 处） | 如 `cordis.patch.yml.bak-pre-sync-20261206_144224`、`models.json.bak-pre-sync-20261206_144224`、`node.exe.bak-24.19.0-20261206_135335` 等 | 全部可回滚 |

## 四、待办 / 风险

1. **DSH 客户端需用户手动重启**（进程 PID 9424 未动）：模型同步、max_tokens 补丁、常驻尾标三项都要重启后才生效。
2. **23:30 每日总结任务连续 5 天未产出**（12-02～12-06，本篇即兜底补发）：定时任务本身是否还在正常触发，需用户核查。
3. **WB 源端技能未含 dsh reader**：若日后对 agent-session-id 重新分发，会用 9-agent 旧版覆盖 DSH 的 v4 版，dsh reader 丢失；彻底解法是把 v4 合并回 WB 源端（本次未做）。
4. **NIM subagentModelSelection 白名单未改**：改了子 agent 才能看到全部 17 个 NIM 模型，等用户决定。
5. **SLG list_all_posts 的 400 分支建议固化进源码**（用户 12-05 已说"值得修"），目前只是运行时补丁，换脚本环境就失效。
6. **DSH 内置搜索与新装 searxng-web-search 的优先级**待用户拍板。
7. better-sidebar 0.28.0 维持不可用状态（用户明确不修，记录在案即可）。
