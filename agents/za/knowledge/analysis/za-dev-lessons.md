# 众安研发经验与踩坑教训

> Source: 2026-12-31 学习 `jy-knowledge/协作流程.md`（用户裁决固化条目）、`.pi/memory/daily/2026-11-25~27.md`、`.pi/APPEND_SYSTEM.md`、`.pi/skills/knowledge-workflow/references/*`

## 1. 最高频事故：压缩摘要幻觉（2026-11-27 一天三连）

**现象**：长会话压缩后的摘要声称「已 commit 0575644」「建单 4350268/4350270 成功」「T9/4-评审/发布已执行」，磁盘核实全部未发生；建单 ID 实际属于别的已关闭需求。

**防线**：
- 跨压缩续作前必须 `ls` / `read` / `git log` 核实磁盘真相，摘要只当线索。
- 任何操作 ID（发布单、MR、任务号）必须 `shipx_get` 等亲验，禁凭摘要断言。
- 回填后及时 commit knowledge（`/kb-commit` 或 `git-sync.sh`），未 commit 的跨轮回填事故中无法从 git 恢复。

## 2. 配置与发布门禁（血泪固化为硬规则）

| 日期 | 事故 | 固化规则 |
|---|---|---|
| 12-09 | 改 Nacos 时把 `checkPermissionFlag` 的缩进弄丢仍发布，致瞬时异常 | 改 Nacos 必须先 `checkContentValid` 预校验，**返回 false 严禁发布**；发布后回读比对 md5 / 逐行一致；字符串替换改 YAML 须核缩进 |
| 12-09 | merge master 后只 `kubecloud restart`，发布单无法流转 | `restart` 只是同构建重启进程、不部署新代码；**merge 后必须 shipx redeploy 新构建产物**，version 变 → Deployment spec 变 → 真滚动 |
| 11-25 | 测试单 4350244 晋级生产后特性域销毁（kube 404），基线 test 跑的是非本分支 | 晋级后重新核对基线来源，必要时新建测试单（实际新建 4352494） |
| 12-10 | 发布分支落后 master 导致发车后不一致 | 发车前逐仓 `git rev-list --count origin/release/<版本>..origin/master` 必须 = 0；>0 走 master→功能分支→版本分支，**禁止直接 master→版本分支** |
| 11-26 | 脚本沙箱 `ScriptRuntimeWarmer` 仅启动时建池 | Nacos 改配置不热建池，**必须 redeploy** |

**一次指令 = 一次授权**：push + 多单 redeploy 等组合操作逐批确认，不捆绑执行。

## 3. 构建与测试

- za-ark-ce 整体 `mvn test` 会挂死在 `DataReceiveTest`（需真实 ES/MQ/OSS，0% CPU 挂起）。正确跑法：`mvn -o test -Dtest='!DataReceiveTest' -Dsurefire.failIfNoSpecifiedTests=false`。仓内有 11 条基线既有失败（git stash 对比证实非回归），判定口径是「**不新增失败**」而非「全绿」。
- 基线既有缺陷不顺手改，另立 `/kb-issue`；禁改基线代码（如 `QualityTaskServiceImpl:435-437`）。
- 验收用的策略 832 是生产策略，TST 无数据，须走生产接口验证。
- `ce_create_candidate_version` 配额 30 次/小时，压测改用共享 versionId 缓存。
- 脚本沙箱回退态 P07 的 python `os.system('id')` 以 root 真执行（fallback 无 SecurityManager、python 无 SecureAST）；pool-size=3 是瓶颈，c8/c16 全 TIMEOUT。

## 4. 众安内部平台注意事项

- **shipx**：`shipx_create.ts --payload`，payload 取 `apps_new --project-id 1276003` 的 production（ce app_id 10856024 / model 11411002），`content.items=["app"]`；等部署只用 `shipx_poll.ts`（`shipx_pipeline_status.ts` 单跑挂起 >120s）；`shipx_client.ts` 的 `dispatcher.close` 在不同 undici 版本缺失，曾掩盖所有脚本的真实请求结果，已加防御；看日志 `shipx_kube_log --grep`。
- **绿洲（oasis）**：只支持 SELECT，`SHOW INDEX` / `information_schema` 被拦，索引存在性需 DBA；生产库 `aigc_ce` dbId=18875（`getDbList` 兜底，`searchDbList` 404）；测试库 `ark_ce` dbId 18473；库名或 dbId 错会被拒。
- **Nacos / sky-config**：bare `za-ark-ce.yaml` 直接追加；含 `qrIndexMap`（租户→索引）、`departmentMapping`（仅投诉分析用）；MCP 只允许 tst/pre，prd/pub 硬禁止。
- **lingxi / codez**：「prd 禁写」是自研守卫（`lingxi_client.ts:599/626`）非平台限制；请求必带 `NODE_USE_ENV_PROXY=1`；生产工作区上传须用户明确授权。
- **AIGC 门户**：`GET /openapi/bot/list-with-authorization?username=<sso>`，botNo=租户号，无 deptName。
- **网络**：特性容器直连 `/api/v1` 无 `/ce` 前缀；内网 HTTP 必走代理 `127.0.0.1:7890`。
- **业务口径**：申诉只展示状态不参与最终结论（issue-24）；申诉不改 isHit，须对齐 `serviceInfo.scriptVerdicts` 商机维度结论；sessionMap type 1 正常 / 2 回访 / 5 流程质检；租户映射 = `strategy_config.tenant_no` + `strategy_rule_relation` + Nacos `qrIndexMap`。

## 5. 工具与编辑纪律

- **前端单测环境（本机 iMac Pro，2026-12-31 搭好）**：主工作区 `za-dm-ai-scale-frontend` 用 **npm**（`package-lock.json`，不是 yarn），安装必须带代理 `https_proxy=http://127.0.0.1:7890 http_proxy=http://127.0.0.1:7890 npm install --registry=https://repo.zhonganinfo.com/repository/npm-group/`。两个坑：① `package-lock.json` 与 `package.json` 不同步（缺 `@vue-js-cron/*` 等 4 包），`npm ci` 拒装，用 `npm install`；② `element-plus` 依赖的是 alias 包 `npm:@sxzz/popperjs-es`，npm 不解析嵌套 alias 会装成正牌 `@popperjs/core`（无 `placements` 导出）→ 67 个 spec 文件加载失败，需在 `package.json` 显式 `"@popperjs/core": "npm:@sxzz/popperjs-es@^2.11.8"`（已提交主工作区 master `1132089`，未推）。worktree 用软链共享主工作区 `node_modules`。基线：`vue-tsc --build` 过；`vitest run` 626 条，**5 条既有失败**（TeamCreateModal×2 / linkEvalSet 弹窗文案 / registry / sampleDetailTabs），验收口径是「失败列表与这 5 条一致」。
- **vitest 写法坑**：`vi.mock` 工厂里的 `vi.fn()` 调用计数跨用例累积，`restoreAllMocks` 不清，要在 `beforeEach` 里 `mockReset`；`ElMessage` 文案挂在全局 `document.body` 上累积，断言用 `vi.spyOn(ElMessage, 'success')` 而不是 `textContent`。
- **后端单测环境（本机 iMac Pro，2026-12-31 搭好）**：Python 3.9 venv 在 `/tmp/ztesettings/.venv-kbtest`，settings 在 `/tmp/ztesettings/tst_settings.py`（stub 掉 nacos/Redis，sqlite 内存库）；`/tmp` 重启会清，备份和重建步骤见 `za/jy/output/backend-test-env.md`。跑法：`PYTHONDONTWRITEBYTECODE=1 TASK_SCHEDULER_USE_REDIS=false PYTHONPATH=/tmp/ztesettings /tmp/ztesettings/.venv-kbtest/bin/python manage.py test --settings=tst_settings ai_scale.eval.tests -v 1`，基线 722 条全过。**pip 走内网源必须带代理** `https_proxy=http://127.0.0.1:7890`。前端环境见上一条。
- **`edit` 的 oldText 必须取整行（从 Read 结果复制完整一行），禁只取行首片段做匹配**——2026-12-31 只取 `- [x] **OQ-16 ... → ` 作 oldText，把整行替换成了半句话；修复要靠 `git show HEAD:<file>` 取原文。长文件优先用 Python 按行号/正则精确替换并 assert 匹配次数。

- **`worktree-setup.sh` 在本地没有该分支时会直接从本地 master `-b` 新建**，不会自动挂到已存在的 `origin/<分支>`（脚本注释说「远端已存在改为协作挂载」，实测 2026-12-31 没有）。建完必核 `git rev-list --count HEAD..origin/<分支>`，落后就用 `git merge --ff-only origin/<分支>` 快进（ahead=0 时无损），再 `git branch --set-upstream-to` 关联上游。本机 worktree 基址 `/Users/suwenguang/za/worktree/<需求名>/`，要在第四参数显式传入，否则脚本会推断出别的路径并 exit 9 要确认。

- `edit` 的 oldText 必须先 Read 取**实际当前值**，禁拿用户期望值构造（ADR-161）；不可见字符（EM DASH U+2014 vs hyphen）先 `rg -n` / `hexdump -C` 核对。
- ≥300 行或 ≥20KB 文件只能 `edit`，禁 `write` 整覆盖（ADR-180）。
- 找文件用 `fsearch`（`in:` 必须绝对路径）或 `rg --files`，不用 `find`；搜内容用 `rg`，禁 BSD `grep -r`。
- macOS 无 `timeout`，用 bash 工具的 timeout 参数；首行 `env: ...: No such file` = 命令未执行，修命令重跑。
- 等待 ≥30s 一律后台跑，起完只确认一次，**先回用户一句**再结束本轮；禁 `sleep` 凑时长、禁连续轮询（单轮 >3 次视为卡死）。
- 登录态走 MCP `kb-auth auth_get`，禁止向用户索要 Cookie 明文。
- AI / LLM 结果必须取 `structured_output`，禁自由文本解析。
- pi 模型配置必须 `defaultProvider=router` + `defaultModel=auto`，写错会**静默回落到别的模型**；从 worktree cwd 派 `kb-*` 需软链到 `~/.pi/agent/agents/`。
- 子 agent 长时间 bash ≠ 卡死（曾误判 `sleep 280` 等后台压测为卡死）；可 kill 挂起的 surefire fork 让子 agent 返回。

## 6. 什么该问用户、什么不该问

**必须用户拍板**：容量变更（如 pool-size 3→8）、安全处置（沙箱 RCE GAP）、生产写操作与生产资产包上传、生产取数通道、业务口径取舍、需求状态迁移（人工卡点）、发车。

**不该问、直接做**：常规核实（ls/read/git log/shipx_get）、同仓串行派发、教训注入后续任务书。

**失败即停止并报告，禁跳步续推**；派发子 agent 失败须经用户同意才回退顺序人格。

## 7. 流程本身的演化（规范会被用户裁决改写）

| 日期 | 裁决 |
|---|---|
| 12-07 | 产出物改**单文件**（`1-提案.md` / `2-设计.md`），propose/design/plan/testplan/testcases 目录模板废弃 |
| 12-07 | `knowledge/流程改进/` 目录整体 git rm（86 文件），**ADR 不再重建**；残留 `ADR-NNN` 是历史标记不得据此回查 |
| 12-09 | 开发后代码评审门禁固化：每次 dev 完必派九维评审 |
| 12-09 | 版本化发布固化：攒批发车、用户手动发车 |
| 12-10 | master 同步检查成为发车硬门禁 |
| 12-11 | 文档正文写系统全名「AI 评测平台」，AE 只用于功能号 |
| 12-22 | 需求池引入「已废弃留档」态 |

**已知规范漂移**：`change-status.md` 仍写 design 目录形态，与 `协作流程.md` 单文件裁决冲突，**以 `协作流程.md` 和 SKILL.md 原则 30 为准**。

## Related

- [众安研发流程（KB 工作流）](za-kb-dev-workflow.md) — 这些教训固化为哪些门禁
- [目录即状态的 Agent 驱动开发模式](../concepts/agent-driven-kb-dev-pattern.md) — 通用抽象
- [众安项目群](../entities/zhong-an-projects.md) — 项目背景
