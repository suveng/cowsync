# 众安项目群（灵眸 / AI 评测平台 / SkillHub / 语音Agent）

> Source: 2026-12-31 学习 `/Users/suwenguang/za/jy/jy-knowledge/README.md`、`协作流程.md`、`.pi/APPEND_SYSTEM.md`、`.pi/SYSTEM.md` 及三路子 agent 调研

## 是什么

用户在众安负责的一组 AI 系统，统一放在工作区 `/Users/suwenguang/za/jy/`。业务源码仓与知识库并列，**改码一律走需求 worktree，主工作区对业务仓只读**。

| 系统线 | 定位 | 代码仓 | 功能号 |
|---|---|---|---|
| 灵眸 | AI 质检平台（会话文本 + 语音 + 销售过程视频） | `za-ark-ce`（接入+管理）· `za-ark-ce-model`（质检引擎）· `za-aigc-reg-tech`（合规视频）· `za-ark-ce-static`（React 17 + Magi）· `za-aigc-reg-tech-compliance`（React 19 + Vite） | QC-01..13 · CT-01..05 |
| AI 评测平台（AE） | 数据集/用例集/技能/任务执行/结果比对/AI 大盘，页面标题 `AiEval` | `za-dm-ai-scale-backend`（Django）· `za-dm-ai-scale-frontend`（Vue 3） | AE-01..08 |
| SkillHub | 灵犀助手业务技能的发布规范与台账，无可部署应用 | 源码在个人仓 `suwenguang/lingxi-skills` | — |
| 语音Agent | AI 外呼/接听电话 | `fin-za-ivr-nlu`（3 应用）· `fin-ivr-camel` · `fin-mars` | 暂未编号 |

另有 `dsh-plugin-*` 系列（pi/harness 插件）和 `tools/`，属于工具链而非业务系统。

## 工作区布局

```
/Users/suwenguang/za/jy/
├── jy-knowledge/        三域知识库（业务域/开发域/测试域 + 设计域 + 需求池 + 版本），670 篇 md
│   ├── README.md        入口：系统线、三域分工、写作约定
│   ├── 功能索引.md       唯一主表，一行一功能，三列直达三域
│   ├── 协作流程.md       角色流水线与门禁的「宪法」，所有用户裁决固化于此
│   └── 需求池/<状态>/    目录即状态
└── .pi/                 pi 编码代理框架的工作空间（独立 git 仓）
    ├── SYSTEM.md / APPEND_SYSTEM.md   总纲：角色、改码门禁、工具纪律
    ├── prompts/kb-*.md  37 个 /kb-* 命令的真相定义
    ├── agents/kb-*.md   6 个子 agent 角色
    ├── skills/          knowledge-workflow（核心）+ 众安内部平台技能（shipx/sky-config/teamx/oasis…）
    └── memory/          pi agent 的长期与每日记忆
```

## 关键入口

- 流程总纲：[众安研发流程（KB 工作流）](../analysis/za-kb-dev-workflow.md)
- 踩坑与经验：[众安研发经验与踩坑教训](../analysis/za-dev-lessons.md)
- 可复用方法论：[目录即状态的 Agent 驱动开发模式](../concepts/agent-driven-kb-dev-pattern.md)

## 事实备忘

- 文档里「评测」二字两义：灵眸里是脚本规则的一个评测页签；AE 是一整套独立平台。写文档一律用系统全名，`AE` 只用于功能号和文件名（2026-12-11 用户裁定）。
- 表名只能写实测存在过的：ce 51 张 / model 47 张 / reg-tech 9 张。
- 已发布需求 11 个、测试中 1 个、已废弃 2 个（截至 2026-12-22）；最近版本 `R20261210`（item23/49/50/28/48/60 等合并发车）。
- 当前在途：灵眸会话 ES 索引拆分与滚动迁移（2026-11-17 进测试中）。

## Related

- [众安研发流程（KB 工作流）](../analysis/za-kb-dev-workflow.md) — 这个项目群怎么从需求走到上线
- [众安研发经验与踩坑教训](../analysis/za-dev-lessons.md) — 这个项目群踩过的坑
- [目录即状态的 Agent 驱动开发模式](../concepts/agent-driven-kb-dev-pattern.md) — 这套体系背后的通用设计思路
