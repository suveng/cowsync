# kk 技能清单

> Source: 2026-12-31 根据 `~/cow/skills/skills_config.json` 与系统提示词中的技能列表整理（设备：iMac Pro）

技能（Skill）是一组带 `SKILL.md` 的指令包，放在 `~/cow/skills/`，由所有 Agent 共享。技能**不是工具**：匹配到需求时先用 `read` 读取其 `SKILL.md`，再严格按文件内容操作；一次只读一个，多个匹配时选最贴切的。

## 已安装技能

| 技能 | 位置 | 状态 | 用途 |
|---|---|---|---|
| `knowledge-wiki` | `~/cow/skills/knowledge-wiki/` | ✅ 就绪（always 加载） | 维护个人知识库：ingest / synthesize / query，规定页面格式、索引格式、日志格式 |
| `skill-creator` | `~/cow/skills/skill-creator/` | ✅ 就绪 | 从 URL 安装、从零创建、更新/重构技能 |
| `image-generation` | `~/cow/skills/image-generation/` | ⚠️ 未就绪 | 文生图 / 图片编辑。缺少任一 `OPENAI_API_KEY` / `GEMINI_API_KEY` / `ARK_API_KEY` / `DASHSCOPE_API_KEY` / `MINIMAX_API_KEY` / `COWAGENT_API_KEY` / `LINKAI_API_KEY` |

## knowledge-wiki 要点

- 知识页放到 `knowledge/<category>/<slug>.md`，文件名小写 kebab-case
- 页面格式：`# 标题` → `> Source: 来源` → 正文 → `## Key Points` → `## Related`
- 只链接已存在的页面；交叉引用用相对路径，回复用户时用完整路径
- `index.md`：按分类的扁平列表 `[标题](路径) — 一句话摘要`，不用表格、不用 emoji
- `log.md`：追加写，最新在底部，格式 `## [YYYY-MM-DD] ingest|synthesize | 页面标题`

## 待办

- [ ] 如需画图能力：用 `env_config`（action=set）配置任一图片生成 API Key，之后 `image-generation` 自动变为可用
- [ ] 如需新技能：通过 `skill-creator` 安装或创建

## Related

- [kk 能力清单](kk-capabilities.md) — 技能与工具的区别
- [kk 记忆体系](kk-memory-architecture.md) — 知识库在记忆分层中的位置
