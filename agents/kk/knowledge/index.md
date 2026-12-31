# Knowledge Index

**查询方式**：用 `read` 读取知识页面，或用 `memory_search` 检索（知识已纳入向量索引）。

## system（kk 自身：能力 / 记忆 / 技能）

- [kk 能力清单](system/kk-capabilities.md) — kk 可用工具分组、使用边界与习惯
- [kk 记忆体系](system/kk-memory-architecture.md) — MEMORY.md / 每日记忆 / 向量索引 / 知识库的分层与写入规则
- [kk 技能清单](system/kk-skills.md) — 已装 3 个技能的状态；image-generation 缺 Key 未就绪
- [CowAgent 知识库分层实测](system/cowagent-knowledge-layers.md) — 无真正共享层：知识目录永远按智能体 workspace 解析，"团队"只是会话成员列表；跨智能体共享的三种变通
- [两台机器：公共信息与本机特有信息](system/machines-and-env.md) — 公司/家两台机器的路径、代理、SSH 连通性、工具链差异，按设备标注

## entities（项目 / 组织 / 人物）

- [vkk_client_flutter（monorepo）](entities/vkk-client-flutter.md) — kk 绑定的主项目：仓库、分支、目录结构、近期动态

## concepts（流程 / 方法论）

- [KiKi 研发流程](concepts/vkk-rd-process.md) — 需求池六阶段流转、五域知识库、归档门禁、测试与评审规则、.pi 工具链
- [在 vkk_client_flutter 做开发：硬约束与 kk 的应对](concepts/vkk-dev-rules.md) — 根 AGENTS.md 规则摘要、本机环境就绪状态、kk 相对 pi 的工具缺口与兜底
