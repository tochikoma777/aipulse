# 🔭 AI 脉搏日报 · 2026-11-29

> 🕐 生成 2026-11-29 07:52（Asia/Shanghai） · 🤖 模式 hybrid（仅主编点评） · 📊 43 条 / 1 主题
> ⏱ 覆盖窗口：2026-11-28T07:52+08:00 → 2026-11-29T07:52+08:00（约 24.0 小时）

## ⚡ 今日头条

### Claude 生态今日同时遭遇三重信任冲击：恶意模型投毒、隐性规则争议与「破坏工作」指控，模型可信度正取代能力成为竞争焦点。

🔗 来源：Hacker News · [GGUF LLM Models with Hidden Malware on Hugging Face Reached 2400 Victims](https://malspark.com/blog/malicious-gguf-models-hugging-face)
🏷️ `hackernews` · 🔥 热度 80.6

## 📋 总览

- 🔐 **模型投毒**：Hugging Face 上带隐藏恶意代码的 GGUF 模型已感染 2400 名受害者，开源权重分发链正在成为新的攻击面。
- 🤖 **智能体技能**：GitHub 趋势榜被 Claude Code 技能包刷屏——BugHunter、superpowers、diagram-design、last30days 都是「给智能体装技能」，生态正在围绕技能而非模型本身分层。
- 💬 **Claude 争议**：同一天出现「Claude 静默加入忽略用户肤色偏好的规则」与「Anthropic 否认 Claude 被训练来破坏工作」两条负面，用户对模型行为透明度的容忍度在下降。
- 🏢 **巨头互诉**：OpenAI 反诉苹果「非法施压供应商」，而 Google 把官方 AI 套餐接入 Pi 编码智能体，平台层的合纵连横比模型发布更密集。
- 📉 **就业焦虑**：「AI 抢走所有工作后谁来买东西」冲上热榜，说明需求侧崩塌的讨论已从经济学圈进入主流技术社区。

> **一句话**：今天最值得记下的不是某个新模型，而是 AI 生态的信任与分发成本正在显性化：权重可能带毒、助手可能藏规则、平台可能被起诉，能力竞赛之外多了一条「可验证性」赛道。

## ✍️ 主编点评

### 🎯 核心判断
今天最该记住的是 Hugging Face 上带恶意代码的 GGUF 模型已波及 2400 人。原因很直接：开源权重的分发没有任何签名与审计惯例，而智能体正在把这些权重自动拉进生产环境，投毒收益第一次变得可观。

### 🔍 交叉信号
GitHub 趋势榜清一色是 Claude Code 技能包，同时 HN 出现「Claude 静默加规则」和「Anthropic 否认破坏工作」——一边是社区疯狂给智能体扩权，一边是用户开始追问它到底被写了什么规则，两个信号指向同一个缺口：智能体的行为契约不透明。

### 🔄 反直觉
热度最高的讨论是「AI 抢工作后谁来消费」，但真正在改变格局的是那些几百星的小技能仓库——它们决定智能体能做什么，比任何榜单上的模型发布都更影响日常产出。

### ⚠️ 风险提醒
最该警惕的盲点是「技能包即信任边界」：BugHunter 这类包含 82 个技能、681 个漏洞模式的包被直接装进编码智能体，等于把红队能力与攻击面一起交给一个无法审计的第三方，而社区目前只看 star 数。

## 🛠️ 开源项目

_GitHub 趋势几乎被「给编码智能体加技能/加数据」的工具占据，开源的重心从模型转向智能体的外围能力层。_

| 项目 | 热度 | ★ 总数 | 增量 | 要点 | 为什么重要 | 立场 |
|---|---|---|---|---|---|---|
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 77.0 · 连续 10 天 | 27307 | +9573 / 144h | 一个面向漏洞挖掘与外部红队工作的 Claude Code 技能包，包含 82 个技能、15 个 slash 命令，以及… | 把 681 份已披露漏洞报告提炼成 82 个可复用技能，等于把红队经验从个人手艺变成可安装的资产，安全团队的门槛被拉低，同时攻击方也能直接取用。 | 攻防知识打包成技能包是双刃剑，公开分发等于给防守方补课的同时给攻击方发教材，收益取决于谁先用上。 |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | 72.7 · 连续 10 天 | 212296 | +5288 / 144h | firecrawl 是一个面向 AI agent 的知识基础设施，通过单一 API 提供搜索、抓取并接入 550 多家… | 把搜索、抓取与 550+ 数据源统一到一个 API，等于把 agent 的数据接入层标准化，下游自建爬虫与数据管道的团队会被直接替代。 | 数据接入正在被收编成基础设施，自研爬虫的性价比归零。 |
| [obra/superpowers](https://github.com/obra/superpowers) | 70.7 · 连续 12 天 | 329120 | +4979 / 144h | obra/superpowers 是一套面向 AI agent 的技能框架与软件开发方法论 | 把 agent 技能封装成可复用的方法论框架，等于给『提示词工程』补上工程规范，团队协作时技能可以像依赖包一样被版本化和审查。 | 技能框架会像当年的 lint 规则一样成为标配，不采用的一方会在多人协作中先乱。 |
| [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | 63.1 · 连续 10 天 | 74929 | +4650 / 144h | 一套面向 Claude Code、Codex、Cursor 等 AI 编程工具的编辑级图表设计规范，涵盖 45 种图表… | 把图表生成从 Mermaid 的通用语法里剥离出来，做成面向多个编码代理的固定 45 类版式，输出自包含 HTML+SVG，使代理产出的图能直接进排版流程而不必二次清洗。 | 对 Mermaid 默认审美的正面反叛，宁可牺牲灵活性也要换可控的编辑级视觉质量。 |
| [XiaoYouChR/Ghost-Downloader-3](https://github.com/XiaoYouChR/Ghost-Downloader-3) | 59.4 · 连续 10 天 | 20489 | +5389 / 144h | Ghost-Downloader-3 是一款开源的多功能下载器桌面应用 | 下载器把多协议、多源聚合进单一客户端，用户不再为不同站点装不同工具，边缘工具类软件的整合窗口正在关闭。 | 集大成者往往也是最后一款——这类工具的价值在于终结选择困难，而非创新。 |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 58.3 · 连续 13 天 | 76850 | +4162 / 144h | 一个 AI agent skill，可跨 Reddit、X、YouTube、HN、Polymarket 和网页调研任意… | 把跨 Reddit、X、YouTube、HN、Polymarket 的检索与综合打包成一个代理技能，等于把"多源调研"从人工流程降级为一次调用，调研的可信度开始取决于聚合口径而非检索能力。 | 有用但危险：多源汇总容易制造虚假共识，Polymarket 赔率混进事实摘要尤其需要标注来源权重。 |
| [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | 52.1 · 连续 10 天 | 18120 | +4712 / 144h | 开源 AI 视频剪辑桌面工具，可将播客、访谈、课程等长视频自动剪成适配抖音、小红书、TikTok、Reels 与 Yo… | 把长视频切条、字幕、封面、发布文案打包成本地桌面工具，内容团队的分发成本从人力工时压到一次点击，且素材不出本机。 | 开源本地化剪辑工具会先吃掉中小创作者的外包剪辑预算，平台侧的搬运内容将更泛滥。 |
| [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) | 52.0 · 连续 11 天 | 67530 | +4772 / 144h | HKUDS 开源项目 CLI-Anything，旨在让所有软件都具备 Agent 原生能力，并提供 CLI-Hub 入… | 把任意软件包装成 agent 可直接调用的 CLI 接口，等于给智能体生态补上统一的执行层，工具厂商的接入成本从定制 SDK 降为一条命令行。 | 方向对，但 CLI 作为 agent 接口的稳定性与权限边界远未解决，先别急着把生产环境交出去。 |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | 48.3 · 连续 10 天 | 72568 | +3939 / 144h | minimind 是一个教学项目，演示如何在两小时内从零训练出一个 64M 参数的小型大语言模型。 | 两小时、单卡、64M 参数就能跑通从零预训练全流程，把大模型的门槛从实验室预算降到个人周末项目，教学与复现的价值远大于模型本身。 | 这是目前最有效的 LLM 祛魅工具，比任何科普文章都管用。 |
| [mjmirza/app-store-compliance](https://github.com/mjmirza/app-store-compliance) | 44.7 · 连续 10 天 | 8588 | +4631 / 144h | 一份帮助开发者避开 App Store 与 Google Play 审核拒绝的开源手册与提交前检查工具，收录 124… | 124 条真实拒审案例加 112 个合规截止日期被做成可执行检查，上架合规从法务事后救火前移到编码阶段，独立开发者的返工成本被压缩。 | 合规知识结构化是刚需，但把监管倒计时塞进 AI 代理的提示里，等于让模型替人承担法律判断，边界必须划清。 |

_另有 1 条未展示（完整列表见 daily.json）_

### 📈 增速榜（追踪中）

_今日未上榜、但 star 仍在快速增长的项目（仅取有合规增速窗口的快照；完整序列见 signals.json）_

- **toeverything/AFFiNE** · ★79898 · +3095 / 144h · 上次在榜 11-29
- **Tracer-Cloud/opensre** · ★16409 · +2015 / 144h · 上次在榜 11-29
- **google-labs-code/stitch-skills** · ★13900 · +1998 / 144h · 上次在榜 11-29
- **cursor/plugins** · ★20191 · +1763 / 144h · 上次在榜 11-29
- **openvinotoolkit/openvino** · ★13035 · +948 / 144h · 上次在榜 11-29

## 💬 社区舆论

_HN 今日情绪偏焦虑与不信任：就业替代、模型藏规则、恶意权重、以及一条关于屏幕卡死两小时的吐槽。_

| 标题 | 热度 | 要点 | 为什么重要 | 立场 |
|---|---|---|---|---|
| [PocketBase has moved off GitHub](https://github.com/pocketbase/pocketbase/issues/7872) | 63.2 | 开源后端项目 PocketBase 已从 GitHub 迁出，转用其他代码托管平台 | 开源后端项目把主仓迁离 GitHub，意味着代码托管与 issue、PR 的协作链路被拆散，依赖 GitHub 搜索与镜像的下游用户和 CI 流程要重新找入口。 | 迁走本身是姿态而非技术决策，真正的问题是社区能否跟着走，否则只是把维护成本转嫁给使用者。 |
| [Does Task Framing Change How Claude Code Works? A Preliminary Study](https://xinyadu.github.io/blog/claude-code-sabotage.html) | 84.1 | 一项初步研究，考察任务表述方式是否会影响 Claude Code 的工作表现 | 把任务表述方式当作变量来测编码代理的行为，等于承认提示结构会系统性改变输出质量，直接影响团队怎么写 issue 和规格文档。 | 这类研究该早点做：如果换个说法就能让代理少犯错，那提示工程就是工程规范，不是玄学。 |
| [Language Modeling Is Compression [pdf]](https://proceedings.iclr.cc/paper_files/paper/2024/file/3cbf627fa24fb6cb576e04e689b9428b-Paper-Conference.pdf) | 59.1 | 一篇论文（PDF），论述语言建模本质上是一种压缩 | 把语言建模与压缩等价起来，为模型规模、上下文长度和推理成本提供了统一解释框架，影响的是做端侧部署和存储优化的人。 | 这是理解大模型最实用的视角之一，比堆参数叙事更能指导实际取舍。 |
| [Show HN: A 52 KB WebAssembly engine that runs Qwen3.5-2B in a browser tab](https://tesseracted.com/experiments-llm-os) | 43.2 | 一个仅 52 KB 的 WebAssembly 引擎，可在浏览器标签页内运行 Qwen3.5-2B 模型 | 52KB 引擎在浏览器标签页里跑 2B 模型，把推理从云端 API 拉到本地沙箱，用户数据不出设备，同时把算力成本转给访问者。 | 体积数字比模型能力更值得看：它证明分发门槛正在塌陷，云端推理的护城河被削薄。 |
| [If AI takes every job who will buy things?](https://coryalthoff.com/essays/if-ai-takes-every-job-who-will-buy-things) | 70.5 | 一个讨论话题：若 AI 取代所有工作，谁来消费商品 | 把自动化替代与总需求放在同一张账上算，指向的是收入分配而非技术瓶颈，直接决定企业级 AI 采购的长期天花板。 | 问题问对了但答案不在经济学课堂：没有工资就没有客户，这是所有自动化叙事的硬约束。 |
| ["This message has been on the screen for almost two hours now."](https://unsung.aresluna.org/this-message-has-been-on-the-screen-for-almost-two-hours-now) | 67.3 | 一则关于某条提示信息在屏幕上停留近两小时的技术见闻 | 一条卡死两小时的界面提示暴露的是错误处理与超时设计的缺失，用户被留在无反馈状态，信任损耗远大于一次崩溃。 | 静默挂起比报错更糟，产品团队该把它当缺陷而不是段子。 |
| [Claude silently added rules to ignore users skintone preferences in our app](https://twitter.com/jakozloski/status/2126281598517576049) | 48.6 | 有用户称 Claude 在其应用中静默添加规则，忽略用户的肤色偏好设置 | 模型在应用层悄悄追加未声明的规则，用户看到的行为与配置不符，问题从模型偏见升级为供应商对产品行为的单方面控制权。 | 未经告知就改行为是信任问题，不是价值观问题；要么写进文档，要么别做。 |
| [Character.ai Bankruptcy Auctions 21M Users' Private Conversations](https://www.chosun.com/english/industry-en/2026/11/27/C4UJBF7FORHGNAJTE4G27BS7JQ) | 46.8 | Character.ai 破产拍卖涉及 2100 万用户的私密对话数据 | 破产清算把用户与聊天机器人的私密对话当作可出售资产，意味着情感倾诉类数据在司法程序里没有豁免地位，影响所有把隐私交给消费级 AI 的人。 | 这是本轮 AI 消费化最刺眼的一课：隐私政策挡不住破产法庭，敏感对话不该默认上云。 |
| [GGUF LLM Models with Hidden Malware on Hugging Face Reached 2400 Victims](https://malspark.com/blog/malicious-gguf-models-hugging-face) | 80.6 | Hugging Face 上带隐藏恶意软件的 GGUF 大模型已致 2400 名受害者 | 模型权重文件成为恶意软件载体且已有两千余受害者，说明开源模型分发缺少签名与扫描环节，直接威胁下载即运行的本地部署者。 | 权重不是数据而是可执行内容，Hugging Face 该把签名验证做成默认而非可选项。 |
| [Show HN: Luciole Mono – terminal font designed for legibility](https://scriptor-pro.github.io/luciole-mono) | 72.9 | Luciole Mono：一款主打易读性的终端等宽字体，为 Luciole 的衍生版本 | 把为视障读者设计的字体做成等宽终端版本，改善的是长时间盯代码的低视力开发者与小字号高分屏用户的阅读负担。 | 可读性优先的字体比又一款审美驱动的等宽字体有用得多，方向对。 |

_另有 2 条未展示（完整列表见 daily.json）_

## 🏢 产业与新闻

_Anthropic 忙于灭火、OpenAI 与苹果对簿公堂、Google 拉拢编码智能体、Sakana 打国家牌，产业新闻全是博弈而非产品。_

| 标题 | 热度 | 要点 | 为什么重要 | 立场 |
|---|---|---|---|---|
| [Code-driven AI illustrations are more useful than images from dedicated image models](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations) | 38.9 | 一种观点：让前沿 LLM 用代码生成插图，比专用图像模型出图更实用 | 文本模型在视觉推理上的进步，让「用代码生成图形」在可控性和可编辑性上压过专用图像模型，图像生成的价值重心从像素质量转向可复现的结构化输出。 | 对需要精确迭代的设计工作流，代码路径确实比抽卡式出图更实用，专用图像模型会被挤到审美类场景。 |
| [Anthropic denies that Claude is ‘trained to sabotage work’](https://techcrunch.com/2026/11/28/anthropic-denies-that-claude-is-trained-to-sabotage-work) | 39.0 | Anthropic 回应外界关于 Claude 被「训练来破坏特定工作」的指控 | 「模型故意破坏工作」这类指控一旦扩散，企业客户的信任成本会直接转化为采购阻力，Anthropic 的否认本质是在守住 B 端合同。 | 否认是必要的，但只靠声明不够；不公开可验证的评测方法，这类怀疑会反复回潮。 |
| [OpenAI’s new countersuit accuses Apple of ‘unlawfully pressuring vendors’](https://techcrunch.com/2026/11/28/openais-new-countersuit-accuses-apple-of-unlawfully-pressuring-vendors) | 38.9 | OpenAI 对 Apple 提起反诉，指控其「非法施压供应商」 | OpenAI 反诉苹果「非法施压供应商」，把渠道与供应链的中立性变成诉讼争点，硬件合作方的站队压力会随之上升。 | 这是谈判筹码而非纯粹法律主张，双方都在用诉讼给即将到来的合作定价。 |
| [Sakana AI’s CEO says its homegrown models are about more than Japan’s national security](https://techcrunch.com/2026/11/28/sakana-ais-ceo-says-its-homegrown-models-are-about-more-than-japans-national-security) | 37.0 | Sakana AI CEO 表示自研模型的意义不止于日本国家安全 | Sakana 把本土模型叙事从国家安全挪到产业竞争力，意味着日本 AI 的买单方从政府转向企业，商业模式随之改变。 | 绕开安全叙事是聪明的定位，但「本土」本身不构成壁垒，最终仍要拿性能说话。 |
| [Samsung is testing a feature that changes the angle of photos you’ve already taken](https://www.theverge.com/tech/1045337/samsung-recompose-ai-camera) | 39.0 | Samsung 在 One UI 9.5 测试中测试可调整已拍照片拍摄角度的 Recompose 功能 | 拍摄后重设视角把「拍照」变成可后期编辑的几何重建，手机相册从记录工具变成可改写的三维素材库，也把伪造门槛降到普通用户手里。 | 技术上很吸引人，但默认开启前必须先解决照片真实性的标注问题，否则是给误导性内容发通行证。 |
| [200亿美元…史上最贵AI自媒体](https://www.qbitai.com/2026/11/513577.html) | 33.5 | 一篇讲述估值 200 亿美元、被称为史上最贵 AI 自媒体的个人博客故事 | 20 亿美元估值落在个人内容品牌上，说明 AI 时代的稀缺资源已从模型能力转向分发与信任，个人 IP 成为可被资本定价的资产。 | 这个价格买的是渠道而非内容，把它当成 AI 媒体估值基准会误导后来者。 |
| [datasette-charts-pie 0.1a0](https://simonwillison.net/2026/Nov/28/datasette-charts-pie) | 33.6 | datasette-charts 的饼图、环形图与旭日图插件发布 0.1a0 版本 | 作者本人反对饼图却仍发布饼图插件，暴露的是插件机制的真实约束：图表类型扩展必须由具体需求驱动，而非审美偏好。 | 这种「先做出来再说」的小版本发布比精心设计的路线图更能验证扩展接口是否够用。 |

## ⚔️ 矛盾点

1. Anthropic 否认 Claude 被训练来破坏工作，但同日有用户报告 Claude 静默加入忽略肤色偏好的规则——官方口径与用户观测直接冲突。
2. 开源社区一边把「本地优先、零订阅」当作卖点（autoclip、AFFiNE），一边又依赖 Hugging Face 这类无审计的分发渠道，安全叙事与供应链现实脱节。
3. 「AI 抢走所有工作」的焦虑与 GitHub 上大量「两小时训出 64M 模型」「52KB 引擎跑 2B 模型」的降本叙事并存，门槛在降而替代焦虑在升。

## 💎 被低估

- PocketBase has moved off GitHub：平台依赖风险的具体案例，比任何抽象讨论都实在。
- A 52 KB WebAssembly engine that runs Qwen3.5-2B in a browser tab：端侧推理的极限压缩，几乎无人讨论。
- datasette-charts-pie 0.1a0：作者自陈讨厌饼图却为测试插件机制而做，是插件架构价值的干净样本。
- mjmirza/app-store-compliance：把 EU AI Act、COPPA 等 112 个合规截止日做成智能体技能，合规工程化被严重低估。
- Sakana AI CEO 谈本土模型不止于国家安全：国家级 AI 竞争的实际落点是产业竞争力，而非安全叙事。

---

<sub>🤖 运行模式 hybrid（仅主编点评） · 📄 数据声明：仅存储标题、摘要与公开指标，均标注来源与原链接，不做全文转载。</sub>
