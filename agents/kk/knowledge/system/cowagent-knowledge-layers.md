# CowAgent 知识库分层实测

> Source: 2026-12-31 用户质疑「共享知识库不能跨团队很奇怪」，kk 直接读 `~/cow/` 目录与 CowAgent 后端源码（`cli/utils.py`）求证（设备：苏文广的 iMac Pro, macOS）

## 结论：没有"共享 vs 独立"两层，只有"每个智能体一间房"

存储层面**不存在**团队（team）这一层，也不存在跨智能体的共享知识库。所谓"共享/独立"是界面标签，底下的实现是：

```
~/cow/                          ← 默认智能体 CowAgent 的 workspace（AGENT.md/MEMORY.md/RULE.md 就放在根）
├── knowledge/                  ← 看起来像"全局共享"，实际是 CowAgent 自己的 KB（当前为空模板）
├── agents/
│   ├── team.json               ← 唯一的花名册：扁平列表，无分组字段
│   ├── kk/                     ← kk 的 workspace
│   │   └── knowledge/          ← kk 的 KB
│   └── kk-worker/knowledge/    ← kk-worker 自己的 KB
├── session_prefs.json          ← "团队"其实是会话级：members: ["kk-worker"] = 谁被拉进这个会话
└── projects.json               ← 会话 ↔ 项目路径
```

## 证据

- 后端 `cli/utils.py`：
  - `get_knowledge_dir(agent_id)` = `state_dir.knowledge_dir(base=get_workspace_dir(agent_id))` → 知识目录**永远**是 `<某智能体 workspace>/knowledge`，函数签名里没有 shared/base 之外的选项
  - `get_workspace_dir` 注释原话："The roster lives in its own team.json" → 一份 team.json = 一个安装实例只有一个团队
- `team.json` 字段只有 `id / name / enabled / description / model / bot_type`，无 `team` 或 `group` 字段
- `session_prefs.json` 里 `members` 挂在 `kk::session_xxx` 下 → 团队 = 会话邀请列表，不是持久组织单元
- `za` 在 `~/cow` 任何位置都不存在（未在此实例创建，或建在别处）

## 为什么设计成这样（推测）

知识库的向量索引放在各智能体自己的 `memory/long-term/`（SQLite），一个 KB 对应一套索引。若做真共享，要么多个索引指向同一目录（写冲突），要么全局一个索引（权限/污染难隔离）。"每人一间房"是最省事的隔离方案；代价就是跨智能体复用只能靠拷贝。

## 如果确实需要跨智能体共享

| 方案 | 做法 | 代价 |
|---|---|---|
| 软链接 | `ln -s ~/cow/knowledge/shared ~/cow/agents/kk/knowledge/shared`，每个智能体目录下挂同一个物理目录 | 各智能体的向量索引仍各自建，`memory_search` 命中情况可能不一致；`index.md` 需各自维护一行 |
| 图书管理员 | 指定一个智能体（如 kk-worker）管共享目录，其他智能体通过 `agent_delegate` 向它要 | 多一跳，依赖会话成员关系 |
| 单向同步 | 定时任务把 `~/cow/knowledge/shared/` 覆盖到各 `agents/*/knowledge/shared/` | 有延迟，只读内容才适用 |

注意：软链接方案改的是 `~/cow/agents/<id>/` 目录，属于 kk 工作空间之外，动手前须经用户同意。

## Related

- [kk 记忆体系](kk-memory-architecture.md) — 单个智能体内 MEMORY / 每日记忆 / 知识库的分工
- [kk 能力清单](kk-capabilities.md) — 智能体注册方式与 kk 无法自建智能体的说明
