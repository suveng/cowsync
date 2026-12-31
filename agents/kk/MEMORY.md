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

- 主项目：`vkk_client_flutter` monorepo，详见 [知识页](knowledge/entities/vkk-client-flutter.md)
- **共享知识库 kiki**（2026-12-31，iMac Pro 上的结构）：实体目录 `~/cow/shared/kiki/knowledge/`，`kk/knowledge` 和 `kk-worker/knowledge` 都是指向它的软链接；CowAgent 根 `~/cow/knowledge/` 不在其中。**本机（kkk 的 Mac Pro）没有 `~/cow/shared/` 结构，`kk/knowledge` 是普通目录**，`kk-worker/knowledge` 独立
- 研发流程：KiKi 产品，需求在 `知识库/需求池` 按 规划中→分析中→开发中→测试中→待发布→已发生产 流转，归档时才落笔产品域/开发域/测试域，执行靠 `.pi/extensions/knowledge-flow` 与 `.pi/skills`；详见 [流程页](knowledge/concepts/vkk-rd-process.md)
- 2026-12-31：拉取 main 快进 95 提交，版本 1.3.6+480 → +483，无依赖变更

## 🖥️ 两台机器（2026-12-31 用户告知）

- 用户有**两台机器：家里的 = kkk 的 Mac Pro（本机），公司的 = 苏文广的 iMac Pro**（2026-12-31 用户确认）；路径、代理、到生产服务器的连通性不同 → **公共信息与本机特有信息分开记，本机信息注明设备**，详见 [两台机器页](knowledge/system/machines-and-env.md)
- **家里的机器（本机）= kkk 的 Mac Pro**：用户 `kiki`，家目录 `/Users/kiki`，项目 `/Users/kiki/orca/projects/vkk_client_flutter`；只有 node 26 / pi 1.12，flutter/dart/cargo/gitee 未装；`~/.zshrc` 代理 `127.0.0.1:7890`（FlClash，实测未监听）；可**直连**生产 APP `43.156.166.236`（无需中转），APP 机上可 ssh 到 DB `10.10.1.2`
- **公司的机器 = 苏文广的 iMac Pro**：用户 `suwenguang`，家目录 `/Users/suwenguang`，项目 `/Users/suwenguang/orca/vkk_client_flutter`；开发环境已就绪（Flutter 3.38.5 / Rust 1.100 / Node 24 / pi 1.12 / gitee；pub get、proto 生成物、quasar/node_modules 均有）；代理 `127.0.0.1:7890`（命令加 `https_proxy`）；到生产连通性待核实

## ⚙️ 环境（公共）

- 已配置 API：仅 `OPENAI_API_BASE`；`image-generation` 技能因缺图片生成 Key 未就绪
- 知识库索引：`knowledge/index.md`；分类 system / entities / concepts
- 坑（与设备无关）：`doger_proto/dart/generate.sh` 第 7 步会改 `doger_dart_pb/pubspec.lock`（源改成 pub.dev、版本漂移），跑完要 `git checkout -- doger_proto/dart/doger_dart_pb/pubspec.lock`
- 在该仓库开发的硬约束（编译前先问、只在 worktree 写、需求ID 闸门、方案门禁 `passed` 才写代码）及 kk 的工具缺口，见 [开发约束页](knowledge/concepts/vkk-dev-rules.md)

## 📌 待办 / 开放问题

- [ ] 两台机器：补「公司的 iMac Pro」到生产的连通方式（直连/中转）与主机名
- [ ] 与用户一起填写 AGENT.md（角色、性格、交流风格）
- [ ] 如需画图，提醒配置图片生成 API Key

---

