---
layout: default
title: 项目流 · 2026-12-06
date: 2026-12-06 23:30:00 +0800
---

## wb-cn（WB 国内版）

> 数据源：D:\AI work\workbuddy\2026-12-05-23-41-23\.workbuddy\memory\2026-12-06.md, D:\AI work\workbuddy\2026-12-06-13-45-47\.workbuddy\memory\2026-12-06.md

（该 Agent 当天日志中未检出此类段落）

## wb-intl（WB 国际版）

> 数据源：D:\workspace\workbuddyai\2026-10-29-16-13-56\.workbuddy-ai\memory\2026-12-06.md, D:\workspace\workbuddyai\2026-12-06-10-47-02\.workbuddy-ai\memory\2026-12-06.md

## C 盘 41 天增长体检 + 治理方案（2026-12-06 12:10）

- 分析工具：`D:\workspace\workbuddyai\tools\wiztree_multisnap.py`（多期 WizTree CSV 比对，depth5/6/7，
  自动剔除非 C 盘快照——11-19 那期实为 D 盘导出）。报告：`cdisk_reports\C盘体检与治理方案_20261206.md`。
- 核心结论：C 盘 100GB 仅剩 11.2GB，41 天净增 15.77GB ≈ **0.38GB/天**；P0+P1 清完后可清目标只剩 0.7GB，
  **每2天盲清追不上增速**，必须换打法（水位触发 + 补规则 + 治本迁移）。
- 持续增长头部：ynote-desktop +2.55、doubao\User Data +1.62、.office-raccoon\agent +1.80、
  xfgames\jmzy +0.58、.codebuddy\.workbuddy plugins/projects +0.5~1.0、openclaw tmp +0.39（现已 1.23GB）。
- 一次性跳增：docker_data.vhdx +5.08（单文件 4.99GB）、zcode preinstalled-tools +2.07、C:\temp\nsp1586.tmp +1.21。
- **规则盲区（约 5.3GB 纯垃圾）**：`C:\temp` 2.54GB（quick 模式不扫此根）、Doubao update_download 0.79GB、
  Documents\WizTree_*.csv 1.36GB、openclaw tmp 1.23GB、winevt Logs 0.73GB、Roaming\npm 1.00GB。
- 待用户决策：是否把上述盲区补进 `cdisk_rules.py`（P0/P1/P2 + WizTree CSV 保留2份），
  以及是否把定时任务改成「水位触发 <12GB + 每周深度」双轨。

## 大文件清理 A+B+C 执行（2026-12-06 13:24）

- 新增工具 `tools\cdisk_bigfiles.py`（全盘 >=N MB 大文件清单，只读，75.9s 扫 102.8 万文件）。
  报告：`cdisk_reports\大文件清单_20261206.md`（29 个 >=200MB，名义 15.24GB，扣硬链接实际 14.29GB）。
- **重要认知：Edge 的 5 份 msedge.dll 是硬链接**（3 份同 inode + 2 份同 inode），名义 1630MB 实际仅 652MB，手删不省空间还会坏 Edge。
  `Windows\Installer` 的 887MB MSI 也绝不能删（卸载/修复会坏）。
- 执行：WizTree CSV×2 (543MB) / lobsterai 备份 (316MB) / C:/WEPE (218MB) 移到 `D:/archive/*`；
  删 Ego+Tabbit crx_cache (473MB)、WDI BootPerfDiagLogger.etl (200MB)；
  `wevtutil cl Security` 把 Security.evtx 从 500MB 压到 1MB。**C: 16.66 → 18.40 GB**。
- 归档目录统一为 `D:/archive/wiztree`，驱动脚本 `ARCHIVE` 常量已同步改。
- **Docker 保留**（闲鱼监控项目要用）：不要跑 `docker system prune -a`，会删掉没在运行的闲鱼镜像。
  瘦身要走「确认镜像 → 删明确不用的 → wsl --shutdown → diskpart compact vdisk」。
- 待用户决定：`Security.evtx` 上限被设成 500MB（客户机默认 20MB），可 `wevtutil sl Security /ms:134217728` 永久压到 128MB。
- 权限认知修正：**本会话实际有管理员权限**（早前用 `whoami /groups` 判断提权失败，结论是错的，别再据此拒绝操作）。

## 曦码输入法（Xime）安装雾凇拼音 rime-ice 方案「文件冲突」修复

- 现象：方案部署失败 — 文件冲突：`lua/convert_ar_num_to_zh.lua`、`lua/date_translator.lua`、`lua/uuid.lua`（已被「内置方案包」使用）。
- 原因：曦码有「方案隔离」机制，同一时刻 rime 目录只保留一个方案来源，解压前会做路径冲突检查。rime-ice 包内带了 3 个与内置包完全同名的 lua 脚本 → 直接拒绝部署。
- 关键路径：
  - 程序：`C:\Program Files\Xime`（winxime-setup.exe 为 Tauri GUI，无 CLI 参数；winxime-server.exe 为输入法服务）
  - 配置/数据：`C:\Users\Administrator\AppData\Roaming\xime`（`.registry.yaml` 记录包归属与 sha256；`market/builtin` 内置包备份；`market/rime-ice/2026.06.30.zip` 方案包；`rime/` 实际 Rime 用户目录；`logs/server.log` 有部署日志）
- 修复动作：备份 `2026.06.30.zip.bak_20261206_1049` 后，从 zip 中剔除那 3 个 lua 文件（其余 100 个文件不动），zip 完整性校验通过，剩余冲突 0。
- 依据：内置包里的同名脚本与 rime-ice 版本代码一致（仅 CRLF/末尾空行差异），uuid.lua 内置版还多了 schema 空值判断，所以删包内重复件不影响方案（`lua_translator@*date_translator` 会解析到 `rime/lua/` 的内置副本）。
- 后续：需用户在 GUI 里点「安装」重试；若仍报冲突，退路是卸载内置方案包（自动备份在 market/builtin，可「恢复默认方案」还原）。
- 结果：11:01 安装成功（rime 目录里出现 rime_ice.schema.yaml、cn_dicts/、opencc/ 等，11:02 部署完成）；安装方式为**解压叠加**，内置方案文件未被删除；部署后 active schema 仍是 `pinyin_simp`（简体拼音），rime-ice 只是加了方案来源。

## 曦码输入法配置调优（@ 直出、关自动算式、雾凇补模糊音）

- 用户诉求：① 确认装 rime-ice 不影响已配好的模糊音；② 打 `@` 不要多候选选半角，直出 `@`；③ 输入「数字-数字」不要自动算，要直出。
- 定位：
  - `@` 多候选来源：`pinyin_simp.schema.yaml` 的 punctuator 来自 `symbols.yaml`，其中 `'@' : [ ＠, ☯ ]`（全角）与 `'@' : [ '@', ©, ®, ℗ ]`（半角）都是列表 → 打 @ 必须选一次。编译产物 `build/pinyin_simp.schema.yaml` 第 99/134 行可验证。
  - 自动算式来源：**曦码自己的**功能，不是 Rime 插件。exe 里有 `CalculatorConfig { auto_detect }` 与设置页文案「数字开头自动识别为算式，按 = 或工具栏计算」，配置项 `calculator`。rime-ice 的 `calc_translator` 反而需要 `c` 前缀（`calculator: "^cC.+"`），不参与。
  - 设置文件：`rime/xime.custom.yaml`（只记与默认不同的项，YAML 深合并）。
- 改动（均已备份 `.bak_20261206_1108`）：
  - `pinyin_simp.custom.yaml`：追加 `punctuator/full_shape/@` 与 `punctuator/half_shape/@` 均为 `{ commit: "@" }`。
  - 新建 `rime_ice.custom.yaml`：同款模糊音（en/eng、in/ing）+ 同样的 @ 直出。
  - `xime.custom.yaml`：加 `calculator: { auto_detect: false }`。
- 生效方式：曦码 IPC 走命名管道、无 TCP 端口，无法脚本触发部署 → 需用户在托盘菜单点「重新部署」/「部署方案」。部署后校验点：`rime/build/pinyin_simp.schema.yaml` 里 `"@"` 应变成 `{commit: "@"}` 而不是列表。


# 工作日志 2026-12-06
- 22:45 星图自动扫描汇报（automation 9585354d）：11:00 轮正常，228 节点不变，0 新增，前推 3；弱信号 1（p424 定时任务总览.html 待确认）；HTML 八端同步一致；冒烟绿1红16（doubao 缺失端）。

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