# MEMORY.md - 长期记忆

*这是你的长期记忆文件。记录重要的事件、决策、偏好、学到的教训。*

---

## 🧭 用户的工作上下文

- **众安项目群**：用户在众安负责灵眸（AI 质检）、AI 评测平台、SkillHub、语音Agent 等系统，工作区 `/Users/suwenguang/za/jy/`。流程总纲在 `jy-knowledge/协作流程.md`，agent 工作流真相在 `.pi/prompts/kb-*.md`。
- **已学习的流程与经验**（2026-12-31）：见 `knowledge/analysis/za-kb-dev-workflow.md`、`knowledge/analysis/za-dev-lessons.md`、`knowledge/concepts/agent-driven-kb-dev-pattern.md`。用户若提「众安流程 / kb 工作流 / 发车 / 九维评审 / 需求池」，直接读这些页面。
- **众安内网站点一律走代理 `127.0.0.1:7890`**（本机 iMac Pro；2026-12-31 用户确认「zhongan 的网站要走代理才能通」）：macOS 系统代理已指向它，所以**浏览器 / Python urllib 自动通**；但 **curl / Node / openssl / git / npm 不读系统代理，必须显式带**——curl 加 `-x http://127.0.0.1:7890`；Node / `.pi/skills` 的 tsx 脚本前缀 `NODE_USE_ENV_PROXY=1 https_proxy=http://127.0.0.1:7890 http_proxy=http://127.0.0.1:7890`（Node fetch 默认连代理环境变量都不认，`NODE_USE_ENV_PROXY=1` 是关键）；npm 加 `--proxy http://127.0.0.1:7890`；git 用同一对环境变量临时带、不改全局（git 全局只给 github 配了代理）。常用仓：`jy-knowledge`（master）、`jypi`（main）。
- **内网制品仓库**（构建依赖一律从这里拉）：maven `https://repo.zhonganinfo.com/repository/maven-public/` · pypi `https://repo.zhonganinfo.com/repository/pypi-group/simple` · npm `https://repo.zhonganinfo.com/repository/npm-group/`。
- **本机 shell 没有 `rg`**：搜代码用 `search_files` 工具或 `grep -rn --include=`。
- **登录态默认走 za 浏览器代登录**（2026-12-31 用户定，后续都用这个）：NSSO 账号 `wb_suwenguang001` + 密码 + 动态令牌登录 → 读 `ATLANTIS_SESSION_ID` → 注入 `~/.cache/kb-auth/auth-store.json`。**密码存 macOS 钥匙串**（service `kb-auth-nSSO`，account 同账号），TOTP 种子图 `~/.cache/kb-auth/totp-seed.png`；脚本 `.pi/scripts/za-login/{creds.sh,totp.py,inject.py}`，`bash .pi/scripts/za-login/creds.sh` 一步取齐密码+当前令牌，**不再向用户索要密码，回复中不得回显**；各平台 serviceName 对照与 SOP 见 `knowledge/analysis/za-kb-auth-login-state.md`。**pi 的 kb-auth MCP 与 Chrome 扩展「KB Auth Sync」已停用，不必启动或修复**（2026-12-31 用户决定「有你，就不用 pi 了」）。**登录态 / za 工具链改动不走项目需求池**（用户：「这个跟项目没啥关系」），docfirst spec 正本是上述知识页。

---

