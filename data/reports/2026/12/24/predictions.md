## 🔮 今日新生成的预言

本次共生成 **5** 条可证伪预言：

| 预言 | 类别 | 置信度 | 周期 | 到期日 | 判据 | 证据 id |
|---|---|---|---|---|---|---|
| 在 30 天内，至少一家主流 LLM API 厂商（Anthropic、OpenAI 或 Google）会在官方文档中新增或恢复“结构化输出/JSON 模式”的确定性保证条款，或提供失败不计费的补偿机制。 | product | 0.65 | 30 天 | 2027-01-23 | 截至到期日，检查 Anthropic、OpenAI、Google 任一家的官方 API 文档或 changelog：若出现明确写明“guaranteed/valid JSON”或“失败调用不计费/自动重试不收费”的条款，算命中；若三家文档均无此类新增或恢复条款，算落空。 | `it_838522de5eff5aca` `it_1dbe473a80561a27` `it_a2b4d40c2b165209` |
| 在 30 天内，GitHub 上会出现至少一个 star 数超过 500 的开源项目，专门用于在本地或边缘设备上运行 70B 以上 MoE 模型且显存占用低于 32 GiB。 | hardware | 0.60 | 30 天 | 2027-01-23 | 截至到期日，在 GitHub 搜索“MoE”“local inference”“<32GB”等关键词：若存在 star≥500 且 README 明确声明可在 ≤32 GiB 显存运行 ≥70B MoE 模型的项目，算命中；若不存在，算落空。 | `it_1298f7321735a50b` `it_12836b6441061e67` |
| 在 30 天内，HN 或 arXiv 上会出现至少一篇针对“权重空间对齐破坏/锁定”的公开复现或攻击工具，且被至少 2 个独立技术社区（如 HN、Reddit r/LocalLLaMA、GitHub）讨论。 | research | 0.55 | 30 天 | 2027-01-23 | 截至到期日，检索 HN、Reddit r/LocalLLaMA 与 GitHub：若存在至少一个公开仓库或帖子，明确复现或实现“在权重空间破坏/锁定 LLM 对齐”的方法，并在 ≥2 个独立社区被讨论，算命中；若仅有原论文、无独立复现或讨论，算落空。 | `it_e93e9d8a922e46ff` `it_accfebce9b9418be` |
| 在 30 天内，至少一个开源全双工实时计算机操作智能体项目（如 MiniSkydive 类）会在 GitHub 上获得 1000 以上 star，或被至少一家主流科技媒体报道。 | community | 0.50 | 30 天 | 2027-01-23 | 截至到期日，检查 GitHub 与主流科技媒体：若存在一个开源全双工实时 computer-use 智能体项目 star≥1000，或被 The Verge、TechCrunch、Ars Technica 等至少一家报道，算命中；若均未达到，算落空。 | `it_c4a0a6aedb086903` `it_c878c23fd92c5ad8` |
| 在 30 天内，Anthropic 或 OpenAI 至少一家会在官方渠道发布针对“模型能力被削弱/降级”争议的正式说明或变更日志条目。 | business | 0.55 | 30 天 | 2027-01-23 | 截至到期日，检查 Anthropic 与 OpenAI 的官方博客、changelog 或 X 官方账号：若任一家发布明确回应“nerfing/降级/能力削弱”争议的正式说明或变更日志，算命中；若两家均无此类正式回应，算落空。 | `it_1dbe473a80561a27` `it_d4896ba89d60b0cf` `it_a2b4d40c2b165209` |

### 证据条目对照（人工核验用）

- `it_838522de5eff5aca` → Claude 5.6 kills guaranteed JSON outputs and bills you when it fails
- `it_1dbe473a80561a27` → Tell HN: Claude is stopping my everything
- `it_a2b4d40c2b165209` → Tell HN: OpenAI is nerfing their models too, even with Daybreak
- `it_1298f7321735a50b` → Show HN: Inferrax – Rust and Metal 4.1 LLM engine running 95B MoE in 23 GiB
- `it_12836b6441061e67` → Nested-MoE: Learning a Model Family Across Memory Budgets from One Pretrained MoE
- `it_e93e9d8a922e46ff` → When the Model Holds the Scalpel: Breaking and Locking LLM Alignment in Weight Space
- `it_accfebce9b9418be` → Ask HN: Will "AI Safety and Guardrails" ultimately lead us to a dystopia?
- `it_c4a0a6aedb086903` → MiniSkydive: Exploring Open-Source Full-Duplex Agents for Real-Time Computer Use and Interaction
- `it_c878c23fd92c5ad8` → Self-Managing Agent Teams Achieve Collective Intelligence
- `it_1dbe473a80561a27` → Tell HN: Claude is stopping my everything
- `it_d4896ba89d60b0cf` → Tell HN: Anthropic doesn't need you forever
- `it_a2b4d40c2b165209` → Tell HN: OpenAI is nerfing their models too, even with Daybreak

> 这些预言的判定结果会在到期后自动出现在当天的 `verdicts.md`，并计入记分板。

---

_生成时间：2026-12-23T23:23:34.643033+00:00_
