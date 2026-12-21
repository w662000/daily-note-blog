---
layout: default
title: 交接文档 · 进度：Tabbit 国内版 → 国际版页面迁移
date: 2026-12-21 23:30:00 +0800
---

# 进度：Tabbit 国内版 → 国际版页面迁移

- **日期**：2026-12-13
- **状态**：✅ 已完结（scan 自动收集）
- **来源**：2026-12-13-18-44-27\进度_迁移Tabbit页面_20261213.md

日期：2026-12-13 18:45 ~ 19:14
会话：1a4a6acf-ded7-404a-a803-84386c8294d9

## 需求
把国内版 Tabbit 当前打开的页面，全部在国际版打开；保持固定页/正常页区分（用户后续选择：不固定，保持普通标签）；打开后关闭国内版，保留国际版。
国际版路径：`D:\Program Files (x86)\Tabbit_Intl\Tabbit\Application\Tabbit Browser.exe --source-shortcut-location=desktop`（实测需追加 `--disable-gpu` 才能启动，用户已确认）。

## 完成情况
| 项 | 状态 | 说明 |
|---|---|---|
| 读取国内版标签页 | ✅ | 51 个用户页面（29 固定 + 22 正常 + 3 标签组），从 tabbit-cli 的 tabs 清单 + Session 二进制(SNSS 命令12)解析 pinned |
| 启动国际版 | ✅ | 加 --disable-gpu 后成功，主进程 PID 6020 |
| 打开全部页面 | ✅(有损耗) | 命令行一次传 51 个 URL 打开；中途误用 /IM 杀进程导致国际版重启，丢页后补开 |
| 固定页还原 | ⏭️ | 用户选择"保持现状不固定"，全部为普通标签 |
| 关闭国内版 | ✅ | DOM 进程数 = 0 |

## 关键产物路径
- `target_tabs.json`：目标 51 页清单（含 pinned/group 标记）
- `tabs_all.json`：国内版原始 52 条 tabs 清单
- `urls.txt`：51 个 URL（每行一个）
- `intl_verify2.json`：国际版最终标签页快照

## 遗留/注意
1. 最终核对：目标 51 页中约 43 页能在国际版精确匹配到 URL，其余多为登录重定向(instabox/ola.cv/nameslink)、本地服务端口、file:// 加载中，实际都已打开但 URL 变化。
2. 国际版浏览器登录态可能与国内版不同，部分需重新登录。
3. CLI 在启动国际版时触发过自更新，已从 .tmp 恢复为正式 tabbit-cli.exe（v1.24.11），rollback 备份仍在 bin 目录。
4. 本机国际版必须加 --disable-gpu，否则 GPU 进程崩溃启动失败。
5. 固定页最终未还原——国际版 chrome.tabs API 无 pin 方法，需 patch Session 文件并重启，用户选择不做。
