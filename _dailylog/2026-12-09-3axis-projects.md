---
layout: default
title: 项目流 · 2026-12-09
date: 2026-12-09 23:30:00 +0800
---

## wb-cn（WB 国内版）

> 数据源：D:\AI work\workbuddy\2026-12-09-14-07-35\.workbuddy\memory\2026-12-09.md, D:\AI work\workbuddy\2026-12-09-14-46-57\.workbuddy\memory\2026-12-09.md

## 联盟战功表整理
- 从16张游戏联盟成员截图（.jfif 实为 PNG）逐行核对，生成62人战功排行榜（按总战功降序）。
- 关键纠错：排名138名字=蘸豆丨非凡；两个"童话丨敛七"是不同人（排名87/90），都保留。
- 产物：战功表/联盟战功排行榜.xlsx（含战功排行榜+汇总两sheet，69公式重算零错误）、战功排行榜.csv/.md。
- 后续：用户提供75人名单（排名1-79段），与62人表按玩家名零重叠、排名段互补、战功首尾衔接；经确认合并成137人完整名单。
- 产物：战功表/联盟成员名单_138人完整版.xlsx（第2-76原75人未改，第77-138新增62人，第139说明；新增阵营/状态列因截图不可见留空）。
- 原75人.xlsx 未改动。

## wb-intl（WB 国际版）

> 数据源：D:\workspace\workbuddyai\2026-12-09-10-34-10\.workbuddy-ai\memory\2026-12-09.md

## 联盟战功榜 · 写出 Excel

- 产物：`联盟战功榜\联盟战功榜_137人.xlsx`（22KB，2 张表：`战功榜` 明细 137 行 + `汇总` 统计）
- 汇总页全公式引用明细（COUNTIF/SUMIF/MAX/占比，179 个公式，editor_sdk 重算 0 错误）；明细带筛选、冻结 C2、战功数据条、在线状态绿底高亮
- 阵营统计：王 55 人/2.44 亿、霸 4 人/4463 万、诡 6 人/3926 万、衡 10 人/3408 万、未记录(截图那批) 62 人/8717 万
- 所在郡：襄阳 131 人 94%、汉中 2 人、当阳 4 人
- 建表链路备忘：`workbuddy-sheet-generation` skill + `uv run --python 3.12 --with "openpyxl>=3.1.0" python build.py`（本机 uv python 是 externally-managed，不能直接 pip install，必须走 uv run --with）；recalc.py / aigc_label.py 也都要带 --with openpyxl

## 联盟战功榜 · 补录第 138 人（童话丨老杨）

- 用户贴截图补一行：童话丨老杨 / 战功 9,137,256 / 攻城贡献 1,013,818 / 贡献排名 9 / 势力 40,190 / 霸 / 襄阳 / (933,634) / 大鸿胪 / 在线未知
- 落位第 8 名（介于 童话丨贝贝 9,823,892 与 童话丨雨轩 8,859,831 之间），第 9~138 名整体后移一位，贡献排名 1–138 至此连续无缺口
- 产物：`联盟战功榜\联盟战功榜_138人.xlsx`（旧 137 版保留）
- 数字变化：人数 137→138、战功合计 4.49 亿→4.584 亿、人均 332 万、霸阵营 4→5 人、襄阳 131→132 人
- **坑1**：editor_sdk 的 `sheet_set_range_value` 走 `--json-file` 必须传完整 params 对象 `{file_id,sheet_id,values:[{row,col,value_type,string_value|number_value|formula}]}`，缺 `value_type` 直接报 `key 'value_type' not found`；`sheet_get_cell_data` 必传 start_row/start_col/end_row/end_col（0-based），不能传 A1 区间
- **坑2**：editor_sdk 保存时会把公式写成**单格数组公式** `<f t="array" ref="D9">`（139 个），Excel 能算但编辑体验差 → 保存后用 zip 重写把 `<f t="array" ref="X">` 替换成 `<f>`
- **坑3**：openpyxl 重新 save 会**丢掉公式缓存值**（`<v/>` 空）并抹掉 docProps 标题 → 改完属性必须再跑一次 `recalc.py` 回填缓存值（180 公式 0 错误），否则预览器/pandas 读到 None
- **坑4**：kernel 保存会把 docProps 的 title/creator 重置成 openpyxl，需手工补 title + 跑 `aigc_label.py --platform WORKBUDDY`
- 交付前三查：condFmt=4/dataBar=3 保留、custom.xml 有 AIGC、`t="array"` 残留为 0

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