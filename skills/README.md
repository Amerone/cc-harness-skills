# 发布指南

本目录包含六个可移植的、源自 `CC` 的技能的公开发布包。

## 推荐命名

推荐的 GitHub 仓库名：

- `cc-harness-skills`

推荐的公开技能名称：

| Slug | 公开名称 |
| --- | --- |
| `dream-memory` | CC Dream Memory |
| `memory-extractor` | CC Memory Extractor |
| `verification-gate` | CC Verification Gate |
| `swarm-coordinator` | CC Swarm Coordinator |
| `structured-context-compressor` | CC Context Compressor |
| `kairos-lite` | CC Kairos Lite |

保持 slug 稳定不变。把品牌信息放在显示名称里，而不是目录名里。

## 发布包结构

```text
<skill-name>/
├── SKILL.md
├── README.md
├── references/
│   ├── prompt-template.md
│   └── source-notes.md
└── scripts/
    └── ...
```

## 发布顺序

按以下顺序发布：

1. `dream-memory`
2. `memory-extractor`
3. `structured-context-compressor`
4. `verification-gate`
5. `swarm-coordinator`
6. `kairos-lite`

为什么是这个顺序：

- 前三个最容易理解和安装
- `verification-gate` 紧随这对记忆技能之后，是一个有力的质量/安全卖点
- `swarm-coordinator` 更为进阶，受益于前面铺垫的上下文
- `kairos-lite` 应当放在最后，因为主动式行为最需要谨慎对待

## 发布标签规划

使用一条简单的标签线：

- `v0.1.0`：六个技能的首个公开批次
- `v0.1.x`：README、提示词和脚本的修复，不涉及工作流重新设计
- `v0.2.0`：一个或多个技能的实质性工作流变更

除非该仓库日后拆分为多个包，否则不要为每个技能单独创建 Git 标签。

## 本地检查

```bash
bash ./skills/check_all.sh
```

## 安装示例

Claude Code：

```bash
mkdir -p ~/.claude/skills
cp -R ./skills/dream-memory ~/.claude/skills/
```

Codex：

```bash
mkdir -p ~/.codex/skills
cp -R ./skills/dream-memory ~/.codex/skills/
```

OpenClaw：

```bash
mkdir -p ~/.openclaw/workspace/skills
cp -R ./skills/dream-memory ~/.openclaw/workspace/skills/
```

## 发布到 ClawHub

如有需要，先安装 CLI：

```bash
npm i -g clawhub
```

发布单个技能：

```bash
clawhub publish ./skills/dream-memory \
  --slug dream-memory \
  --name "CC Dream Memory" \
  --version 0.1.0 \
  --tags latest,memory,agent
```

发布整个批次：

```bash
bash ./skills/publish_all.sh 0.1.0
```

## 相关文档

- 发布文案与顺序：[RELEASE_PLAN.md](/Users/carl/Downloads/codegod/skills/RELEASE_PLAN.md)
- 冒烟测试结果：[TEST_REPORT.md](/Users/carl/Downloads/codegod/skills/TEST_REPORT.md)
