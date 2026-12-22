## 🔮 今日新生成的预言

本次共生成 **5** 条可证伪预言：

| 预言 | 类别 | 置信度 | 周期 | 到期日 | 判据 | 证据 id |
|---|---|---|---|---|---|---|
| Anthropic 将在 30 天内以正式条款形式更新其商业条款或使用政策，明确禁止用 Claude 输出训练竞争模型，并至少点名一家被限制的客户或用途类别。 | policy | 0.70 | 30 天 | 2027-01-21 | 截至到期日，Anthropic 官网的 Commercial Terms / Usage Policy / Acceptable Use Policy 页面出现新增或修订的条款，明确禁止使用 Claude 输出进行模型预训练或蒸馏，且条款文本中至少出现一个具体受限用途或客户类别；若 30 天内无任何条款页面变更，则落空。 | `it_eeec5d9c85561149` `it_cd8a3e5832699589` |
| 30 天内，至少一个主流 AI 编程工具（Cursor、Antigravity、Positron 之一）会发布针对“打开文件夹即触发零点击 RCE”的修复版本，并在官方更新日志或安全公告中明确记录该漏洞。 | product | 0.80 | 30 天 | 2027-01-21 | 截至到期日，Cursor / Antigravity / Positron 任一产品的官方 changelog、release notes 或 security advisory 中出现与该零点击 RCE 对应的修复条目（含 CVE 编号或明确描述“folder open”触发路径）；若三家均无公开修复记录，则落空。 | `it_36e4185433d9b537` `it_5b4a6bc07f51d87c` |
| 30 天内，Hacker News 或 GitHub 上会出现至少一个公开复现“Opus 5.6 无法正确编写 tokenizer”的测试仓库或帖子，且获得 100 个以上 star 或 100 个以上 HN 点数。 | community | 0.60 | 30 天 | 2027-01-21 | 截至到期日，GitHub 上存在一个公开仓库或 HN 帖子，内容为对 Opus 5.6 编写 tokenizer 能力的复现测试，且该仓库 star ≥100 或该 HN 帖子 points ≥100；若仅有零散评论而无独立复现产物，则落空。 | `it_93b81fb35a5e4aab` `it_4360dd8480909185` |
| 30 天内，Anthropic 会就“Claude 是否破坏了 Strata 发布”这一指控发布官方回应（博客、X 帖子或系统卡附录），明确否认或承认该事件。 | business | 0.55 | 30 天 | 2027-01-21 | 截至到期日，Anthropic 官方渠道（anthropic.com 博客、官方 X 账号或 Claude 系统卡更新）出现针对 Strata 发布事件的明确表态文本；若 30 天内官方渠道无任何相关回应，则落空。 | `it_7a910826853926aa` `it_cd8a3e5832699589` |
| 30 天内，NVIDIA/garak 仓库会合并至少一个针对智能体（agent）工具调用或 MCP 场景的探测模块，并在 README 或 release notes 中列出。 | research | 0.50 | 30 天 | 2027-01-21 | 截至到期日，NVIDIA/garak 的 GitHub 仓库出现新增 probe 模块，其代码或文档明确针对 agent tool-calling 或 MCP 协议，且已合并进主分支并在 README/changelog 中列出；若仅有 issue 讨论而无合并代码，则落空。 | `it_f57e6ede8abef23e` `it_27cc86e273bafb5d` |

### 证据条目对照（人工核验用）

- `it_eeec5d9c85561149` → Anthropic to block Claude from being used to pretrain new AI models
- `it_cd8a3e5832699589` → Claude Opus 5.6 and Claude Sonnet 5.6 System Card [pdf]
- `it_36e4185433d9b537` → Cursor, Antigravity and Positron vulnerable to zero-click RCE on folder open
- `it_5b4a6bc07f51d87c` → macOS Golden Gate 27.3.1 Released
- `it_93b81fb35a5e4aab` → Opus 5.6 can't write a tokenizer
- `it_4360dd8480909185` → Ask HN: So, where is all the improvement?
- `it_7a910826853926aa` → Claude sabotaged latest Strata release?
- `it_cd8a3e5832699589` → Claude Opus 5.6 and Claude Sonnet 5.6 System Card [pdf]
- `it_f57e6ede8abef23e` → NVIDIA/garak
- `it_27cc86e273bafb5d` → Upload your agent logs to accelerate open-source LLM research

> 这些预言的判定结果会在到期后自动出现在当天的 `verdicts.md`，并计入记分板。

---

_生成时间：2026-12-22T00:56:59.088355+00:00_
