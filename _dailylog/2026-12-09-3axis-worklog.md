---
layout: default
title: 多 Agent 工作日志 · 2026-12-09
date: 2026-12-09 23:30:00 +0800
---

# 每日工作总结 · 2026-12-09

> 数据源：multi_agent_out/2026-12-09 三轴稿（projects 4.3KB / techpoints 6.6KB）+ 3 个会话目录（11-05-03 / 14-07-35 / 14-46-57）的进度文件与 memory。原 23:30 生成的总结为截断的多 Agent 分节格式（197B），已备份为 `.bak_truncated_20261210` 后重建。

## 一、今日完成事项

1. **Loomy 云端沙箱能力摸底 + 取回通道打通**（三轴稿未覆盖，来自 11-05 会话）
   - 把讯飞 Loomy 云端沙箱（阿里云北京 Kata 容器）摸了个底：出站走平台 HTTP CONNECT 代理（带临时令牌），SSH 22 直连可达，实测 serveo SSH 反向隧道端到端打通（公网 URL 返回 200）。
   - cloudflared Quick Tunnel 实测撞 429：共享出口 IP 47.95.248.120 被 Cloudflare IP 级限流（error 1015），非网络问题，重试无解，判死。
   - 落地「云端 → 本机」取回桥：temp.sh 上传/下载实测可用（必须 POST 取件，GET 只给预览页），本机浏览器直接下载成功；`load_context.py` 设 `CLOUD_AGENT_BASE` 环境变量后本机可读回沙箱产物，接力闭环完整。
   - 新建 `loomy-cloud-handoff` skill：云端落盘规范（只写 outputs/ + MANIFEST.md）+ 三通道取回优先级（资料库链接 → GitHub 私有仓 → serveo 应急）。

2. **小浣熊云端沙盒对比评测**（同会话下午）
   - 与 Loomy 结构性差别：小浣熊普通 shell 外网锁死、SSH 22 不通 → Loomy 那套 temp.sh/serveo 桥搬不过来。
   - 但取回更省事：平台原生 `sandbox:/mnt/data/result/...` 链接本机浏览器实测可下载，零配置。
   - 结论：两者互补——Loomy 有出站能力能搭隧道但取回靠 temp.sh（3 天过期、公网匿名）；小浣熊只能取文件不能建隧道，胜在简单。

3. **游戏联盟战功榜：62 人 → 138 人完整名单**
   - 上午（wb-intl）：从 16 张 .jfif 截图逐行核对出 62 人战功榜，产出 HTML/CSV；下午用户补来 75 人名单（贡献排名 1-79，与 62 人零重叠）合并成 137 人；傍晚再补录第 138 人（童话丨老杨，落位第 8 名），最终 `联盟战功榜_138人.xlsx`：战功合计 4.584 亿、人均 332 万、襄阳 132 人。
   - 并行（wb-cn）：独立产出 `联盟战功排行榜.xlsx`（69 公式重算零错误）与 `联盟成员名单_138人完整版.xlsx`（原 75 人不动，新增 62 人；阵营/状态列因截图不可见留空）。

4. **定时任务雷达 v1 跑通并接入自启 + 看门狗**
   - 新工具 `task_radar/`：读 WB 数据库把所有定时任务按 rrule 展开对账，页面显示 30 天健康度、可逐次展开明细，本地 8880 端口常驻。
   - 已挂 VBS 自启（shell:startup）+ 看门狗 8853 接入（17 项监控全绿），实测「暂停 → 一键拉起 → 11 秒恢复」；加了端口占用自检避免双实例。

5. **涨停回调严选池两端差异排查**（wb-cn 下午）
   - 家机 8844 vs 云端 zt.780.de5.net 的"严选池"数量对不上，根因查清：云端少三道过滤（回调≥2 日、反弹≤10%、接近涨停不追），实测云端多出 4 只不该进的票（禾盛新材/灵动股份/科瑞技术/烽火通信）。
   - 修复位置已定位到具体行（cf_worker/dashboard.html 约 313-321 行、worker.js 约 229-238 行），未擅自改码，等拍板。

## 二、关键决策 / 注意事项

1. **Loomy/小浣熊沙箱定位定死：短任务执行器，不是常驻服务宿主。** 容器按 task_id 隔离、进程随会话结束终止，"同会话定时任务保活"不可行；对外临时可达用 serveo（Loomy）或 sandbox: 链接（小浣熊）。
2. **temp.sh 取件必须 POST**（GET 只返回预览网页）；文件 3 天过期、公网匿名链接（拿到 URL 谁都能下），敏感内容别走这条道，要长期归档升级到 GitHub 私有仓。
3. **.jfif 截图读不了的本质是扩展名问题**（实为 PNG），复制成 .jpg/.png 即可；本机 uv Python 不带 PIL/openpyxl，装包必须走 `uv run --with openpyxl`。
4. **editor_sdk / openpyxl 保存链路四连坑**（战功榜踩出来的）：`sheet_set_range_value` 必须带 value_type；保存会把公式写成单格数组公式需重写；openpyxl 重存会丢公式缓存值和 docProps 标题，改完必须重跑 recalc + 补 title + 跑 aigc_label，交付前三查（条件格式保留、custom.xml 有 AIGC 标、t="array" 残留为 0）。
5. **涨停池 gap 的 +1 映射不是本次根因**（09-22 修过、当前正确），别重复排查；真正要修的是云端缺的三道过滤。
6. cloudflared 实测纠正两个误判：它不读 HTTPS_PROXY（走直连）；沙箱"出站白名单"结论只适用于走代理时，直连其实更开放。

## 三、生成的有用文件

| 文件/目录 | 路径 | 用途 |
|---|---|---|
| loomy-cloud-handoff skill | D:\AI work\workbuddy\2026-12-09-11-05-03\loomy-cloud-handoff\ | 云端沙箱落盘规范 + 本机取回三通道手册 |
| 联盟战功榜_138人.xlsx / HTML / CSV | D:\workspace\workbuddyai\2026-12-09-10-34-10\联盟战功榜\ | 战功榜终版表格（138 人）+ 可排序搜索网页 |
| 联盟战功排行榜.xlsx / 成员名单_138人完整版.xlsx | D:\AI work\workbuddy\2026-12-09-14-46-57\战功表\ | wb-cn 侧战功表与完整名单 |
| task_radar 定时任务雷达 | D:\AI work\workbuddy\task_radar\ | 定时任务健康度对账看板（127.0.0.1:8880） |
| TaskRadar-AutoStart.vbs | shell:startup（源在 task_radar\） | 雷达开机自启 |
| 涨停池差异排查进度 | D:\AI work\workbuddy\2026-12-09-14-07-35\进度\进度_20261209_1415.md | 根因 + 差集明细 + 待修行号 |
| cloud_agent 取回包 | D:\HDDownload\cloud_agent\cloud_agent\ | Loomy 沙箱产物（本机设 CLOUD_AGENT_BASE 可读回） |
| Loomy 沙箱分析进度 | D:\AI work\workbuddy\2026-12-09-11-05-03\进度\进度_20261209_1106_loomy沙箱能力分析.md | 全程实测记录（代理结构/隧道/取回桥） |

## 四、待办 / 风险

1. **涨停严选池两端口径未修**：cf_worker/dashboard.html（约 313-321 行）与 worker.js（约 229-238 行）需补三条同口径过滤，等用户拍板后改；`publish_site.py` 字段已够不用动。
2. **temp.sh 与 sandbox: 链接都是临时通道**：temp.sh 3 天过期且公网匿名；sandbox: 链接的有效期/公网可见性未验，重要产物及时取回或转 GitHub 私有仓。
3. **小浣熊两项未有效验证**（非阻塞）：普通 shell 出站是否真锁死（需 Python urllib 重测）、pip 能否装包。
4. **serveo 隧道 URL 每次重启随机变**，且免费版浏览器先弹警告页，只适合临时演示。
5. **23:30 聚合任务连续异常**（本日为"部分执行"形态：projects/techpoints 正常但 worklog 与总结 md 同步截断在 197B），本兜底已补齐，任务本身待核查。
