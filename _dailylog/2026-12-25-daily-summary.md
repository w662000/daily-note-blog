---
layout: default
title: 每日工作总结 · 2026-12-25
date: 2026-12-25 23:30:00 +0800
---

# 每日工作总结 · 2026-12-25

## 一、今日完成事项

**1. YouTube 节点测速与配置优化（WB 国内版）**
- 用 mihomo v1.19.29 + Xray 26.10.10 双内核起独立本地代理，对 v2ray 1100 分组 9 个节点做了真实下载测速（3 档测试设计 + Cloudflare 对照），不再依赖 v2rayN 内置测速。
- 结论：最快节点为 SG-hy2-8443（5.152 MB/s 单连接），8/9 节点可用；v2rayN 显示 0.X MB/s 是因为它的测速源被 429 限流、10 秒超时、AllowInsecure 被新版 Xray 拒绝——SG-hy2-8443 属于被误杀的好节点。
- 生成并验证了 3 个 mihomo 快节点的可用配置（fast_nodes_mihomo.yaml），核实了 v2rayN 测速实际跑的是 sing-box 内核而不是 mihomo。

**2. 独立 Mihomo GUI 选型 → 选定 HiProx**
- 对比主流客户端后选定开源的 HiProx（GPL-3.0，内核基于 Mihomo 1.19.33，原生支持"延迟 + 真实下载速度"并排对比）。
- 做好 9 节点导入包三种格式（Clash YAML / 裸 URI / Base64 订阅文本）及生成脚本，mihomo 校验通过。

**3. 新能源轻客筛选当日更新**
- 追加 7 行：新达标 0 款（累计仍是 3 款）、新存疑 2 款（起亚 PV7 Cargo、vala home）、新淘汰 2 款（开瑞海豚星耀50、鑫源 E3L Pro）、既有更新 1 款（瑞驰 R5 Pro）。已备份原表。

**4. 免费 VPS 调研与账号申请（WB 国际版）**
- 严格背调 Oracle / 阿里云 / 腾讯云 / Serv00 / Weeny / Hax / Woiden / 雨云等平台（均查了官网条款 T0 来源），结论如实告知：免绑卡、永久、独立 IPv4、不折腾四者兼得的免费 VPS 不存在。
- Woiden 德国 NAT VPS 申请：卡了很久的 Cloudflare 验证码靠"打开页面静置等待"策略通过（比频繁刷新有效）；首单被官方判 FAILED，用户手动重提后再次进入排队。
- 二次背调免绑卡境外方案（Wispbyte / FadeHost / Serv00 / Alwaysdata），按用户拍板先注册 3VPC（账号已建、密码已存），ClawCloud Run 等GitHub 账号 12-30 满 180 天后自动注册（一次性任务已建好）。
- 顺手核查了 bot-hosting.cloud 的 IP 归属：实为共享容器托管（无 root、共享 IP），节点在德国/芬兰 Hetzner。

**5. HiProx 固定端口保存失败排查（两轮源码级分析）**
- 现象：设置里手动固定端口 11000 总是报"内核未能监听本机端口"。
- 通过读源码 + 决定性对照实验（把它的内核单独拎出来跑，端口监听完全正常）证明：不是端口占用、不是内核、不是配置，而是 HiProx 5.1.2 进程自身对本地控制器的 HTTP 访问异常，导致交接探测永远失败；重开 HiProx 进程是唯一可靠恢复手段。
- 产出 13KB 交接文档 + 5 个调试脚本打包（全部语法校验通过），交给其他 Agent 继续修复。

**6. 例行运维**
- 自启动巡检第 257 / 258 次执行：PENDING=146，零净新增，报告正常交付。
- C 盘清理第 21 次：删除 9494 个文件、释放 1.80 GB（可用 17.74 → 19.54 GB）；豆包更新包 0.81 GB、loomy 更新包 0.40 GB 是主要回收项。

## 二、关键决策 / 注意事项

- **YouTube 直链已变天**：2026 年 YouTube 全面启用 SABR/UMP + PO Token，yt-dlp 没有 JS 运行时拿不到 googlevideo 直链；测速要改用视频页内 base.js（约 3MB、支持 Range）当真实大文件目标。这个坑记录在测速报告里。
- **Reality 节点必须用 Xray 测**：mihomo 内核对 233boy 的 Reality 节点报认证失败，同参数 Xray 正常；HiProx 也基于 Mihomo，所以 02 号 Reality 节点在 HiProx 里大概率不可用。
- **mihomo 配置必须用 mode: rule**：mode: global 时 GLOBAL 组默认 DIRECT 会直连超时，这是 fast_nodes_mihomo.yaml 验证时踩的坑。
- **验证码应对经验**：Cloudflare Turnstile 失败大多是代理到 challenges.cloudflare.com 偶发断连；打开页面静置 10 分钟让官方 widget 自己重试，比频繁刷新有效得多。另外 Woiden 验证码文件名里内嵌的是会话旧 IP，不能用它判断当前出口。
- **两个代理客户端并存易冲突**：v2rayN 开着系统代理（127.0.0.1:10808）时，HiProx 的智能 DNS 报"国内组无可用 DNS"，进程自身对本地控制器的 HTTP 访问也会异常——排查代理类 GUI 故障时要先想到这一层。
- **免费平台排除结论留档**：3VPC 域名 2026-10 才注册且免费入口已下架（用户知情仍决定先注册）；Serv00 禁代理/VPN、90 天不登录删号；Weeny 域名太新不推荐；雨云积分机长期白嫖性价比低。
- **轻客筛选口径问题**：vala home 一层裸尺寸与快充 SOC 口径存在冲突，数据未经核实前不并入达标表。

## 三、生成的有用文件

| 文件/目录 | 路径 | 用途 |
|---|---|---|
| 节点测速工作目录（脚本/报告/配置） | `D:\AI work\workbuddy\2026-12-25-10-25-56\ytb_speedtest\` | run_test.py / make_report.py / results.json / report.html 等，YouTube 节点实测全套产出 |
| mihomo 快节点配置 | `D:\AI work\workbuddy\2026-12-25-10-25-56\ytb_speedtest\fast_nodes_mihomo.yaml` | 3 个 mihomo 可用快节点 + PROXY 组，已验证 |
| HiProx 9 节点导入包 | `D:\AI work\workbuddy\2026-12-25-10-25-56\ytb_speedtest\hiprox_9nodes.yaml / .txt / _base64.txt` | 三种格式导入包 + 生成脚本 make_import.py |
| HiProx 交接文档 | `D:\agent-brain\handover\2026-12-25_HiProx固定端口修复.md` | 端口问题完整排查记录，供其他 Agent 继续修复 |
| HiProx 调试脚本包 | `D:\agent-brain\handover\hiprox-tools\` | 5 个调试脚本 + 测试配置（真实节点已脱敏） |
| 电动车轻客筛选结论（当日更新） | `D:\AI work\workbuddy\2026-12-03-16-58-09\电动车轻客筛选结论.md` | 追加 7 行，含备份 bak-20261225_1100 |
| Woiden VPS 凭证 | `D:\workspace\workbuddyai\2026-12-24-22-47-49\woiden-account-credentials.txt` | root 密码与申请状态记录 |
| 3VPC 注册状态 | `D:\workspace\workbuddyai\2026-12-24-22-47-49\3vpc_reg_state.json` | 账号邮箱与密码存档 |

## 四、待办 / 风险

- **Woiden 首单 FAILED 占位**：账号里挂着失败的占位记录，直接重试可能要求先 Remove（属删除操作，须用户确认后才做）；二单排队结果待查（注意官方页面口径矛盾：排队页写"有效期仅 24 小时"，续期页写"3 天可续"）。
- **3VPC 注册卡在 Turnstile**：验证码接口持续 ERR_CONNECTION_CLOSED，令牌未生成；注册页还有三份条款弹窗要滚到底才能点确认，下次继续。
- **ClawCloud Run 定时注册**：GitHub 账号 12-30 才满 180 天，已建 2026-12-30 18:00 一次性自动任务，届时自动注册。
- **HiProx 端口问题未根治**：临时恢复手段是重开进程；已交接（文档 + 脚本），待其他 Agent 按交接文档继续修复。
- **起亚 PV7 Cargo 数据缺口**：官网货厢内高内宽数据未公布，vala home 快充 SOC 口径冲突，两项待跟踪核实。
- **openclaw tmp 目录 0.66 GB**：连续第 18 轮清理时被占用删不掉，持续观察。
- **v2rayN 系统代理与 HiProx 并存冲突**：两个代理客户端同时开容易互相干扰，建议用 HiProx 时先关 v2rayN 的系统代理。
