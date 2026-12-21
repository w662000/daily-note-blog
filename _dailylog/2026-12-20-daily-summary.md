---
layout: default
title: 每日工作总结 · 2026-12-20
date: 2026-12-20 23:30:00 +0800
---

# 每日工作总结 · 2026-12-20

> 本篇由 10:00 离线兜底任务于 2026-12-21 重建：当日 23:30/22:45 汇总任务因模型不可用仅产出分节原文兜底格式，未发布双端；已按原始日志重建人读版。原文件备份为 `2026-12-20_每日工作总结.md.bak_agentformat_20261221`。

## 一、今日完成事项

**1. context-mode 全家桶接入 8 个 Agent 端（当天主线，全部完成）**
- 把 context-mode（本地 MCP 工具，把大工具输出存进 SQLite、模型只拿精简结果，省上下文）接入 8 端：WB 国内版、WB 国际版、DSH、LobsterAI、Loomy、办公小浣熊、AutoClaw 国内版、AutoClaw 国际版。
- 逐端摸清配置落点：Loomy 实为 OpenCode 底座、小浣熊是商汤 Box-Agent 底座、AutoClaw 国内版是 OpenClaw 底座、国际版是 ZCode 底座（官方支持）；DSH/LobsterAI 走 YAML 补丁文件。
- DSH + LobsterAI 重启后已验证：3 个 context-mode server 子进程稳定存活，配置生效。
- 国际版（ZCode）额外补全 hook + 3 个 ctx skill（官方支持宿主才补，其余 7 端不瞎编）。
- 新建 skill `mcp-context-mode-multiagent-setup`（8 端配置落点总表 + 5 个必踩坑 + 验证方法），分发 8 端全部成功。

**2. 3080 隐藏 DSH 溯源 + 微信桥接全清**
- 查明 3080 端口有个隐藏 DSH web 是"DSH Web UI"计划任务（登录触发、隐藏窗口）拉的，用途是把微信消息桥进 DSH 会话。
- 用户判定这是 8 月首次配 DSH 时批量配微信提醒留下的，非本人所需 → 备份 25 个文件后全清：停进程、删计划任务、删脚本和微信配置，最终 3080 无监听、DSH 桌面版（57437）未误伤。

**3. 浏览器插件大清理（Tabbit 国际版 / Edge / 国内版，四轮累计释放约 3.6GB）**
- 篡改猴恢复：国际版油猴脚本库损坏（只剩心跳元数据），用国内版的完整库（13 个脚本）整目录替换恢复，另找到 11-26 的旧备份 zip（17 脚本）。
- 插件备份：建 `D:\TabbitPluginsBackup`，含 13 个脚本源码 + 元数据 + LevelDB 原库 + 扩展清单（25 个）。
- 四轮清理：国际版 14 个扩展（896.8MB）→ Edge 10 项（1027MB）+ 国内版 9 项（740.2MB）→ 旧 profile + crx 缓存（1020MB），全部先备份后删除，0 失败。
- 顺手把 C 盘 Downloads 的 18 项（约 1.1GB）迁到 `D:\HDDownload`。

**4. 签到体系大修（多端接入 + 修复 daily_combo）**
- 重写 `daily_combo.py` v2：token 改为运行时解密、签到优先走本机 RPC（wbipc）再退回直连，喵旅行直连并实测领到当日奖励。
- 新增国际版签到脚本（实测已签，连签 3 天）+ LobsterAI、AutoClaw 国内/国际、豆包 3 个签到脚本（均实测成功），配套新建 3 个定时自动化。ZCode / Loomy / 小浣熊暂无可用方案，未接入。

**5. 其他**
- GitHub 调研 YouTube 下载工具（用户大陆速度诉求）：结论 yt-dlp 是唯一核心，GUI 都是它的壳；用户确认 Windows + 要浏览器扩展 → 选定 MediaGo v3.6.0（Chrome/Edge 扩展随安装包）。
- 改造 `gridea_auto_sync.py`：多出口探测推送，绕开 7897 死代理，实测 10808 出口推送成功，Gridea 恢复自动更新能力。
- C 盘清理巡检第 16 次：释放 0.94GB（豆包更新缓存为主），可用空间 15.60 → 16.52GB。

## 二、关键决策 / 注意事项

- **YAML 配置两个坑（DSH/LobsterAI 类）**：新增条目必须用 `- insert:` 块（顶层 `- id:` 报 entry not found）；Windows 路径必须用**单引号**（双引号里 `\U` 会被当 Unicode 转义）。
- **3080 溯源方法论**：用文件创建时间（birth time）做时间线溯源，锁定"DSH Web UI"计划任务为 8 月批量配微信时所建；安全审计（4698）未开启导致无法 100% 确认创建者，属既有盲区。
- **浏览器清理红线**：不碰 Secure Preferences（改 MAC 校验会导致全部扩展配置重置）；AI 运行依赖（LocalAgent workspace-dependencies 1.3GB）不可删；清理后扩展页可能显示"已损坏"，需手动点移除。
- **签到脚本安全做法**：token 全部运行时解密（不落盘明文）、优先本机 RPC 零凭据，签到接口与喵旅行接口的 host 不同（喵旅行必须带 X-User-Id 走直连）。
- **context-mode 限制**：无 hook 自动拦截（需提示词驱动，仅 ZCode 官方支持 hook）；ctx_execute 非强隔离沙箱；Loomy / 小浣熊 / AutoClaw 两版需重启后才生效。

## 三、生成的有用文件

| 文件/目录 | 路径 | 用途 |
|---|---|---|
| 插件备份目录 | `D:\TabbitPluginsBackup\` | 油猴脚本 + 扩展清单 + 清理前备份 + 清理报告 |
| 微信桥接清理备份 | `D:\AI work\workbuddy\备份\清理微信桥接_20261220_1155\` | 25 文件/165K，3080 微信桥接全量备份 |
| 新 skill | `mcp-context-mode-multiagent-setup`（已分发 8 端） | context-mode 8 端接入指南 + 踩坑清单 |
| context-mode 进度文件 | `D:\AI work\workbuddy\2026-12-20-11-13-24\进度\` | 8 端接入 / 溯源 / 验证共 8 份进度记录 |
| daily_combo.py v2 | `D:\AI work\workbuddy\scripts\daily_combo.py` | 签到+喵旅行（RPC 优先 + token 运行时解密） |
| 多端签到脚本 | 同目录 `daily_checkin_intl.py` / `daily_lobsterai.py` / `daily_autoclaw.py` / `daily_doubao.py` | 国际版 / LobsterAI / AutoClaw 双版 / 豆包签到 |
| Gridea 推送改造 | `D:\AI work\workbuddy\gridea_auto_sync.py` | 多出口探测推送，绕开死代理 |
| 篡改猴恢复备份 | `D:\workspace\workbuddyai\2026-12-20-14-11-38\.tools\tm_restore\` | 国际版油猴 LevelDB 恢复前备份 |
| MediaGo 调研结论 | 见 wb-intl 会话日志 | YouTube 下载工具选型（v3.6.0） |

## 四、待办 / 风险

- **重启生效项**：context-mode 在 Loomy、办公小浣熊、AutoClaw 两版共 4 端已配置但**需重启应用才生效**；WB 两版也需重启后核验。
- **扩展页"已损坏"提示**：清理后 Tabbit/Edge 扩展页可能显示残留项"已损坏"，属预期，手动点移除即可。
- **Edge/国内版仍有大件未清**（仅列清单未动）：Edge Extensions 仍有残留（Service Worker 52.6MB 等）、国内版 Tabbit Extensions 878MB，是否再清等用户决定。
- **签到体系待观察**：新增 3 个自动化的稳定性待跑几天验证；ZCode（限时套餐领取）、Loomy、小浣熊三端无签到方案。
- **23:30/22:45 汇总任务连续第 19 天无有效人读产出**（当日模型不可用，fallback 仍为分节原文），本兜底持续生效中，建议核查定时任务模型可用性。
- **MediaGo 使用前提**：YouTube 下载仍需用户自解决跨境网络，工具本身不解决速度瓶颈。
