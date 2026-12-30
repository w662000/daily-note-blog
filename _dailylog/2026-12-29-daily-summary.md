---
layout: default
title: 每日工作总结 · 2026-12-29
date: 2026-12-29 23:30:00 +0800
---

# 每日工作总结 · 2026-12-29

## 一、今日完成事项

**免费 VPS 雷达看板（当日主战场，wb-intl 全天迭代）：**
- 上线「免费 VPS / 容器信息日历」本地看板（`D:\workspace\workbuddyai\2026-12-29-10-33-14\free-vps-radar\`），左日期右详情，含过时纠正、使用说明页签。
- 按用户硬规则重构为「零绑卡白名单」：所有需绑卡平台一律不收录，最终白名单 9 个平台（Botkeep / Railway / Altare / Solare / Render / Cloudflare Workers / GitHub Pages / Netlify / Vercel Hobby），全部经 T0 官网核实。
- 信源扩到多渠道：B站（52 条）、GitHub API、Telegram、抖音登录态采集（8 条真实线索）、自建 SearXNG；微信公众号/X 走人工线索并入。
- 页面按「副业雷达」同款改版（深绿顶栏 + 左侧导航 + 摸鱼绿/白天/夜间三套主题），并起本地服务 8871 端口常驻。
- 首页新增「免卡注册领取入口速查表」（6 列：平台/类型/免费档要点/适合跑什么/是否绑卡/注册入口），11 个平台的注册入口逐一实测修正（如 Solare 实际入口是 me.solare.cc/register）。
- 反伪免费两连：Weeny Cloud 被用户面板截图实锤「7 天试用后 $3/月、必须绑卡」→ 移入需绑卡剔除名单；SnapDeploy 已注册过 → 新增已注册平台去重闸门，不再推荐。
- 主动剔除 Hax.co.id / Woiden.id（两站首页互相跳转引流，用户实测体验差）；Telegram 信源从 haxserver 换成 natbox 官方频道 @natboxio。

**Solare 新加坡免费 VPS 抢号：**
- 建 5 分钟常驻监控（无窗后台），下午发现 Singapore 04 空位 5 台，自动抢号脚本修复两个 bug（失败误写成功标记、CSRF 缺失报 419）后提交被 hCaptcha 拦截——写了后台辅助脚本等用户点验证码，16:54 用户完成验证后自动提交成功，任务号 #10505（sg-debian13-juw7e，Debian 13，0 元），目前在全站免费队列排队（约 300+ 位）。

**DeployVera 免费容器部署青龙面板成功：**
- 原地改仓库为 `w662000/qinglong-panel`，构建部署上线，健康检查 `version 2.25.0, status ok`；初始化向导留给用户自行设置管理员密码。
- 踩坑：仓库为 private 时平台安全扫描拉不到代码报 503，改 public 后通过。

**青龙云端定时任务 skill 收编：**
- 新 skill `qinglong-cloud-cron` 已入共享库分发 8 端；面板密码用 Windows DPAPI 加密存储（仅 Administrator 可读，不进任何 Git），API 细节已实测归档。

**例行运维（全绿）：**
- wb-cn：电动车轻客筛选自动任务复跑，新增达标「东风福瑞通 V10E 货运版 2026款」，累计达标 4 款，淘汰旧版御风EV V10E。
- Gridea 早间兜底 10:27 推送成功（712 篇，direct 直连一次成功，较罕见）。
- daily_combo 签到成功（连续第 9 天）；wb-intl 巡检 317/318 次 PENDING=149 零新增；11:40 failover 核验 12-28 各端全绿并补发 SLG 技术点 1 篇（id=27626）。

## 二、关键决策 / 注意事项

- **零绑卡硬规则**（用户定死）：所有需绑卡平台一律不收录。「是否绑卡」不能只看官网首页营销语，必须核实际注册/面板结算条款——Weeny Cloud 官网写「free forever / no card needed」但面板实为 7 天试用后收费，以实际下单为准。
- **已注册平台不再推荐**：新增 `data/registered_platforms.json` 登记表，三层过滤（条目生成 / SearXNG 候选 / 渠道线索）全挂闸门。
- **Hax.co.id / Woiden.id 拉黑**：两站互相引流 + 广告过滤强推，从白名单和信源渠道里彻底剔除，线索层也过滤。
- **Docker 节点部署核查结论**：免费容器里「容器内嵌套 Docker 跑镜像」无成功案例且技能文档明确不可行；成功案例全是容器内跑二进制（Nodaroo 拉 xray、bot-hosting Node 拉 sing-box 等）。以后别再尝试 docker run 路线。
- **Solare 抢号三个技术要点**：CSRF token 在 `GET /api/session` 返回的 csrf 字段（请求头 `X-CSRF-Token`）；服务端强制 hCaptcha 无法纯接口绕过；pythonw 无控制台环境下 `print()` 会抛 OSError 导致进程退出，log 里必须 try/except。
- **DeployVera 免费版口径**：0.5 vCPU / 512MB / 2GB / 每月 100 万请求，超量停机到下月 1 号；定时任务最多 2 个、最短 60 分钟；ToS 禁代理/VPN/隧道/挖矿（含自用），青龙不在明禁名单但别跑代理类脚本。
- Gridea 兜底本次 5 个本地代理口全部拒连，靠 direct 直连成功——若 direct 也失效需检查 v2rayN/sing-box 订阅。

## 三、生成的有用文件

| 文件/目录 | 路径 | 用途 |
|---|---|---|
| 免费 VPS 雷达看板 | `D:\workspace\workbuddyai\2026-12-29-10-33-14\free-vps-radar\` | 免费服务器信息日历（index.html + data/ + scripts/） |
| 8871 本地服务 | `free-vps-radar\serve_8871.py` + `start_8871.vbs` | 无窗常驻看板服务（127.0.0.1:8871） |
| 抢号监控脚本组 | `free-vps-radar\scripts\solare_ego_*.mjs`、`solare_sg_watch.py` | Solare 新加坡 5 分钟监控 + 自动抢号 |
| 抢号辅助脚本 | `free-vps-radar\scripts\solare_claim_assist.mjs` + `start_claim_assist.py` | 后台接管：用户点完 hCaptcha 后自动提交 |
| 已注册平台登记表 | `free-vps-radar\data\registered_platforms.json` | 已注册平台去重闸门数据源 |
| 伪免费证据 | `free-vps-radar\research\evidence\weeny_dashboard_card_required.png` | Weeny Cloud 需绑卡面板截图（T0） |
| 注册入口实测记录 | `free-vps-radar\research\signup_probe_final.json` | 11 平台注册入口全量实测结果 |
| 青龙面板凭证 | `C:\Users\Administrator\.config\qinglong-panel\credentials.json` | DPAPI 加密，仅 Administrator 可读 |
| 青龙定时任务 skill | `D:\agents-shared\skills\qinglong-cloud-cron\` | 共享库 8 端分发 |
| 轻客筛选结论（更新） | `D:\AI work\workbuddy\2026-12-03-16-58-09\电动车轻客筛选结论.md` | 纯追加 4 处（备份 .bak-20261229_1100） |
| DeployVera 青龙实例 | https://hello-deployvera-8d2483.apps.deployvera.com/ | 青龙面板线上地址（待用户初始化） |

## 四、待办 / 风险

- **Solare 抢号排队中**：任务 #10505 在免费队列 waiting（提交时第 331 位，全站 300+），到号后自动创建 Debian 13 VPS；`solare_sg_watch.py` 见 `solare_sg_claimed.json` 会自动退出，防重复。
- **DeployVera 青龙待初始化**：管理员账号密码需用户在 `/initialization` 向导自行设置（助手不代设密码）。
- **Telegram 信源待确认**：旧 haxserver 频道已过滤但渠道条目还在，是否整条移除待用户拍板。
- **抖音采集有限速**：连续多关键词搜索触发 15~22s 超时，采集器带 4s 延迟 + 2 次重试；未接入静默刷新（防弹窗），需手动触发。
- **Botkeep 续期窗口临近**：uucloud 额度 2027-01-01 到期，续期自动化已设 12-31 21:00 提醒（12-28 已记，最紧要待办）。
- **Gridea 代理口风险**：本次 5 个本地代理口全拒连、direct 直连成功属侥幸，若后续 direct 也失效需检查节点订阅。
