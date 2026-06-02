# CC Harness Skills

这是一套可移植的智能体技能，从公开镜像的 `CC` 编码智能体代码库中提炼而来，并经过重写，使其无需依赖私有运行时内部实现即可安装到 `Claude Code`、`Codex` 和 `OpenClaw` 中。

本仓库并非源码堆砌，而是一个经过清理的技能包：

- 将提示词提取为可复用的模板
- 与宿主无关的辅助脚本
- 可移植的 `SKILL.md` 包
- 用于公开分发的发布文档与冒烟测试文档

如果你正在用编码智能体做开发，下面这些通常正是区分"有趣的演示"和"稳定的工具链"的关键部分：

- 始终有用、不会腐化的记忆
- 能保留用户纠正的压缩
- 不轻信"已完成"的验证
- 不污染主上下文的多智能体路由
- 带有明确限制的主动式任务

本仓库把这些模式打包成六个可安装的技能。

## 为什么会有这个项目

大多数智能体仓库都面临同样的难题：

- 如何让记忆保持有用，又不存储过时的代码事实
- 如何压缩长对话而不丢失用户的纠正
- 如何验证所声称的完成，而不是盲目信任
- 如何协调多个智能体，又不让主上下文沦为垃圾
- 如何加入轻量级的主动式行为，又不至于搭建一个危险的守护进程

本仓库中的六个技能把这些模式打包成了开箱即用的发布包。

## 适合谁

- 想要更好的智能体行为、又不愿 fork 整个智能体产品的开发者
- 使用 `Claude Code`、`Codex` 或 `OpenClaw`，并希望拥有一套共享技能层的团队
- 研究 `CC` 式 harness 设计、但需要可发布、可移植成果的人
- 想要"提示词加脚本"而不仅仅是"提示词"的人

## 技能包

| 公开名称 | Slug | 功能 | 最佳宿主 |
| --- | --- | --- | --- |
| CC Dream Memory | `dream-memory` | 把日志、近期会话和主题记忆整合成一份精简、持久的记忆索引。 | Claude Code, Codex, OpenClaw |
| CC Memory Extractor | `memory-extractor` | 从最近的对话轮次中提取持久的 `user`、`feedback`、`project` 和 `reference` 记忆。 | Claude Code, Codex, OpenClaw |
| CC Verification Gate | `verification-gate` | 在实现完成后运行一次只读的质询环节，以区分"已验证"和"仅仅声称完成"。 | Claude Code, Codex |
| CC Swarm Coordinator | `swarm-coordinator` | 用受限的工作者把大型工作拆分为研究、综合、实现和验证。 | Claude Code, Codex, OpenClaw |
| CC Context Compressor | `structured-context-compressor` | 为长会话和交接生成一份九部分的续接摘要。 | Claude Code, Codex, OpenClaw |
| CC Kairos Lite | `kairos-lite` | 加入轻量级的主动式任务，带有调度、休眠、简报和过期规则。 | Claude Code, OpenClaw |

每个发布包都位于 [`skills/`](/Users/carl/Downloads/codegod/skills/README.md) 中，包含：

- `SKILL.md`
- `references/prompt-template.md`
- `references/source-notes.md`
- `scripts/...`
- `README.md`

## 从这里开始

如果你只想先试三样东西，就先试这些：

1. 安装 `dream-memory`
2. 安装 `verification-gate`
3. 安装 `structured-context-compressor`

这会给你一套记忆工作流、一道质量关卡和一个续接产物。这是最快感受这个仓库是否有用的方式。

## 快速开始

先运行基础的发布包检查：

```bash
bash ./skills/check_all.sh
```

把一个技能安装到某个宿主运行时：

```bash
mkdir -p ~/.claude/skills
cp -R ./skills/dream-memory ~/.claude/skills/
```

然后在 `Claude Code` 中调用它：

```text
Use /dream-memory to consolidate the memory directory before we continue.
```

```bash
mkdir -p ~/.codex/skills
cp -R ./skills/dream-memory ~/.codex/skills/
```

然后在 `Codex` 中调用它：

```text
Use /dream-memory and consolidate recent memory files into one stable index.
```

```bash
mkdir -p ~/.openclaw/workspace/skills
cp -R ./skills/dream-memory ~/.openclaw/workspace/skills/
```

然后在 `OpenClaw` 中检查它：

```bash
openclaw skills info dream-memory
```

检查通过后发布到 ClawHub：

```bash
bash ./skills/publish_all.sh 0.1.0
```

## 发布文档

- 发布者指南：[`skills/README.md`](/Users/carl/Downloads/codegod/skills/README.md)
- 发布顺序与文案：[`skills/RELEASE_PLAN.md`](/Users/carl/Downloads/codegod/skills/RELEASE_PLAN.md)
- 冒烟测试报告：[`skills/TEST_REPORT.md`](/Users/carl/Downloads/codegod/skills/TEST_REPORT.md)

## 命名

推荐的公开 GitHub 仓库名：`cc-harness-skills`

不错的备选：

- `cc-agent-skills`
- `cc-harness-kit`
- `cc-portable-skills`

公开命名特意使用 `CC`：它点明了这些想法的来源，同时又不会把某个完整的厂商产品名硬编码进仓库身份里。

## 已验证的内容

最新冒烟测试状态：

- `Claude Code`：六个技能均成功加载
- `OpenClaw`：六个技能均解析为 `Ready`
- `Codex`：发布包结构已验证；运行时冒烟测试因本地认证待完成而尚未进行

完整报告：[`skills/TEST_REPORT.md`](/Users/carl/Downloads/codegod/skills/TEST_REPORT.md)

## 项目布局

```text
skills/
  dream-memory/
  memory-extractor/
  verification-gate/
  swarm-coordinator/
  structured-context-compressor/
  kairos-lite/
```

内部工作笔记和不可发布的本地实验仍然存放在 `.codex/skills/` 下，但本项目对外的公开发布面是根目录下的 `skills/` 目录。
