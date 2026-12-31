# vkk_client_flutter（monorepo）

> Source: 2026-12-31 `git status` / `git remote` / 目录结构与 `agents/team.json`（设备：iMac Pro）

kk 当前绑定的主项目。team.json 对 kk 的描述即「monorepo 的项目」。

## 基本信息

- **本地路径（按设备）**：kkk 的 Mac Pro → `/Users/kiki/orca/projects/vkk_client_flutter`；苏文广的 iMac Pro → `/Users/suwenguang/orca/vkk_client_flutter`（旧克隆 `/Users/suwenguang/doger/vkk_client_flutter` 已不用）
- **远程**：`https://gitee.com/suveng/vkk_client_flutter`（origin）
- **主分支**：`main`，通过 Pull Request 合并（分支命名如 `dev/r20261226-svip`、`build/flutter-profile-20261231-0228`）
- **提交规范**：`type(scope): 描述`，常见 type：feat / fix / docs / test / chore；scope 如 svip、game、活动、需求、flutter、任务池

## 目录结构

| 目录 | 内容 |
|---|---|
| `vkk_client_flutter/` | Flutter 客户端本体（`pubspec.yaml` 版本 `1.3.6+483`，SDK ^3.10.1）；页面在 `lib/pages/<模块>/{page,vm,widget}` |
| `rust_server/` | Rust 服务端 |
| `quasar/` | 管理后台（Quasar） |
| `quasar_h5/` | H5 页面 |
| `doger_proto/` | Protobuf 协议定义 |
| `知识库/` | 产品需求/设计/测试知识库：`00-导航.md`、`AGENTS.md`、`模块注册表.json`，子目录 产品域 / 开发域 / 测试域 / 设计域 / 需求池 |
| `scripts/` | 脚本 |

## 近期动态（2026-12-31 拉取）

- 快进 95 个提交，615 文件变更；主要围绕 SVIP（匿名公聊、中心快照、进度卡）、活动模板、减法战场
- `pubspec.yaml` 仅版本号变更（+480 → +483），无需 `flutter pub get`

## Related

- [KiKi 研发流程](../concepts/vkk-rd-process.md) — 需求如何在 `知识库/需求池` 中流转、归档门禁与 .pi 工具链
- [kk 能力清单](../system/kk-capabilities.md) — 拉代码、看 diff 所用工具
- [两台机器：公共信息与本机特有信息](../system/machines-and-env.md) — 各设备的本地路径、代理与生产连通性
