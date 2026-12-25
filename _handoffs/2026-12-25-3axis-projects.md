---
layout: default
title: 项目流 · 2026-12-25
date: 2026-12-25 23:30:00 +0800
---

## wb-cn（WB 国内版）

> 数据源：D:\AI work\workbuddy\2026-12-25-10-25-56\.workbuddy\memory\2026-12-25.md, D:\AI work\workbuddy\automation-2026-12-03-19-03-18\.workbuddy\memory\2026-12-25.md

（该 Agent 当天日志中未检出此类段落）

## wb-intl（WB 国际版）

> 数据源：D:\workspace\workbuddyai\2026-12-24-10-41-17\.workbuddy-ai\memory\2026-12-25.md, D:\workspace\workbuddyai\2026-12-24-22-47-49\.workbuddy-ai\memory\2026-12-25.md

## 交接文档与脚本打包（22:20）

- 按用户要求「你不是已经下载 hiprox 的源码还有你写的调试脚本了吗 写一个交接文档 md 我让其他 agent 修复」，产出交接文档 `D:\agent-brain\handover\2026-12-25_HiProx固定端口修复.md`（13KB，按 `D:\agent-brain\handover\TEMPLATE.md` 格式，Owner=workbuddy国际版 wb-intl，会话 ID `f39fb9db-efbe-47ec-ab37-eb36eafa7ad8`）。含用户目标/原话、源码链路、环境事实、决定性实验、未解核心、下一步优先级 1–6、关键文件绝对路径、8 条避坑提醒、需用户拍板事项；遵守 README 未写凭据原文。
- 交接调试脚本目录 `D:\agent-brain\handover\hiprox-tools\`：`hp_mon.py`、`probe_cand.py`、`dec_set.py`、`ui.py`、`test_cfg.py`、`cfg_dns.json`（`cfg_dns.json` 已把真实 hysteria2 节点替换为安全本地 socks5 127.0.0.1:1080，mixed-port=11000）。修复 `hp_mon.py` docstring 内 `C:\Users\...` 触发的 `\U` unicodeescape 语法错误（改为 raw docstring `r"""`），全部 5 个 `.py` 经 `compile()` 校验通过，`cfg_dns.json` 经 `json.load` 校验通过，`__pycache__` 已删除。
- 顺手清理 `C:\Temp` 漏网 3 个临时文件（probe16852.py / p_diagtop.png / p_icons.png），保留 `C:\Temp\HiProx-src`。


# 2026-12-25 工作日志

## Xray / sing-box / mihomo 测速差异研究（T0 源码与官方文档核对）
- 核对了 2026-12-25 当前官方文档与源码，得到几个易踩坑且已过时的认知修正：
  1. mihomo 延迟测试（adapter/adapter.go URLTest）：HTTP HEAD；`unified-delay` 默认 false（含 DialContext 隧道握手+目标站 TLS 握手），开启后复用连接测第二次请求并重置 start；支持 expectedStatus 检查。sing-box（testing 分支 common/urltest/urltest.go）：HTTP HEAD，默认不检查状态码；启用 Multiplex 时先跑一次 KeepSession 预热；`N.NeedHandshakeForWrite(instance)` 为 true 时把 start 重置到握手后。Xray 核心本身无内置面向用户的 url-test，面板延迟由 GUI 实现。
  2. mihomo TLS 指纹（component/tls/utls.go GetFingerprint + transport/vmess/tls.go）：`client-fingerprint` 为空或 `none` 时返回 false，回退 `metacubex/tls` 原生 Go TLS ClientHello；REALITY 不填 client-fingerprint 直接报错。sing-box uTLS 开启但 fingerprint 留空默认 `chrome`。mihomo `random` 指纹是 once 启动时按 6:3:1 选一次 chrome/safari/firefox。
  3. Hysteria2 CC：mihomo 用 `metacubex/sing-quic/hysteria2`，up/down 不填 `StringToBps` 为 0 → 走 `NewBbrSenderWithProfile`（BBR standard）而非 Brutal；sing-box `up_mbps/down_mbps` 留空同样走 BBR（1.14 起支持 bbr_profile）。
  4. Xray 新版（2026 文档）：`streamSettings.method`（raw/xhttp/grpc/websocket/httpupgrade/hysteria/masque/xdrive/mkcp），`finalmask`、`VLESS Encryption`（mlkem768x25519plus，默认带 padding/delay，支持 0rtt/1rtt）；Vision 在 Linux+纯 TCP 入站+TLS1.3 才触发内核 Splice（网速统计断开后才计入），Vision 默认拦截 UDP443；新 Mux 字段 `maxInnerConns` 默认 0（禁用），官方警告勿与 gRPC 等自带复用叠加。
  5. mihomo TUN 官方文档当前默认 stack 为自研 `mips`（拥塞控制默认 cubic，可选 cubic/reno/bbr/bbr3）；sing-box 1.15 起 TUN `stack` 字段已标记弃用（计划 1.17 移除，改用 sing-tun 自带栈）。
- 会话 ID 获取方式已跑通：`agent-session-id/scripts/get_session_id.py --agent wb-intl`（uv 独立 Python）。

## bot-hosting.cloud (Bot-Hosting.net) VPS/托管 IP 归属核查
- bot-hosting.cloud 跳转 bot-hosting.net（法国个体商户 Leo Andert，SIREN 894 885 003）。它实际是共享容器托管（无 root，非独立 IP VPS）：同一节点上所有租户共享节点公网 IPv4 + 分配端口；Edge 反代在欧盟（德国/芬兰 Hetzner）。
- 官方 legal 6.2 节列明部署节点供应商：Hetzner（德国、芬兰）、OVH SAS（法国，备份在 Gravelines）、DataWagon LLC（美国，独立服务器）。官网域名本身走 Cloudflare CDN（104.21.x.x/172.67.x.x），不代表节点位置。
- 实测官网示例 community-api.apps.bot-hosting.cloud -> 178.105.112.237，RIPE RDAP 网段名 CLOUD-FSN1，Hetzner Online GmbH（AS24940），ipinfo 定位德国 Falkenstein。


# 2026-12-25

- 14:06 自启动巡检定时任务第 257 次执行：exit 0，PENDING=146（扫描 14:09:27），与 13:00 第 256 次条目集合完全一致、零净新增。构成：77 端口 + 50 自启动[41 scheduled + 7 run + 2 folder] + 13 port_change + startup_change 2 + watchdog_change/dashboard_change/wd_dash_mismatch 各 1 + unmanaged|8855。HTML 报告 147 行核验一致并交付。未执行 --resolve，未修改看门狗/8853看板/对账表/projects.json/star_map.json。详见 automation memory 8aa7b322-393d-4902-8c0c-de9c2fc26c5e 第 257 条。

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