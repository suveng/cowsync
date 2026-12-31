# Knowledge Index

**查询方式**：用 `read` 读取知识页面，或用 `memory_search` 检索（知识已纳入向量索引）。

## Entities（项目 / 组织）
- [众安项目群（灵眸 / AI 评测平台 / SkillHub / 语音Agent）](entities/zhong-an-projects.md) — 工作区 `/Users/suwenguang/za/jy` 四条系统线、代码仓、jy-knowledge 三域知识库与 .pi 工作空间布局

## Analysis（流程 / 方案）
- [众安研发流程（KB 工作流）](analysis/za-kb-dev-workflow.md) — 目录即状态的需求七态、D1–D5 门禁、角色流水线、九维代码评审、版本化发车、分支与提交规范、产物文件实际形态
- [众安研发经验与踩坑教训](analysis/za-dev-lessons.md) — 压缩摘要幻觉、Nacos/merge 发布门禁、mvn 挂死跑法、shipx/绿洲/lingxi 平台注意事项、该问与不该问用户的事、流程演化时间线
- [众安 kb-auth 登录态机制](analysis/za-kb-auth-login-state.md) — **默认路径：za 浏览器代登录 SOP**（账号+密码(钥匙串)+TOTP → 注入 auth-store.json，脚本 `.pi/scripts/za-login/`；扩展 / MCP 已停用，降为历史链路）；auth-store.json 格式、各平台 serviceName 对照、auth_get 取用、踩坑

## Concepts（方法论）
- [目录即状态的 Agent 驱动开发模式](concepts/agent-driven-kb-dev-pattern.md) — 从众安 KB 工作流抽象的七个可复用设计：目录即状态、单一真源脚本派生、PM 做门禁子 agent 做执行、一写者一目录、固定视角评审
