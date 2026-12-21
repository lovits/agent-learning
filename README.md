# Agent Learning

AI Agent 相关开源项目收藏与源码学习导航。

本仓库集中整理 Agent 领域的开源实现、入门教程和基础工具，方便按主题查找项目、阅读源码和对比不同实现。收录内容围绕 Agent 的构建与应用，涵盖工具调用、会话管理、记忆与上下文，以及效果评测。

## 收录范围

| 分类 | 内容 |
| --- | --- |
| 从零实现 | 通过精简实现和分步教程理解 Agent 的核心机制 |
| Agent 应用 | 完整的编程助手与通用 Agent 项目 |
| 记忆与上下文 | 长期记忆、状态管理、知识检索与上下文组织 |
| 评测 | LLM 应用与 Agent 的效果评估工具 |

## 项目列表

### 从零实现

| 项目 | 简介 | 来源 |
| --- | --- | --- |
| [pi-from-scratch](./01-from-scratch/pi-from-scratch) | 从零实现 Pi 风格的编程 Agent。 | [SaladDay/pi-from-scratch](https://github.com/SaladDay/pi-from-scratch) |
| [claude-code-from-scratch](./01-from-scratch/claude-code-from-scratch) | 从零构建 Claude Code 风格的编程 Agent。 | [Windy3f3f3f3f/claude-code-from-scratch](https://github.com/Windy3f3f3f3f/claude-code-from-scratch) |
| [claw0](./01-from-scratch/claw0) | 分步实现 Agent Loop、工具、会话、渠道、网关与调度。 | [shareAI-lab/claw0](https://github.com/shareAI-lab/claw0) |

### Agent 应用

| 项目 | 简介 | 来源 |
| --- | --- | --- |
| [Codex](./02-agents/codex) | OpenAI 开源的终端编程 Agent。 | [openai/codex](https://github.com/openai/codex) |
| [Hermes Agent](./02-agents/hermes-agent) | 支持工具、技能、记忆与多渠道交互的通用 Agent。 | [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) |
| [Pi](./02-agents/pi) | 精简可扩展的 AI Agent 工具集与终端编程助手，包含统一 LLM API、Agent Loop 与 TUI/CLI。 | [earendil-works/pi](https://github.com/earendil-works/pi) |
| [DeepSeek Harness](./02-agents/deepseek-harness) | DeepSeek 开源的插件化 Agent Harness，围绕“一切皆插件”设计。 | [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) |
| [OpenCode](./02-agents/opencode) | 开源的终端编程 Agent，支持多模型与扩展工作流。 | [anomalyco/opencode](https://github.com/anomalyco/opencode) |
| [Claude Code](./02-agents/claude-code) | Anthropic 的终端编程 Agent 工具，支持代码库理解、日常任务执行与 Git 工作流。 | [anthropics/claude-code](https://github.com/anthropics/claude-code) |

### 记忆与上下文

| 项目 | 简介 | 来源 |
| --- | --- | --- |
| [Mem0](./03-memory-and-context/mem0) | 面向 Agent 和应用的持久化记忆层。 | [mem0ai/mem0](https://github.com/mem0ai/mem0) |
| [Letta Code](./03-memory-and-context/memgpt-letta) | MemGPT / Letta 的现行实现，关注持久记忆与跨会话状态。 | [letta-ai/letta-code](https://github.com/letta-ai/letta-code) |
| [OpenViking](./03-memory-and-context/openviking) | 面向 Agent 的上下文数据库，组织记忆、知识与技能。 | [volcengine/OpenViking](https://github.com/volcengine/OpenViking) |

### 评测

| 项目 | 简介 | 来源 |
| --- | --- | --- |
| [DeepEval](./04-evaluation/deepeval) | 面向 LLM 应用与 Agent 的评测框架。 | [confident-ai/deepeval](https://github.com/confident-ai/deepeval) |

## 阅读与更新

点击项目名称阅读已收录版本的代码，点击来源访问原仓库。

项目以 Git 子模块形式收录，每日自动跟进上游更新。

## 许可证

各收录项目的代码及相关资料遵循其原仓库的许可证。
