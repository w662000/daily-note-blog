---
layout: default
title: 项目流 · 2026-11-30
date: 2026-11-30 23:30:00 +0800
---

## wb-cn（WB 国内版）

> 数据源：无

（该 Agent 当天日志中未检出此类段落）

## wb-intl（WB 国际版）

> 数据源：D:\workspace\workbuddyai\2026-11-29-20-16-02\.workbuddy-ai\memory\2026-11-30.md, D:\workspace\workbuddyai\2026-11-30-16-21-42\.workbuddy-ai\memory\2026-11-30.md

## fra/altare 两台主机连不上的诊断（只读，未做任何改动）
- 星图定位：fra.780.de5.net = neoheberg 法国 VPS（项目 p181，D:/workspace/loomy/neoheberg法国VPS部署避坑指南）；altare.780.de5.net = Altare 曼谷沙盒（项目 p185/p186，D:/workspace/raccoonwork/xray-hosts-sop）。
- T0 实测：两台域名均返回 Cloudflare 530 / error code 1033；CF API 显示隧道 fra-de5(df7ca7e2...) 与 altare-bkk(38975d74...) status=down；DNS CNAME 两条均正确指向各自隧道。判定为隧道连接器离线，不是域名解析错误。
- T1 历史记录：fra 隧道用 nohup 裸跑、未配 systemd 自启（重启即失效，待办）；altare 是 proot 沙盒，keeper+.bashrc 假自启，重启后必须 SSH 登录一次才会拉起；altare 直连 REALITY 端口 th-bkk05.altare.global:25055 本次也超时。
- 连接方式留档：fra VLESS-WS /fraWs686397（UUID 38f0958b...），altare VLESS-WS /bkkws9f2x（UUID 17a142c6...），均走 443 + CF 隧道。
- 未做修复：法国 VPS 密码未在工作区，Altare 沙盒需平台控制台登录，需用户确认后再动手。
- 19:05 官网核实【T0 WebFetch】：NeoHeberg 官网 https://neoheberg.fr ，客户面板 https://dash.neoheberg.fr/ （本地部署报告里还有 /services/ 与 /vps/terminal?id= 路径）；Altare 官网 https://altare.gg ，控制台 https://console.altare.gg/ 。Altare SSH（T1）：ssh -i ~/.ssh/id_ed25519_huawei_sg -p 25055 root@th-bkk05.altare.global。
- 19:30 用户截图【T0】：NeoHeberg 面板提示法语 "Ce VPS est suspendu. Répondés au support pour régulariser la situation ; l'arrêt reste possible." = 该 VPS 已被服务商暂停，必须回复 support 工单才能恢复；截图未说明具体原因（欠费/合规均属猜测，不要断言）。
- 19:30 Altare 官方状态页【T0 WebFetch】：https://status.altare.gg/ 有自 11/20 起未解决的 "Heavy demand affecting deployments and the Console"（影响 Sandboxes/Console/App Deployments）；11/25 官方另声明状态页探针不准。/c/sandboxes 当前 Operational 但 24h uptime 79.23%、峰值 7.84s；/c/th-bkk05 当前 Checking、24h uptime 0.00%、无响应数据。结合本机 SSH 25055 超时 + CF 隧道 down，判断沙盒/节点侧故障，非我们配置问题；但我无面板登录态，具体服务器状态需用户截图确认。
- 19:35 用户 Altare 截图【T0】：控制台服务器名显示 TestServer261120，但 SSH 地址仍是 th-bkk05.altare.global:25055（推断为同一台、可能改过名）。弹窗原文「你的应用目前不可用。无法连接到运行它的节点。你可以检查阿尔塔状态页或者再次尝试在一分钟内。」另 4 张状态页截图显示近期 Platform/Compute/Storage/Network 各类组件普遍红条，佐证平台侧大面积异常。
- 19:35 实时复测：TCP 25055 仍超时；CF API altare-bkk / fra-de5 两条隧道仍 down；直连两域名仍 530 + error code 1033。本机代理 4419 当前未监听（不影响直连结论）。

## 22:40 职业匹配分析（青未境 195 篇分享 vs 用户技能画像）
- 数据源【T0】：https://www.qingweijing.top/shares 抓到 195 个职业入口（只有标题+分类+地区，无正文）；本地 AutoClaw Default 项目下 `agent工程师画像-十边形.html`（评估日 11-24，综合 8.1/10）；项目星图 --stats（11-30 11:00，198 节点）；技能星图 skill_map.json（11-30，292 节点/78 自建/17 共有）。
- 画像 10 维：Skill工程9.0、跨端联邦9.0、多Agent8.5、常驻自动化8.5、发布交付8.5、自托管基建8.0、数据量化7.5、浏览器自动化7.5、前端可视化7.0、安全风控7.0。
- 结论：最接近的职业为 devops（GPU服务器方向）、AI产品运营、Saas软件交付、软件实施工程师、网络安全、后端研发工程师、全链路产品经理运营、云计算/AI智算售前技术支持。匹配基于标题与画像，未读 195 篇正文，属主观分析非官方测评。
- 发现 skill-star-map 的 find_skill.py 无参汇总有 bug：out() 多参数 TypeError（在第 192 行），输出节点统计后崩溃；本次直接读 JSON 绕过，未改脚本。

## 22:55 青未境行业分类表 + 正文复核
- 【T0】抓 https://www.qingweijing.top/industries/ 与 11 个分类页，解析出 11 类/195 条职业明细（分类名、URL、篇数、地区、公司、详情页）；站点**没有分类专属介绍**，只有总说明「根据岗位名称和公司背景，将 195 篇分享整理为 11 个宽口径分类…」。原始页存 `qwj_pages/`，结构化数据 `qwj_data.json`。
- 交付：`青未境职业分类与清单_20261130.xlsx`（3 sheet：分类汇总/职业明细/说明），公式重算 0 错误、已写 AIGC 标识。
- 【T0】补读 11 篇正文（8 个原推荐 + 海外SEO/SEO游戏网站编辑/ai产运生图/内容增长运营）。正文显著修正标题判断：AI产品运营=大模型评测+工作流Agent+数据分析（最匹配）；devops=Linux/Python/监控/组网/GPU硬件（强匹配但缺 GPU 经验）；软件实施=医院驻点24h待命、技术含量低（剔除）；全链路产运实为化妆品全流程+90%沟通（剔除）；Saas交付长期驻场出差（生活方式不匹配）；网安=渗透测试/代码审计（非现有护栏经验）；SEO游戏编辑/内容增长运营=低技能内容农场（剔除）。
- 结论：按正文重新分层为 A 强匹配（AI产品运营、devops GPU）、B 中高（海外SEO技术向、ai产运生图、云计算售前）、C 条件匹配（网安、Saas交付、后端研发）。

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

> 数据源：C:\Users\Administrator\.zcode\cli\db\db.sqlite

（该 Agent 当天日志中未检出此类段落）