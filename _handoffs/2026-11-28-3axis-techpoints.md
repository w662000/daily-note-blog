---
layout: default
title: 技术点 · 2026-11-28
date: 2026-11-28 23:30:00 +0800
---

## wb-cn（WB 国内版）

> 数据源：无

（该 Agent 当天日志中未检出此类段落）

## wb-intl（WB 国际版）

> 数据源：D:\workspace\workbuddyai\2026-11-28-12-23-45\.workbuddy-ai\memory\2026-11-28.md, D:\workspace\workbuddyai\2026-11-28-13-29-43\.workbuddy-ai\memory\2026-11-28.md

## 三文件夹分类（21:03~21:45）

- 用户在 Inkstone 建了 3 个文件夹（工作日志/项目流/技术点）。新建 `scripts/assign_note_folders.py`：按 inkstone_ledger.jsonl 台账 axis→folder，PATCH folderId+rev（quiet/preserveVersion），天然幂等（已是目标 folder 跳过）。
- 主轮 774 篇 moved=764 fail=8（偶发 409：代理超时重试导致同篇 PATCH 两次、第二次带旧 rev）；复跑一轮 moved=0 kept=772 fails=0 收尾。2 篇 Welcome 起始笔记不分类（正确）。
- 最终分布验证（全量分页统计）：技术点 346 / 项目流 270 / 工作日志 156 / 根目录 2。与 WP 分类计数一致（工作日志多出的 5 篇为 11-23~27 补发）。
- **inkstone_publish.py 已加自动入文件夹**：resolve_folders() 按名字实时解析 3 个文件夹 id，sync 的 POST/PATCH payload 带 folderId——以后新笔记自动进对应文件夹，无需再手工分类。注意 `GET /api/notes?folderId=x` 的过滤参数不生效（返回全部），统计分布要全量拉取后按 folderId 计数。

## 文件夹内时间排序修复（21:50~22:0x）

- 用户问文件夹内是否按时间降序。机制上 Inkstone 默认 sort='updated' desc（置顶优先），但当晚分类操作把 772 篇 updatedAt 刷成分类时刻，排序退化为导入序兜底，实际不是文章日期序（工作日志里 08-15 排在 08-26 前）。
- 修复：`scripts/fix_note_timestamps.py` 生成 1544 条 SQL（772 篇 × UPDATE created_at/updated_at=文章自身日期 + INSERT changes upsert 让已连客户端增量同步），wrangler d1 execute --file 执行（rows_written 6176）。前置备份：notes_ts_backup_20261128_2150.json（774 行原始时间戳）。
- 文章日期来源：legacy 767 篇用 manifest 的 WP published；dailylog 补发 5 篇用本地 frontmatter date；Welcome 2 篇不动。
- 验证：工作日志 11-27→11-23、项目流 11-15→11-13、技术点 11-17→10-26，全部严格文章日期降序 ✓
- 排序机制备忘：UI 排序键 updated/created/title + asc/desc，isPinned 优先置顶；同值落 id 字典序。PATCH API 无法设置 updatedAt，只能绕过应用层直改 D1（changes 表补 upsert 记录保持客户端一致）。


# 2026-11-28 工作日志

## 华为云新加坡 ECS 资源评估 + 轻量运维部署（15:06~15:15）

- 主机：华为云新加坡 ECS `hcss-ecs-ddda` / 111.91.31.39；handoff 文档在 `C:\Users\Administrator\.openclaw-autoclaw\workspace\.openclaw\tmp\handoff-huawei-ecs.md`（快照 2026-11-22）。
- **只读 SSH 实测纠正 handoff 数据**：Netdata 实际 RSS 主进程 131MB + python.d.plugin 39.6MB + apps.plugin 11.5MB ≈ 178MB，不是 handoff 写的 31MB（page cache=16 和 bind=127.0.0.1 配置确实生效，但插件把占用推高了）；fail2ban 68MB；Xray 38.6MB；vnstatd 2.7MB；journal 磁盘 120M。未装 Docker。
- 动工前备份：`/root/manual_backup_20261128_1512/pre_change.tar.gz`（17MB，sha256 `a5771e8b056ec2827d961d0ad518cbd4b1402ecbdf6ac3922f6cde27f1d1e629`）。
- 已执行：
  1. `systemctl stop netdata && systemctl disable netdata` → 19999 端口不再监听，available 内存 273MB → 454MB（+181MB）。恢复命令：`systemctl enable --now netdata`。
  2. apt 安装 rclone 1.60.1（curl 已有）。
  3. 部署 `/root/scripts/backup_configs.sh`（rclone local backend 备份 /etc/xray、crontab、fail2ban、sshd_config.d、/root/scripts 到 `/root/backups/configs/<时间戳>`，保留 7 天），cron 每日 03:00；手动实测成功，日志 `/var/log/config_backup.log`。
  4. 部署 `/root/scripts/notify.sh` + `notify.conf`（WEBHOOK_URL 留空，只记 `/var/log/notify.log` 不报错；payload 为企业微信/钉钉风格 text JSON），systemd timer `heartbeat-notify.timer` 每日 09:00 心跳，下次触发 2026-11-29 09:00。
- 本地脚本源文件（base64 传输用）：`D:\workspace\workbuddyai\2026-11-28-14-30-23\deploy_tmp_20261128\`。
- **待用户提供**：① rclone 云备份目标（华为云 OBS 或其他 remote 的凭据/配置），目前只做本地备份；② 推送 webhook URL（企业微信/钉钉/Server酱等），拿到后填 `/root/scripts/notify.conf` 并实测真实推送。
- 结论：青龙/白虎面板仍不适合这台 1G 机；停掉 Netdata 后 available 约 440~454MB，适合 cron 备份、脚本任务、WireGuard 等轻量服务。

## 重建 Runbook 落地（15:35~15:43）
- 用户明确：不做系统盘快照，只备份服务/配置，系统坏了重装 Debian 12 再按 runbook 恢复。
- 已写 `/root/scripts/REBUILD.md`（3725 字节，本地 md5 `6732930051babae5894a077302bff63f`，远端一致）：覆盖控制台重装+安全组、SSH 密钥加固、Xray 配置还原与 `xray url`、fail2ban(backend=systemd)/vnstat、rclone 凭据重填、cron/timer 恢复、验证清单与已知坑。
- `backup_configs.sh` 加注释明确 `/root/scripts` 递归包含 REBUILD.md；手动跑备份验证 `/root/backups/configs/20261128_154306/scripts/REBUILD.md` 已落盘。
- 云备份仍未配：CF R2 未开通且用户没绑卡；给出华为云 OBS 为首选替代，等 AK/SK + bucket + endpoint。

## 会话约定复核
- 本机用户级 MEMORY.md 红线已遵守：子进程无弹窗（全程 SSH 只读/命令，无 Windows 控制台程序）、升级前先备份、数字标可信度、不瞎编官方要求。


# 2026-11-28 工作日志

## 曦码（Xime / 曦码·曜，Rime 内核）翻页键配置

- 用户诉求：把候选栏翻页改成 `-` `=`（Rime 标准），顺带 `[` `]`。
- 配置落点：`C:\Users\Administrator\AppData\Roaming\xime\rime\default.custom.yaml`
  - 注意：同目录 `xime.custom.yaml` 是曦码设置页（候选词数量）用的；`C:\Program Files\Xime\user-data\default.custom.yaml` 是程序内置基线，会同步覆盖用户目录那份，**不要直接改内置基线**。
- 正确写法（已验证生效）：在 `patch:` 下用 `key_binder/bindings/+:` 追加，**不要用 `bindings:` 直接写**（Rime 列表默认整体替换，会冲掉 `default.yaml` 原有 ↑↓/数字选字绑定）。
- 备份：`default.custom.yaml.bak_20261128_1330`
- 验证：用户点「重新部署」后 `build/default.yaml` 中新增 minus/equal/bracketleft/bracketright 四条 Page_Up/Page_Down 绑定，原有 ↑↓ 与 1-9 选字保留完好。
- 风险：曦码在启动/设置变动时会重新同步 `default.custom.yaml`，改动可能被覆盖，翻页失灵时检查该文件并重新追加。

## 12:25-12:31 技能星空图清晰度修复（已完成 ✅）

- 用户反馈 AutoClaw 国际版查看副本技能星空图界面/文字糊，要求参考项目星图 `D:/workspace/workbuddyai/2026-10-29-16-13-56/星图预览.html` 提高清晰度。
- 根因：技能星图首屏 `DPR=1` 且从未调用 `calcDPR()`；自动 DPR 上限写死 2；`skillmap.dpr` 只写不读；fit 边距/缩放偏小；低星标签 9.4px/alpha 0.88。
- 动工前备份 18 个文件并逐文件校验：`D:/workspace/workbuddyai/2026-10-29-16-13-56_bak_20261128_122904_skillmap_clarity`（8 端 HTML+JSON、查看副本 HTML、同步脚本、manifest）。
- 修改权威 HTML `C:/Users/Administrator/.workbuddy-ai/skills/skill-star-map/data/skill星空图-全量.html`：
  - DPR 与项目图一致：自动 2~2.5、手动 2×/3×、刷新后从 localStorage 恢复；初始化即 `calcDPR()`，解决首屏 1 倍渲染。
  - fit 边距改为 64/84/104、缩放系数 0.85→0.95，标签/光晕不再贴边。
  - 低星标签 9.4→10.8px、alpha 0.88→0.95、描边 2.6→3.0；保留收紧碰撞盒防重叠。
  - body 加 `-webkit-font-smoothing: antialiased; text-rendering: optimizeLegibility;`。
- 用 `sync_skill_starmap.py --skill-only` 同步，9 份 HTML 哈希统一 `8673f3910445`；8 份 JSON 与数据对象未变；dry-run 0 更新，幂等。
- 验证：JS `node --check` 通过；9/9 HTML 哈希一致；8/8 JSON 未变；DATA 语义未变。
- 已知非本次问题：4 个旧模型 skill（autoclaw-add-model 等）星图有节点但磁盘已无，同步器保留节点并把覆盖归零，日志照常报 4 条。

## autoclaw-115（AutoClaw 1.15）

> 数据源：无

（该 Agent 当天日志中未检出此类段落）

## zcode（ZCode）

> 数据源：C:\Users\Administrator\.zcode\cli\db\db.sqlite

（该 Agent 当天日志中未检出此类段落）