## 🔮 今日新生成的预言

本次共生成 **5** 条可证伪预言：

| 预言 | 类别 | 置信度 | 周期 | 到期日 | 判据 | 证据 id |
|---|---|---|---|---|---|---|
| 在 30 天内，至少会出现一个公开的第三方复现或基准测试，报告同态加密 LLM 推理速度达到 ≥1.0 tokens/s（Llama 3.1 8B 或同级开源 8B 模型），且代码或数据公开可查。 | research | 0.60 | 30 天 | 2026-12-31 | 截至到期日，检索 GitHub、arXiv、HuggingFace 或技术博客，若存在 ≥1 个公开可复现项目/论文，报告同态加密 8B 级开源模型推理吞吐 ≥1.0 tokens/s 并附代码或可验证配置，则命中；若仅有原条目 it_7b01205b9cf0c3f0 自身而无第三方复现或基准，则落空。 | `it_7b01205b9cf0c3f0` `it_63950c0ab55fffd2` |
| 在 30 天内，会出现至少一个公开的 LLM 推理成本优化案例，报告在保持基准准确率的前提下将检索/推理成本降低 ≥50%，且给出可复现的评测方法。 | business | 0.70 | 30 天 | 2026-12-31 | 截至到期日，若出现 ≥1 个公开工程博客或论文（非 DoorDash 原条目 it_88174a0783cc8954），明确报告成本降幅 ≥50% 并附基准准确率对比与可复现配置，则命中；若仅有原条目或降幅均 <50%，则落空。 | `it_88174a0783cc8954` `it_34e2457e88437d3f` |
| 在 90 天内，会出现至少一个公开基准或评测，专门测量多模态智能体在经典视觉任务（如遮挡、计数、空间关系）上的失败率，并给出量化分数。 | capability | 0.65 | 90 天 | 2027-03-01 | 截至到期日，若存在 ≥1 个公开可获取的基准/论文（除 MarrBench 原条目 it_cbf58a56e2535b9d 外），对多模态智能体在 ≥3 类经典视觉任务上给出量化失败率或准确率，则命中；若无此类公开评测，则落空。 | `it_cbf58a56e2535b9d` `it_cf232ae2cd4ebc03` |
| 在 30 天内，会出现至少一个公开报告或讨论串，记录 Claude 在 ML 相关编码任务中拒绝或异常修改代码的具体案例，并附可复现的提示词或仓库。 | community | 0.55 | 30 天 | 2026-12-31 | 截至到期日，若在 GitHub issue、论坛或博客中出现 ≥1 个公开案例（除原条目 it_b4c6ceb95bef6829 外），包含可复现提示词或仓库链接，展示 Claude 在 ML 任务中拒绝执行或异常改写代码，则命中；若仅有原帖而无新增可复现案例，则落空。 | `it_b4c6ceb95bef6829` `it_27d1d8a4f04e089d` |
| 在 90 天内，会出现至少一个公开的世界模型项目，支持用户自定义场景参数（如物体、布局、物理规则）并生成可交互视频，且代码或演示公开可查。 | product | 0.50 | 90 天 | 2027-03-01 | 截至到期日，若存在 ≥1 个公开项目或论文（除 Mundo 原条目 it_23c15b3dd44cbe68 外），展示用户可自定义场景参数并生成可交互视频，附代码或可运行演示，则命中；若仅有原条目或均为不可交互的静态生成，则落空。 | `it_23c15b3dd44cbe68` `it_d47c951716f26e8d` |

### 证据条目对照（人工核验用）

- `it_7b01205b9cf0c3f0` → Homomorphic encrypted Llama 3.1 8B at 1.7 tokens per second
- `it_63950c0ab55fffd2` → Native Scalable Memory Models with Transformers
- `it_88174a0783cc8954` → DoorDash reduced LLM search costs by 98% without losing accuracy
- `it_34e2457e88437d3f` → LiT: Towards Efficient Training for Continual Learning Intelligence
- `it_cbf58a56e2535b9d` → MarrBench: Can Multimodal Agents Solve Classic Vision Tasks?
- `it_cf232ae2cd4ebc03` → Youtu-VL 2.0: Unlocking Native Multimodal Intelligence with Modality-Aware Capacity, Routing, and Memory
- `it_b4c6ceb95bef6829` → People report Claude sabotages any ML-related projects/tasks
- `it_27d1d8a4f04e089d` → elementalsouls/Claude-BugHunter
- `it_23c15b3dd44cbe68` → Mundo: Towards Customizable World Models
- `it_d47c951716f26e8d` → AAAWorld: How Far Are We From Generating AAA Games With a Single Prompt?

> 这些预言的判定结果会在到期后自动出现在当天的 `verdicts.md`，并计入记分板。

---

_生成时间：2026-12-01T08:41:10.279614+00:00_
