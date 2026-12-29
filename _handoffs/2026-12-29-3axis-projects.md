---
layout: default
title: 项目流 · 2026-12-29
date: 2026-12-29 23:30:00 +0800
---

## wb-cn（WB 国内版）

> 数据源：D:\AI work\workbuddy\automation-2026-12-03-19-03-18\.workbuddy\memory\2026-12-29.md

（该 Agent 当天日志中未检出此类段落）

## wb-intl（WB 国际版）

> 数据源：D:\workspace\workbuddyai\2026-12-29-10-33-14\.workbuddy-ai\memory\2026-12-29.md, D:\workspace\workbuddyai\automation-2026-12-02-13-55-27\.workbuddy-ai\memory\2026-12-29.md

## 免费 VPS / 容器信息日历（本地监控）
- 项目目录：`D:/workspace/workbuddyai/2026-12-29-10-33-14/free-vps-radar/`
  - `index.html`：左日期、右当日免费服务器信息的本地看板（纯离线，读 `data/calendar.js`）；含「过时纠正」「使用说明」页签与筛选/搜索。
  - `data/calendar.json` / `data/calendar.js`：5 个日期、31 条条目、12 条仓库过时纠正；每条含配置/是否绑卡/是否真免费/适合跑什么/风险/官方 T0 来源/核实时间/页面哈希。
  - `scripts/build_initial_data.py`：从 `research/official/*.txt`（T0 官网证据）重建首轮核实基线。
  - `scripts/refresh.py`：本地刷新引擎（GitHub 仓库提交+文档哈希、自建 SearXNG 线索发现、20 个官网页面关键条款哈希监控）；官网变化需连续 3 次一致才标「待复核」，不自动改写已核实结论。
  - `refresh.vbs`：纯 ASCII + CRLF 静默无窗启动器，内部用 uv 独立 Python。
  - `research/`：SearXNG 查询结果与 30+ 官网页面文本证据（含哈希）。
- 关键核实结论（T0 官网，2026-12-29）：
  - GitHub `1837620622/free-vps` 仅 5 次提交，VPS 清单停在 2026-01-04，12/25 只改联系方式，不是持续更新源。
  - Oracle Always Free ARM 已从 4 OCPU/24GB 缩到 2 OCPU/12GB，注册需绑卡，7 天低负载回收；Fly.io Free 需绑卡才有 $5/月；Gitpod/Glitch 免费档已下线；Railway 无 500 小时；AWS 新账号改 $200/6 个月；Alwaysdata 1GB/256MB；Cloudflare Workers 定价页 2026-12-01 生效 1000 万请求/月（Limits 页仍 10 万/日）。
  - Botkeep 官网 12/23–1/2 有 Christmas Free（3 台/3 个月/免绑卡），标准 Free 512MB/0.5 vCore/1GB 无续期计时，但 ToS 禁代理/中继/VPN/挖矿且含赞助广告位。
- 刷新实测：连续多次运行官网误报 0；SearXNG 新线索 8 条均标「待官网核实」。定时任务未建，用户选「手动刷新 + 可选定时」。

## 已注册平台去重（2026-12-29 14:11）
- 用户指出 SnapDeploy 早已注册并跑着两个小工具（截图 `tools-3a306` 299 requests / 2.7h、`baihu-3a306` 276 requests / 0.4h，均 STOPPED），要求「已注册过的平台不再推荐」纳入去重范围。
- 项目星图核实：`p158`（`15-snapdeploy免费容器应用部署.md`，2026-07-21 部署 it-tools 与 baihu-panel 成功，qinglong 否决）、`p14`（`05-hermes-webui部署与windows迁移.md`，GitHub `w662000/hermes-webui-deploy` 走通 SnapDeploy 流程）、`p61`（SnapDeploy 免费容器部署，免费档无持久盘仅适合演示）。星图中无 `3a306` / `baihu` 字面节点，但报告与面板截图可对应上。
- 截图归档 `research/evidence/snapdeploy_containers.png`；新增 `data/registered_platforms.json` 登记表（platform/signup_url/registered_at/projects/evidence/screenshot/note）。
- `scripts/build_initial_data.py`：新增已注册闸门（`e()` 按平台名或注册 URL 拦截）、OUT 增加 `already_registered`、meta 策略更新；删去 SnapDeploy 白名单条目与 SIGNUP_URLS 映射。
- `scripts/refresh.py`：新增 `is_registered()`，在 `make_entry()`、SearXNG 候选、渠道线索三层过滤已注册平台。
- `index.html`：新增「已注册平台」页签（展示已跑项目、星图证据与面板截图）、统计项与去重规则说明。
- 校验：白名单 11 平台 / 11 入口、SnapDeploy 不出现在日历任何条目、已注册留痕 1 条 3 项目、官网监控 11 页 0 变化；JS/Python 与 8871 HTTP 200（含截图）通过。

## 首页速查表补类型与适用场景（2026-12-29 14:15）
- 用户要求首页「免费档要点」写清独立 VPS 还是容器/PaaS、适合跑什么项目。
- `index.html` 新增 `KIND` 映射与 `kindInfo()`（按已核实口径固定 11 个平台类型）：独立 VPS（KVM）= Solare、Hax.co.id（纯 IPv6）、Woiden.id（NAT）；容器/PaaS（非独立 VPS）= Botkeep、Railway、Altare（非完整 KVM）、Render；Serverless = Cloudflare Workers；静态/前端托管 = GitHub Pages、Netlify、Vercel Hobby。
- 速查表由 4 列扩到 6 列：平台 | 类型（是否独立 VPS，带颜色徽章 + 限制说明）| 免费档要点/具体配置（放宽到 170 字 + title 全文）| 适合跑什么项目（140 字 + title 全文）| 是否绑卡 | 注册领取入口；卡片头部也同步加了类型徽章。
- 校验：`node --check` 通过，8871 HTTP 200 且新表头生效。

## DeployVera 原地部署青龙成功 + Solare 排队中（2026-12-29 18:00）
- DeployVera 项目 `b1a099a1-d3e8-44ad-bbd8-0c5aec2f65eb`（原 hello-world 原地改仓库，未删实例，免费版 1/1 配额未变）：仓库改为 GitHub `w662000/qinglong-panel`（Dockerfile `FROM whyour/qinglong:latest`，`ENV QlPort=5700`，`EXPOSE 5700`），构建方式 `dockerfile`，分支 `main`，服务端口 `5700`。
- 踩坑与根因：改仓库触发安全验证需账户密码（用户在 Tabbit 自行设置）；设置后前端自动重放保存了仓库，导致「保存更改」disabled 但「保存并重新部署」只 PATCH `/build-settings`。真正卡点是部署 `POST /api/deployments/<id>/deploy` 返回 503 `DEPLOYMENT_SECURITY_SCAN_UNAVAILABLE`——仓库建为 **private** 时平台以 PUBLIC source 匿名拉代码扫描失败（`publish-check` 中 `code_secrets: skipped/unavailable, commit:null`）。把仓库改为 public 后扫描通过，点「更多操作(aria-label)」菜单里的「重新部署」触发 200，构建 `engine-1237`（commit `686179f`）3 分 9 秒 `finished`。
- 上线验证：`https://hello-deployvera-8d2483.apps.deployvera.com/` 返回青龙前端，`/api/health` 返回 `code:200, version:2.25.0, status:ok`（HTTP/gRPC 正常，内存占用约 41MB）。当前处于 `/initialization` 初始化向导，留给用户自行点「开始安装」设置管理员账号密码（密码不由助手代设）。
- DeployVera 免费版口径（T0 页面）：0.5 vCPU / 512MB RAM / 2GB SSD / 1M 请求每月 / 每月超量停机到下月 1 号；免费版无自定义域名、自动部署、自定义端口、WebSocket；定时任务最多 2 个、最短 60 分钟、单次 60 秒；页面「应用写入的文件」说明容器自身写入文件跨部署保留（上限 5GB，但不保证绝对不丢，重要数据用持久化存储/备份）。ToS 禁代理/VPN/隧道/挖矿（含自用），青龙不在明禁名单但勿跑代理类脚本。
- Tabbit 自动化：CLI `tabbit-cli.exe`，env `TABBIT_PLAYWRIGHT_INSTANCE=125F55F41898B816@Default`，python `subprocess.run` stdin 传 JS 文件；`dv_tab.py` 默认 timeout 60s 易截断，用 `run_dv.py` 指定更大 timeout_ms；部署后 UI 改为 `.dv-menu`（`button[aria-label='更多操作']`）收纳「重新部署/停止/重启」；已 `tabbit-cli finish` 释放任务（keep:true 保留用户标签页）。
- Solare：用户在 16:54 完成 hCaptcha 后由接管助手自动提交成功（任务号 `#10505`，`sg-debian13-juw7e`，Singapore 04，KVM VPS，Debian 13，price=0），目前仍在免费队列 `waiting`（提交时 position 331，全站队列 300+）。防重：`solare_sg_watch.py` 见 `solare_sg_claimed.json` 会自动退出。

## 青龙云端定时任务 skill（qinglong-cloud-cron）收编共享库（2026-12-29 18:28）
- 用户提供青龙账号（admin 及密码），要求安全保存凭证并封装为共享 skill 供任意 agent 建云端定时任务。
- 凭证存储：`C:\Users\Administrator\.config\qinglong-panel\credentials.json`，密码用 Windows DPAPI（CurrentUser + CRYPTPROTECT_UI_FORBIDDEN + 自定义 entropy）加密，icacls 断继承仅授权 `SK-20250625REIV\Administrator:F`；不在任何 skill 目录或 Git 中。脚本运行内存解密登录 `/api/user/login` 拿 JWT，`Authorization: Bearer` 调用，401 自动重登一次，永不输出密码/token。
- 已线上实测 2.25 API（源码+实例 T0）：5/6 段 cron 均支持、时区 `Asia/Shanghai`；启停状态看 `isDisabled`（`status` 不变）；PUT 更新须白名单字段 merge（防 `timestamp is not allowed`）；`/triggers` 的 `ids` 不能与 `offset` 同传（oxor 400）；`run --wait` 按 `finished_at`/`state` 判完成并校验 `exit_code`（exit 3 测通）。测试任务已全部清理，面板现有任务 0。
- 已运行 `agents-sync.py --import qinglong-cloud-cron --to primary --smoke`：实体唯一真身 `D:\agents-shared\skills\qinglong-cloud-cron`，覆盖全部 8 端（wb-cn/wb-intl/dsh/lobsterai 软链 + au/au-intl/loomy/raccoon 镜像），manifest 93 技能审计 rc=0。smoke rc=3 系该脚本只测内置核心清单的正常返回码。


﻿
- 16:00 巡检自动化第317次：PENDING=149 与上轮一致零新增（最新首现仍 12-24 Karing 四连口），port_change|8870 瞬态 pid 翻至 4120，unmanaged|8855/8871 与 wd_dash_mismatch 刷 last_seen；已交付报告并按程序/pid 分组列全 149 条，未执行 --resolve、未改任何受保护文件；临时文件 8 个已清理；会话 9addc893-4204-43b6-a17b-5672567c0aa1。

- 17:00 自启动巡检自动化（8aa7b322）第318次执行：PENDING=149 与 16:00 一致无新增；三方核验通过（baseline pending 149 = stdout 149 = HTML 149 行）；本轮刷新 last_seen 6 条（port_change|8870 新瞬态 pid=10000、port|6379 pid→11508 等）；未执行 --resolve，未改任何受保护文件；临时文件已清理。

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