---
title: Orca 分屏协作：Codex 规划，OpenCode Go 执行
aliases:
  - 体系一
  - GPT 和 DeepSeek Flash 1214 协作
tags:
  - AI/Agent
  - AI/开发工具
  - AI/使用方法
status: active
created: 2026-12-26
updated: 2026-12-26
---

# Orca 分屏协作：Codex 规划，OpenCode Go 执行

在 Mac 上打开 **Orca → 项目工作区 → Codex CLI**，用 GPT 正常讲需求。GPT 负责定方案和验收，适合独立完成的部分交给右侧的 DeepSeek Flash 1214。中途无需手动搬运上下文或盯着进度。

> [!example] 可以直接这样说
> 按体系一执行。你先定验收标准，让 Flash 给解析器补空输入和重复记录的测试，只改测试文件。跑完后你核对结果，告诉我还有哪些边界没覆盖。

| 想怎么做 | 在哪里操作 |
| --- | --- |
| 让 GPT 判断是否需要协作 | 在 Orca 的 Codex 里正常提需求。复杂任务优先派发，简单问答、轻量改动和只要方案时直接处理 |
| 明确派给 Flash | 在需求前加「按体系一执行」或「交给 Flash」 |
| 本次全程由 GPT 完成 | 加一句「只用 GPT」 |
| 简单任务完全走 Go | 单独打开 OpenCode，选 `opencode-go/deepseek-v4.1-flash` |

## 派发后，什么时候需要看右边？

左侧 GPT 说明目标、可修改范围和验收条件。右侧 Flash 自己读代码、实现、跑测试、修复常规错误。GPT 派完就结束这一轮，Flash 遇到关键阻塞或完成任务时由 Orca 唤醒 GPT。**左侧暂时停下来，右侧仍在执行，是正常现象。**

右侧完成后保留。下一次同一 Codex 会话可以复用这个空闲窗格，也会延续其中的上下文。想隔离任务就说「这次用独立标签页」。已有其他分屏时，脚本会保留原布局，另开标签页。没有看到右侧窗口时，先看 GPT 的派发回执。

## 为什么把规则放在 Codex 侧

目标是把 Plus 额度留给规划和关键判断，让 Go 承担反复读文件、运行测试和排错。GPT 处理回报、回答阻塞问题和验收仍会消耗额度。因此默认一次派一个完整任务，只回传改动、测试证据和风险，避免定时轮询和整段日志回灌。

Codex [原生子代理会继承主会话的服务商](https://learn.chatgpt.com/docs/agent-configuration/subagents)。这次由 [Orca](https://orca.dev/docs/cli/orchestration) 协调两个 CLI，各用自己的订阅。`codex -p go` 则会把整个 Codex 会话切到 Go，不能代替 GPT 主导的分工。

双方都能看到官方的 `orchestration` 技能。个人分工规则只写在 Codex 侧，普通终端里的 Codex 和独立 OpenCode 会话不自动触发。单独使用 OmO 属于体系二，由自己另行配置。本次未安装 OmO，派发脚本检测到已知 OmO 插件或角色时会暂停。

## 12 月 26 日实际验证了什么

| 本机联调 | 结果 |
| --- | --- |
| 文件处理 | Flash 将 7 条合成记录按 ID 去重，保留最后一条，再按颜色求和。GPT 独立复算，蓝 11、红 10、绿 4，结果一致 |
| 分屏和回传 | 右侧 Flash 算出订单总额 90 元，退款 15 元，实收 75 元。Orca 自动唤醒左侧 GPT，验收后右侧仍保留且符合复用条件 |

第一次联调结束后终端自动关闭。第二次改为显式分屏并保留窗格。两次小任务验证了交接流程，**还没测出实际节省多少 Plus 额度，也没做过真实项目的效率对照**。后续可以沿用 [[02-主题/AI与LLM/用 Orca 管理多个 Agent：什么时候才需要我介入#一次小实验|原来的对照实验]]，同时记录会话切换次数、人工审阅时间和 Codex `/status` 的用量变化。

> [!info]- 本机配置与排查
> 2026-12-26 联调环境为 Orca 1.4.320、Codex CLI 0.179.0、OpenCode 2.6.6。依据为本次配置记录、两次 Orca 完成回执和 GPT 复核结果。
>
> - 默认分工在 `~/.codex/AGENTS.md`，由 GPT 按指令判断是否派发。
> - 操作规则在 `~/.codex/skills/orca-flash/SKILL.md`，脚本在同目录的 `scripts/dispatch.py`。
> - 在 Orca 的 Codex 会话里说「只检查体系一的派发条件，不启动 Flash」，让 Codex 执行 `python3 ~/.codex/skills/orca-flash/scripts/dispatch.py --check`。
> - 默认左右分屏。需要独立标签页时，派发脚本支持 `--tab`。同步这篇笔记不会同步 Mac 上的脚本或订阅登录状态。
