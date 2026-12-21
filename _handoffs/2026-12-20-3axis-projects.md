---
layout: default
title: 项目流 · 2026-12-20
date: 2026-12-20 23:30:00 +0800
---

## wb-cn（WB 国内版）

> 数据源：D:\AI work\workbuddy\2026-12-20-11-13-24\.workbuddy\memory\2026-12-20.md

（该 Agent 当天日志中未检出此类段落）

## wb-intl（WB 国际版）

> 数据源：D:\workspace\workbuddyai\2026-12-20-12-11-00\.workbuddy-ai\memory\2026-12-20.md, D:\workspace\workbuddyai\2026-12-20-14-06-31\.workbuddy-ai\memory\2026-12-20.md

（该 Agent 当天日志中未检出此类段落）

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

> 数据源：C:\Users\Administrator\.dsh\sessions\--D-AI~0020work-deepseekharness--\session-be6ca22f-1da7-42ad-9b68-ea39c1a0d52e\session.v4.jsonl.zstd, C:\Users\Administrator\.dsh\sessions\--D-AI~0020work-deepseekharness--\session-86f9023d-2f7d-4a36-9818-d3927e59c1e2\session.v4.jsonl.zstd

## 子代理

| 工具 | 功能 |
|------|------|
| `subagent` | 委托独立子代理执行任务 |
| `subagent_fork` | 委托继承当前对话上下文的子代理 |
| `list_agents` | 列出子代理树 |
| `send_message` | 向其他代理发送消息 |
| `wait_agent` | 等待代理输入/完成 |

## 上下文管理

| 工具 | 功能 |
|------|------|
| `ctx_execute` | 沙箱中执行代码，仅返回结果 |
| `ctx_batch` | 批量执行命令 + 搜索 |
| `ctx_search` | 搜索已存储内容 |
| `ctx_index` | 索引内容以便搜索 |
| `ctx_purge` | 删除已存储数据 |
| `ctx_resume` | 恢复上下文摘要 |
| `ctx_stats` | 报告上下文节省统计 |
| `ctx_doctor` | 检查 context-mode 安装状态 |
| `ctx_upgrade` | 升级 context-mode |

## 辅助工具

| 工具 | 功能 |
|------|------|
| `todo_write` | 管理任务清单 |
| `ask_user_question` | 向用户提问 |
| `present` | 声明最终交付物 |
| `plugin_manager` | 管理插件/扩展包 |
| `schedule_create` | 创建定时任务 |
| `schedule_list` | 列出定时任务 |
| `schedule_view` | 查看定时任务 |
| `schedule_edit` | 更新/暂停/删除定时任务 |
| `workflow` | 编排大规模子代理工作流 |

---

**总计：约 50 个工具**，覆盖文件操作、代码执行、网络搜索、子代理委托、团队协作、MCP 资源、上下文管理等功能。