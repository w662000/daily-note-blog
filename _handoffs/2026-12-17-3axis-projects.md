---
layout: default
title: 项目流 · 2026-12-17
date: 2026-12-17 23:30:00 +0800
---

## wb-cn（WB 国内版）

> 数据源：无

（该 Agent 当天日志中未检出此类段落）

## wb-intl（WB 国际版）

> 数据源：D:\workspace\workbuddyai\2026-12-17-14-04-22\.workbuddy-ai\memory\2026-12-17.md

## 14:35 安卓工具链路径写入长期记忆 + web-to-apk 升级 v1.2.0 并 9 端分发

- 用户指出 D 盘已有 568MB 工具链：`D:/workspace/workbuddyai/2026-12-15-20-14-14/android-build/toolchain/`（jdk-17.0.21.1+2 / android-14 build-tools34 / android-35 platform35），不用搬。
- 已写入用户级 MEMORY.md（新增「本机安卓 APK 打包工具链」章节）。
- 升级 skill `web-to-apk` v1.1.1 → v1.2.0（源头 C:/Users/Administrator/.workbuddy/skills/web-to-apk）：build_native_shell.sh 增加共享工具链回退（TOOLCHAIN > <ROOT>/toolchain > /d/workspace/.../toolchain，固定目录名兜底）；SKILL.md 新增「本机现成安卓工具链」章节 + description 加触发词；route-native-shell.md 拆「先查本机现成 / 下载兜底」；CHANGELOG 记 v1.2.0。
- 冒烟验证：无 toolchain/ 目录、不设环境变量，用共享工具链构建模板成功（21,219B，v2+v3 签名，zipalign OK，debuggable no）。
- `sync_skill.py web-to-apk --to primary` 分发完成，绿灯闸 GREEN 9/9（wb-cn/wb-intl/au/au-intl/dsh/lobsterai/loomy/raccoon/doubao 全部 version 1.2.0 + SHARED_TOOLCHAIN 命中）。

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