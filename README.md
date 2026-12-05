# Agent Learning

Agent 源码学习入口。9 个项目通过 Git 子模块直接引用原仓库，按学习重点分为四类，保留原作者、提交历史和许可证。

点击项目目录即可在 GitHub 阅读已同步提交的代码；各表格右侧链接直接打开原仓库。目录分类按主要学习用途划分，部分项目同时涉及 Agent、记忆和工具等多个领域。

## 01 从零实现 Agent

目录：[01-from-scratch](./01-from-scratch)

| 项目 / 已同步代码 | 学习重点 | 原仓库 |
| --- | --- | --- |
| [pi-from-scratch](./01-from-scratch/pi-from-scratch) | 从零实现 Pi 风格的编程 Agent，学习核心运行机制。 | [SaladDay/pi-from-scratch](https://github.com/SaladDay/pi-from-scratch) |
| [claude-code-from-scratch](./01-from-scratch/claude-code-from-scratch) | 从零构建 Claude Code 风格的编程 Agent。 | [Windy3f3f3f3f/claude-code-from-scratch](https://github.com/Windy3f3f3f3f/claude-code-from-scratch) |
| [claw0](./01-from-scratch/claw0) | 循序实现 Agent Loop、工具、会话、渠道、网关与调度。 | [shareAI-lab/claw0](https://github.com/shareAI-lab/claw0) |

## 02 Agent 应用

目录：[02-agents](./02-agents)

| 项目 / 已同步代码 | 学习重点 | 原仓库 |
| --- | --- | --- |
| [Codex](./02-agents/codex) | OpenAI 的终端编程 Agent，学习实际工程实现。 | [openai/codex](https://github.com/openai/codex) |
| [Hermes Agent](./02-agents/hermes-agent) | 通用个人 Agent，学习工具、技能、记忆与多渠道交互。 | [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) |

## 03 记忆与上下文

目录：[03-memory-and-context](./03-memory-and-context)

| 项目 / 已同步代码 | 学习重点 | 原仓库 |
| --- | --- | --- |
| [Mem0](./03-memory-and-context/mem0) | 为 Agent 和应用提供可持久化的记忆层。 | [mem0ai/mem0](https://github.com/mem0ai/mem0) |
| [MemGPT / Letta（现行 Letta Code）](./03-memory-and-context/memgpt-letta) | 沿用 MemGPT / Letta 路线的现行 Agent 实现，关注持久记忆与跨会话状态。 | [letta-ai/letta-code](https://github.com/letta-ai/letta-code) |
| [OpenViking](./03-memory-and-context/openviking) | 面向 Agent 的上下文数据库，组织记忆、知识与技能。 | [volcengine/OpenViking](https://github.com/volcengine/OpenViking) |

## 04 评测

目录：[04-evaluation](./04-evaluation)

| 项目 / 已同步代码 | 学习重点 | 原仓库 |
| --- | --- | --- |
| [DeepEval](./04-evaluation/deepeval) | LLM 应用与 Agent 评测框架。 | [confident-ai/deepeval](https://github.com/confident-ai/deepeval) |

MemGPT / Letta 说明：旧仓库 [`letta-ai/letta`](https://github.com/letta-ai/letta) 已将现行代码入口指向 Letta Code；本仓库按你的选择引用并更新 [`letta-ai/letta-code`](https://github.com/letta-ai/letta-code)，不跟踪旧实现的 `archive` 分支。

## 自动更新

GitHub Actions 每天北京时间 **09:17** 检查这 9 个项目在 `.gitmodules` 中配置的默认分支。有新提交时，自动更新子模块引用并提交；没有更新时不产生提交。GitHub 调度可能延迟。

此流程在 GitHub 云端运行，无需电脑开机或启动 Codex。同步时使用浅克隆获取代码引用，不执行项目代码，也不安装其依赖。本仓库只保存项目引用与导航，不复制原项目文件。

需要立即同步时，打开 [Actions → Update upstream references](https://github.com/lovits/agent-learning/actions/workflows/update-submodules.yml)，点击 **Run workflow**。
