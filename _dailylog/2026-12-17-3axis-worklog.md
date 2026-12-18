---
layout: default
title: 多 Agent 工作日志 · 2026-12-17
date: 2026-12-17 23:30:00 +0800
---

# 多 Agent 每日工作日志 · 2026-12-17

> 机器汇总（模型不可用，原文按 agent 分节保留，未做润色）

## 一、WB 国内版（wb-cn）

今日无机器日志记录。

## 二、WB 国际版（wb-intl）
> 数据源：D:\workspace\workbuddyai\2026-12-17-14-04-22\.workbuddy-ai\memory\2026-12-17.md


# 2026-12-17

## 14:10 识别 WorkBuddy 安卓 App 下载二维码 + 拆包（改成国际版评估）

- 二维码解码：`https://www.workbuddy.cn/app-download/?from=pc_qr`（zxing-cpp，装在 `.venv`）
- 下载页是 SPA，APK 真实地址（从 JS 里抠出）：`https://download.codebuddy.cn/web/workbuddy/workbuddy-latest.apk`（217,785,535 B，Last-Modified 2026-12-11），存于 `apk_work/workbuddy-cn.apk`
- 包信息：com.tencent.workbuddy.app，v2.13.0 (1307)，minSdk 24 / targetSdk 36，v1+v2 签名，40 权限，27 Activity/17 Service/19 Provider
- 技术栈：Flutter（libflutter.so + 62MB libapp.so Dart AOT + flutter_assets）+ React Native（assets/index.android.bundle 5.4MB，登录组件 EmailLogin/MobileLogin/WeChatLogin/QQLogin/OneKeyLogin/SsoLogin 等）+ 大量腾讯 SDK（IM/Bugly/Qimei/TPNS/Turing/editor_sdk_ffi 219MB）
- 关键发现：
  - `assets/workbuddy-package-region.txt` 内容 = `domestic`
  - libapp.so 内有 domestic/overseas/international 区域逻辑（AppRegion/ProductRegion/workbuddy_app_region_user_override/missingOverseasHostUrls）和海外域名（www.workbuddy.ai、staging.workbuddy.ai、www.codebuddy.ai）
  - 但**接口主机地址不在任何明文里**（libapp.so/dex/assets 均无 api.* 主机），是运行时拼装/配置下发；海外 host 配置 CN 包可能缺失
  - 国际版官网/文档（workbuddy.ai）无任何移动端 App；国际版远程控制只走 IM 绑定（Assistant Remote Control：微信/企微/钉钉/Slack/Telegram/Discord）
  - 本机无 Java/adb/模拟器，改包无法签名与实测
- 结论：硬改 APK 成国际版不可行（Dart AOT 改不了逻辑、域名非明文、重签名破坏微信/QQ SDK、国际版无对应移动端后端），已向用户说明并给替代方案（官方 IM 遥控 / 自建轻量 App + PC 本地服务）

## 14:35 安卓工具链路径写入长期记忆 + web-to-apk 升级 v1.2.0 并 9 端分发

- 用户指出 D 盘已有 568MB 工具链：`D:/workspace/workbuddyai/2026-12-15-20-14-14/android-build/toolchain/`（jdk-17.0.21.1+2 / android-14 build-tools34 / android-35 platform35），不用搬。
- 已写入用户级 MEMORY.md（新增「本机安卓 APK 打包工具链」章节）。
- 升级 skill `web-to-apk` v1.1.1 → v1.2.0（源头 C:/Users/Administrator/.workbuddy/skills/web-to-apk）：build_native_shell.sh 增加共享工具链回退（TOOLCHAIN > <ROOT>/toolchain > /d/workspace/.../toolchain，固定目录名兜底）；SKILL.md 新增「本机现成安卓工具链」章节 + description 加触发词；route-native-shell.md 拆「先查本机现成 / 下载兜底」；CHANGELOG 记 v1.2.0。
- 冒烟验证：无 toolchain/ 目录、不设环境变量，用共享工具链构建模板成功（21,219B，v2+v3 签名，zipalign OK，debuggable no）。
- `sync_skill.py web-to-apk --to primary` 分发完成，绿灯闸 GREEN 9/9（wb-cn/wb-intl/au/au-intl/dsh/lobsterai/loomy/raccoon/doubao 全部 version 1.2.0 + SHARED_TOOLCHAIN 命中）。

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

- 当天有日志的 agent：1/8
- 日志总字符数：2208