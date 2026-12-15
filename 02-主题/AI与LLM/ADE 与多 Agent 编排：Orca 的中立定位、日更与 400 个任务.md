---
title: ADE 与多 Agent 编排：Orca 的中立定位、日更与 400 个任务
tags:
  - AI/Agent
  - AI/开发工具
  - 创业
  - 来源/视频转写
status: active
created: 2026-12-15
updated: 2026-12-15
---

# ADE 与多 Agent 编排：Orca 的中立定位、日更与 400 个任务

> [!abstract] 一句话
> Orca 不做 harness，只做 harness 之上的**调度层**：把 Claude Code、Codex、OpenCode 装进同一个 worktree 编排界面，靠**中立**（不逼用户二选一）、**日更**（PTY 快照让更新不丢会话）和**自己就是重度用户**建立位置；而"一个人同时推 400 个 feature"靠的是搜索、agent 管 agent、自动化三层，不是靠盯。

来源：B 站 @课代表立正《一个人管 400 个 AI 任务，已经是标配了？｜对话 GitHub 七万星的 Orca 创始人津晶》，1 小时 06 分 54 秒，发布于 2026-09-20（录制时约 4.9 万星，上传时约 7 万星）。受访者：Orca 联合创始人津晶（梁津晶，前 Google，co-founder 前 Uber）。

[[attachments/2026-12-15-课代表立正-对话Orca创始人津晶-整理稿.md|整理稿]] · [[attachments/2026-12-15-课代表立正-对话Orca创始人津晶-转写全文_逐行.txt|原始逐行转写]] · [[attachments/2026-12-15-课代表立正-对话Orca创始人津晶-字幕_带时间戳.srt|时间戳字幕]]

> [!warning] 利益相关
> **访谈者是 Orca 的投资方**（简介自述），片中有两段自家社区与课程口播（00:32:19、01:06:06）。方法论可复用，产品结论需独立验证。**受访者观点，不代表笔记作者立场。**

---

## 一、可复用的概念区分：harness / ADE

这是本片最值得留下的一组定义。

| 层 | 是什么 | 例子 |
|---|---|---|
| **harness** | 把"input → output"变成可循环的 loop，并挂上 tools（读 bash、search the web、routine） | Claude Code、Codex、OpenCode、Pi、Devin |
| **ADE**（Agentic Development Environment） | 建在 harness 之上：**不做 loop、不绑 model**，只做人与 agent 之间的管理 workflow | Orca（自称 ADE，且是 GitHub 上最早自标 ADE 的项目） |

ADE 要解决的三件事：**中途结果可见**（100 个不同 harness 的进展）、**人需要输入时能快速给反馈**、**结果与中途产物（HTML 设计稿等）可 review**。

访谈者用一句话翻译：以前做翻译是"一个 markdown 文件 + `claude -p`"，等于调用一个 harness 改文件；**ADE 就是把这个过程 UI 化、系统化——从"跑一个 Claude Code"变成"调度 100 个 Claude Code"。**

配套的两个判断：

- **TUI 不是复古，是能力差**。Codex 的 GUI 与 CLI 几乎 on par（first party），但 Claude Desktop 与 Claude Code 完全不 on par，Claude Code 领先好多步。所以选 TUI 既是习惯问题，也是能不能第一时间拿到新功能的问题。
- **不做自己的 harness 是产品决策**。Claude Code / Codex 的 CLI 用户远大于 desktop app 用户；如果 Orca 逼用户换界面，每次 Claude Code 出新模式都得在自己的 GUI 里重做一遍 rendering，**这直接拖慢自己的迭代速度**。

## 二、中立性为什么能成为产品

她的核心论点不是"我们功能更多"，而是"**集成性和中立性被低估了**"：

1. **不是所有人都用 Claude Code**。哪怕功能一模一样，一个能汇入各种 agent / model 的 status 视图也有独立价值；采购侧的大趋势是从单一 vendor 转向多 vendor 与 open model。
2. **成本维度最尖刻**。Claude Code 额度打满，Orca 的 handoff 一键把任务交给 Codex 接着跑；她自己的顺序是 Claude Code → Codex → OpenCode Go（DeepSeek）→ Grok → Antigravity。对企业更直接：**Anthropic 的账单已成为很多客户的第一大开销，超过工程师工资**（她的转述，无公开数据）。
3. **incentive 不对齐是结构性的**。Anthropic / OpenAI 的生意是让用户 lock in，因此"让 Claude Code 和 Codex 更好用"这件事它们做不了——这比"我们迭代快"更 durable。
4. **不逼用户做选择**。对比 OpenCode：model 层开放，但 harness 层是 opinionated 的，你得选一个；Pi 同理——**你没法用 Pi 去用 Claude Code 这个 harness**（只能换 model，不能换 harness）。Orca 的说法是"Claude Code 有的我们都有，Codex 有的我们都有，但我们有它们没有的"。

**为什么它敢不怕被大厂顺手做掉**：短期理由是迭代速度（每天一个 stable 版本、每版上百个 PR），但她自己承认"这不是一个非常 defensible 的长久的 position"；中期理由是同理心（大厂团队 unlimited token、处在 cushion 的环境，想不到要管多个订阅、要省额度）；长期理由就是上面的 incentive。

## 三、工程护城河在细节：日更与 PTY 快照

Orca 的产品灵感来自 Ghostty 与 iTerm 的切屏体验，但它列出了这两者三个 limitation：

| Ghostty / iTerm | Orca |
|---|---|
| 不是 worktree centric | 管理所有 worktree 与 PR lifecycle |
| agent status 只是一个 terminal title | status 做成可集成 API，并开放 extension |
| 一 update，所有 session 全丢 | 每次更新 restore 所有 PTY |

第三点是**增长引擎而不只是功能**：因为更新会丢 50 个正在跑的 agent，"iTerm 和 Ghostty updates 很慢，基本上没有人敢 update"，用户和工具一起迭代的速度也就慢了下来。Orca 的做法是给每个 PTY 做 local database 快照，更新后把 history 带回来、进程继续跑，dev server 也不 kill。难点不在快照本身，而在几百个 session 的 state tracking 非常占内存，需要一整套 caching / cold storage 的性能优化。

访谈者的总结值得留档：**"Prototype 到真正的 production 中间是有个鸿沟的。能力不够你是看不见这个鸿沟的；AI 可以把你更快地带到这个鸿沟边上，但你想跨过鸿沟，还是需要很多时间精力和水平。"**

## 四、400 个任务怎么管：三层

1. **搜索做到极致（不是 agentic 搜索）**。类比 Notion：2 个文档靠列表，1000 个文档只能靠搜索。排序会抓 agent session title、worktree name、关联 Linear ticket 的关键词，于是"三天前我在弄的那个东西现在到哪了"一搜就跳回那个 terminal。她强调这是很快的 index 搜索，**放什么字段进搜索结果才是真正的差异**，而这来自团队自己踩过的坑。她也承认 freshness 与 retrieval speed 之间仍有取舍。
2. **让 agent 管 agent**。用户手里普遍有一条固定 recipe：读 Linear ticket → 收集 requirements → 写 design doc → 反复 review → implement → QA（Orca 自带 browser use 与 mobile simulator）→ 交出 PR 和 HTML report。**Claude Code 驾驭着 Codex。** 人被压缩到两头：定目标与标准、最后验收；需要人拍板时，要求 AI 把决策包装成易 review 的形式（很多用户会要求"给我一个 visualization 的解释"）。
3. **自动化成 SOP**。她 400 多个任务里 200 多个已自动化定时跑。最有说服力的例子是 Orca 自己的日更：release agent 每小时跑一次，自动从 Linear / Slack 收集内测 bug、做决定、需要她时自己发 Slack 消息。四人团队的 Discord、微信社区、X 上几万 follower 的回复与 triage 也都是自动化的，跑在一台共享 remote host 上。

## 五、成本的现实：订阅补贴与多账号

| 说法 | 打折 |
|---|---|
| 纯按 API 算，她每月好几万（未说币种，推测美元） | 个人量级，不具普遍性 |
| Claude Code / OpenAI 按 API 约 90% profit margin，订阅 heavily subsidized | **口述观点，无公开财报** |
| 每个 provider 买一两个 200 美元档就够一个月的 automation + 快速迭代 | 可执行的一手经验 |

**这是本片最实用的一条**：在订阅制重补贴的窗口期，多 provider 多账号的组合是把 token 成本压下来的现实解法，而多 harness 工具让这种切换几乎无摩擦。窗口期是否会关闭，本片没有讨论。

## 六、创业方法论：深访 100 个人，只问三个问题

这是后半场的核心，也是最不依赖 Orca 的部分。

**每个新点子都回到"第一次在黑板上头脑风暴"的状态，按固定步骤走：深度访谈约 100 个人**（不是 100 份问卷——做婚礼直播时他们给最早的新人夫妻一个个打电话）。

| 问题 | 挖出来的东西 |
|---|---|
| 你为什么会遇到这个问题？ | 需求的真实触发场景 |
| 你为什么找这种解决方案？考虑过别的吗？（"你为什么没考虑 Zoom？"） | 真实替代方案 → **我的优势具体在哪，资源往哪砸** |
| 你在类似产品上花了多少钱？ | 变现空间（**这就是《The Mom Test》**：不问"你愿不愿意付钱"，问"你已经在别处花了多少"） |

**Michael Seibel（YC Group Partner）的标准**：做 B2B，你得知道客户去年收入、收入增幅、最大开销是什么，以及你能不能成为他们第一或第二大开销。"如果你都不知道你的用户的收入是多少、增长是多少、最大的问题是什么，那不管是宣传还是产品设计，你都在隔靴搔痒。"

她的落地方式很朴素：**直接问**，问不到就换人问，问多了发现各家回答大同小异。湾区给了天然优势（身边朋友能直接问采购、营收、AI tool budget）。一个反直觉的样本结论：**很多公司的第一大开销现在是 AI，在 AI 之前是 Datadog，不是 AWS。**

**从痛点到 solution**：先听用户已有的 solution（那是一个很好的 baseline）→ 快速迭代。她对 agent status 位置的那段自述很说明问题：第一版放中心，后来觉得"想看的时候再看"就挪到角落，发现"根本没有任何用处"，再试好多版。**"有很好的判断，但我不能保证判断是正确的。"**

**关于反馈的诚实之处**：访谈者追问怎么避免 biased sample，她的回答是"**可能这个不太科学，我们还没有做任何科学的实验，很多还是靠自己最后的判断**"——社区 PR、issue、论坛反馈、Qualitative 与 Quantitative 的集成全部只作为**信息**，最后决定权在四个人手里。访谈者做数据科学，认同"数据能告诉你的东西可能也就 30%，最后要看 mental model"。

## 七、增长：留存 + Leverage Marketing

- **试用不难，留存才是关键**。赛道天然易传播（不停有新 tool、大家本来对 iTerm / Ghostty 不满意），"traffic in 还挺容易的"；但"留存率高才能有 viral growth，第一天看一眼就走就散播不出去"。
- 她观察到的规律：用户会试遍所有工具，无论先后顺序，**最后大多留在 Orca**。（这是留存观察，不是随机对照。）
- **Leverage Marketing**：竞品把 Claude Code / Codex 当竞争对手，对方一发新功能就"天塌了"；Orca 的动作是**给它们点赞**——"这个新功能在 Orca 里可以这样用"。因为开发者爱学"新的 Claude Code trick / Codex trick"，五分钟发一条通常就有几百赞。逻辑和不做自己 harness 完全一致：**不改变用户的使用习惯，就不需要大额 marketing 去改变它。**
- **渠道借力**：早期冒着自造词的风险，在 GitHub 上把自己标为唯一的 ADE，换来"越来越多人搜 ADE / agent development"的站内自然流量。
- 三次创业起步都有大量 inbound：Orca（大家管不过来 agent）、Stably（AI 生成太多 junk code，测试跟不上）、线上活动直播（赶上疫情尾声，App Store 上就有陌生人找上门）。

## 八、taste 与两个"开悟点"

1. **以自己作为标准用户**：犹豫不决时，就试一下能不能提升自己团队的效率。她同时是标准用户、团队协作者、卖过大公司产品的人、又是快速迭代团队——"虽然大家可能不喜欢，但它至少提升了我们的效率，这恰恰可能最后是一个非常好的结果。"
2. **不要 fight against 现有产品，要 build on top of it**：产品分化成"general coding agent"和"在现有 UI 里加 chat box"两类，后者 context loss 太多。她的判断是"好的 taste 还是可以给你一个很大的领先机会"——即使"现在 AI 捏一个就可以了"，未来一年内做好产品仍需要大量时间和 token 的打磨。

## 九、世界观与机会判断

**乐观的前提是"AI 与人互补"**。两年前她也认为 AI 会取代人类（"蒸汽机取代体力劳动，至少还有脑力；现在 AI 取代脑力，那我还有什么用"），后来发现"脑力不是一个简单的维度"——**Orca 就是虎鲸，它是一个聪明的动物，它的 intelligence 和人的不一样**。由此她推出一个社会判断：**财富分配是否恶化，取决于人和 AI 的智能是否互补**——若互补，"哪怕是我们觉得比较愚蠢的人，他都能提供一个 AI 达不到的智能"，分配形态会延续；若不互补，大部分人会被掌握 AI 的少数人视为无价值。

访谈者 partially agree：人确实不可替代，但**"我们在教育的过程中，过度强调了那些可以被 AI 取代的东西，而人的真正独特的东西是没有强调的"**——工业革命之后把人打造成了标准件，而标准件最容易被取代。他看好在 AI native 世界里长大的下一代会反过来强调 craft、兴趣、passion。

**三个创业机会**：

| 方向 | 她的判断 |
|---|---|
| **2C** | B2B 并没有因为 AI 加速，反而**采购更慢**（反复衡量买多少 AI usage，签了三个月又想解约）；2C 的 ROI 变好（一个人一个月能做好多个 APP）、**付费意愿提高**（免费补贴模式难以为继）。但要分清**零和型**（跟 TikTok 抢时间）和**增长型**（以前做不到的事，iPhone 时代的 Uber / Airbnb） |
| **硬件** | 国内的先天优势，供应链不是美国短期能追上的；软硬结合（PLAUD 是例子） |
| **算力 / 底层** | host model、self-host、找算力；**芯片到 token 之间的纯 software 优化层**（CUDA 之外的机会）。湾区 MacBook Air 高配脱销是她给的紧缺信号 |

补充：FDE / 技术服务方向可行但需求热点逐月漂移，必须持续 adapt；**传统行业（建筑等）机会在于"填沟"**——Anthropic 的产品设计模式与具体行业场景之间有巨大鸿沟，AI 对这些行业是纯 enable。

## 十、需要打折的地方

1. **利益相关**：访谈者为投资方，片中有两段自家口播。
2. **星数口径**：口述 4.9 万（录制时）、简介 7 万（上传时）、标题"七万星"——三者时间点不同，并不矛盾；但"估计这个视频发的时候你们就十多万了"明显偏乐观。
3. **团队规模**：口述"4 个人"，与 YC 公司页 employee 数不一致（页面滞后或已扩张），两口径并存。
4. **"90% profit margin""Anthropic 账单超过工程师工资""第一大开销是 Datadog"**：全部是口述 / 访谈样本，无公开数据。
5. **"用户试遍工具最后都选 Orca"**：留存观察而非对照实验，她自己也说没做科学实验、靠最后判断；同期同赛道的人里一定有人觉得不简单。
6. **"日更、每版上百个 PR"**：提交频率与日更节奏吻合（外部核对：2026-03-17 建仓、约 6 个月 1.1 万余次提交），但"每版上百 PR"无法逐版核验，且 **PR 数不是质量证据**。
7. **"400 个 feature、200 多个自动化"是个人工作流自述**，不构成普遍结论；[[02-主题/思维方式/hype 与伟大营销：内核立不立得住|hype 与伟大营销]] 里技术合伙人的批评（没做好 evaluation 就开很多 agents 会产生海量垃圾）在本片**没有被回应**。
8. **历史与文明尺度**："纺织技术出现时 80–90% 英国青年失业""处在朝一类文明的百分之一"均为口述未核实。
9. **"2C 付费意愿在提高"**："从很多数据看到"，未给来源。
10. **AI 与人互补、财富分配取决于互补性**：个人信念，她自己也承认"很多 AI 专家可能会出来打断我"。只记录，不背书。

## 十一、与已有笔记的关系

- [[02-主题/思维方式/hype 与伟大营销：内核立不立得住|hype 与伟大营销：内核立不立得住]] —— 本片是它的**原始访谈底稿**。那篇的判据是"产品对核心用户 technical insight 是否成立"，本片给出的正是 founder 视角的内核陈述：集成性 + 中立 + 日更 + 自己就是重度用户。**那篇列出的 7 条打折项，在本片里一条也没有被正面回答**，其中"降低门槛缺少证据""核心用户不到十分之一"两条，本片反而提供了反面素材（越强的工具越需要高投入的工作流）。
- [[02-主题/AI与LLM/Orca 与 Super Agent：编排层产品的两条路线|Orca 与 Super Agent：编排层产品的两条路线]] —— 同一产品的**另一个证据来源**：那篇基于官网与文档检索（未实测），记的是 Orca 当前的完整形态（27+ 种 CLI 智能体、伴侣 App、Orca Bots、MCP/hooks）。本片是 2026 年 8–9 月的创始人访谈，口径更早（只提 Claude Code / Codex / OpenCode / Pi / Devin），**两篇的时间差正好能看出这个产品的迭代速度**。那篇第 9 节的 worktree 机制讨论，则是本片"每个 feature 一个 worktree"的通用知识底座。
- [[02-主题/AI与LLM/Agent 信任曲线：验证、技能与硬约束（Lauren Tan 谈 GrokBot 工程实践）|Agent 信任曲线]] —— "并行度是信任的函数"。本片讲的是**并行度靠什么撑起来**（status 集成、搜索、自动化、handoff），那篇讲的是**并行度凭什么可信**（验证、技能、CI）。两篇合起来才是完整问题。
- [[02-主题/AI与LLM/极简 Agent 工作流：Markdown 与 Search、Document First 和邮件交接|极简 Agent 工作流]] —— 同一作者的上一条：上下文做成文件系统、检索交给 search。本片的"搜索做到极致"是同一思路的产品化版本。
- [[02-主题/工作方法/表演型工作（Fake Work）：结构成因、AI 的两面与求真的落点|表演型工作（Fake Work）]] —— "AI 先膨胀后贬值"：生成成本趋零后信号失效。本片的"每天上百个 PR、日更"是同一枚硬币的另一面。

**一个本片自己没说破的张力**：她把"中立"论证为长期护城河，但中立的前提是**大厂永远不把编排层做成标配**。而本片又承认 Codex 的 CLI 与 GUI 已经 on par、Claude Code 的 agent view 也在补齐——如果 first party 把 status 集成做到够用，中立性的溢价会被压缩。这与 [[02-主题/思维方式/判断新技术的五层框架与 hype 机制|五层框架]] 里"必须找到真正的比较对象"是同一个要求。

## 回查位置

| 时间点 | 内容 |
|---|---|
| 00:00 | 冷开场：5 个 Claude Code 就管不过来 / 400 多个 feature / 20 个 worktree / 十个里面九个失败 |
| 00:53 | 报星数 4.9 万；请她介绍产品 |
| 01:19 | Orca 是 ADE |
| 02:49 | "我们并没有自己的 harness"；一分钟上手 |
| 03:48 | harness 是一个 loop；ADE 建在 harness 之上 |
| 05:30 | TUI vs GUI：没有强 opinion，但 CLI 用户远大于 desktop |
| 06:49 | agent status 集成；集成性与中立性被低估 |
| 08:00 | 多 vendor 采购；skill 放公共目录 |
| 10:29 | handoff：Claude Code 用完切 Codex；企业侧 Anthropic 账单第一大 |
| 11:29 | 为什么不是 Anthropic / OpenAI 的 feature：迭代速度、同理心、incentive |
| 15:04 | generative UI；与 OpenCode、Pi 的差别：不逼用户做选择 |
| 18:00 | 灵感来源：Ghostty / iTerm 的三个 limitation |
| 19:45 | PTY 快照与 restore；性能优化 |
| 22:01 | 搜索：不是 agentic 搜索，是 index 搜索 |
| 23:46 | 让 agent 管 agent：Linear ticket → design doc → QA → PR + HTML report |
| 25:53 | 自动化：200 多个跑成 SOP；日更 release agent |
| 27:23 | token 成本；订阅补贴；每 provider 一两个 200 美元档 |
| 28:32 | plugin 与 skill；UI 型 plugin |
| 30:07 | 用户画像：personal project、炒股 automation、Cloudflare 工程师的 20 个 worktree |
| 32:19 | （口播）超线性学院推广 |
| 32:53 | 创业经历：2016 毕业 → 量化 → Google |
| 34:52 | 第二个点子 Stably；DevTool 向 general coding 坍缩 |
| 35:39 | 让 Claude Code 去 prompt Seedance 做 video editing |
| 38:00 | 留存率；试遍工具最后留在 Orca |
| 41:00 | Leverage Marketing：给 Claude Code / Codex 点赞 |
| 42:00 | 执行力：把各方面都打通 |
| 43:26 | 深访 100 个人 |
| 44:26 | 三个问题；The Mom Test |
| 44:39 | Michael Seibel 的标准 |
| 45:51 | 直接问；第一大开销是 AI，之前是 Datadog |
| 47:44 | feedback loop：没做科学实验，最后决定权在四个人 |
| 48:30 | product sense 两个开悟点 |
| 52:00 | 三个项目起步都有 inbound；造词 ADE 换 GitHub 流量 |
| 54:11 | Orca = 虎鲸；AI 与人互补 |
| 54:56 | 一类文明；财富分配取决于互补性 |
| 57:00 | 访谈者 partially agree：教育过度强调可被取代的东西 |
| 58:01 | 三个创业机会：2C、硬件、算力 |
| 01:02:42 | 黄仁勋 Five Layers Cake；CUDA 之外的优化层 |
| 01:04:06 | 传统行业：填沟 |
| 01:06:06 | （口播）AI Builders 课程推广 |
