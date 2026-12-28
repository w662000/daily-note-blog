---
layout: default
title: 技术点 · 2026-12-28
date: 2026-12-28 23:30:00 +0800
---

## wb-cn（WB 国内版）

> 数据源：无

（该 Agent 当天日志中未检出此类段落）

## wb-intl（WB 国际版）

> 数据源：D:\workspace\workbuddyai\2026-12-28-13-29-12\.workbuddy-ai\memory\2026-12-28.md, D:\workspace\workbuddyai\automation-2026-12-02-13-55-27\.workbuddy-ai\memory\2026-12-28.md

## # 2026-12-28 工作日志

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
- 控制台已知警告引发登录 403 `rejected by cors-check`：Botkeep 网关反代 IP 51.75.76.215 不在 copyparty 默认信任列表，导致 xf-proto/xf-host 不生效、Origin 校验失败。已在 main.py 加 `--xff-src=51.75.0.0/16 --rproxy=1 --xf-host=x-forwarded-host --xf-proto=x-forwarded-proto --acao=https://uucloud.bot-keep.xyz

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