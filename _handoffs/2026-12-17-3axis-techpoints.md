---
layout: default
title: 技术点 · 2026-12-17
date: 2026-12-17 23:30:00 +0800
---

## wb-cn（WB 国内版）

> 数据源：无

（该 Agent 当天日志中未检出此类段落）

## wb-intl（WB 国际版）

> 数据源：D:\workspace\workbuddyai\2026-12-17-14-04-22\.workbuddy-ai\memory\2026-12-17.md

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