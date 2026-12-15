---
title: Orca 与 Super Agent：编排层产品的两条路线
aliases:
  - Orca vs Super Agent
  - Orca 与 Super Agent 区别
created: 2026-12-15
updated: 2026-12-15
tags:
  - 主题
  - AI/Agent
  - AI/架构对比
  - 来源/外部检索
  - 来源/对话澄清
status: researched-not-verified
source: 官网与文档（onorca.dev、super-agent.team）、第三方目录 intelligenttools.co、GitHub 仓库信息；2026-12-15 检索，未实际上手
related:
  - "[[Super Agent 三方对照：需求侧、系统侧与平台侧]]"
  - "[[DeepSeek Super Agent：架构、个人理解与纠偏]]"
  - "[[2026 Personal Agent 战局：Muse 之后]]"
  - "[[hype 与伟大营销：内核立不立得住]]"
  - "[[ADE 与多 Agent 编排：Orca 的中立定位、日更与 400 个任务]]"
---

# Orca 与 Super Agent：编排层产品的两条路线

> [!abstract] 一句话
> 两者是同一赛道里的两种形态：**Orca 是工作台**（你坐在电脑前，和多个编程智能体并行协作），**Super Agent 是遥控器 + 值守班底**（你不在电脑前，也能指挥多台机器上的智能体干活）。都不卖模型，都用你自己的订阅。

> [!info] 先消歧
> 这两个名字都有多个同名产品，本篇只讨论：
> - **Orca** = Stably AI（Lovecast Inc.）的开源桌面智能体 IDE，官网 onorca.dev
> - **Super Agent** = super-agent.team 的常驻智能体团队，个人开发者 Johnson Kerat 的产品
>
> 容易混淆的另外几个：**DeepSeek Harness 团队的 `dsh-superagent`**（MIT 研究原型，非正式产品，见 [[DeepSeek Super Agent：架构、个人理解与纠偏]]）；做安全方向的 superagent.sh（YC W24）；以及 orcaagent.dev 的 Orca Agent（DeepSeek 原生终端编程智能体）。本篇不涉及它们。

> [!warning] 证据等级
> - **A｜官网与文档直接表述**：产品定位、功能列表、定价、许可。
> - **B｜第三方目录与媒体**：GitHub star 数、团队规模、公司背景。
> - **C｜本篇推论**：选型判断、"可叠加"的推测。
>
> 本篇为检索整理，**两款产品均未实际上手测试**。两者迭代都很快，功能与价格以官网为准。

---

## 一、分别是什么

| | **Orca** | **Super Agent** |
|---|---|---|
| 官网 | onorca.dev | super-agent.team |
| 一句话 | 开源**桌面端智能体 IDE**：在隔离的 git worktree 里并排跑 Claude Code、Codex、Gemini CLI 等编程智能体 | **常驻在线的"智能体团队"**：把多台电脑上的 Claude Code / Codex / Grok 连起来，从任意浏览器、手机、微信派活 |
| 形态 | 桌面应用（macOS / Windows / Linux）+ iOS/Android 伴侣 App + `orca` CLI + 可选 SSH / 自建服务器 / 云 VM | Web 工作区 + 桌面端（作连接器）+ 本地守护进程 `crewbot` + 微信 / Telegram |
| 开发方 | Lovecast Inc.（d/b/a Stably AI），旧金山，YC 孵化（B） | 独立开发者 Johnson Kerat，Product Hunt 发布（B） |
| 许可 / 价格 | MIT 开源，**免费、无付费档**（A） | 免费版 + Pro $14.90/月，解锁 24 小时在线的 Super-Agent 助理（A） |
| 体量 | GitHub 约 7–9 万 star（B，第三方目录记录 71,810） | 极小（B，第三方目录记录 4 star） |
| 支持的智能体 | **27+ 种 CLI 智能体**，几乎任意能在终端跑的 agent（A） | **3 种**：Claude Code、Codex、Grok（A） |

## 二、核心功能

### Orca：为"多智能体"重做的一套 IDE

- **并行 worktree**（A）：每个任务一个独立 git worktree；同一个提示分发给 5 个智能体，比结果、合并胜者，不撞车
- **编排**（A）：Coordinator 智能体拆活、派给各 worktree 的 Worker、回收结果；`orca` CLI 让智能体自己也能驱动 Orca（`orca worktree create`、`snapshot`、`click`、`fill`）
- **双界面**（A）：Chat UI 与真实终端（WebGL 渲染、无限分屏）随时切换，上下文不丢
- **内嵌 Chromium + Design Mode**（A）：点任意 UI 元素，把它的 HTML、CSS、裁剪截图直接塞进智能体提示
- **diff 审阅与 Git**（A）：在任意 diff 行加评论回传给智能体；起草 commit / PR、处理 CI 失败；GitHub / Linear / Jira 原生集成
- **远程运行**（A）：SSH worktree、自建 Orca 服务器、云 VM；自动重连与端口转发，笔记本休眠也不停
- **伴侣 App**（A）：智能体完成时推送通知、锁屏读消息、发后续指令；查看 Claude / Codex 用量与限额重置时间
- **Automations + Orca Bots**（A）：定时跑 prompt（夜间依赖升级、每周工单分诊）；在 Slack / Linear / GitHub / Gmail / Sentry / Notion / Webhooks 里派活
- 暴露 MCP / hooks 让智能体反过来驱动 Orca（A）

### Super Agent：你不在桌前也能指挥的值班团队

- **多机汇聚**（A）：一条命令连接笔记本、台式机、云开发机；一眼看到哪台在线、哪台在干活、哪台在等你审批
- **专人专 bot**（A）：每个 bot 绑定一台电脑 + 一个项目目录 + 一套指令 / 技能 / 工具 / 审批级别；信任的 bot 问得少
- **远程审批**（A）：改文件、跑命令要许可时在浏览器或手机弹窗，任意设备第一个回答生效
- **任务看板**（A）：每次会话变成看板上一个任务，在跑的 / 完成的 / 等你的，一屏看清
- **随时插话 / 续跑**（A）：任务进行中可发新指令；说"继续"从原上下文恢复；一键停止
- **Super-Agent 助理（Pro）**（A）：24 小时在线，自动把请求分给合适的 bot，支持定时与规则，可在微信群 / Telegram 对话（群聊先"只观察"）
- **隐私边界**（A）：文件与工作留在你自己的机器（需开机），只有对话同步云端；`crewbot` 只做单向出站连接，不开端口

## 三、相似点

1. **都是"自带订阅"的编排层**（A）：不卖模型、不转售 agent、不做中间代理加价，你已有的 Claude Code / Codex 订阅直接用
2. **出发点相同**（C）：人只能盯 3–5 个窗口，两者都让你同时跑多个智能体而不必手动切终端——这与 [[Super Agent 三方对照：需求侧、系统侧与平台侧]] 里 spike 的"人舍不得关 Session"是同一个痛点
3. **工作留在你自己的机器上**，只同步必要信息（A）
4. **都提供移动端 / 远程审批**，离开工位也能放行改动（A）
5. **都支持定时自动化**，以及从 Slack / GitHub / IM 等入口派任务（A）
6. **都偏 MIT 开源 + 免费起步**：Orca 整体 MIT；Super Agent 的 crewbot 连接器 MIT（A）

## 四、定位差异

| 维度 | **Orca** | **Super Agent** |
|---|---|---|
| 本质 | **IDE 替代品**——你坐在电脑前和多个智能体"一起写代码"的完整环境 | **远程指挥 / 值守层**——你不坐在电脑前也能指挥多台机器上的智能体 |
| 主战场 | 单机（或自选远程）上的**深度开发体验**：终端、浏览器、diff 审阅、Git / PR | **跨多台机器的团队编排**：路由、任务板、审批、IM 触达 |
| 隔离方式 | 每个任务一个独立 **git worktree**（硬隔离，可并行比结果） | 每个 bot 绑一个**电脑 + 项目文件夹**（靠目录与权限隔离，不强调 worktree 竞争） |
| 智能体数量 | 27+ 种 CLI | 3 种 |
| 交互入口 | 桌面应用为主，伴侣 App、Slack / Linear / GitHub Bot 为辅 | **Web / 浏览器、手机、微信、Telegram** 为先，桌面端只是连接器 |
| 模式标签 | 开源完整产品、大社区、YC 公司（B） | 独立开发者作品、体量小、偏个人效率工具（B） |

## 五、怎么选（C，本篇判断）

| 你的场景 | 更合适 |
|---|---|
| 坐在电脑前深抠：审 diff、提 PR、在终端 / 浏览器里细看 | **Orca** |
| 想让 3–5 个智能体并行解同一问题、比结果 | **Orca**（worktree 硬隔离是杀手锏） |
| 用很多种 CLI 智能体（Cursor、Gemini、OpenCode、Kimi…） | **Orca**（27+ vs 3 种） |
| 手头有多台跑 agent 的机器，想统一指挥 | **Super Agent** |
| 想"扔个任务就走人，回来收结果"，在手机 / 微信上操作 | **Super Agent** |
| 想要一个 24 小时在线、会自己分活的助理 | **Super Agent**（需 Pro） |

**两者不冲突，甚至可能叠加**（C）：Orca 所在的那台机器照样可以被 Super Agent 派 bot。这一点没有验证，只是从两者的连接方式推出来的可能性。

## 六、与本库已有笔记的衔接

| 已有笔记 | 关系 |
|---|---|
| [[Super Agent 三方对照：需求侧、系统侧与平台侧]] | 那篇讲的是 **DeepSeek 语境下的 Super Agent 架构**（Router / Worker 双层、事件驱动、Thread 直通）与阿里云编排层、spike 需求侧的对照；**与本篇的 super-agent.team 产品不是同一个东西**。两篇共用"人只能盯 3–5 个 Session"这个出发点，但一篇谈架构，一篇谈产品形态 |
| [[DeepSeek Super Agent：架构、个人理解与纠偏]] | `dsh-superagent` 原型的逐条核验；本篇消歧部分引用其结论，不复述 |
| [[2026 Personal Agent 战局：Muse 之后]] | 产品竞争与入口战视角；本篇的两款产品属于"个人开发者侧的编排层"这一细分 |
| [[hype 与伟大营销：内核立不立得住]] | 那篇把 Orca 判为 **good design**（对核心用户 technical insight 成立，但核心用户不到十分之一）。本篇只做形态对照，**不构成对 Orca 是否 hype 的独立验证**——那篇已列出"降低门槛缺证据""利益相关未充分披露"等需要打折的地方 |

**一处需要明确的差异**：本篇的 Orca 与那篇 hype 视频里的 Orca 是同一个产品（Stably AI 的桌面 IDE），但本篇的 Super Agent 与那两篇 Super Agent 笔记（DeepSeek / 阿里云）**同名不同物**。

## 七、仍待核验

- 两款产品均未实际上手；Orca 的 27+ 智能体支持深度、Super Agent 的多机稳定性都只有官网自述。
- GitHub star 数与团队规模来自第三方目录（intelligenttools.co），未用 GitHub API 复核。
- Super Agent 体量极小（第三方记录 4 star），长期维护与 Pro 服务的可持续性未知。
- "两者可叠加"是推论，未验证。
- Orca 的公司收入模式未公开（其 ToS 只说明软件 MIT、在线服务另行提供）。

## 八、来源索引

1. Orca 官方文档（What is Orca? / 支持的智能体 / 更新日志）：onorca.dev/docs
2. Orca 服务条款（Lovecast Inc. d/b/a Stably AI，MIT 许可、在线服务范围）：orca.dev/terms
3. Orca README（中文版，功能清单与安装方式）：github.com/stablyai/orca
4. Super Agent 官网与 crew 页：super-agent.team
5. Super Agent 桌面端说明（intelligenttools.co 工具目录，2026-11-07 更新）
6. 第三方对比页 Orca vs Super Agent（定价、star 数、最近提交时间）：intelligenttools.co/compare/orca-vs-super-agent
7. MakerHunt / AITNT 产品页（创始人自述、Pro 定价）

> 本篇为外部检索整理，未部署、未实测。2026-12-15 整理。

---

## 九、对话补充：worktree 到底解决了什么（2026-12-15）

> [!note] 本节性质
> 本节是 2026-12-15 对话中逐步澄清形成的理解，由助手整理、用户确认。其中 **git worktree 机制属于通用知识（确定）**，**Orca 的产品行为依据官方文档（未实测）**。

### 9.1 三层结构：Orca 卖的不是"切换界面"

| 层 | 解决什么 | 三个终端 + vault | Orca |
|---|---|---|---|
| ① 共享上下文 | 背景接不接得上 | **已具备**：vault + AGENTS.md + 记忆 | 不解决，靠你自己接 |
| ② 执行隔离 | 同时改会不会撞车 | 无：同一工作树，后保存的覆盖先保存的 | **核心**：每任务一个 worktree |
| ③ 审阅回收 | 改完怎么挑怎么合 | 手动：自己 `git diff` 逐个看 | **核心**：行级评论回传 + 合并 |

**结论**：切换窗口是最不值钱的部分，三个终端本来就有。Orca 真正花力气的是 ②③。

### 9.2 用一次笔记整理来看差别

场景：把库里 4 篇贝叶斯笔记合并成 1 篇主线 + 改 `02-主题导航.md` + 改 `06-素材/视频转写素材索引.md`。三份活：活 A 合并正文并删旧文件，活 B 改导航页，活 C 改素材索引。

**三个终端会怎样**：

- 活 A 删旧文件时，活 C 还在往索引里写这些文件的链接 → 链接悬空
- 活 B 与活 A 对"4 条并 1 条还是保留对照"判断不一致 → **谁后保存谁覆盖，且是静默的**
- 中途想纠偏要切窗口 Ctrl+C，另一个可能已经跑完提交了

**Orca 会怎样**：三份活各进一个 worktree，互相看不见；一屏看三份 diff；在导航页那行写评论直接回传给对应 agent；冲突在合并那一刻显式弹出，而不是悄悄覆盖。

`02-主题导航.md` 正是本库记录的高频冲突点（远端重构 vs 本地新增分类，需手动保留双方），也是这套机制最能救的场景。

### 9.3 worktree 的准确机制

- **不是三个独立 git 仓库，是同一个仓库的三个工作目录**，共用同一个 `.git` 对象库
- 每个 worktree 检出**不同分支**（git 规则：同一分支不能被两个 worktree 同时检出）
- 共享对象库 ⇒ 任一棵树提交的 commit（**含未推送的**）另外两棵立刻可见
- **"看得到" ≠ "已经在手里"**：B 提交后，A 的工作目录仍是 A 自己的版本，要显式取用

| 想做什么 | 命令 |
|---|---|
| 看 B 改了什么 | `git -C <B路径> diff` / `git log branchB` |
| 只取 B 某一个 commit | `git cherry-pick <sha>` |
| 只要 B 某个文件的版本 | `git show branchB:02-主题导航.md` |
| 把 B 整个并进来 | `git merge branchB` |

补充三点：

1. 跨树访问**默认不发生**，要显式发起。Orca 的 Coordinator / Worker 编排做的就是这件事——建子 worktree、派任务、回收结果。
2. **不要读对方的半成品工作目录**。稳妥做法是等对方完成，或只取已 commit 的内容。
3. 共享对象库的另一好处：不用各自 clone 一遍，vault 体积大时省空间。

### 9.4 不是长期分支，是一次性工作区

Orca 文档的设计假设是**工作树一次性**：默认给智能体预填跳过权限的启动参数，理由是"在自己的检出里运行的智能体可以实验，而你在合并之前可以挑选或丢弃差异"。

生命周期：建出来 → 智能体随便折腾 → 看 diff → 要么合并、要么整个丢掉。

所以它与"我自己维护三条长期分支"的差别**不在 git 能力，而在管理成本**：建删 worktree、prune、状态可见性（哪个在跑、哪个在等你批）、一键丢弃——这些它替你管。

### 9.5 与本库已有认知的衔接

[[Super Agent 三方对照：需求侧、系统侧与平台侧]] 里 spike 区分过两种接续方式：**靠 Session 接续** vs **靠工作产物接力**。本库的 vault + AGENTS.md 属于后者（靠读笔记和记忆接力，不共享执行会话）；Orca 属于前者（它管会话与 worktree 本身）。**两者不是替代关系，是不同层。**

### 9.6 对我当前场景的判断（待验证）

- 日常的转写沉淀、读书笔记属于"读同一套背景、各写各的产物"，不同时改同一批文件 → **Orca 的隔离层用不上**，单线程一个 agent 足够
- 真正用得上的场景：多篇笔记合并重构、同时改导航页与索引这类会撞车的整理
- 验证方式：下次整理那 4 篇贝叶斯笔记时开三个终端试一次，看是否真会踩到 9.2 里的问题
- [[hype 与伟大营销：内核立不立得住]] 说的"第二层价值"（让普通人看到高手怎么用 AI）在本次对话里得到印证：Orca 对我当前的主要价值可能是"界面告诉我可以这么用"，而不是效率工具
