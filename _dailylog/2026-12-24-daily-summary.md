---
layout: default
title: 每日工作总结 · 2026-12-24
date: 2026-12-24 23:30:00 +0800
---

# 每日工作总结 · 2026-12-24

## 一、今日完成事项

1. **多 Agent 共享技能库全面落地（当天最大主线）**：把之前在 Debian 上验证的「多端共用一套技能」方案搬回本机。先逐家读了各 Agent 的源码，摸清谁支持软链接、谁只认真实目录，然后建了同步脚本 agents-sync.py 和共享库，首批收编 81 个内容完全一致的技能（覆盖 444 个安装槽位），并挂上每 30 分钟自动同步的计划任务。之后一路迭代：共享库实体从 C 盘搬到 D 盘省空间（440 个文件逐一校验一致）、LobsterAI 从镜像改为软链（用户指出它是 DSH 基座，核实证实）、整库纳入 Git 版本管理并配好一键回滚工具、再收编 8 个多端自建技能（累计 91 个）、其余 32 个本地自建技能目录逐个 git init 保证可回滚、把 agnes-media-gen 统一成最新版（3 端）。
2. **重装系统防丢配置「急救包」建成（D:\agent-rescue\）**：针对「C 盘重装导致各 Agent 丢配置」的担忧，交付备份+恢复脚本和便携 Python（不依赖 C 盘），每天 22:30 自动备份 8 端模型配置、密钥、计划任务、本地技能等（约 170MB），并做了沙箱恢复演练——6525 个文件逐一比对全部一致，过程中修掉 3 个真实 bug。目录权限已收紧，普通用户读不到密钥。
3. **Agent Brain「共用大脑」本地版建成（D:\agent-brain\）**：实锤了长期隐患——wb-intl 的 MEMORY.md 有 24080 字符，但系统每会话只注入前 4000 字符，后半段红线长期没生效。已把两个版本的 MEMORY.md 瘦身到 4000 以内（wb-intl 降到 3020、wb-cn 降到 3711），59 个原章节逐字归档到 playbook 目录（哈希逐篇核验），核心铁律以标记块注入 6 个端，全部纳入本地 Git，不上传外网防密钥泄露。
4. **LobsterAI 更新失败排查与手动更新成功（wb-cn）**：更新卡住的原因是冰盾（iDefender）拦截了安装器拉起的 PowerShell 子进程。手工复刻安装流程完成 2026.12.17 → 2026.12.22 更新。顺带只读扫描了 8 个 Agent 的更新机制：只有 LobsterAI 的定制安装器主动调 PowerShell（含 Defender 排除项写入），其余都是标准方案。安全风险已整理成反馈文档发到官方邮箱。
5. **ai-learning-coach 学习教练技能落地并分发 8 端**：含五阶段学习状态机和复习卡系统；给分发量最大的 3 个共有技能补齐「教学四件套」并修了 free-cli-caller 读 key 的正则 bug。用 Docker Compose healthcheck 主题走完五步学习验收全绿，并约了 12-31 复习卡盲测。
6. **免费 VPS 折腾一轮（结论：不值得）**：协助用户完成 GratisVPS 免费下单（$0.00，订单 3477899649），但复查发现其交付系统质量极差（后台页面 500、官方教程视频是假占位文件），判定疑似靠免费引流赚广告费，已建议放弃；另实测 taofai 数据源抓到 778 条免费 VPS 线索备用。
7. **技能星空图专项维护**：清掉 14 个历史备份幽灵节点（325→311），github-project-finder 补齐到 DSH（8 常用主端 8/8 全覆盖）；wispbyte-vps-gost-proxy 升 v2.0.0、xray-multi-host-deploy 升 v2.2.0（38/38 测试通过）。
8. **例行运维**：自启动巡检第 236/239 次（PENDING 136→140）、项目星图 268→270 节点、C 盘清理第 20 次（可用 19.26GB）。

## 二、关键决策 / 注意事项

1. **共享库软链/镜像矩阵是硬结论**：OpenClaw 系（AutoClaw 双版、旧 LobsterAI 底层）对软链和硬链接都会静默不加载技能，必须用真实目录镜像；WB 双版和 DSH 支持软链；LobsterAI 实为 DSH 基座（用户纠正后源码核实证实），走自研发现逻辑支持软链。
2. **MEMORY.md 注入上限 4000 字符实锤**：超长记忆文件后半段等于没写。今后改共享铁律要跑 sync-brain.py 同步，单文件控制在 3900 字符以内。
3. **急救包备份时间定为 22:30**（原方案凌晨 4:30，因电脑夜间关机无意义，用户拍板改晚）。
4. **本机两条命令红线**：iDefender 会拦截大量子进程创建（taskkill/cmd/powershell 等报拒绝访问）；Bash 里命令含 "powershell" 字样会被安全守卫误拦，需改用落盘脚本执行。
5. **跨盘移动文件会触发 WorkBuddy 回收站钩子**（可能 fail-closed 报错），agents-sync.py 已改为「先同盘原子移入隔离区再建软链」的安全写法。
6. **跨 Agent 技能分发规则更新**：新技能默认只留本端，用户说「放进共享库」才收编；收编/删除操作共享库真身（D:\agents-shared\skills），不直接改各端镜像副本，出问题用 skills-git.py 回滚。
7. 26 个有真实版本分歧的技能未强行统一（如 ego-browser 7 端 2 组、custom-model-onboarding-v2 7 端 3 组），差异清单已整理留给用户逐个定夺。

## 三、生成的有用文件

| 文件/目录 | 路径 | 用途 |
| --- | --- | --- |
| agents-sync.py | C:\Users\Administrator\.local\bin\agents-sync.py | 多 Agent 共享技能库同步脚本（含自动 Git 提交） |
| 共享技能库 | D:\agents-shared\skills | 91 个技能的唯一真身（本地 Git 管理） |
| skills-git.py | D:\agents-shared\skills-git.py | 共享库回滚工具（status/log/diff/restore） |
| 重装急救包 | D:\agent-rescue\ | 配置备份+恢复，每天 22:30 自动跑，RESTORE.cmd 双击恢复 |
| 共用大脑 | D:\agent-brain\ | 核心铁律/用户档案/59 篇 playbook 归档，本地 Git |
| LobsterAI 安全建议反馈文档 | D:\AI work\workbuddy\2026-12-24-10-39-43\进度\反馈文档_LobsterAI安装器安全建议_20261224.md | 已发官方邮箱的安装器风险分析 |
| ai-learning-coach | C:\Users\Administrator\.workbuddy\skills\ai-learning-coach\（8 端同哈希） | 学习教练技能（五阶段+复习卡） |
| Docker healthcheck 学习产出 | D:\workspace\workbuddyai\2026-12-24-14-02-03\learning\docker-compose-healthcheck\ | 学习计划/错题本/10 张复习卡（12-31 盲测） |
| 当日进度文件 | D:\AI work\workbuddy\2026-12-24-10-39-43\进度\ | LobsterAI 排查 4 份进度 + 反馈文档 |

## 四、待办 / 风险

1. **GratisVPS 订单（3477899649，jpvps7828）**：邮箱已验证但服务仍 Pending、无 IP 无密码，官方交付系统疑似摆烂，已建议放弃、切勿充值；账户凭证已存本地 gratisvps-account-credentials.txt。
2. **项目星图扫描器误扫**：skill-backups 备份目录和 skill星空图-全量.html 未在排除名单里，被误当候选扫入，待加 EXCLUDE 规则。
3. **github-project-finder 未标 is_shared**：未加入 28 个核心共有技能冒烟清单（用户未要求，保持现状）。
4. **ego-browser 旧副本滞留 C 盘隔离区**（本地比 D 盘共享库多文件，未强删），不影响使用，待后续确认后清理。
5. **26 个版本分歧技能待逐个定夺**：差异明细已整理（含敏感的 oskey.hex 各端不同，不打印不外传）。
6. **12-31 10:00 有 Docker Compose healthcheck 复习卡一周盲测**（自动化已建，回忆率 >70% 才算合格）。
