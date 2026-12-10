---
layout: default
title: 交接文档 · 为何 DSH 有 agent-teams 插件，WB _ au 没有？——架构分析
date: 2026-12-10 23:30:00 +0800
---

# 为何 DSH 有 agent-teams 插件，WB / au 没有？——架构分析

- **日期**：2026-12-06
- **状态**：✅ 已完结（scan 自动收集）
- **来源**：2026-12-06-13-45-47\为何DSH有agent-teams而WB和au没有-架构分析.md

> 生成时间：2026-12-06 15:20 GMT+8
> 可信度标注：**T0** = 官方一手文档 / 本机实测文件；**T1** = 二手转载、社区文章、产品导航页

---

## 一、结论先行

**不是简单的"WB 架构落后"，也不是"WB 没有多智能体能力"。真实结论分三层：**

1. **WB 和 au 都有多智能体协作能力，但它是"内置功能 + 团队包"，不是 DSH 那种"可 npm 安装的运行时插件"。**
   - WB 官方有「团队模式」文档，明确支持成员独立上下文、成员互发消息、共享任务列表、按分工认领任务，还能用自然语言临时组队。（T0：workbuddy.cn/docs/ide/Features/Team）
   - 本机 `~/.workbuddy/teams/` 下已有 5 个真实团队目录（opc-ai-tech、probe12、software-snake-game 等），配置里带 `leadAgentId`、`members`、`inboxes/`——WB 的团队机制是实打实在跑的。（T0：本机实测）
   - au（AutoClaw）基于 OpenClaw，官方同样是"主智能体 + 子分身"协作架构，本机 `~/.openclaw-autoclaw/agent-team-sessions.json` 也有对应的团队会话数据结构。（T0：官方 aigc.cn 介绍 + 本机实测）

2. **DSH 的 agent-teams 之所以能以"插件"形态存在，是因为 DSH 把团队协作做成了宿主的可扩展内核接口（cordis 依赖注入 + 23 个内部包暴露的 seam），第三方可以挂进去。**
   - DSH 内置 **380 个 `@deepseek-ai/*` 包**，其中原生就有 `dsh-agent-team`（"Shared task DAG and change waits for subagent trees"）、`dsh-client-ui-agent-team`（"Web shared task board"）、`dsh-subagent`、`dsh-tool-subagent`、`dsh-tool-agent-team` 等一整套。（T0：本机实测）
   - 第三方插件 `@nanmicoder/dsh-agent-teams@0.1.32` 的 `peerDependencies` 里声明了 **23 个 `@deepseek-ai/*` 内部包**（cordis、dsh-subagent、dsh-session、dsh-client-ui-* 等），`cordis.patch.yml` 通过 `- insert:` 把 bundle 插进宿主组合层。**它是往宿主内部注册工具、系统提示、Web 路由、UI 卡片，不是给 agent 看一份 Markdown 说明书。**（T0：本机实测）

3. **所以这是"扩展架构哲学"的差距，不是"有没有团队能力"的差距。**
   - DSH：微内核 + 依赖注入，团队协作的"骨架"在宿主里，插件可以接管/增强，生态可第三方自由生长。
   - WB / au：能力内置在客户端，扩展体系是 Skill（Markdown 说明）/ MCP（外部工具）/ 连接器 / Hook / Agent / Rule 这几类，团队以"团队包/专家团"形式分发。**能力不比 DSH 少，但开放的底层 seam 更少，第三方做不出"另一种团队引擎"来替换它。**

---

## 二、四方能力对照表

| 维度 | DSH + agent-teams | WB 国内/国际版 | au 国内/国际版（AutoClaw） |
|---|---|---|---|
| 多智能体协作 | ✅ 第三方插件 | ✅ 内置「团队模式」 | ✅ OpenClaw 主+子分身 |
| 团队能力来源 | 第三方 npm 包 + 宿主原生 seam | 客户端内置 + 团队包/专家团 | OpenClaw 框架 + 智谱增强 |
| 扩展载体 | cordis bundle（JS，patch 注入宿主） | Skill(MD) / MCP / Hook / Agent / Rule / 团队包 | Skill / MCP / 连接器 |
| 能否改宿主 UI | ✅ 插件自带 Web 路由 + React 面板 | ❌ 官方插件类型未声明支持 | ❌ 未见支持 |
| 能否注册内部工具 | ✅ 挂进共享 `tools` registry | 通过 Skill/MCP 间接提供工具 | 通过 Skill/MCP |
| 状态持久化 | `<workspace>/.agent-teams/<id>/` | `~/.workbuddy/teams/<id>/` | `agent-team-sessions.json` |
| 质量门禁/审批 | ✅ 内建 staged 审批 + verdict 门禁 | 依赖团队提示词约定 | 依赖框架/SOP |
| 值得注意的差别 | **开放可替换的运行时内核** | **能力内建、开放面窄** | **能力内建、开放面窄** |

（来源：T0 = workbuddy.cn 官方文档、autoclaw.dev / 智谱官方博客、本机全部目录实测）

---

## 三、逐层拆解：为什么形态差这么多

### 3.1 DSH：把"团队协作"做成了操作系统级接口

DSH 的架构是 **cordis 微内核 + 依赖注入**（T0：本机 `cordis@4.2.0-alpha.3` 的 README：TypeScript plugin framework，explicit dependency injection、scoped services、lifecycle-managed cleanup、configuration-driven loading）。

在这个内核上，DSH 拆了 380 个细粒度包。跟团队直接相关的就有一长串：

- `dsh-subagent` — 子代理抽象层（`ctx.subagents`）
- `dsh-agent-team` — 共享任务 DAG + 变更等待
- `dsh-client-ui-agent-team` — Web 共享任务看板
- `dsh-tool-agent-team`、`dsh-tool-subagent` — 工具层
- `dsh-session*`、`dsh-session-projection*` — 会话投影与持久化

第三方 agent-teams 插件的本质，是**在上述骨架之上加了一层产品化封装**：14 个 `agent_teams_*` 工具、staged 审批、质量门禁、邮箱、Web 活动面板、Team Console。它通过 `cordis.patch.yml` 的 `- insert:` 把 bundle 插进 profile 的组合层，并对 23 个内部包声明 peer 依赖——**没有这些内部 seam，这个插件一行都跑不起来**。

一句话：**DSH 允许用户写"另一个 agent-teams"，因为宿主把协作的原语都暴露了。**

### 3.2 WB：能力是内置的，扩展面是"声明式"的

WB 的官方文档说得很清楚：插件类型只有 **Skill / MCP / Hook / Agent / Rule** 五种（T0：workbuddy.cn/docs/workbuddy/Plugins）。团队能力的实现路径是：

- 设置 → 团队页 → 团队市场安装"团队包"；
- 或本地声明团队（`.codebuddy-plugin/plugin.json` + `agents/*.md` + `settings.json`），导入安装；
- 或在对话里自然语言临时组队。

团队的能力靠 **"团队声明 + 各 Agent 的提示词"** 保存和执行（T0：官方文档原文）。成员沟通、共享任务列表这些机制由客户端提供，但**第三方拿不到"往宿主注册新工具/新 Web 路由/新 UI 面板"的公开接口**——它只能声明角色、写提示词、接 MCP 工具。

本机 `~/.workbuddy/teams/opc-ai-tech/config.json` 就是活证据：`leadAgentId`、`members[].prompt`、`inboxes/*.json` 都在，但形态是"配置 + 提示词"，不是可执行的宿主扩展包。（T0：本机实测）

**所以不是 WB 做不到协作，而是 WB 选择把协作做成"产品功能"，不是"可编程平台"。**

### 3.3 au（AutoClaw）：同样的逻辑，底座换成 OpenClaw

au 是智谱基于 OpenClaw 的本地化封装（T1：aigc.cn 产品导航；T0 官方 autoclaw.dev/docs/how-it-works 描述的是托管版架构 Gateway + AI Agent + Skills）。核心层完整兼容 OpenClaw 的"主智能体 + 子分身"协作，扩展方式是 Skill / MCP / 连接器（T0：智谱官方博客 `autoclaw.zhipuai.cn/blog/tutorial/skill-vs-mcp`）。

本机 `~/.openclaw-autoclaw/agent-team-sessions.json` 有 `sessions / agents / runs` 三个字段（当前为空），说明有团队会话的数据结构但还没实际用过。（T0：本机实测）

形态跟 WB 一样：**能力在框架里，第三方扩展点是 Skill/MCP，不是运行时插件。**

---

## 四、这是"架构差距"吗？——精确回答

**如果说的是"能不能多智能体协作"：不是差距，四家都有。**

**如果说的是"第三方能不能写一个插件，深度改造协作引擎"：是差距，而且差距明确在"扩展架构"这一层：**

| 差距项 | 具体表现 |
|---|---|
| **底层 seam 开放度** | DSH 用 cordis 把 subagent / session / tools / client-ui 全部做成可注入服务；WB/au 的团队协作封装在客户端内部，没有公开同等的注入点 |
| **插件形态** | DSH 插件是 JS 代码包，能注册工具、路由、UI；WB 插件主要是 MD 说明 + MCP 工具声明；au 类似 |
| **可替换性** | DSH 你可以不用官方 team，装第三方 team；WB/au 只能用内置的团队机制 |
| **生态生长方式** | DSH 靠 npm 包自由生长（代价是版本地狱，你今天踩的 alpha.4 + 插件 0.1.32 就是例子）；WB/au 靠官方团队市场审核分发（代价是第三方创新空间小） |

**打个大白话比方：**

- DSH 像一台**装了标准插槽的电脑**：团队协作是一块可选显卡，官方有一块，第三方也能做一块插上去，还能改风扇、改灯效。
- WB / au 像一台**一体机**：显卡、内存都在主板里焊好了，性能不差，甚至更稳，但你没法自己插一块第三方显卡进去。

所以你问"这是 WB 架构上的差距吗"——**准确说法是：这是"封闭产品"与"开放平台"的差距，不是"能力强弱"的差距。** WB 选择做稳、做省心；DSH 选择做可扩展、允许折腾。你这种喜欢折腾 agent 工作流的人会觉得 DSH 更爽，正是这个原因。

---

## 五、要诚实说明的边界

1. **WB 国际版 / au 国际版我主要依据官方文档和同类架构推断，没有逐个实测本机客户端**。国内版目录是实测的；国际版若底层版本不同，细节可能有出入。
2. **WB 的"团队模式"文档页面域名是 workbuddy.cn，正文标注适用"WorkBuddy Code IDE 5.0 及以上"**——这是 IDE/CLI 侧的团队能力，桌面版入口可能略有差异，但团队机制本身确实存在且本机有真实数据。
3. **DSH 的 380 个内部包是本机实测数字，但"插件作者能用多少"取决于 cordis 实际暴露的稳定接口，不等于全部可自由调用**——agent-teams 用了 23 个，这是已验证可用的集合。
4. **au 的三层架构描述里，百度智能云那两篇是 T1 转载**，我只用来佐证"容器化 + 技能框架 + 适配器"的大方向，具体结论以智谱官方博客和本机实测为准。

---

## 六、资料索引（T0 优先）

| 来源 | 可信度 | 地址 / 路径 |
|---|---|---|
| WB 插件系统官方定义 | T0 | https://www.workbuddy.cn/docs/workbuddy/Plugins |
| WB 团队模式官方文档 | T0 | https://www.workbuddy.cn/docs/ide/Features/Team |
| WB 声明团队官方文档 | T0 | https://www.workbuddy.cn/docs/ide/Features/Team-Declaration |
| WB 专家团（开放平台） | T0 | https://open.workbuddy.cn/docs/expert-team |
| WB 子代理文档 | T0 | http://www.codebuddy.cn/docs/cli/sub-agents |
| AutoClaw 官方 How It Works | T0 | https://autoclaw.dev/docs/how-it-works |
| 智谱 AutoClaw Skill vs MCP | T0 | https://autoclaw.zhipuai.cn/blog/tutorial/skill-vs-mcp |
| DSH agent-teams GitHub | T0 | https://github.com/NanmiCoder/dsh-agent-teams |
| 本机 DSH 内核包实测 | T0 | `D:\Program Files\DeepSeekHarness\resources\server\runtime\node_modules\@deepseek-ai\` |
| 本机 WB 团队数据实测 | T0 | `C:\Users\Administrator\.workbuddy\teams\` |
| 本机 au 团队数据结构实测 | T0 | `C:\Users\Administrator\.openclaw-autoclaw\agent-team-sessions.json` |
| 百度智能云 AutoClaw 架构解析 | T1 | https://cloud.baidu.com/article/6246828 |

【workbuddy会话IDf3db95cd-7668-4f71-a176-01fecb2d4cec】
