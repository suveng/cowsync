# 两台机器：公共信息与本机特有信息

> Source: 2026-12-31 用户告知「有两台机器，一台在公司、一台在家，路径 / 代理 / 到生产服务器的连通性可能不一样，要区分公共与本机特有」；本页为本机（kkk 的 Mac Pro）实测 + 另一台（苏文广的 iMac Pro）既有记录

用户有两台机器。**除本页外的知识页写公共内容**（产品、流程、代码规则、生产拓扑）；本页记录各机器不同的东西：路径、代理、SSH 连通性、工具链安装状态。写本机特有信息时一律注明设备。

## 设备一览

| 设备（运行时显示名） | 位置 | 主机名 | 用户 / 家目录 | 项目工作目录 | 系统 |
|---|---|---|---|---|---|
| kkk 的 Mac Pro（本机） | 家 | kkkdeMac-Pro.local | kiki / /Users/kiki | /Users/kiki/orca/projects/vkk_client_flutter | macOS 26.7.5，Mac Pro (MacPro7,1)，32GB |
| 苏文广的 iMac Pro | 公司 | 待补 | suwenguang / /Users/suwenguang | /Users/suwenguang/orca/vkk_client_flutter（旧克隆 /Users/suwenguang/doger/vkk_client_flutter 已不用） | iMac Pro，macOS |

- **家里的机器 = kkk 的 Mac Pro（本机）**；**公司的机器 = 苏文广的 iMac Pro**（2026-12-31 用户确认）
- 观察：本机的 `~/cow` 含另一台 2026-12-31 整理的全部记忆与知识页（同一套内容）

## 家里的机器：kkk 的 Mac Pro（本机，2026-12-31 实测）

- **路径**：`~/cow` = `/Users/kiki/cow`；项目 = `/Users/kiki/orca/projects/vkk_client_flutter`
- **知识库结构**：`~/cow/agents/kk/knowledge` 是**普通目录**（本机没有 `~/cow/shared/` 的共享软链接结构；`kk-worker/knowledge` 是独立目录，只有 index.md）
- **工具链**：有 node v26.15.1 / npm / pi 1.12.0 / python3；**未装 flutter / dart / cargo / rustc / gitee / bun**
- **构建产物**：vkk_client_flutter 未 `flutter pub get`；`quasar/node_modules` 不存在
- **代理**：`~/.zshrc` 有 `HTTP_PROXY`/`HTTPS_PROXY`/`ALL_PROXY=http://127.0.0.1:7890`（FlClash）与 NO_PROXY；实测 7890 端口当前没监听（代理软件未开）
- **到生产机器的连通性**：可**直连**生产 APP 机 `ubuntu@43.156.166.236`（kiki-sg-app），无需中转；可直连香港 `ubuntu@124.156.165.230`；在 APP 机上可免密 `ssh ubuntu@10.10.1.2` 到 DB 机（kiki-sg-db，内网）
- 2026-12-31 生产巡检结果见当日每日记忆

## 公司的机器：苏文广的 iMac Pro（截至 2026-12-31 的记录）

- **路径**：`~/cow` = `/Users/suwenguang/cow`；项目 = `/Users/suwenguang/orca/vkk_client_flutter`
- **知识库结构**：`kk/knowledge`、`kk-worker/knowledge` 软链到 `~/cow/shared/kiki/knowledge/`（共享知识库 kiki）
- **工具链（2026-12-31 已就绪）**：Flutter 3.38.5 / Dart 3.10.4 / Rust 1.100 + nightly-2026-11-21 / Node 24 / Python 3.9 / Java 21 / pi 1.12.0 / gitee CLI；`flutter pub get`、proto 三端生成物（Dart 877 文件 / `rust_server_proto` 已编译 / Quasar 374 文件）、`quasar/node_modules` 均已生成；守卫测试与 SVIP 单测可跑绿
- **代理**：`http://127.0.0.1:7890`（访问 GitHub / pub.dev / npm 时给命令加 `https_proxy`/`http_proxy`，如 `generate.sh`、`generate-grpc.sh`）
- **到生产的连通性**：待核实（未在该机实测过 SSH；部署脚本设计是 `DEPLOY_RELAY_TARGET` 经香港中转，见各端 `deploy.local.env`）

## 使用约定

- 引用路径、代理、SSH 连接方式前，先确认当前是哪台设备（运行时块「设备=…」或 `hostname`），按上面对号入座
- 新发现的本机特有信息 → 补到对应设备小节，不写进公共页
- 公共知识见 [vkk_client_flutter（monorepo）](../entities/vkk-client-flutter.md)、[KiKi 研发流程](../concepts/vkk-rd-process.md)

## Related

- [kk 记忆体系](kk-memory-architecture.md) — 公共 vs 本机信息的写入规则
- [在 vkk_client_flutter 做开发：硬约束与 kk 的应对](../concepts/vkk-dev-rules.md) — 开发环境就绪状态（按设备）
- [vkk_client_flutter（monorepo）](../entities/vkk-client-flutter.md) — 仓库与本地路径
