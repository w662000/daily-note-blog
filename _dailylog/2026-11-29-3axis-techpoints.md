---
layout: default
title: 技术点 · 2026-11-29
date: 2026-11-29 23:30:00 +0800
---

## wb-cn（WB 国内版）

> 数据源：无

（该 Agent 当天日志中未检出此类段落）

## wb-intl（WB 国际版）

> 数据源：D:\workspace\workbuddyai\2026-11-28-17-30-04\.workbuddy-ai\memory\2026-11-29.md, D:\workspace\workbuddyai\2026-11-29-19-18-27\.workbuddy-ai\memory\2026-11-29.md

## 20:20 TVBox_服务.exe（D://hddownload）管理令牌定位
- 源文件 D://hddownload//TVBox_服务.exe（87MB，Node 打包）+ data\tvbox-data.json（73MB），端口 5678，进程 PID 15784。
- 管理令牌默认是 admin：exe 内嵌代码 `adminToken: process.env.ADMIN_TOKEN || "admin"`，且未设 ADMIN_TOKEN 时控制台会打印默认值提示；D://hddownload 下无 .env，实测 curl -H 'Authorization: Bearer admin' /admin/config-data HTTP 200（454KB），/admin、/admin/config-editor、/builder 均走同一令牌。
- 使用：管理页输 admin；TVBox 客户端配置地址本机 http://localhost:5678/，局域网（电视盒子）用 http://192.168.5.4:5678/（配置内 jar/img URL 均写死该 IP）。改令牌：exe 旁新建 .env 写 ADMIN_TOKEN=xxx 后重启。

## 20:40 TVBox 站点精简——实测速度前10
- 用户要把859站点精简为速度最快的前10个导入另一个TVBox Win版。服务端无逐站点搜索耗时，只有18个源加载速度和站点健康ok/fail(355个中301 ok)。
- 实测方法：268个远程脚本站点归并成28个唯一URL(其余590个为内置csp爬虫无独立URL)，Python并发GET测响应取2次最小值。最快:各种豆采集30ms/九合一版31ms/热播影视40ms；通用引擎drpy2.min.js被188站点共用(866ms)不可当作站点速度。
- 筛选口径：独立脚本(1个URL只服务1站点)+健康探测ok+实测最快，取前10(30~147ms)。注意这10个searchable=0(仅播放不进全局搜索，TVBox仍可用)。
- 依赖：全部站点jar指向http://192.168.5.4:5678/jar/xxx，4个jar实测HTTP200可用——另一个TVBox必须能访问该局域网IP，否则失效。
- 产出：tvbox_sites_top10.json(2.6KB)，完整测速明细speed_all.json。原始全量:speed=282KB sites文件tvbox_sites_import.json。

## 20:50 映源Vyro导入TVBox聚合配置报错——根因定位
- 用户把 http://192.168.5.4:5678/ 导入映源Vyro v1.0.4 Win版，报 'VOD JSON 解析失败: Unexpected token #, #!/usr/bin...'。
- 根因(高可信实测)：859站点中857个是type:3脚本站点(api指向.py/.js脚本，开头#!/usr/bin/python)，映源无脚本引擎，把脚本URL当VOD JSON请求导致解析失败。非IP/配置问题。
- GitHub仓库 vyro-adam/vyro 是空的(size=0，仅50字节README)，无源码无文档；release v1.0.4说明只写功能更新(支持直播导入/订阅探测缓存/荐片黑名单)，无站点格式文档。
- 服务端有 /live.json(33MB直播JSON)、/live-config(25MB)、/index.json(337MB全量) 接口。
- 解决：筛出type:1标准VOD JSON站点2个(无尽资源 api.wujinapi.me、建安采集 154.219.117.232:9981)，生成 vyro_compatible.json(882B)。映源只认标准VOD JSON API，不认type:3脚本站点。

## 20:55 映源可搜点播站点统计(回答用户三问)
- 用户要求:①只要点播②要能搜(searchable=1)③映源导入后能搜片④满足①②③的若>100个取速度前10。
- 统计:859站点中searchable=1共509个，其中507个是type:3脚本站点(映源不支持)，仅2个type:1标准VOD JSON(无尽资源、建安采集)。远小于100，无需取前10。
- 实测搜索接口(带wd参数):无尽资源 api.wujinapi.me 搜索返回403 Forbidden(列表正常但禁搜索)，剔除；建安采集 154.219.117.232:9981 搜索HTTP200正常(6.5万条)。
- 结论:映源能搜片的点播站点只有1个(建安采集)，生成 vyro_searchable.json(单站点)。sources文档无公开资料，判断基于实测。

## 21:00 换播放器方案调研(映源不支持type:3脚本站点后的出路)
- 用户要找带jar引擎、支持type:3脚本站点的播放器试用。GitHub调研结果(T0官方仓库/文档)：
- 【首选】cwe88108/free-new-desk-public (Free New Desk) v1.7.0, Windows 11 x64, Electron+JVM SpiderHost+Drpy2 Worker,142star,源码公开。release资产:Free-New-Desk-Portable-1.7.0-x64.exe(151MB)/Setup版。文档确认:支持TVBox配置导入(含加密shell)、JVM JAR爬虫需Java17+且仅纯JVM(13个JAR样本中8个Android-required不支持)、T3_PY(.py脚本)为独立类型但导入默认禁用+需设FND_PYTHON_TRUSTED_RUNTIME=1环境变量且装CPython3.10+，仅支持标准库ABI python-catvod-stdlib-v3。用户配置859站点里大量.py脚本，需开Python预览开关才可能用。
- 【备选】waifu-project/movie 小猫影视 v2.6.1(2025-11-07),2192star,全平台含catmovie-windows.zip(37MB),支持VOD/JS扩展源(未确认jar/type3)。FongMi/TV官方仓库10866star但无release(需自编译或第三方构建)。iodefog/VipVideo v1.1.7(Win 64位103MB)聚合App但非TVBox脚本体系。
- 结论:Windows上能试jar引擎的首选Free New Desk;注意Python脚本默认关、JAR非纯JVM不支持的现实限制。未下载安装(用户说先试用，未授权下载)。

## 21:10 小猫影视(waifu-project/movie v2.6.1)打不开排查
- 用户Win10 19045，下载 D://HDDownload//catmovie-windows 后打不开。依赖齐全(WebView2 151.0.4129.72、VC++ v14.42、libmpv-2.dll/data/app.so全在)。
- 实测:进程启动后窗口被创建(FLUTTER_RUNNER_WIN32_WINDOW,标题小猫影视)但Visible=False，卡在隐藏态；原先有2个卡死进程(PID16460/5044,21:03启动)。已Stop-Process清理两进程+删除default.isar-lck锁文件+清理测试进程。
- 关键:本环境安全策略把reg.exe列入程序黑名单，小猫影视启动调reg query读主题(helper.dart:209 getWindowsThemeMode)被拒→ProcessException拒绝访问→窗口卡隐藏。这是WorkBuddy沙箱的干扰，不代表用户手动双击的真实原因(用户进程不受沙箱限)。
- 结论:无法在沙箱内复现用户真实启动场景；已清理残留，需用户自己重新双击试，若仍打不开要用户提供具体现象(闪退/报错文字/无反应)。

## 21:25 Win10带jar引擎播放器=FlyTV(找到并下载中)
- 用户Win10 19045，Free New Desk要求Win11装不了；小猫影视是JS源播放器无jar引擎且窗口卡隐藏(进程PID16340窗口Visible=False，已清理)。
- 【找到】LanLanff/FlyTV v1.0.60(2026-11-21)，39star，Java引擎，README明确Windows10/11免安装、自带精简JRE、架构含flytv-engine.jar+jar爬虫宿主(9790)、JarHost.java，兼容TVBox jar爬虫和XML/JSON源。下载包FlyTV-1.0.60-win.zip(91.3MB)。
- 用户说继续找Win10能装的带jar播放器，已授权性质=找+试用。正在下载到D://HDDownload(代理502，用gh-proxy.com镜像分段续传中)。
- 小猫影视反复出现窗口Visible=False问题：进程活着但窗口隐藏，怀疑与单实例锁/主题读取有关(Dart Process.runSync调reg query被本环境安全策略拦)，用户手动双击同样无窗口。

## 21:40 FlyTV验证成功(Win10带jar引擎播放器最终方案)
- 下载并解压 FlyTV v1.0.60 到 D://HDDownload//FlyTV-1.0.60// (91.3MB zip，sha256 066ddc00...，ZIP完整)。GitHub release官方包。
- 已把数据目录 %LOCALAPPDATA%\TVBox for Windows\configs.json 的默认失效源(8815.kstore.vip)替换为用户订阅 http://192.168.5.4:5678/，原配置备份 configs.json.bak_20261129_2138。
- 实测启动验证:引擎日志明确 '启动配置暂不可用，本次临时使用: http://192.168.5.4:5678/ → 859 站点'，JarHost在9790就绪、JS蜘蛛预热成功(优酷视频加载OK，drpy2 3.9.52)。说明type:3 jar/JS站点能被FlyTV加载。
- 用户手动双击FlyTV.exe即可常驻(本会话启动的进程会被会话回收，无法代跑)。Web地址 http://127.0.0.1:9978/web。
- 能力边界(源码确认):支持type:3 jar爬虫(JarHost.java)+JS脚本(JsSpider GraalJS/drpy2)，不支持.py脚本(无Python宿主)。859站点中约846个有望用。首点站点需10-60秒下载转换爬虫。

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