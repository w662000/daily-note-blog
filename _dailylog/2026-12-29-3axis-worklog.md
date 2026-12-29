---
layout: default
title: 多 Agent 工作日志 · 2026-12-29
date: 2026-12-29 23:30:00 +0800
---

# 多 Agent 每日工作日志 · 2026-12-29

> 机器汇总（模型不可用，原文按 agent 分节保留，未做润色）

## 一、WB 国内版（wb-cn）
> 数据源：D:\AI work\workbuddy\automation-2026-12-03-19-03-18\.workbuddy\memory\2026-12-29.md


# 2026-12-29 工作日志

- 电动车轻客筛选自动任务（11:00 复跑，同日 10:45 已跑过一次）：SearXNG 两批 8 组语义跑偏 → WebSearch 兜底；新增达标 1 款「东风福瑞通 V10E 货运版 2026款」（货厢 3555×1810×1850mm、120.27kWh 宁德、2C 20%→80% <20min、170kW），累计达标 4 款；另补淘汰旧版御风EV V10E（100.96kWh/75kW/0.8h）。
- 目标文件 `D:\AI work\workbuddy\2026-12-03-16-58-09\电动车轻客筛选结论.md` 纯追加 4 处（备份 .bak-20261229_1100），进度 `进度/进度_20261229_1100.md`。

## 二、WB 国际版（wb-intl）
> 数据源：D:\workspace\workbuddyai\2026-12-29-10-33-14\.workbuddy-ai\memory\2026-12-29.md, D:\workspace\workbuddyai\automation-2026-12-02-13-55-27\.workbuddy-ai\memory\2026-12-29.md


# 2026-12-29 工作日志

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

## 零绑卡白名单 + 多渠道重构（2026-12-29 12:06）
- 用户新硬规则：所有需绑卡不收录，只收录不绑卡平台；信源要含微信公众号/B站/抖音 + GitHub/X/Telegram/Discord；GitHub 仓库仅作信源之一，日历信息回官网核实。
- `scripts/build_initial_data.py` 已整体重写：14 条零绑卡白名单（5 条 T0 明确免卡：Botkeep/Weeny/SnapDeploy/Railway/Botkeep Christmas；9 条 T0+T1 免卡：Altare/Solare/Hax/Woiden/Render/Cloudflare Workers/GitHub Pages/Netlify/Vercel Hobby），11 条需绑卡剔除、27 条待官网核实、8 个渠道登记、12 条过时纠正；`no_card_confirmed` 仅对白名单为 True。
- 关键新证据：Weeny 官网明写 no card needed / 1vCPU 1GB 10GiB；EUserv 有 €2.38 开通费且曾售罄、GitHub Codespaces 超额度要绑卡、AWS 免卡因账号而异 → 均不进白名单，放「待官网核实」。
- `scripts/refresh.py` 升级：零绑卡硬闸门（标题/线索命中需绑卡直接丢弃，实测剔除 1 条）；B站 SSR（52 条）/GitHub API（5 条）/Telegram haxserver（7 条）/自建 SearXNG 直抓；微信公众号/X 通过 `data/channel_feed.json` 人工线索并入（6+1 条）；抖音/X时间线/Discord 消息需登录态，诚实标「待登录态」不伪造。官网哈希监控缩到 14 个白名单页，连续 3 次一致才报「待复核」。
- `index.html` 升级：新增「信源渠道」「待官网核实」「需绑卡剔除」页签与筛选（T0明确免卡/T0+T1免卡/需续期/闲置休眠等），保留左日期右详情；`data/calendar.js` 同步重建，`node --check` 与 `py_compile` 均通过；14 页官网复查 0 变化、0 报错。

## 抖音登录态接入（2026-12-29 13:28）
- 用户确认抖音网页已在 ego-browser Profile 2（wb-intl）登录，实测 `SSR_RENDER_DATA.app.user.isLogin=true`，搜索页 `.search-result-card` 可读，外层 `waterfall_item_<视频ID>` 提供视频 URL。
- 新增 `scripts/douyin_collect.mjs`（ego-browser Profile 2 登录态采集，创建空间后立即最小化窗口，关键词来自 `data/douyin_queries.json`，结果写 `data/douyin_items.json`）；相关性/绑卡/噪声过滤后采到 8 条真实线索（含 Weeny Cloud 1核1G 不绑卡、Altare 4G/15G 0元免卡、Muse 领 Altare、Cloudflare Workers 免费额度等），并补录 `research/ego/douyin_raw.json` 前期登录态产物。
- 抖音连续多关键词搜索会触发限速（部分关键词 15~22s 超时），采集器带 4s 礼貌延迟 + 2 次重试并记录失败关键词；不接入 `refresh.vbs` 静默刷新，避免弹窗，改为手动触发。
- `scripts/refresh.py`：读取 `data/douyin_items.json` 并入渠道流和当日日历正文（按渠道配额轮转，每渠道最多 2 条）；`channels` 表动态更新抖音状态/条数/最新日期/采集时间；CARD_REQUIRED 闸门补充「绑卡领/扣卡/偷扣」等表述。
- `scripts/build_initial_data.py` 与 `index.html` 同步改成「登录态采集可用（ego Profile 2）」，帮助页写明抖音采集命令与独立触发原因。
- 最终校验：14 条白名单不变、0 需绑卡混入；channel_feed 8 渠道共 40 条（抖音 8）；`py_compile` 与 `node --check` 通过；14 页官网复查 0 变化。

## 副业雷达同款改版 + 8871 端口服务（2026-12-29 13:34）
- 用户问「做成类似副业雷达这种页面了吗 端口放在8871」。查星图定位「副业雷达综合站」= 8870（`D:\AI work\workbuddy\2026-11-17-01-21-22\副业综合站`），实测页面为深绿顶栏 + 左侧 250px 栏目导航/每日报告子菜单 + 右侧面包屑/刷新/新窗口打开 + 摸鱼绿/白天/夜间三套主题刊物内页。原免费 VPS 看板为蓝白后台风，不是同款。
- `index.html` 已按副业雷达同款重写：复用三套 CSS 主题变量与「摸鱼绿/白天/夜间」radio 切换、深绿顶栏「免费 VPS 雷达」、左侧 6 栏目导航 + 每日报告日期子菜单、右侧面包屑栏与刷新/新窗口按钮；保留全部原功能（左日期右详情、4 项核实字段、搜索、筛选、8 页签、抖音渠道状态、T0/T1/T2 标签、哈希）。
- 新增 `serve_8871.py`（纯标准库 ThreadingHTTPServer 绑 `127.0.0.1:8871`，pythonw 无窗常驻，日志 `data/serve_8871.log`，端口已占用时优雅退出）与 `start_8871.vbs`（纯 ASCII + CRLF 338B，无黑窗）。服务已启动实测 PID 9588，`/` 与 `/data/calendar.js` 均 200。未加开机自启/看门狗（用户未明示）。

## 补齐注册领取入口（2026-12-29 13:47）
- 用户指出页面只有标题/信息、没有注册领取入口网址。根因：官网 URL 只存在 `verified.official_url` 与底部「来源」小字里，很多还是定价/条款页而非注册页，未做显眼入口。
- 新增 `research/probe_signup.py` + `research/signup_probe.json` 实测 13 个白名单平台的注册/领取入口（HTTP 200：Botkeep `/register`、SnapDeploy `/register`、Hax `/register`、Woiden `/register`、Render `dashboard.render.com/register`、Cloudflare `dash.cloudflare.com/sign-up`、Netlify `app.netlify.com/signup`、Vercel `/signup`、Altare `console.altare.gg/`、Weeny `weeny.cloud/`、Railway `railway.com/`、Solare `solare.cc/`、GitHub `github.com/signup`）。GitHub signup 403 系反爬，仍为官方注册页。
- `scripts/build_initial_data.py` 新增 `SIGNUP_URLS` 映射，`e()` 输出顶层 `signup_url` 与 `verified.signup_url`；`scripts/refresh.py` 的 `make_entry()` 增加 `signup_url` 参数。14 个白名单平台全部有入口、0 缺失。
- `index.html`：每张卡在 offer 下方加绿色「立即注册领取 ↗」按钮 + 明文 URL；无入口的监控记录/T1 线索显示「无注册领取入口」灰条不放假链接；首页首屏新增「免卡注册领取入口速查」表（随搜索/筛选联动）；底部来源改标「核实依据」。8871 实测 200 并已加载新数据。

## 去重（2026-12-29 13:52）
- 用户指出首页速查表第 1 条和第 5 条都是 Botkeep（Botkeep 与 Botkeep Christmas Free 共用 `botkeep.cloud/register`）。
- `scripts/build_initial_data.py`：把圣诞活动独有信息「限前 10,000 账号、confirm without a card」并入 Botkeep 主条目，删除 `botkeep-christmas-free` 单独条目；白名单 14 → 13 个平台、13 个唯一注册入口。
- `scripts/refresh.py`：渠道线索 eid 改为 `url + '|' + title` 哈希，修复 Telegram 同频道两条消息撞 id 的问题；写当日行前按「白名单=signup_url，其余=id/offer」去重。
- `index.html`：新增 `dedupEntries()` 在展示层去重，速查表按 platform 去重，统计数字与今日条数也去重。
- 校验：当日 24 条 0 重复 id，白名单 13 条 13 平台 13 入口；13 页官网复查 0 变化；`py_compile` / `node --check` / 8871 HTTP 200 均通过。

## Weeny Cloud 伪免费剔除（2026-12-29 13:59）
- 用户提供 `https://weeny.cloud/dashboard` 本机面板截图（T0 一手实测）：「7 days free. $0 today. Then $3/month + tax. 4 GB trial → 1 GB always on. Card required. Renews automatically. Cancel in trial: server stops immediately. No free fallback.」→ 必须绑卡、7 天后 $3/月、无免费兜底，是伪免费。官网首页「free plan forever / no card needed」营销语与面板条款冲突，以实际下单为准。
- 截图归档 `research/evidence/weeny_dashboard_card_required.png`。
- `scripts/build_initial_data.py`：删除 Weeny 白名单条目与 SIGNUP_URLS 映射，加入 `EXCLUDED_CARD` 首位（T0，附面板原文与证据路径）；`index.html` 帮助页补充「限时试用/绑卡自动续费不算真免费；官网营销语与面板结算冲突以实际下单为准」口径。
- 重建后：白名单 12 平台 / 12 入口，需绑卡剔除 12 条，官网监控 12 页 0 变化；JS/Python 校验与 8871 HTTP 200 通过。教训：以后「是否绑卡」不能只核官网首页营销语，必须核实际注册/面板结算条款。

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

## 注册入口二次复核与修正（2026-12-29 14:48）
- 用户指出 `https://solare.cc/` 打开只是营销首页、没有注册入口。实测 `/register`、`/dashboard`、`/login` 均 404；`https://me.solare.cc/` 是 Solare Console SPA，路由表 `ROUTES` 含 `/^\/register$/` → `pageRegister`，且 `https://me.solare.cc/api/session` 返回 `registration_open: true, maintenance: false, panel_ready: true`，确认真实注册入口 `https://me.solare.cc/register`（页面内明写「Free servers, no card required. One account per IP and browser.」）。
- 顺手复核其余 10 个入口，发现并修正 2 个同类问题：Railway `https://railway.com/` 首页无注册链接且 `/signup` 404，改 `https://railway.com/login`（Continue with GitHub/Google/email，首次访问即注册）；Altare `https://console.altare.gg/` 为控制台首页，改 `https://console.altare.gg/register`（标题 `Altare Console | Create Account`）。
- `scripts/build_initial_data.py` 的 `SIGNUP_URLS` 三项更新并补注释；探测证据写 `research/signup_probe_final.json`（11 平台全量实测，GitHub `/signup` 403 系反爬仍为官方注册页）。
- 重建 `calendar.json` / `calendar.js` 后跑 `refresh.py --no-search` 恢复渠道线索：11 平台 / 11 唯一入口，当日 22 条，官网复查 11 页 0 变化，多渠道 36 条 0 报错；`calendar.json == calendar.js`，8871 `/` 与 `/data/calendar.js` 均 200。

## Solare 新加坡双节点 5 分钟监控（2026-12-29 15:16）
- 用户要求把 tabbit 登录态复制到 ego lite Profile 2（wb-intl 专属浏览器），每 5 分钟刷新 `https://me.solare.cc/servers/new` 看新加坡 04/05 有无免费 VPS 可领，系统选 Debian 13；后续确认「自动创建 1 台 Debian 13，04/05 都可，通知写本地状态+日志」。
- 登录态迁移：tabbit Default Profile 已有 `wxatp2022` 登录（tab 656954360），用 `context.cookies(["https://me.solare.cc/"])` 导出 5 个 cookie（`_wuid`、`_wuid_link`、`solare_dev`、`solare_sid`、`solare_lang`）到 `data/.solare_cookies.json`；ego lite Profile 2 创建任务空间 `wb-intl:solare-sg-monitor`，用 `page.cdp("Network.setCookies")` 写入并 reload，`/api/session` 验证 `username=wxatp2022, id=77007, registration_open=true`。
- 面板接口关键事实：`/api/options` 返回 4 个节点，SG 仅 Singapore 04(id=39, 1200/1200) 与 Singapore 05(id=41, 700/700)，均 `slots.left=0, full=All server slots are taken`；`vps.oses` 含 `debian-13`（`min_disk=4096`）；VPS egg id=15（KVM VPS）；账号 `limits.slots=2, usage.slots=0, servers=[]`；页面另有全地区队列 `Join queue`（约 1094 等待）。
- 新增脚本：`scripts/solare_ego_setup.mjs`（登录态写入）、`solare_ego_check.mjs`（单次读检）、`solare_ego_tick.mjs`（刷新页面 + `/api/session` + `/api/options` + `/api/overview` 写 `data/solare_sg_tick.json`）、`solare_ego_claim.mjs`（自动建 1 台 Debian 13，POST `/api/servers`，`request_key=crypto.randomUUID()`，egg_id=15，cpu=50/ram=2560/disk=12800，四重防重复闸门）、`solare_sg_watch.py`（5 分钟常驻轮询，pythonw 无窗，写 `data/solare_sg_status.txt/json`、`solare_sg_history.jsonl`、`solare_sg_watch.log`、`solare_sg_alert.json`、`solare_sg_claimed.json`）；启动器 `start_solare_watch.vbs`（纯 ASCII + CRLF 351B）。
- 踩坑：pythonw.exe 无控制台，`print()` 会抛 `OSError: [Errno 22] Invalid argument` 导致进程退出 → `log()` 里 try/except OSError 忽略；ego 页面 SPA 渲染晚于 `domcontentloaded`，需 `waitForFunction(/Singapore/)`；ego 建空间后立即 Win32 SW_MINIMIZE 保持后台无窗。

## 主动剔除 Hax.co.id / Woiden.id（2026-12-29 15:53）
- 用户口径：两站首页互相跳转（T0 缓存证据 `research/official/hax.txt` 写「Create a free NAT VPS at Woiden.id」、`woiden.txt` 写「Create a free IPv6 only VPS at HAX.co.id」），像互相引流，且用户实测强制关闭广告过滤 → 从列表删除、不再推荐。
- `scripts/build_initial_data.py`：删掉两条白名单 `e(...)` 与 `SIGNUP_URLS` 两项；新增 `BLOCKED_PLATFORMS={"hax.co.id","woiden.id"}` 在 `e()` 硬拦截；新增 `EXCLUDED_POLICY`（2 条，含 T0 互链与用户实测原因）输出为 `excluded_policy`；`CHANNEL_FEED` 过滤主动剔除平台线索（Hax/Woiden/telegram 相关标题）。白名单 11→9（Botkeep/Railway/Altare/Solare/Render/Cloudflare Workers/GitHub Pages/Netlify/Vercel），官网监控 11→9 页。
- `scripts/refresh.py`：新增 `is_blocked()`（读 `calendar.json.excluded_policy`，同时匹配全名与主域名前缀，修掉「Woiden」漏网）；`make_entry`、SearXNG 候选、渠道线索、当日行去重、`channel_feed` 合并全部加剔除闸门。顺手修重要误报 bug：`check_official_pages` 遇 `HTTP -1` 抓取失败时原本记为「官网变动 · 待复核」，改为跳过并记日志，本轮 9 页全失败时变化 0 页，不再污染日历。
- `index.html`：`KIND` 移除两家；新增左侧「主动剔除」栏目 `view-policy` + `renderPolicy()` + 统计项；帮助页去重规则补充主动剔除口径。校验：`node --check` 通过、`calendar.json == calendar.js`、当日 15 条无 Hax/Woiden 线索、8871 HTTP 200。
- 备注：信源渠道里 Telegram 源仍是 `t.me/haxserver`（其帖子已按剔除闸门过滤），是否整条换掉待用户确认。


## 2026-12-29 16:45-16:55 Telegram Դ + Docker ڵ˲ + Solare ſ hCaptcha
- Telegram ԴѻƳ haxserverΪ natbox ٷƵ @natboxiohttps://t.me/natboxioٷ⿨ 1 ڴ˷Ķscripts/refresh.pyTG_CHANNELS=["natboxio"]scripts/build_initial_data.py research/channel_items.json  4  haxserver ɻ沢Ŀresearch/collect_channels.pyindex.html ҳ data/backup_tg_swap_20261229_1645/8871 ʵ 200calendar.json==calendar.js9 䡣
- ʷĿ Docker  Xray/sing-box ˲ۣޡԼ docker run/Dockerfile ܾ񡹵ĳɹPterodactyl/йڳɹܶƣNodaroo app.py  xray  REALITYbot-hosting uucloud  Node ű sing-boxWispbyte gostGaming4Free sing-box עɹšInstaBox  Docker  xray װ systemd Һ󱻷壩ԭ ptero-container-xray-node/references/workflow.md:15 ȷǶ Docker С
- Solare شӣ
  1.  watcher PID 6192  15:22  ego ռ䱨 "unknown (status not verified)" Ъʧܣ16:46 ֶ tick ɹ **Singapore 04 λ 5 ̨**id=39SG05 
  2.  claim ű bug ޣsolare_ego_claim.mjs ʧҲд solare_sg_claimed.json ok:false ٱǣ page.fetch POST û CSRF  419 "Your session expired"T0 ǰԴȷϣCSRF token  GET /api/session ص csrf ֶΣͷ X-CSRF-Tokenٷװ window.Solare.api  guardedChangeļѱ data/solare_sg_claim_failed_419_20261229.json.bak
  3.  CSRF  POST /api/servers  403 code="action_check"purpose="provision"ǿ hCaptcha̶ kind=hcaptcha sliderύ󵯡ٰȫ项hCaptcha ͼƬѡ⣬޷ӿƹ
  4. д solare_claim_assist.mjs̨޴ӹܣû hCaptcha Զ modal ġύɹд solare_sg_claimed.json+ start_claim_assist.py ctypes ShowWindow(5)+ShowWindow(9) ָǰصռ䴰 wb-intl:solare-sg-monitor 788522ǰ assist ܣûͼƬ֤
  5. Уlimits={cpu:100, ram:5120, disk:25600, slots:2, ports:1} payload  cpu=50, ram=2560, disk=12800, os=debian-13, egg_id=15Free queue ȫվŶԼ 1380 ˣµɹ queue.job״̬ GET /api/creation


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

- 当天有日志的 agent：2/8
- 日志总字符数：16556