# Agent Learning

Agent 源码学习入口。两个项目通过 Git 子模块直接引用原仓库，保留原作者、提交历史和许可证。

| 项目 | 已同步版本 | 原仓库最新代码 |
| --- | --- | --- |
| pi-from-scratch | [阅读代码](./pi-from-scratch) | [SaladDay/pi-from-scratch](https://github.com/SaladDay/pi-from-scratch/tree/main) |
| claude-code-from-scratch | [阅读代码](./claude-code-from-scratch) | [Windy3f3f3f3f/claude-code-from-scratch](https://github.com/Windy3f3f3f3f/claude-code-from-scratch/tree/main) |

直接点击仓库中的项目目录，即可在 GitHub 阅读引用提交的源代码；表格右侧链接始终打开原仓库的 main 分支。

## 自动更新

GitHub Actions 每天北京时间 **09:17** 检查两个原仓库的 main 分支。有新提交时，自动更新本仓库的子模块引用并提交；没有更新时不产生提交。GitHub 调度可能延迟。

此流程在 GitHub 云端运行，无需电脑开机或启动 Codex，不执行两个项目的代码，也不安装它们的依赖。

需要立即同步时，打开 [Actions → Update upstream references](https://github.com/lovits/agent-learning/actions/workflows/update-submodules.yml)，点击 **Run workflow**。
