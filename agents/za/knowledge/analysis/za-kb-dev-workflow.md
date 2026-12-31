# 众安研发流程（KB 工作流）

> Source: 2026-12-31 学习 `jy-knowledge/协作流程.md`、`.pi/APPEND_SYSTEM.md`、`.pi/skills/knowledge-workflow/{SKILL.md,SOP.md,references/*}`、`.pi/agents/kb-*.md`、`.pi/prompts/kb-*.md`，以及 `需求池/已发布/20261210151354-脚本规则接口租户隔离加固/` 与 `版本/已发布/R20261210/` 的实际落地样本

## 一句话

需求是目录、状态是目录名、门禁是文件；PM（Parent agent）只管状态迁移、人工卡点、僵局协调，开发/评审默认派子 agent，**每次开发完成必过九维代码评审，评审通过才能部署提测；需求先入版本才能建发布单；用户手动发车**。

## 1. 需求生命周期：目录即状态

```
knowledge/需求池/<状态>/<YYYYMMDDHHMMSS>-<中文需求名>/
分析中 → 评审中 → 待开发 → 开发中 → 测试中 → 待发布 → 已发布        （已废弃 = 留档态）
```

- 时间戳必须 `date +%Y%m%d%H%M%S` 实取；名字必须含中文（英文只允许需求号如 `HEALTH-PR-939425`）。
- **唯一自动流转**：`开发中 → 测试中`，由 `/kb-test-run` 判定（测试环境部署成功 + 冒烟全绿）。其余全部人工卡点，唯一入口 `/kb-promote <dir> [--back|--discard]`。
- `--discard` 需用户回「确认废弃并删除」才 `git rm -r`；2026-12-22 起另有「已废弃留档」模式：`0-状态.md` 顶部写 `> **⚠ 已废弃（日期，裁决人）**：原因 + 不得据此继续开发 + 代码侧留档`。
- 定位需求用 `ls knowledge/需求池/*/<change-dir>`，不得假定状态。

## 2. 五个阶段与门禁

`0-状态.md` 是门禁唯一入口（D1–D5 各 `pending/in_progress/done/blocked`）和**开放问题唯一登记处**（`## 待确认项`），其他文档禁止另设 OQ 汇总节。

| 阶段 | 命令 → 产物 | 谁做 | 准入门禁 |
|---|---|---|---|
| **D1 定义** | `/kb-propose` → `0-状态.md` + `1-提案.md`；`/kb-design` → `2-设计.md`（单文件） | PM 起草；ar 架构初稿；bdev 续写详设 | 待确认项无开放项；先落改动点清单经用户确认；design 禁写测试计划 |
| **D2 实现** | `/kb-plan` → `3-计划.md`；`/kb-apply` 派 `kb-dev` 在 worktree 改码 → `3-开发.md` | 计划人格；kb-dev | 目录必须在 `开发中/`；`3-计划` 存在；`## Git 信息.repos` 非空；D2=done 前跑 `kb-audit-apply.mjs --json`，`result=drift` 禁止标 done |
| **D3 评审发布** | `/kb-review` → `4-评审.md`；shipx 部署测试环境 → `发布.md`；`/kb-qamail` → `提测.md` | PM 派 `kb-code-reviewer`；bdev 部署 | 评审通过；`git status` 干净；目录在 `待发布/`；有所属版本且台账含本需求；`git rev-list --count origin/release/<版本>..origin/master` = 0 |
| **D4 测试** | `/kb-test-plan` → `3-测试计划.md`；`/kb-test-case` → `32-测试用例/`；`/kb-test-run` → `执行记录/<ts>/summary.md`；QA 侧 `/kb-qa-start/plan/case/run` | 测试人格或 QA | 每个出口跑 `d4-precheck.sh <dir> --stage=plan\|case\|run\|archive`，exit 1 禁止推进；P0 通过率 100% |
| **D5 归档** | `/kb-archive` → `5-归档.md`，再 `git mv` 到 `已发布/` | PM | 最近 summary 执行角色匹配 QA 介入方式；单文件 >500 行阻断；先写归档再 mv |

变更分岔：`3-计划` 未出 → `/kb-change`（一致性清单 C1–C11）；已出 → `/kb-issue` + `/kb-apply <dir> issue-{N}`，有 `publish_id` 时必须过合并 master 门禁后 redeploy。

## 3. 设计流水线（角色分工）

```
用户/PM 提案(需求+AC) → ar 架构初稿 → bdev 详设(时序/流程/DB/接口性能/接口文档)
→ ui 出 UI 稿(D2C) → fdev 统筹评审(接口+架构+UI稿) → 用户人工卡点 → 开发
```

- **点到点评审**：发现别的角色产物有问题直接找对应角色改，不经 PM 中转；后端详设发现架构问题找 ar 改初稿，不自行推翻。
- 评审通过后 PM 才迁状态进开发；PM 只管状态迁移、人工卡点、跨角色僵局。

## 4. 代码评审门禁（2026-12-09 固化）

- **每次 dev 完成 PM 必派 `kb-code-reviewer`**，不等提醒；只读评审 `git diff master...HEAD`；**九维固定视角**：
  1. 线上影响面与回归（第一优先，拆「改现有 / 纯新增」，追调用方）
  2. Bug 扫描
  3. 数据与存储一致性
  4. 并发 / 性能 / 线程模型
  5. 发布 / 回滚 / 兼容
  6. 测试有效性
  7. 服务契约（AI 结果必取结构化字段）
  8. 设计偏差与规范合规
  9. 可观测性
- 结论三档：通过 / 有条件通过 / 不通过；有 BLOCK 派 dev 修 → 复审直到通过；发布前再跑一轮全量复审。
- **评审通过 → 必须通过 shipx 发布单部署测试环境（复用 publish_id、redeploy retry=false）→ 部署成功 + 回归绿 → 才进测试验收**。不得跳过部署直接提测。
- `4-评审.md` 写法范式：头部写评审 tip / base / diff 口径；`一、结论` 开门见山 + 维度判断表；`阻塞 n · 警告 n · 建议 n`，BLOCK-n / W-n / S-n 编号，每条「事实 / 为什么必须修 / 修法」；HEAD vs 基线失败对照表逐类标「基线既有 / 本需求修好」；**残留风险如实留档，不许写成已验证**；复审以 `# 复审结论（第二轮）` 追加同文件。

## 5. 版本化发布（2026-12-09 固化，12-10 补硬门禁）

**不频繁单独发；待办需求攒成一个版本批量发；节奏 = 用户手动发车。**

- 版本号 `R{YYYYMMDD}-{序号}`；台账落 `版本/<状态>/<版本号>/0-版本台账.md`，4 态：攒批中 → 已冻结 → 待发车 → 已发布。**版本不是需求**，不占需求池状态位。
- **真源在需求侧**：需求 `0-状态.md` 头部 `> **所属版本**: R20261210`（纯版本号单行；未纳入就不写这行）；台账需求清单由 `version-sync.py` 从该行扫出，**禁止手写**，`--check` 校验漂移。
- **公用一条 `release/R…` 分支**（ce/model/static 各仓同名），需求分支只作开发/评审载体；**发布单绑 release 分支，不绑需求分支**；未纳入版本的需求一律禁止建发布单。
- **发车前 master 同步硬门禁**：逐仓 `git rev-list --count origin/release/<版本>..origin/master`，> 0 则顺序固定：① master → 功能分支 `kb-<需求名>` 解冲突跑门禁 → ② 功能分支 → 版本分支，直到 behind=0 → ③ 重新构建部署并重跑版本级回归。**禁止直接 master → 版本分支**（会让功能分支与版本分支分叉）。任仓 >0 即阻断，`kb-release` / `kb-lint B-01/B-02` 内置。
- 版本级门禁：合并无冲突 + 版本级九维复审（重点跨需求影响面叠加）+ 版本级回归（各需求 AC + 交叉回归）。
- 发车：PM 汇总需求清单 + 门禁状态报用户，用户说发才发；生产推进按依赖 ce → model → static（DDL 先行）；发布后必检 + 需求一起归档。hotfix 可单独紧急发，事后登记。
- 台账配套：`1-发车前准备.md`（bdev）、`2-发布计划.md`（PM：前置 P1–Pn 表、Step 0 冻结 → Step 1 ce → Step 2 model → Step 3 static → Step 4 收尾、回滚预案、打印用 checklist）、`执行记录/`（一句话结论 → 时间线表 → 三单 version/pod 对照 → 分应用冒烟 → 异常信号定性 → 回读核对清单 → 遗留 → 复现命令）。

## 6. 分支、worktree、提交

- 分支 = `kb-<需求目录名去 14 位时间戳>`（保留中文，≤80 codepoint），base 固定 `master`，冲突即阻断。
- worktree 由 `worktree-setup.sh <REPO_ROOT> <BRANCH> <REPO> [WT_BASE]` 建，PM 亲自做；业务仓**只能改** `<worktree-path>/<repo>/` 下文件。
- **一写者一目录**：同仓串行、跨仓并行；za-ark-ce 所有任务共用一个 worktree。
- 一 task 一 commit，消息 `<需求号> <需求名称> <task-id>: <task-name>`；KB 产物 `kb(<需求标识>): <描述>`。
- **无条件禁 `git add -A`**，按文件 add；禁 amend / `push --force` / `--no-verify` / `reset --hard` / `clean -fd` / 跨任务合并提交。
- ≥300 行或 ≥20KB 的文件只能 `edit`，禁 `write` 整覆盖（ADR-180，截断丢失）。

## 7. 产物文件的实际形态（已与规范有漂移，以此为准）

README 写英文 propose/design/plan，**实际落地用中文名**：`0-状态.md / 1-提案.md / 2-设计.md / 3-开发.md（或 3-计划.md）/ 4-评审.md / 提测.md / 发布.md / 5-归档.md / 执行记录/`。

- `1-提案.md` 六节：需求（用户原话与裁决链）→ 现状（代码锚点表 `文件:行`）→ 新设计 → 验收标准表（AC | 内容 | 判据，判据写「接口实测 + DB 回读」这类可验证形式）→ 待确认项（已决用删除线 + `→ 已裁决`）→ 范围与影响面。
- `2-设计.md` 三部分：现状（ar）→ 架构初稿（ar：设计主张与被否备选、逐条方案、错误码、灰度回滚、给 QA 的回归面）→ 详设（bdev：逐文件逐方法「改前/改后」）。每部分头部标角色/阶段/代码基线 tip。
- `3-开发.md`：交付概览 → 代码改动表 → 单测表 → **门禁**（命令 + 为什么必须带某参数 + 判定口径「不新增失败」）→ 与详设偏差 → 遗留。
- `提测.md`：合并与门禁数字表 → 部署表（发布单、流水线、实例、容器 version 与 release tip 逐字对齐、Pod、健康三证）→ 回归数据 → 按 AC 的请求/响应/回读证据表。
- `发布.md`：prod 发布单表 → 天眼关键字冒烟 → 「test 验收只作功能证据，不作 prod 放行」→ 遗留 → 回滚。
- `执行记录/<ts>-<名称>/summary.md`：结论 → 观察项表 → **独立性声明** → 改前快照 → 按 AC 的表 → 指向 `原始响应/*.txt`、`DB回读-*`、截图。

## 8. 文档与图

- 简体中文，先说结论；业务域讲人话不写类名表名，开发域讲类名表名，测试域讲能验证的动作，三域通过功能编号互斥关联，每篇末尾「关联（三域）」回指表。
- 功能索引.md 唯一主表；新增功能先拿 ID 再写三篇；三域同名文件 `<域>/<系统>/<NN-模块>/<ID>-<名>.md`。
- **图一律 plantuml**（fence 写 `plantuml` 或 `uml`，不写 `puml`；块内完整 `@startuml…@enduml`），**禁 mermaid**；提交前 `check-plantuml.sh knowledge`，渲染后读图核对。
- 提案/设计/评审必须「第一部分现状（带代码锚点）+ 第二部分新版设计」；涉及前端必出 `原型/` HTML。
- tag 只进 frontmatter（2–5 个），正文禁裸 `#tag`；`title` 全限定 `{主题} {维度}`；主库互引 `[[文件名#锚点|显示]]`。
- `kb-lint`：链接 L-01~09、frontmatter F、系统线头部 H、tag T、命名 N、行数 S（>500 阻断）；G-01~03 准入门控；V-01~05 版本台账漂移；B-01/02 版本分支落后 master 阻断发车。`--fix` 只修安全项。

## 9. 设计域（D2C）

一端一稿；页名 `<页面名> <路由路径>` 一一对应前端路由；画板名 `<页面短名>-<档位>[-状态]`；`功能文件引用 ⊆ boards.json ⊆ 稿内节点`，`verify_design_boards.py` exit 0 才算出稿；**两步视觉确认**（先布局后色系，记录写功能文件 §7）；**先抓实机基准再动笔**；画板零注记；`.desigma` 稿进 git 前必须 `compact_desigma.py`（>64MiB 打不开）。

## Related

- [众安项目群（灵眸 / AI 评测平台 / SkillHub / 语音Agent）](../entities/zhong-an-projects.md) — 这套流程服务的系统
- [众安研发经验与踩坑教训](za-dev-lessons.md) — 流程背后的血泪
- [目录即状态的 Agent 驱动开发模式](../concepts/agent-driven-kb-dev-pattern.md) — 抽象出来的通用设计
