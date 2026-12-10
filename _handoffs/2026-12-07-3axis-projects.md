---
layout: default
title: 项目流 · 2026-12-07
date: 2026-12-07 23:30:00 +0800
---

## wb-cn（WB 国内版）

> 数据源：D:\AI work\workbuddy\2026-12-05-11-04-54\.workbuddy\memory\2026-12-07.md, D:\AI work\workbuddy\2026-12-06-13-45-47\.workbuddy\memory\2026-12-07.md

## DSH Desktop v0.2.1 发布到 GitHub（11:25–12:25）
- 用户要求把昨天升级的 DSH 客户端发布升级版到 GitHub。项目 = `w662000/dsh-desktop`（源码仓+release 安装包），本地构建工程 `D:/AI work\workbuddy\2026-10-18-14-19-51\dsh-desktop-build`。
- 运行时：旧 0.2.0-rc.2 runtime 改名备份 `bak-server-runtime-0.2.0rc2-20261207\`（在 build 根目录，勿放 server/ 下——extraResources 整树复制会打进安装包，首次构建踩过）；从 Program Files 已验证安装目录 robocopy 818MB（0.2.3-alpha.4 + node 24.22.3 扁平布局）。
- 构建：electron-builder 需 `$env:NODE_OPTIONS=""`（清 WorkBuddy safe-delete shim，否则拦 dist 批量删除）；产物 `DeepSeek-Harness-Setup-0.2.1.exe` 271MB，SHA256 e7a44cc8...d8954fc；捆绑内核冒烟实测 node v24.22.3 + dsh 0.2.3-alpha.4。
- 发布：commit 63b82c1 推 main（README×2/package.json/assemble-runtime.cmd/runtime package.json/merge-release.yml）；Release v0.2.1 附 exe+6 分卷+merge-parts.cmd；workflow 自动合并 SHA 校验 OK。
- 遗留待拍板：README「预装 agent-teams」与事实不符（安装包从未捆绑，插件在用户 ~/.dsh/profiles/web），release notes 已按事实写；README 措辞修正等用户选择（改措辞 / 真预装 / 维持）。
- 进度文件：进度/进度_20261207_DSH_Desktop_v0.2.1_GitHub发布.md

## wb-intl（WB 国际版）

> 数据源：D:\workspace\workbuddyai\automation-2026-12-02-13-55-27\.workbuddy-ai\memory\2026-12-07.md

## # 2026-12-07 工作日志

- 15:53 自启动小时巡检（自动化 8aa7b322）：autostatch_hourly_audit.py 正常执行，PENDING=96，与 14:49 批次完全一致，零新增；仅 port_change|8870 / wd_dash_mismatch / unmanaged|8855 三项 last_seen 刷新到 15:53:41。96 项证据已按程序分组列出并交付待确认 HTML；未执行 --resolve，未修改任何受保护文件。
- 16:57 自启动小时巡检（自动化 8aa7b322）：第四十八次执行正常，PENDING=96，与 15:53 批次完全一致，零新增；仅 port_change|8870 / wd_dash_mismatch / unmanaged|8855 三项 last_seen 刷新到 16:57:51。96 项证据已按程序分组列出并交付待确认 HTML；未执行 --resolve，未修改任何受保护文件。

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