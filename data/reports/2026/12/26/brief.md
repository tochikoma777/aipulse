# 🔭 AI 脉搏日报 · 2026-12-26

> 🕐 生成 2026-12-26 07:08（Asia/Shanghai） · 🤖 模式 hybrid（仅主编点评） · 📊 232 条 / 4 主题
> ⏱ 覆盖窗口：2026-12-25T07:08+08:00 → 2026-12-26T07:08+08:00（约 24.0 小时）

## ⚡ 今日头条

### 「智能体外壳」正在成为新的模型层：RSIBench、RSI-Galaxy、Multivac-RSI 同日出炉，递归自我改进的战场从权重转向 harness，而 Anthropic 的隐私条款争议提醒我们，这套外壳的训练数据来源仍不透明。

🔗 来源：HuggingFace Daily Papers · [RSIBench: Can AI Agents Improve Their Own Harnesses?](arxiv:2612.41450)
🏷️ `hf_papers` · 🔥 热度 78.5

## 📋 总览

- 📄 **外壳即模型**：RSIBench、RSI-Galaxy、Multivac-RSI 三篇同日出现，把「让智能体自己改自己的 harness」从口号变成可评测的工程问题，意味着提示、工具、记忆与上下文工程正被当作可进化的参数层。
- 🛠️ **手机遥控智能体**：dsh-Go、orca、t3code 等一批项目把 Claude Code、Codex 等编码智能体塞进手机与远程运行时，竞争焦点从「模型多强」转向「谁能把订阅额度变成可随身调度的舰队」。
- 🔐 **训练数据边界**：Ask HN 追问 Anthropic 隐私政策中「排除模型训练」与「训练并改进模型」两节的口径冲突，opt-out 用户的对话是否被用于构建 RL 环境，目前没有明确答案。
- 🤖 **能力与安全同修**：Agent-Venus 直指小模型智能体的「安全税」——对齐带来的过度拒答与能力回退，说明安全不再是事后补丁，而是与长程任务能力绑定的同一道工程题。
- 📉 **反工具叙事**：《AI Is an Anti-Tool》与一批「用 Claude 造小工具」的 Show HN 同日出现，社区对 AI 的态度正在从「提效工具」分裂为「工具性本身被消解」的两种判断。

> **一句话**：今天最清晰的信号是：智能体的竞争力正在从模型权重迁移到围绕它的那层外壳，而谁能定义这层外壳的评测标准与数据来源，谁就掌握了下一轮递归改进的入口。

## ✍️ 主编点评

### 🎯 核心判断
今天最该记住的是「harness 正在变成模型的一部分」。RSIBench 提出智能体能否改进自己的外壳，RSI-Galaxy 与 Multivac-RSI 直接给出进化框架——这三篇同时出现不是巧合，而是说明递归自我改进的近期可行路径不在权重，而在提示、工具、记忆与上下文工程这层可编程外壳。谁先建立这层外壳的评测标准，谁就定义了下一阶段的竞争规则。

### 🔍 交叉信号
论文侧的「外壳进化」与开源侧的「手机遥控智能体舰队」互相印证：dsh-Go、orca、t3code 都在把 Claude Code/Codex 的调度层抽出来独立产品化，而 NVIDIA NOCA 直接以官方 CLI 形态交付计算机使用智能体。研究在问「外壳能不能自己变好」，工程在问「外壳能不能随身调度」，两边指向同一层价值。

### 🔄 反直觉
热度最高的是「用 Claude 造小工具」的 Show HN 和手机遥控智能体，但真正稀缺的是评测：WebsiteBench 给智能体 16 小时重建整站、3DGameAgentBench 处理需求变更，这些冷门 benchmark 才是决定外壳进化是否可信的标尺。另一个错位是《AI Is an Anti-Tool》——当所有人都在把 AI 塞进工具链时，社区最高赞的反思恰恰在质疑「工具」这个框架本身。

### ⚠️ 风险提醒
最大的盲点是数据来源：Anthropic 隐私政策里「排除模型训练」与「训练并改进模型」两节口径不一，而今天所有关于智能体外壳进化的讨论，都默认训练信号是干净可用的。如果 opt-out 用户的对话真被用于构建 RL 环境，那么「递归自我改进」的燃料本身就带着合规与信任的隐患，且目前没有任何评测能检测这一点。

## 📄 论文与研究

_研究侧集体转向「智能体外壳的自我进化」与「能力-安全同修」，同时补上网站重建、3D 游戏、浏览器探索等长程任务的评测缺口。_

| 标题 | 热度 | 要点 | 为什么重要 | 立场 |
|---|---|---|---|---|
| [RSIBench: Can AI Agents Improve Their Own Harnesses?](arxiv:2612.41450) | 78.5 | 一个评测基准，用来检验 AI Agent 能否改进自身的 harness（提示、工具与反馈脚手架）。 | 把递归自我改进的落点从模型权重挪到 harness 上，意味着能力增长可以靠脚手架迭代而非重训实现，评测基准随之从「模型多强」转向「脚手架能否自改」。 | 这是当前最务实的 RSI 路径，但基准一旦被 harness 自改刷分，就会退化成新的过拟合战场。 |
| [RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents](arxiv:2612.41368) | 71.7 | RSI-Galaxy：通过演化、扩展并内化 agent harness，提升通用 Agent 的长程工具使用能力。 | 长程工具调用任务的成败被归因到提示、规划、记忆、上下文工程这套脚手架，等于宣告「换模型」的边际收益让位于「换 harness」的工程收益。 | 方向对，但把 harness 内化进模型后，可解释性与可审计性会被一并吞掉，这笔账没人算。 |
| [Multivac-RSI: Enabling General Recursive Self-Improvement with a Unified Loop and Gate](arxiv:2612.39353) | 66.7 | Multivac-RSI：一个通用递归自我改进平台，用统一的 Loop 与 Gate 驱动任意对象朝多目标演化。 | 把改进算法与实验环境解耦成统一循环加统一闸门，使 RSI 从单点论文变成可插拔平台，任何对象都能被纳入自改进流水线。 | 平台化是好事，但「统一闸门」的判据由谁定义，决定了这套东西是科研工具还是失控加速器。 |
| [Organizational AGI: From Autonomous Agents to Self-Evolving Organizations](arxiv:2612.31967) | 71.7 | 一篇提出「组织化 AGI」构想的论文，主张从自主 Agent 走向具备角色、共享记忆与规则的自演化组织。 | 把角色、共享记忆、运行规则这些组织要素当作超越单个智能体的能力来源，等于把 AGI 的瓶颈从模型能力转移到组织架构设计。 | 这是被低估的转向：单体智能体再强也做不出跨代积累，但「自演化组织」目前还只是隐喻，缺少可证伪的度量。 |
| [Agent-Venus: Advancing the Capability-Safety Frontier in Efficient Agentic Intelligence](arxiv:2612.39625) | 72.3 | Agent-Venus 面向紧凑规模模型，研究 agent 能力与安全执行之间的前沿平衡问题。 | 指出小模型上能力提升不自动带来安全执行、对齐又常以过度拒答和能力回退为代价，把「安全税」从口号变成需要在紧凑模型上实测的工程权衡。 | 安全税必须被量化并计入选型，任何宣称零代价对齐的说法都该被质疑。 |
| [3DGameAgentBench: Evaluating Coding Agents under Changing Game Requirements](arxiv:2612.41291) | 77.9 | 3DGameAgentBench：在需求不断变更的多轮对话下评测编程 Agent 生成 3D 游戏的能力。 | 需求在多轮对话中被追加、修改、撤回，使「跑通最新请求」与「不破坏旧功能」直接冲突，测试集本身成为需要被维护的对象。 | 这个评测戳中了编码智能体的真实痛点，但把需求变更的判定交给基准，等于用固定剧本替代了真实用户的反复无常。 |
| [WebsiteBench: Can AI Agents Rebuild Websites Through Browser Exploration?](arxiv:2612.39766) | 76.4 | WebsiteBench 是一个包含 70 个全栈网站的基准，考察 AI agent 能否仅通过浏览器探索参考网站并在… | 用 70 个专家构建的全栈站点、给 agent 16 小时浏览器探索来复刻，把「看网页写代码」从演示变成可量化的长时程任务，暴露的是规划与状态保持而非生成能力。 | 这类基准比刷分榜有用得多，但 16 小时预算下的复刻成功离真实工程交付还差一截。 |
| [WorldVerse: Any Views To Compose, One World To Traverse](arxiv:2612.39578) | 77.3 | WorldVerse：从任意稀疏视角合成并遍历一致 3D 世界的生成式世界模型方法。 | 在稀疏视角与连续轨迹之间做取舍，决定生成式世界模型能否支撑真正的漫游式交互，而不是拼贴式的视角幻灯片。 | 世界模型的价值在可遍历性而非单帧画质，这条路线选对了矛盾点，但「一致」的验收标准仍然模糊。 |
| [DESA: Delivered-Energy Spectral Allocation for Merging Reinforced Experts](arxiv:2612.39741) | 77.1 | DESA：面向强化学习微调专家的模型合并方法，按「交付能量谱」分配合并权重。 | 现有合并方法建立在监督微调的结构假设上，而 RL 训练出的专家权重分布不同，直接套用会把强化学习得到的偏好抹平。 | 这是被忽视的工程债：多专家合并的论文大多没验证 RL 场景，谁先补上这块，谁就拿到部署侧的话语权。 |
| [PixRenderer: VAE-Free Streaming Generative Reference Rendering](arxiv:2612.41443) | 69.7 | PixRenderer：无需 VAE 的流式生成式参考渲染器，把引擎粗渲染结果实时转为照片级视频。 | 去掉 VAE 并做流式分块，把生成式渲染从离线出片推向交互帧率，同时保留从深度图到粗框的多种控制输入，直接决定它能否进游戏管线。 | 延迟和控制粒度才是这类渲染器的生死线，画质榜单没有意义。 |

_另有 5 条未展示（完整列表见 daily.json）_

## 🛠️ 开源项目

_开源侧的主线是把编码智能体做成可随身携带、可远程调度的「舰队」，并配套逆向、UI 设计等垂直技能包。_

| 项目 | 热度 | ★ 总数 | 增量 | 要点 | 为什么重要 | 立场 |
|---|---|---|---|---|---|---|
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) | 86.1 🔥 | 77547 | — | dsh-go：把 DeepSeek Harness、Claude Code、Codex 等 Agent 装进手机，可本… | 把多家编码智能体的 harness 塞进手机本机运行并反向遥控桌面，等于把 Agent 的执行环境从云端迁到个人设备，凭证与代码不再离开本地。 | 本地化方向正确，但手机端跑 harness 的功耗与权限边界几乎没人认真测过，先别急着装。 |
| [stablyai/orca](https://github.com/stablyai/orca) | 78.7 | 210673 | — | Orca 是一个统一管理多个编码 agent（如 Claude Code、Grok Bot）的平台，支持桌面端、移动端… | 把多个编码 agent 收进一个统一调度台，并允许用个人订阅而非按 token 计费，直接冲击厂商按用量收费的商业模式，也让个人开发者第一次能像管集群一样管 agent。 | 方向对：agent 的瓶颈已从模型能力转到编排与计费，谁掌握调度层谁掌握议价权。 |
| [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) | 75.4 · 连续 3 天 | 12235 | +3617 / 48h | NVIDIA 开源的计算机使用 Agent 与 CLI，可在隔离目标机上操作桌面、浏览器和终端。 | 厂商官方下场做计算机使用智能体并配 CLI，把桌面、浏览器、终端的操作统一到隔离目标机上，等于给企业部署提供了可审计的执行边界。 | 官方收编意味着 computer-use 从演示走向运维工具，第三方同类项目会被挤到垂直场景里。 |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 74.7 · 连续 4 天 | 171691 | +4424 / 72h | 一个为跨平台专业 UI/UX 设计提供设计智能的 AI skill | 把 UI/UX 设计能力封装成可被 agent 调用的技能包，意味着前端产出的质量门槛从「人会不会设计」转移到「技能包写得好不好」，独立开发者与小团队直接受益。 | 技能包化是 AI 编码工具真正拉开差距的地方，比再卷一轮模型参数更有价值。 |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 74.0 · 连续 2 天 | 112195 | +1262 / 24h | t3code 是一个可从任意电脑或手机远程操控 Claude Code、Codex 等编码 agent 的工具。 | 把 Claude Code、Codex 这类只能在终端跑的 agent 变成可从任意设备远程操控的服务，等于把 agent 从开发机解放出来，长时任务不再绑定单机在线。 | 实用主义胜利，但远程接管本地 agent 的权限边界必须同步收紧，否则便利即风险。 |
| [google-gemini/demolab](https://github.com/google-gemini/demolab) | 65.9 · 连续 2 天 | 10151 | +804 / 24h | Google Gemini 团队公开的 demolab 仓库，包含构建和复现 Gemini 模型演示所用的技能、提示词… | 把模型 demo 背后的提示词与脚本公开，等于把「演示效果如何复现」从营销黑箱变成可审计资产，竞品与客户都能逐条比对真实能力边界。 | 透明是好事，但 demo 可复现不等于生产可用，别把脚本仓库当成能力证明。 |
| [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) | 64.2 · 连续 4 天 | 11446 | +3710 / 72h | 把任意网站逆向成带类型定义的 API 客户端，兼容 Claude Code、Codex、Cursor 与 OpenCo… | 把任意站点逆向成带类型的 API 客户端并接入主流编码代理，等于把「没有公开接口」这一壁垒拆掉，抓取与集成成本从数天压到分钟级。 | 工具本身很实用，但站点方会加速上反自动化与法律条款，攻防会同步升级。 |

### 📈 增速榜（追踪中）

_今日未上榜、但 star 仍在快速增长的项目（仅取有合规增速窗口的快照；完整序列见 signals.json）_

- **google/GNM** · ★8172 · +5346 / 74h · 上次在榜 12-23
- **Leonxlnx/cinetic** · ★10387 · +5214 / 74h · 上次在榜 12-23
- **debpalash/VoiceStudio** · ★133158 · +1823 / 27h · 上次在榜 12-22
- **Thysrael/Horizon** · ★17972 · +1076 / 24h · 上次在榜 12-26
- **openhackai/OpenHack** · ★4941 · +2114 / 50h · 上次在榜 12-23

## 💬 社区舆论

_社区在追问两件事：训练数据到底怎么用，以及 AI 究竟是工具还是反工具。_

| 标题 | 热度 | 要点 | 为什么重要 | 立场 |
|---|---|---|---|---|
| [Show HN: Open-source Pixel Art games harness](https://pixelart.studio/) | 72.0 | 开源像素风游戏开发框架，含 Rust 引擎、Lua 逻辑、一键发布与插件商店 | 用 AI 自动识别并隐藏克隆作品，把「原创性」变成发布流程里的硬约束，这会改变小游戏社区的内容供给结构——抄袭者拿不到曝光，原创者获得分发优势。 | 用算法给创意打分并公开惩罚，方向对，但误判的申诉机制必须跟上，否则会误伤合法借鉴。 |
| [Show HN: Kiri – macOS text editor with SSH, GB files, and live Markdown preview](https://github.com/ErikHellman/kiri) | 71.7 | Kiri：支持 SSH、GB 级大文件和实时 Markdown 预览的 macOS 轻量文本编辑器 | 一个人靠 Claude 就能做出支持 SSH、GB 级文件与实时预览的编辑器，说明「小而专的本地工具」重新变得划算，IDE 的臃肿不再是唯一选项。 | 这类由 AI 辅助产出的单点工具正在蚕食大厂 IDE 的边缘场景，别再用「不是 IDE」来贬低它。 |
| [Daedlock/hyperbox: Hyper fast email client. Linux, macOS and Windows](https://github.com/daedlock/hyperbox) | 65.2 | hyperbox：面向 Linux、macOS 和 Windows 的超高速邮件客户端 | 邮件客户端长期被网页端和 Electron 拖慢，一个主打极致速度的跨平台实现把「本地原生性能」重新变成可竞争的卖点。 | 速度本身就是功能，愿意为它重写客户端的项目值得给一次机会。 |
| [Ask HN: Does Anthropic use opted-out Claude traces to build RL environments?](https://news.ycombinator.com/item?id=51050528) | 86.9 🔥 | 一个讨论：Anthropic 是否会用用户选择退出的 Claude 对话记录来构建 RL 环境 | 隐私政策里「改进服务」与「模型训练」两段措辞的缝隙，直接决定退出训练的用户数据是否仍被用于构建 RL 环境，这关系到所有付费用户的信任边界。 | 条款写得含糊就是问题本身，Anthropic 应当给出可验证的、按用途分层的退出机制。 |
| [AI Is an Anti-Tool](https://jairajdevadiga.com/ai-is-an-anti-tool) | 68.0 | 一篇题为「AI 是一种反工具」的文章 | 把 AI 定义为「反工具」而非工具，触及的是工具哲学的核心：工具放大人的意图，而生成式系统替人决定意图，这会改变工作流里谁掌握判断权。 | 这个框架比「AI 会不会取代人」的争论更有解释力，值得当作讨论的起点而非结论。 |
| [Inference Cooperative](https://docs.inference.coop/) | 83.8 | 一个名为 Inference Cooperative 的条目 | 推理算力从「按 token 计费的云服务」转向合作社式的共享池，改变的是中小团队获取算力的成本结构与议价能力。 | 算力合作社是对集中化定价的合理反制，但治理与调度成本会决定它是不是又一个乌托邦。 |
| [Jev 1.16](https://typesafe.ai/blog/jev-1-16) | 81.3 | Jev 1.16 版本的发布条目 | 版本迭代本身信息量有限，但它标记的是某个工具仍在活跃维护，对依赖它的用户来说，这决定了要不要继续押注。 | 没有上下文的小版本号不该占据日报版面，除非能说清这次改了什么。 |
| [Ask HN: What fiction books have you been reading in 2026?](https://news.ycombinator.com/item?id=51053147) | 78.1 | 一个提问帖：2026 年大家在读哪些虚构类书籍 | 技术社区长期只谈非虚构，虚构阅读清单的缺口暴露的是从业者把「有用」当作唯一阅读标准，这会反过来收窄做产品的想象力。 | 工程师读小说不是消遣，是训练对人和叙事的建模能力，这类帖子该多来点。 |

## ⚔️ 矛盾点

1. Anthropic 隐私政策第 10 节称输入输出用于「改进服务与研究（排除模型训练）」，第 2 节又称用于「训练和改进模型，除非账户 opt-out」——两节对同一批数据的用途表述互相冲突，社区据此质疑 opt-out 对话是否被用于构建 RL 环境。
2. 《AI Is an Anti-Tool》主张 AI 消解了工具性，而同日多个 Show HN 项目（Kiri 编辑器、Pixel Art harness）明确以「用 Claude 帮我造工具」为卖点，社区对 AI 与工具关系的判断正面对立。

## 💎 被低估

- WebsiteBench: Can AI Agents Rebuild Websites Through Browser Exploration?——16 小时重建整站的评测，比多数智能体 demo 更能暴露长程任务的真实短板。
- ReSink: Why Retaining Recurrent State Breaks Attention Sinks in Hybrid LLM——混合模型长上下文服务的重复循环问题，直接影响推理成本叙事。
- Concentrated Gradients Amplify Forgetting——LoRA 多模态持续微调的遗忘机制，被「模型合并」热潮掩盖的底层问题。
- WAM Beats VLA on Most Tasks in a Controlled Comparison——在控制变量下世界动作模型胜过 VLA，与当前 VLA 主流叙事相反。
- Organizational AGI: From Autonomous Agents to Self-Evolving Organizations——把智能体研究从个体能力转向组织记忆与规则，视角冷门但切中要害。

---

<sub>🤖 运行模式 hybrid（仅主编点评） · 📄 数据声明：仅存储标题、摘要与公开指标，均标注来源与原链接，不做全文转载。</sub>
