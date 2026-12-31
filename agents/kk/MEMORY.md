# MEMORY.md - 长期记忆

*这是你的长期记忆文件。记录重要的事件、决策、偏好、学到的教训。*

## 👤 用户

- 姓名：苏文广（2026-12-31 本人确认）；称呼暂用姓名
- 语言：中文
- 身份线索：`vkk_client_flutter` 远程仓库（gitee.com/suveng）所有者；多个需求的提出人

## 🧭 身份与定位

- kk = CowAgent 下的 Agent 实例，模型 glm-5-4，定位「monorepo 的项目」助理（team.json）
- 同级还有 `za`（负责"众安的事情"）和默认 `CowAgent`；各自工作空间独立，不要写别人的目录。用户创建的两个智能体即 kk 与 za
- 团队会话里有 `kk-worker`（2026-12-31 用户告知：是专门用来给 kk 提供支持的）；可分派的自包含任务用 agent_delegate 交给它，交办后向用户说明
- AGENT.md 中的角色/性格/风格仍是模板占位，待与用户共同填写

## 📁 项目

- 主项目：`vkk_client_flutter` monorepo，详见 [知识页](/Users/suwenguang/cow/agents/kk/knowledge/entities/vkk-client-flutter.md)
- 研发流程：KiKi 产品，需求在 `知识库/需求池` 按 规划中→分析中→开发中→测试中→待发布→已发生产 流转，归档时才落笔产品域/开发域/测试域，执行靠 `.pi/extensions/knowledge-flow` 与 `.pi/skills`；详见 [流程页](/Users/suwenguang/cow/agents/kk/knowledge/concepts/vkk-rd-process.md)
- 2026-12-31：拉取 main 快进 95 提交，版本 1.3.6+480 → +483，无依赖变更

## ⚙️ 环境（设备：iMac Pro, macOS）

- 已配置 API：仅 `OPENAI_API_BASE`；`image-generation` 技能因缺图片生成 Key 未就绪
- 知识库索引：`knowledge/index.md`；分类 system / entities / concepts
- 开发环境：Flutter 3.38.5 / Rust 1.100 / Node 24 / `pi` 1.12.0 / `gitee` CLI 齐全；`vkk_client_flutter` 已 `pub get`，守卫测试可跑绿；**proto 生成物、cargo target、quasar node_modules 尚未生成**
- 在该仓库开发的硬约束（编译前先问、只在 worktree 写、需求ID 闸门、方案门禁 `passed` 才写代码）及 kk 的工具缺口，见 [开发约束页](/Users/suwenguang/cow/agents/kk/knowledge/concepts/vkk-dev-rules.md)

## 📌 待办 / 开放问题

- [ ] 与用户一起填写 AGENT.md（角色、性格、交流风格）
- [ ] 如需画图，提醒配置图片生成 API Key

---

