## 🧭 到期验证结果

本次共处理 **5** 条到期预言。

| 预言 | 判定 | 置信度 | 来源 | 判定方 | 依据 |
|---|---|---|---|---|---|
| 截至 30 天后，Cursor Marketplace 上被指带后门的 Claude Code VS Code 扩展已被下架，或 Anthropic/Cursor 已发布公开安全公告（安全公告页、官方博客或 GitHub Security Advisory 之一）。 | ⏭ 无法验证 | 0.65 | llm | 系统 | 到期窗口内仅检索到 2 条达标证据（门槛 3 条 / 强相关 0.3）；宽限期已过，标记 unverifiable |
| 截至 30 天后，至少一个“prompt-to-game”或“agent 全流程视频剪辑”类开源项目（VibeGame、WeVisCut 或同类）在 README 中提供可公开访问的在线 Demo 链接，且该链接在到期日仍可正常打开。 | ⏭ 无法验证 | 0.45 | llm | 系统 | 到期窗口内仅检索到 1 条达标证据（门槛 3 条 / 强相关 0.3）；宽限期已过，标记 unverifiable |
| 截至 30 天后，至少一个主流 agent 框架（LangChain、LlamaIndex、browser-use、CrewAI 之一）在官方文档或 release notes 中新增对 lightpanda-io/browser 或 WebAnything 这类“网页转 agent 环境”方案的集成或明确引用。 | ⏭ 无法验证 | 0.40 | llm | 系统 | 到期窗口内仅检索到 1 条达标证据（门槛 3 条 / 强相关 0.3）；宽限期已过，标记 unverifiable |
| 在 30 天窗口内，GitHub 上新创建的 browser-use / computer-use 类 agent 开源项目中出现 ≥3 个 star 达到 500 的仓库。 | ❌ 落空 | 0.70 | llm | 系统 | 判定标准要求在窗口内新创建（created:>2026-11-07）的 browser-use/computer-use 类 agent 仓库中，有 ≥3 个 star ≥500。检索到的证据仅有 3 条：it_86ae015325b831… |
| 到 30 天后，GitHub 上由大型组织官方账号发布、仓库名含 "skills" 且用于向 AI 编码智能体提供可插拔能力的仓库总数将达到 4 个或以上（基线为 anthropics/skills、google/skills、cloudflare/security-audit-skill 三个）。 | ❌ 落空 | 0.70 | llm | 系统 | 判定标准要求：由 star 总数 >1000 的大型组织官方账号发布、仓库名含 "skills"、README 明确描述为 agent/LLM 能力包的仓库总数 ≥4（基线为 anthropics/skills、google/skills、… |

---

_生成时间：2026-12-08T06:13:24.643324+00:00_
