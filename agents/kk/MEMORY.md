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

## 🤝 协作约定

- **记录类操作不要问，直接做**（2026-12-31 用户：「这个还要问我的吗？」）：归档、更新知识索引、写记忆、把已发生的事补进知识页这类可逆的内部整理，一律直接完成再简短告知；只需先确认的是对外发布（发 issue / 提 PR / 发消息）、删文件、改其他智能体目录
- **缺陷归属按测试轮次**（2026-12-31 用户纠正）：测试某需求时反馈的缺陷，即使触及的是已上线功能，也登记为该需求的 `bugs/B-NN.md`，不另建缺陷需求（我曾把 SVIP 测试轮次的 4 条公共问题另建 2 个需求，被要求撤回并改登记为 B-49~B-52）。`需求池/AGENTS.md` 里「归属需求已发生产须新建缺陷需求」仅适用于真正的线上问题，不适用于测试包反馈
- **我提的 PR 我自己合入 main**（2026-12-31 用户：「pr 你提了, 你要自己去合入到 main 的啊」）：推送后先 rebase 到最新 `origin/main`，跑 `mainline_precheck.py`，再 `gitee pr merge <n> --method merge`（需求分支不加 `--delete-branch`）；若被「未通过设置的审查」拦下（HTTP 405），先 `gitee pr review <n>` 与 `pulls/<n>/test -X POST` 再合；合完 fetch + ff 核验合并提交含 REQ_ID。不要再把合并留给用户

## 📁 项目

- 主项目：`vkk_client_flutter` monorepo，详见 [知识页](/Users/suwenguang/cow/agents/kk/knowledge/entities/vkk-client-flutter.md)
- **共享知识库 kiki**（2026-12-31）：实体目录 `~/cow/shared/kiki/knowledge/`，`kk/knowledge` 和 `kk-worker/knowledge` 都是指向它的软链接；CowAgent 根 `~/cow/knowledge/` 不在其中。放在 `~/cow/shared/` 而非 `agents/` 下，是为了避免与将来 id 为 kiki 的智能体 workspace 冲突。写知识页时路径仍写 `/Users/suwenguang/cow/agents/kk/knowledge/...`（经软链接穿透），kk-worker 实时可见，但它的向量索引需自行重建才能搜到
- 研发流程：KiKi 产品，需求在 `知识库/需求池` 按 规划中→分析中→开发中→测试中→待发布→已发生产 流转，归档时才落笔产品域/开发域/测试域，执行靠 `.pi/extensions/knowledge-flow` 与 `.pi/skills`；详见 [流程页](/Users/suwenguang/cow/agents/kk/knowledge/concepts/vkk-rd-process.md)
- 2026-12-31：拉取 main 快进 95 提交，版本 1.3.6+480 → +483，无依赖变更

## ⚙️ 环境（设备：iMac Pro, macOS）

- 已配置 API：仅 `OPENAI_API_BASE`；`image-generation` 技能因缺图片生成 Key 未就绪
- 知识库索引：`knowledge/index.md`；分类 system / entities / concepts
- 开发环境（2026-12-31 已就绪）：Flutter 3.38.5 / Rust 1.100 + nightly-2026-11-21 / Node 24 / `pi` 1.12.0 / `gitee` CLI；Flutter 已 `pub get`，proto 三端生成物（Dart 877 文件 / Rust `rust_server_proto` 已编译 / Quasar 374 文件）与 `quasar/node_modules` 均已生成；守卫测试与 SVIP 单测可跑绿
- 本机代理：`http://127.0.0.1:7890`（访问 GitHub / pub.dev / npm 时给命令加 `https_proxy`/`http_proxy`，例如 `generate.sh` 克隆 protobuf 仓库、`generate-grpc.sh` 下载插件）
- 坑：`doger_proto/dart/generate.sh` 第 7 步会改 `doger_dart_pb/pubspec.lock`（源改成 pub.dev、版本漂移），跑完要 `git checkout -- doger_proto/dart/doger_dart_pb/pubspec.lock`
- 在该仓库开发的硬约束（编译前先问、只在 worktree 写、需求ID 闸门、方案门禁 `passed` 才写代码）及 kk 的工具缺口，见 [开发约束页](/Users/suwenguang/cow/agents/kk/knowledge/concepts/vkk-dev-rules.md)

## 📌 待办 / 开放问题

- [ ] 与用户一起填写 AGENT.md（角色、性格、交流风格）
- [ ] 如需画图，提醒配置图片生成 API Key

---

