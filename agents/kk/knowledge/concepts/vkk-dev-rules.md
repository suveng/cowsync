# 在 vkk_client_flutter 做开发：硬约束与 kk 的应对

> Source: 2026-12-31 阅读仓库根 `AGENTS.md`、`.pi/SYSTEM.md`、`.pi/skills/git-workflow/SKILL.md`，并在本机实测 `flutter pub get` / `flutter test`（设备：iMac Pro）

## 1. 仓库对开发 Agent 的硬约束（根 AGENTS.md 摘要）

| 类别 | 规则 | 违反后果 |
|---|---|---|
| 需求ID 闸门 | 改变产品行为的代码必须有需求ID；需求须处于「开发中 / 测试中」；开工前输出 `本条改动归属：R-xxxx`，提交带 `REQ_ID=<需求ID>` | 停手 |
| 方案门禁 | 写代码前 `kb_review_state` 必须返回 `passed`（或有合规跳过记录）；工具不可用 / `missing` / `open` 都不得写代码 | 停手 |
| 编译测试 | **编译、构建、会触发编译的单测、部署，一律先问用户**；特性 worktree 只写不编译，验证在 `main` 构建工作区串行做 | 违规 |
| Worktree | 所有改动在独立分支 + worktree：`git worktree add -b dev/r<YYYYMMDD>-<英文短名> ../vkk-<短名> origin/main`；**禁止直接写 main** | 违规 |
| Git | Conventional Commits，单行中文 ≤ 50 字；按文件路径暂存；PR 用 `gitee` CLI；需求分支合入时不删分支 | 违规 |
| 代码 | 手写文件建议 ≤ 300 行；中文注释；枚举只在 `.proto` 定义；迁移只追加不改 | 提示 / 违规 |
| 测试 | 不连数据库、不写集成 / golden、不用模拟器；`TC-<功能ID>-<序号>` 标注；开发完成即写单测 | 违规 |
| 文档 | 新增目录必须同建 `AGENTS.md`；改 `AGENTS.md` 先读 Skill `agents-md`；写完跑 `check_md.py` | 不可提交 |
| 回复 | 第一句固定「好的, 主人」；飞书 @ 提问人；emoji 小标题；**不用 Markdown 表格** | 风格约定 |

主工作区还有 `main-worktree-guard` 扩展硬拦写入（gitignored 路径除外），以及 LaunchAgent `com.kiki.vkk-main-sync` 每 5 分钟自动把 main 快进到 `origin/main`。

## 2. 开发环境就绪状态（按设备，2026-12-31）

- **苏文广的 iMac Pro**：工具链 ✅ Flutter 3.38.5 / Dart 3.10.4 / Rust 1.100 / Node 24 / Python 3.9 / Java 21 / `pi` 1.12.0 / `gitee` CLI；`flutter pub get` 已执行（254 包），守卫测试 6 条全绿；proto 三端生成物（Dart 877 文件 / `rust_server_proto` 已编译 / Quasar 374 文件）与 `quasar/node_modules` 均已生成；SVIP 单测 8/8 绿
- **kkk 的 Mac Pro（本机）**：只有 node 26 / `pi` 1.12 / python3；flutter、dart、cargo、rustc、gitee 未装；未 `flutter pub get`，无 `quasar/node_modules`
- 各设备路径、代理、SSH 连通性差异见 [两台机器：公共信息与本机特有信息](../system/machines-and-env.md)

## 3. kk 相对 pi 的工具缺口与应对

| pi 专属能力 | kk 是否有 | 应对 |
|---|---|---|
| `/req` `/kb` `/test` 斜杠命令、`kb_need_create` / `kb_need_advance` / `kb_review_state` | 无 | 直接调用 `.pi/extensions/knowledge-flow/scripts/*.py` 与 `lib/review-cli.ts`（`node --experimental-strip-types`）；或按 `prompts/*.md` 手工执行并留痕 |
| `subagent({agent:"reviewer", context:"fresh"})` 独立评审 | 有通用 `subagent`（天然 fresh 上下文） | 用 subagent 做独立方案 / 代码评审，结论逐字记入 `02-设计-评审.md` / `05-代码评审.md` |
| MCP `codegraph` 调用链、`figma` / `desigma` 设计稿 | 无 | 用 `search_files` / `rg` 查调用链；设计稿需用户另行导出 |
| `feishu_ask` 选择卡、飞书 @ 提醒 | 无 | 在本对话用文字发选择题；飞书协作交回 pi |
| `main-worktree-guard` 写入拦截 | 无 | 自律：写入前 `git status`，只在 worktree 写 |

## 4. 干不动时的兜底

1. **先校准**：从「分析中 / 开发中」挑一个单端、改动面小的需求，按全套规则跑通一遍，再决定分工
2. **分工方案**：pi 负责需求流程与飞书协作（建单、门禁记录、归档），kk 负责代码、测试与文档落笔；或反过来
3. **硬护栏**：不问不编译；不写 main；门禁不是 `passed` 不写代码；卡住时停下给证据和 2～3 个选项，不硬编
4. **可回滚**：全部改动隔离在 worktree，main 始终干净；出错 `git worktree remove` 即可

## Related

- [KiKi 研发流程](vkk-rd-process.md) — 阶段流转与归档门禁
- [vkk_client_flutter（monorepo）](../entities/vkk-client-flutter.md) — 仓库结构
- [kk 能力清单](../system/kk-capabilities.md) — kk 自身工具盘点
