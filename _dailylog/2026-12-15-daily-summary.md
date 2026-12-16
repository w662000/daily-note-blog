---
layout: default
title: 每日工作总结 · 2026-12-15
date: 2026-12-15 23:30:00 +0800
---

# 每日工作总结 · 2026-12-15

> 依对话上下文小结（基于 12-15 三轴稿与双 Agent 当日日志重建，人读版）

## 一、今日完成事项

1. **观云天气网站成功打包成安卓 APK（当天最大主线，国内/国际两个会话接力完成）**
   - 用户提供「观云天气 · 全球版」网站（https://w662000.alwaysdata.net/），想把网站变成手机 App。
   - 晚间国内版会话先做方案咨询：实测该站不是 PWA，本机也没装 Java/Android Studio，给出「Capacitor WebView 壳（推荐）」和「PWA/TWA（可上架 Play）」两条路，并搭好了 Capacitor 项目骨架和 GitHub Actions 云端构建工作流。
   - 国际版会话直接采用手写工具链（aapt2 → javac → d8 → zipalign → apksigner，全程无 Gradle、无需装 Android Studio）把 APK 真正构建了出来：**观云天气 v1.0.0（38KB，包名 com.guanyun.weather，v2+v3 签名与 zipalign 校验全部通过）**，图标为矢量自适应图标（蓝渐变+太阳+白云），用纯 Python 光栅脚本生成。
2. **项目星图每日扫描补跑**：248 节点 / 264 边 / 9 星座持平，无漏收（候选 36 全部核验）；技能星图检查 314 节点持平。
3. **观云天气站城市目录维护**：全球城市从 282 扩到 317（补首都缺口、枢纽与旅游名城、俄远东，含赤道几内亚 2026 迁都「和平城」），单测 27/27 全绿，已部署上线（远程 /health 678 城，与本地一致）。
4. **例行巡检**：国际版第 156 次巡检只读通过，PENDING=112 零新增，刷新 4 项 last_seen（8870 端口进程又重启、8855 端口看板不匹配等）。

## 二、关键决策 / 注意事项（踩坑记录）

- **签名密钥必须长期保存**：APK 升级必须用同一把 key（`guanyun-weather.jks`，alias guanyun），丢了就无法覆盖安装，只能卸载重装换包名。
- **Capacitor 9 要求 Node ≥ 24**：本机 Node 22 会让 npm 自动把 CLI 降到 8.7.1，造成 core9/cli8 错配——三个包全部锁 8.7.1 才稳。
- **Android 工具链下载提速**：Oracle/Corretto（CloudFront）极慢（4 分钟 15MB），清华 TUNA 镜像 50 秒下完 191MB；dl.google.com 直连反而快。platform-34_r02.zip 不存在（404），改用 platform-35 作 compileSdk（manifest targetSdk 仍 34）。
- **Git Bash 编码坑两个**：@sources.txt 里不能写 MSYS 路径（/d/...），要 cd 进 app 目录用相对路径；aapt2 输出中文在 GBK 终端显示乱码只是解码问题，重定向到文件按 UTF-8 读即正常。
- **昨晚 23:00/23:10 两个星图计划轮没执行**（LastRunTime 停在 12-14 中午，日志无 23 点段）——推测当时已关机/睡眠，属环境原因非程序故障，今晚需再观察。
- alwaysdata 免费档 30 分钟无访问会休眠，站点唤醒有延迟属正常。

## 三、生成的有用文件

| 文件/目录 | 路径 | 用途 |
|---|---|---|
| 观云天气 APK v1.0.0 | `D:\workspace\loomy\观云天气站\android-build\dist\guanyun-weather-v1.0.0.apk`（根目录另存 `观云天气-v1.0.0.apk`） | 成品安装包，38KB，已签名 |
| 签名密钥 | `android-build\keystore\guanyun-weather.jks` | 后续 APK 升级必须用同一把 key |
| 手写构建脚本 | `android-build\build.sh` + `toolchain\`（约 568MB） | 免 Android Studio 的完整构建链 |
| 图标生成脚本 | `app\tools\render_icons.py` | 纯标准库生成自适应图标 PNG |
| Capacitor 项目 | `D:\AI work\workbuddy\2026-12-15-20-12-53\weather-apk\` | WebView 壳方案 B 线（含 `.github/workflows/build-apk.yml` 云端构建） |
| 打包咨询进度文件 | `2026-12-15-20-12-53\进度\进度_20261215_2015_天气网站打包APK.md` | 方案选型与执行过程记录 |
| 星图预览 / 巡检报告 | 星图预览.html、待确认 HTML 报告 | 当日双星图与巡检交付物 |

## 四、待办 / 风险

- **APK 未做真机验证**：本机无安卓设备/模拟器，v1.0.0 只过了签名与 zipalign 校验，装到手机上的实际表现（WebView 加载、图标显示）待用户实测。
- **Capacitor 云端构建线尚未验证**：`weather-apk` 项目需 push 到 GitHub 触发 Actions 才知道能否出包（与手写工具链出包互为备份）。
- **星图计划轮关机缺跑**：昨晚 23:00（项目）/23:10（技能）两轮未执行，若今晚仍缺跑需考虑给计划任务加开机补偿。
- **zcode 端技能星图缺失已第 10 天**，仍为 7 端 + 1 查看副本。
- 15:00 巡检发现 8870 端口进程（pid 13472）又一次自行重启、8855 端口仅看板有记录（看板不匹配），均未处置，留观。
