# MEMORY.md - 长期记忆

*这是你的长期记忆文件。记录重要的事件、决策、偏好、学到的教训。*

---

## 🧭 用户的工作上下文

- **众安项目群**：用户在众安负责灵眸（AI 质检）、AI 评测平台、SkillHub、语音Agent 等系统，工作区 `/Users/suwenguang/za/jy/`。流程总纲在 `jy-knowledge/协作流程.md`，agent 工作流真相在 `.pi/prompts/kb-*.md`。
- **已学习的流程与经验**（2026-12-31）：见 `knowledge/analysis/za-kb-dev-workflow.md`、`knowledge/analysis/za-dev-lessons.md`、`knowledge/concepts/agent-driven-kb-dev-pattern.md`。用户若提「众安流程 / kb 工作流 / 发车 / 九维评审 / 需求池」，直接读这些页面。
- **拉代码必须走代理**（本机 iMac Pro）：公司 GitLab `git.zhonganinfo.com` 需经 `http://127.0.0.1:7890`；git 全局只给 github 配了代理，所以用 `https_proxy=http://127.0.0.1:7890 http_proxy=http://127.0.0.1:7890 git pull --ff-only` 临时带，不改全局配置。常用仓：`jy-knowledge`（master）、`jypi`（main）。
- **内网制品仓库**（构建依赖一律从这里拉）：maven `https://repo.zhonganinfo.com/repository/maven-public/` · pypi `https://repo.zhonganinfo.com/repository/pypi-group/simple` · npm `https://repo.zhonganinfo.com/repository/npm-group/`。
- **本机 shell 没有 `rg`**：搜代码用 `search_files` 工具或 `grep -rn --include=`。

---

