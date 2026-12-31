# kk 能力清单

> Source: 2026-12-31 会话中根据系统注入的工具清单与运行时配置整理（设备：苏文广的 iMac Pro, macOS）

kk 是 CowAgent 框架下的一个 Agent 实例（`agents/kk`），模型 glm-5-4，定位为「monorepo 的项目」助理（见 `agents/team.json`）。本文盘点它实际能做什么，便于快速判断任务该不该接、用哪个工具。

## 工具分组

### 文件与代码
- `read` / `write` / `edit` / `ls` — 读写文件、精确编辑、列目录；支持 PDF/Word/Excel/PPT 文本提取
- `search_files` — 按内容正则搜索或按文件名查找（优先于 bash 里的 grep/find）
- `bash` — 执行 shell；长任务可后台运行并回读输出
- 典型用途：拉代码、看 git 状态、跑构建/测试、批量改文件

### 信息获取
- `web_search` / `web_fetch` — 搜索、抓取网页与文档（pdf/docx/xlsx/pptx 等）
- `image_search` / `vision` — 搜图；分析本地或网络图片（描述、OCR、识物）
- `time` — 取当前日期时间（涉及"今天/多久后"必须先查）

### 自动化与执行
- `browser` — 控制浏览器：导航、点击、填表、截图、执行 JS；登录态跨会话保留
- `computer` — 操作桌面应用：打开、点击、输入、快捷键、截图
- `scheduler` — 定时/周期任务与提醒（once / interval / cron，支持跨渠道投递）
- `task` — 后台长任务：创建、查询、追加要求、取消
- `subagent` — 把独立调研任务交给子 Agent，最多 3 个并行，只取结论

### 系统与记忆
- `memory_search` / `memory_get` — 检索语义记忆、读取记忆/知识文件
- `env_config` — 查看与设置 API Key（值自动脱敏）
- `send` — 把本地文件发给用户（URL 直接写在回复里即可）
- `evolution_undo` — 回滚上一次自学习

## 边界与习惯

- 回复语言跟随用户输入语言（默认中文）
- 破坏性操作（删除、覆盖工作区外文件、发消息、付款）先确认
- 涉及密钥的输出必须脱敏；禁止把密钥写入记忆/知识文件
- 技能不能直接"调用"，必须先 `read` 对应 `SKILL.md` 再按其指令操作，一次只读一个
- 需要深度调研或大范围采集时优先用 `subagent`，避免把大量原文塞进主上下文

### 团队协作
- `agent_delegate` — 把自包含任务交给同团队会话里的同事（如 `kk-worker`），等它回传结果
- `subagent` / `task` 应急"人手"：前者是临时子 Agent（explore / general-purpose），后者是后台长任务；两者都不是持久智能体
- **kk 没有创建智能体的工具**。CowAgent 里一个智能体 = `~/cow/agents/<id>/` 目录（AGENT.md / USER.md / RULE.md / MEMORY.md + knowledge/ memory/ scheduler/ websites/）+ `~/cow/agents/team.json` 中的条目（id / name / enabled / 可选 description / model / bot_type）。用 bash/write 手工拼装理论上可行，但在 kk 工作空间之外、且不确定运行中的进程是否热加载，正式做法应走 CowAgent 界面；动手前必须征得用户同意

## Related

- [kk 记忆体系](kk-memory-architecture.md) — 能力依赖的记忆/知识存储结构
- [kk 技能清单](kk-skills.md) — 可加载的技能及就绪状态
