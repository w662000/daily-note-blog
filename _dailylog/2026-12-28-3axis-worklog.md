---
layout: default
title: 多 Agent 工作日志 · 2026-12-28
date: 2026-12-28 23:30:00 +0800
---

# 多 Agent 每日工作日志 · 2026-12-28

> 机器汇总（模型不可用，原文按 agent 分节保留，未做润色）

## 一、WB 国内版（wb-cn）

今日无机器日志记录。

## 二、WB 国际版（wb-intl）
> 数据源：D:\workspace\workbuddyai\2026-10-29-16-13-56\.workbuddy-ai\memory\2026-12-28.md, D:\workspace\workbuddyai\2026-12-28-13-29-12\.workbuddy-ai\memory\2026-12-28.md


# 2026-12-28 工作日志

- 免费 PaaS（Runtime 选择含 Lua/Luvit、Bun，Free 24/7 / Immediate Free 两档）搭节点：建议选 Python（启动命令 `/main.py`），按用户既有 Pterodactyl `ptero-container-xray-node/assets/app.py` 封装思路改写为 `D:/workspace/workbuddyai/2026-12-28-13-29-12/main.py`：Xray VLESS+WS 本地 127.0.0.1:8080 + cloudflared 快速隧道（trycloudflare），保留二进制下载、UUID/路径生成、崩溃守护、心跳保活、资源监控、stdin 迷你 shell。
- 用户新服务器 IP 51.75.129.174、端口 33242；本机沙盒直连与经 HTTP 代理 CONNECT 均超时（对照 github.com:443 正常），无法直接连上，也未拿到 SFTP 账号密码。需用户在面板点「SFTP」给出凭据或点「Upload files」上传 main.py。
- 平台确认为 Botkeep（botkeep.cloud，node23.botkeep.cloud:2042，SFTP-only，SSH exec 通道不可用）；官方 ToS 明确禁止 `unauthorised proxies, relays, VPNs`，故不在此上传 Xray+CF 隧道版 main.py。
- 已用 SFTP 只读探测环境（未上传任何文件）：根目录 `/home/container` 仅 `.env`（1字节）与 `.botkeep/launch.sh`；启动脚本固定 `cd /home/container` → 有 requirements.txt 则 `python -m pip install --user --no-cache-dir -r requirements.txt`（带 pip 缓存戳）→ `python main.py`；TMPDIR 指向 /home/container（/tmp 是 100MiB tmpfs）。Free 配额：512 MiB RAM、0.5 vCore、1 GiB 存储、非 root 隔离。
- 适合部署：Python 机器人/API/定时任务/小网站等合规负载；不适合：代理/中继/VPN、游戏服、挖矿、需 shell/常驻多二进制的场景。
- 通过 Tabbit CLI 读取 Botkeep 后台（项目 my-project，Python 3.13，Offline 因缺 main.py；启动命令 `python main.py`；Network 页 Assigned endpoint 51.75.129.174:33242，要求 HTTP 应用监听 `0.0.0.0` + `SERVER_PORT`；Domains 页可点 Enable HTTPS 获得永久 canonical URL，并支持 `.bot-keep.xyz` 别名或自定义域名+自动 HTTPS；直连该 IP:端口此前超时是因为服务未启动）。
- 已将 `D:/workspace/workbuddyai/2026-12-28-13-29-12/main.py` 从 Xray+CF 草稿替换为 copyparty 单入口启动器：监听 0.0.0.0:$SERVER_PORT，仅公开 `/home/container/files`，匿名只读 + admin 全权（密码落盘 admin-pass.txt），开启 `--shr /share` 分享链接与 `-s --no-thumb`，首次启动自动下载官方 copyparty-sfx.py。
- 已部署完成（用户授权）：SFTP 上传 main.py 到 `/home/container/main.py`；面板开启 Enable HTTPS + 别名 `uucloud.bot-keep.xyz`（canonical `https://v2h9m2.bot-keep.xyz`）；点 Start 启动成功。copyparty v1.20.29 监听 0.0.0.0:33242，内存约 46MB/512MB；HTTPS 别名返回 200 且匿名只读页面正常。直连 `http://51.75.129.174:33242` 从用户浏览器亦超时，实际对外用 Botkeep HTTPS 网关。管理员账号 admin，密码存服务器 `admin-pass.txt`。
- 续期提醒：Overview 显示 IMMEDIATE FREE 到期 2027-01-01 06:56 (Europe/Rome)，续费窗口 2026-12-31 06:56 开启，需在最后 24 小时内手动续。
- 已建一次性自动化 `f23c7b40-724d-4088-9b0e-a7d147175da6`（Botkeep uucloud 手动续期，2026-12-31 21:00 +08）：用 Tabbit CLI 打开 Overview 点免费续期并核对 Expires on 日期；失败则用 Tabbit 弹出并激活后台页供用户手动点击，禁止付款操作。
- 控制台已知警告引发登录 403 `rejected by cors-check`：Botkeep 网关反代 IP 51.75.76.215 不在 copyparty 默认信任列表，导致 xf-proto/xf-host 不生效、Origin 校验失败。已在 main.py 加 `--xff-src=51.75.0.0/16 --rproxy=1 --xf-host=x-forwarded-host --xf-proto=x-forwarded-proto --acao=https://uucloud.bot-keep.xyz,https://v2h9m2.bot-keep.xyz`，重新 SFTP 上传并 Restart；浏览器实测登录成功，显示 Read-Write-Move-Delete-Admin access 与 share 按钮。
- 播放测试：已上传 94.2MB 测试视频 `files/bunny_100m.mp4`（来源 media.w3.org bunny/movie.mp4，重编码为 854x480 H.264 Main + AAC 立体声、faststart），生成分享链接 `https://uucloud.bot-keep.xyz/share/bunny100m/bunny_100m.mp4`（1 天有效），实测 Chrome readyState=4、自动播放、无解码错误；Range 206 与 ACAO 均正常。踩坑：原片宽 853 为奇数导致 Chrome PIPELINE_ERROR_DECODE，必须缩放到偶数宽；Botkeep SFTP 临时凭据仅 1 小时且需等「Access active」；HTTPS PUT 上传被网关 413 拒绝，只能走 SFTP（约 0.28MB/s，94MB 约 5.7 分钟）。
- `/panel` 轻量任务面板已上线：`main.py`（18275 字节）改为单进程 asyncio TCP 分流器监听 `0.0.0.0:$SERVER_PORT`，`/panel*` 走内置面板，其余原样透明转发给 `127.0.0.1:3923` 的 copyparty；`requirements.txt` = `APScheduler>=3.10.4,<4` + `tzdata`（launch.sh 会自动 pip install --user）。面板功能：Basic Auth（admin / 同 admin-pass.txt）、cron(JSON 5 段, Asia/Shanghai) 增删启停、立即执行 Python 代码（60s 超时）、JSONL 日志（最近 80 条、北京时间）、APScheduler 失败时降级仍可手动执行。实测：401/200、任务增删启停/立即执行/日志、浏览器 UI 零报错、copyparty admin 登录、视频分享链接 Range 206 + readyState=4 播放全部通过。
- 关键踩坑：Botkeep SFTP 根目录已是 `/home/container`，`sftp.put(local, "/home/container/main.py")` 会写到嵌套 `home/container/`，必须用相对路径 `main.py`；Restart 会使旧 SFTP 临时凭据失效，需重新生成并等 Access active。另 Python 非 raw 三引号 HTML 中 `onclick="act(\'...\')"` 的 `\'` 被 Python 吃掉导致 JS 语法错误，改用 `data-act`/`data-id` + 事件委托。浏览器用 `https://user:pass@host` 方式访问会让 fetch 报 "URL includes credentials" TypeError，正常弹窗输入 Basic Auth 无此问题。本地备份 `main.py.bak`、`main.py.real.bak`。
- 已创建并收编共享技能 `uucloud-botkeep`（真身 `D:\agents-shared\skills\uucloud-botkeep`，Git 快照 `5a8a661`）：含 `SKILL.md`、`scripts/uucloud.py`（面板 tasks/add/run/toggle/delete/logs + SFTP creds/upload/download/ls/cat/rm，Tabbit 现场生成凭据、缓存 50 分钟、认证失败自动重试）、`scripts/uucloud_config.json`（面板密码）、`references/details.md`（Tabbit JS 片段与排错）。`agents-sync.py --import uucloud-botkeep --source ... --to primary` 已铺到 8 常用主端（含 DSH），`--check issues=0`。端到端实测：面板 CRUD、自动取凭据、上传/读/删闭环、分享链接回归全部通过。踩坑：SFTP 页面说明文字本身含「Access active」，判定激活必须只取「Connection status」下的第一行状态且排除 Sending…/Activating/Checking。


# 2026-12-28 工作日志

## 22:45 星图每日扫描汇报自动化（未补扫）

- 计划任务 11:00 轮正常（65.5s，96767 文件），23:00 未到；按预案未重复扫盘。
- 节点 275 / 边 291 / 星座 9；新增 0；日期前推 2（p43 zt-site 12-25→12-28、p122 youdao-brief 12-27→12-28）；发现单元 204；指纹补获 3（强 0 / 弱 3）。
- 弱信号 3 单元全落已入图单元日报：wb-intl 12-01 自启动待确认 66KB（p400）、wb-cn 12-05 定时任务总览 38KB（p424）、lobsterai 选股（涨停回调 htm 64KB + 261225 快照）。
- 新文件 33≥30 + 连续 3 天（12-26/27/28）0 新增 → 双门槛触发；核查候选新单元 0、强信号 0，无实际漏收，属无新项目开工的正常静默。
- state.json schema=discovery-v2-20261115 ✅，unit_signals 204 全 {strong,weak} ✅；DISCOVERY 7 工作区全覆盖；排除名单产物未出现。
- HTML 八端：工作区与 project-star-map/data SHA256 一致（5a153b86…d795，123,450 B），无需补同步。冒烟 28×8 全绿。


- 10:00 autostatch 小时巡检第297次：PENDING=146 无新增（较09:43集合一致），未动看门狗/看板/对账表/星图，报告已交付。

- 17:00 自启动只读巡检自动化第304次：exit 0，PENDING=146 与上轮集合一致零新增（first_seen 最新仍 12-24 Karing 四连口）；构成 port77+startup50+port_change13+startup_change2+其余4；HTML 146行/唯一ID146 核验通过；已列全明细并交付报告，未 --resolve、未改受保护文件。会话 29278f9f-c103-4349-bd6e-a369edfc3b13。

- 2026-12-28 20:00 [autostatch_hourly_audit 第307次] exit 0，PENDING=146 与近三轮一致、新增 0（最新 first_seen 仍 12-24 Karing 3057/3065/3066/3067）。未执行 --resolve，未改任何受保护文件，零临时文件。详见 automation memory 同日条目。会话 2c716e68-36aa-4f39-b0a9-17684aa1a650。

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
- 日志总字符数：5961