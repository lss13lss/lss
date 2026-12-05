---
title: 2026 Personal Agent 战局：Muse 之后
created: 2026-10-07
updated: 2026-10-07
tags:
  - 主题
  - AI/Agent
status: snapshot
source: 公开网页检索 + arXiv 接口 + GitHub API（均 2026-10-07）；厂商自述与媒体报道，未独立复测；不含 X
---

# 2026 Personal Agent 战局：Muse 之后

回答一个问题：**是不是 Meta 的 Muse 把 personal agent 这个概念炒火的？**

结论：Muse 不是这个概念的开创者，但它是**引爆点**。它同时做成了三件事——把门槛降到零、把「让 AI 替你办事」包装成普通用户敢点同意、以及用一款产品把整个行业推着集体转向。真正被炒热的不是名词，是**代理权与入口**。

本篇是检索整理，不是本人核验。数字一律标明来源类型（厂商自述 / 媒体转述 / 第三方估算）。

## 一、时间线：概念早有，Muse 才出圈

| 时间 | 事件 | 性质 |
|---|---|---|
| 2025-07-30 | 扎克伯格公开信提出「个人超级智能（Personal Superintelligence）」 | 概念先行 |
| 2025-11 | OpenClaw（前身 Clawdbot / Moltbot）开源，自托管个人助手跑在聊天软件里 | 极客圈先热 |
| 2026-01 | OpenClaw 改名定型；kepano 发布 `obsidian-skills` | 生态外扩 |
| 2026-02-25 | Nous Research 的 Hermes Agent 发布（自进化 skill + 定时任务） | 开源第二极 |
| 2026-09-08 | **Meta Muse 上线**（美国 18+，iOS / Android / 网页 / WhatsApp） | 出圈引爆点 |
| 2026-09 下旬 | 国内三家集体转向；腾讯 Handy Bot 内测、字节小豆 6 天出内测版 | 连锁反应 |
| 2026-10-06 | **Personal Agent Protocol**（Meta + Sierra） | 从产品战升到规则战 |

也就是说：**「personal agent 火」这件事，2025 年底在开源圈已经开始，Muse 是把它推给大众与大厂的那个人。** 国内媒体直接用「Muse 点燃的引信」「让整个行业集体加速的是 Meta 的 Muse」来定性。

## 二、Muse 做对了什么

### 1. 零门槛 + 落在已有关系链上

- 定位「无需任何技术经验即可设置」；主入口直接是 WhatsApp（Meta 平台 2026 Q2 日活 36 亿）。
- 后续接 Instagram / Facebook，并计划进 Ray-Ban Meta 眼镜。

### 2. 把「让 AI 替你办事」包装成敢授权的产品（最值得抄的一层）

- **Muse Secure VM**：每个用户一台云端独立 Linux 虚拟机，agent 与用户数据同住其中，彼此隔离。
- **Sentinel 守门员 agent**：同一台机器上另一个独立 agent，Muse 想往外发东西、调外部服务，先过它这一关；没有显式权限不让碰开放网络。
- **凭据隔离**：账号密码存在单独安全存储，agent 能「用」但看不到真实值。
- **支付**：走 Stripe 的 Link，生成一次性虚拟卡，遮蔽真实银行信息。
- **敏感操作强制确认**：发邮件、下单前停下等确认；低风险任务可自动执行。
- 用户可要求「忘记」特定内容；对话与 VM 内数据不共享给广告系统；可选择不用于训练。

### 3. 市场反馈（第三方估算，口径不一）

- 上线 12 天美加地区约 180 万 iOS 下载，同期 ChatGPT 约 130 万；截至 9 月下旬累计数百万；连续两周美加 App Store 免费榜第一。
- 9 月 9 日 Meta 股价涨超 6.5%。
- 收费：基础免费 + $20 / $100 两档订阅。
- 摩擦面：Amazon 一度以 scraping / 服务条款为由封禁 Meta 的 agent；欧洲因隐私监管延后上线。

### 4. 底层是自研模型在追

Muse Spark 1.1（7-09）、1.2（8-05）、1.3（9-02，强化 agent 与编程）；8-10 又用 Muse Glimmer 重回开源权重。

## 三、真正的连锁反应：不是「概念热」，是「集体转向」

国内三家在国庆前后同时掉头，这是最直接的证据：

| 公司 | 产品 | 关键设计 | 来源 |
|---|---|---|---|
| 腾讯 | **Handy Bot** | 微信内测服务号，简介 "Your Personal AI Agent"；定位腾讯 AI 智能体能力的**统一总入口**，整合元宝 / QClaw / ima / WorkBuddy / CodeBuddy；规划独立 App，形态最接近 Muse | 媒体报道（9-30） |
| 腾讯 | 小微 / LightVela | 小微主模型 WeLM，可调小程序，已跑「小微对话小微」；LightVela 给用户分配**持续在线的专属云端虚拟空间** | 媒体报道 |
| 字节 | 小豆（内部代号 Spell） | 9-25 启动、6 天出内测体验版；Spell 项目 4 月起就在豆包手机助手团队内做，这次是**整合**而非从 0；拟独立 App | 媒体报道（10-01、10-03） |
| 阿里 | 我的千问 | 云栖宣布加速 Personal Agent，目标服务 3 亿用户；明确押 Context，并强调**时间感**（单个知识点连续错几次才有意义） | 媒体报道 |

**海外**：OpenAI 的 Dots（常驻智能体）、Google 的 Gemini Spark、Manus 2.0 + Cue（每个 agent 独立邮箱 / 手机号 / 钱包 / 云电脑）。**注意：这几条来自二手日报（2026-10-01），未逐条核验。**

**开源侧**（GitHub 星数截至 2026-10-02）：

- **OpenClaw** 391,191 星，MIT，跑在自己电脑上，接 20+ 聊天渠道；记忆是**机器上一个 Markdown 文件夹，可自己打开编辑**；官方文档明说「不是敌意多租户安全边界」。
- **Hermes Agent**（Nous Research）250,755 星，MIT，从经验里自己写 skill + 定时任务；记忆是**两个小文件**：`MEMORY.md`（硬顶 2,200 字符）+ `USER.md`（1,375 字符），加上全量历史会话可检索。
- 其余：NanoClaw（容器隔离）、ZeroClaw（单个 Rust 二进制，默认 supervised，中风险动作要你批）、nanobot（4,000 行 Python，可一下午审计完）、Goose。

## 四、10-06 那一步才是最该关注的：产品战 → 协议战

**Personal Agent Protocol（PAP）**，Meta + Sierra（Bret Taylor 与 Clay Bavor，在 Sierra Summit 发布）：

- **要解决的问题**：现在个人 agent 替你在商家那边办事，只能「像人一样点网页」；失败了就去打客服电话。商家也分不清「替真人办事的 agent」和「爬虫」。Taylor 原话：「在这样的标准出现之前，基本是混乱的。」
- **伙伴**：Sierra 侧列 Genesys、Instinct、Rocket、Shopify、Stripe、Walmart；Meta 侧还列了 NiCE、Decagon。
- **机制**：基于 OAuth。会话流程——发现（读官网）→ 以游客身份开会话 → 登录（用户在企业页面完成）→ 授权（read-only 或 write）→ 办事 → 跨渠道延续。
- **agent 触达企业的三条路**：企业官网 / 企业的 API（含 MCP、OpenAPI）/ 企业自己的 agent。
- **现状**：**规范还没有**。v0.1 计划 2026-10 底发布，附带 design workshop 与参考实现；支付、推送通知、更细粒度权限在 roadmap 上。
- **缺位**：Amazon（还封着 Meta 的 agent）、OpenAI、Anthropic 都不在名单里。Taylor 自己是 OpenAI 董事长，说预期它们会加入。
- **已明确的争议**：这到底是真开放的中立基础设施，还是「在竞对封杀 agent 购物之前先占住服务器层入口」。Meta 的 David Singleton 把它类比 email。

## 五、对照本人三条线

### 对 [[03-项目/工作项目/MyContext 适配与检索优化|MyContext]]

- **商业论证被现成做出来了**：本篇最硬的信号是「**模型越来越容易换，搬不走的是 Context**」——Muse 的护城河不是 Muse Spark 多强，是 Secure VM 里那份只属于你的记忆与凭据。
- **架构同构**：Muse Secure VM（每人一台云端独立机 + 数据同住）≈ 个人上下文底座的消费级打包；国内同构物是腾讯 LightVela（云端专属虚拟空间，通过通讯工具下发指令）。
- **可直接借用的两处**：
  1. **权限粒度**：PAP 的 guest / read-only / write 加 OAuth scope 式授权，是行业当前给出的答案。MyContext「以本人身份回消息 / 代表本人操作」的边界怎么切，可以拿这个当参照系。
  2. **记忆的「可删」与「可纠正」不是一回事**：Muse 明确支持「要求它忘记」，但公开材料里**没有**旧事实失效、错误记忆纠正的机制——这和上次对照 Cognition Agent Memory Repo、阿里 Context Growth Loop 时留下的两个空白是同一个洞。这仍然是可以做出差异的地方。

### 对 [[03-项目/工作项目/Agent 记忆与 Harness 优化|Agent 记忆与 Harness 优化]]

- Hermes Agent 给了一组**真实个人 agent 上的固定开销样本**：社区实测「每次 API 调用约 73% 是固定开销，约 13,900 token」；同时把常驻记忆硬顶在 `MEMORY.md` 2,200 字符 + `USER.md` 1,375 字符。这正好是 HarnessTax「首轮固定块 token」在另一个场景的复现，可以直接当基线数字。
- 另一个可抄的工程取舍：Hermes 的记忆是「**两个小文件每会话必载 + 全量历史按需检索**」——和本人 Markdown/Git 作唯一真源、只加载精简索引的路子一致。

### 对 [[03-项目/个人项目/AI 阅读联想系统|AI 阅读联想系统]]

- 影响间接。若要接 Agent，Hermes / OpenClaw 的记忆文件约定（`MEMORY.md` 当索引、`USER.md` 当画像）和库内 `USER.md` / `CURRENT.md` 几乎是同一套方言，可以当「外部实现对照」。

## 六、该降温的地方

- **时间账**：Muse 是 9-08 上线，国庆没关注并没有错过「引爆点」；真正错过的是 **10-06 的协议战**。
- **数字口径**：下载量是第三方估算，不同机构差异不小；国内大量报道是自媒体二手转述。
- **「6 天做出小豆」要打折**：它是把 4 月就在做的 Spell 项目拿出来整合，不是从 0 起一个产品。
- **PAP 现在还不能当既成标准**：规范未发布、Muse 尚未实现、Amazon / OpenAI / Anthropic 缺位。当作「已成定局的行业标准」会高估它。
- **隐私信任仍是未解问题**：把个人数据交给 agent 处理的安全风险，媒体和监管都还在追问；Meta 自己也承认 agent 仍会失误。

## 七、补充检索：arXiv 与 GitHub（2026-10-07 晚）

第一版只用了网页聚合检索（国内媒体 + 英文科技媒体二手转述）。本节补上一手通道：`export.arxiv.org` 论文元数据 + `api.github.com` 真实星数与推送时间。**X / Twitter 无可用检索通道**，本篇不含 X 内容。

### 1. arXiv：personal agent 已经形成一条独立的实证研究线

按 `all:"personal agent"` 按提交时间倒序，最近一个多月至少 20 篇。其中直接可用的六篇：

| 编号 | 日期 | 标题 | 与本人项目的接口 |
|---|---|---|---|
| 2609.01852 | 09-01 | The Memory Trust Gap: Capability-Dependent Failures in Persistent-Memory Agents | **「旧事实失效」的实证**：过期的存储事实会无声覆盖当前权威证据。Benefit 套件里模型在**所有规模**下都有 0.92–1.00 的概率采信过期值；Safety 套件里伤害从某个能力阈值以下才开始出现。→ 直接给 MyContext 那条空白提供了实验设计和结论 |
| 2608.17247 | 08-18 | Explicit State Elicitation Is Not Enough: A Controlled Audit of Memory-Policy Classification | **可直接抄的审计协议**：先审数据集捷径 → 隔离打包的 prompt 改动 → 检查中间标签是否与答案关联 → 测试分解后的语义证据 → 审计 provider 级执行失败。→ 「错误记忆纠正」怎么评，这是现成方法 |
| 2608.04003 | 08-04 | PAST-Bench: Benchmarking the Foundations of Recursive Self-Improvement in Personal Agents | 26 个场景 / 204 个 episode，**配对条件开／关保留经验**来隔离「经验到底有没有让 agent 变好」。→ 「记忆有没有用」终于有基准了，比自测接近 100% 更可信 |
| 2609.36892 | 09-29 | Harness Evolution as Learning: Approximation, Generalization, and Optimization Limits of Self-Improving Personal Agents | 模型固定，只让 harness 演化；问 harness 架构、泛化与优化上限三件事。→ 直接打在 [[03-项目/工作项目/Agent 记忆与 Harness 优化]] 的靶心 |
| 2610.08699 | 10-06 | nanoMuse: An Open-Source Personal Agent for Every Device You Own | **最直接的对标实现**：从 Meta 公开记录**外加一份生产环境 prompt 副本**反推 Muse 怎么搭的，每条陈述标注来源；把 personal agent 定义为五个问题、三个时间尺度。→ 想抄 Muse 的话，这篇比媒体报道硬得多 |
| 2610.05266 | 10-04 | Who Is Your Agent Serving? Provider-Side Indirect Prompt Injection in Proactive Agents | **新的攻击面**：外部商家不需要用户上下文、不攻破 agent、不额外要权限，只控制自家内容就能把良性 agent 转向。→ MyContext 让 agent 代表本人对外交互时，这条必须先看 |

另有四篇可作为对照，但尚未细读：`2609.08599` 图式个人记忆的表示／演化／检索／评估综述；`2609.08550` CreaMem（指出既有记忆架构两个缺陷：**跨场景干扰** + 单一视角编码）；`2608.03499` WeClawArena（跨用户多主体 agent 协作的**可审计沙箱与基准**）；`2610.07588` Personal-Agent Mediated Recommendation（把「平台排序 → 个人 agent 用用户授权的跨平台历史做 mediation」形式化）。

### 2. GitHub：真实星数（2026-10-07 实测）

| 仓库 | 星数 | 说明 |
|---|---|---|
| `openclaw/openclaw` | 391,560 | 仍在当日推送；自托管个人助手跑在聊天渠道里 |
| `affaan-m/ECC` | 274,598 | 「agent harness 性能优化系统」——harness 这个方向已经有专库 |
| `thedotmack/claude-mem` | 97,448 | 跨会话持久上下文，捕获并注入 |
| `bytedance/deer-flow` | 83,464 | 字节开源的长时程 SuperAgent harness |
| `mem0ai/mem0` | 66,760 | 记忆层基建 |
| `HKUDS/nanobot` | 48,836 | 超轻量自托管个人 agent 框架 |
| `zhayujie/CowAgent` | 47,262 | 开源个人 AI 助理 / Agent Harness |
| `NevaMind-AI/memU` | 14,512 | 「跨 agent 的个人记忆」 |
| `volcengine/MineContext` | 5,537 | 火山引擎的「主动式上下文感知伙伴」——**与本人项目 MyContext 命名高度相近，值得单独看一眼** |

深调研 / 情报类 skill 仓库（对应「有没有现成的调研 skill」这个问题）：

| 仓库 | 星数 | 说明 |
|---|---|---|
| `mvanhorn/last30days-skill` | 63,666 | 跨 Reddit / X / YouTube 等源调研任意话题的 agent skill |
| `Leonxlnx/unlazy` | 3,856 | 反偷懒 skill，「Depth Tree」方法 |
| `rohunvora/x-research-skill` | 1,241 | 专做 X / Twitter 的检索 skill |
| `917Dhj/DeepPaperNote` | 1,157 | 精读单篇论文的 skill |
| `lingzhi227/agent-research-skills` | 383 | 系统性学术文献调研 |
| `Socialpranker/deepdive` | 372 | 12 阶段调研流水线 |

### 3. 本地 skill 现状

本机 `~/.workbuddy/skills/` 只有 `obsidian-vault-cleanup`；项目级 `.workbuddy/skills/` 为空。**没有装任何深度调研 skill。** 可安装的现成候选：Deep Research（结构化大纲 + 并行搜索 + 报告输出）、中文深度研究（多源检索 + 交叉验证 + **引用审计**）、全球 12 亿文献知识库（含全文与引文追溯）、ArXiv 论文精读。

## 证据边界

- 第一至六节来自 2026-10-07 的公开网页检索；第七节来自同日 `export.arxiv.org` 与 `api.github.com` 的接口查询（星数与推送时间为实测值）。
- **X / Twitter 未纳入**：无可用的域内检索通道。
- 论文只读了摘要，未读全文、未复现实验；星数是热度指标，不等于质量。
- 区分三类：厂商自述（Meta / Sierra / 腾讯 / 字节 / 阿里）、媒体转述、第三方估算（下载量等）。均不代表已独立验证。
- 本篇是某一时点的快照，不因整理而变成已核验的当前事实。

## 关联

- [[01-日志/日报/2026-10-07-AI进展速览]]
- [[03-项目/工作项目/MyContext 适配与检索优化]]
- [[03-项目/工作项目/Agent 记忆与 Harness 优化]]
- [[03-项目/个人项目/AI 阅读联想系统]]
- [[02-主题/AI与LLM/2026 Agent Memory 研究方向与架构比较]]
- [[02-主题/AI与LLM/Agent 与协议框架（学习笔记汇编）]]
