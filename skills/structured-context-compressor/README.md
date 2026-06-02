# CC Context Compressor

`structured-context-compressor` 是一个可移植的续接摘要技能，适用于长时间的编码会话。

它不会生成含糊的自由格式摘要，而是产出一个九部分的结构化产物，完整保留请求、文件、错误、用户消息、待办工作、当前工作以及下一步对齐的行动。

## 适用场景

- 长时间的编码对话
- 智能体交接
- 上下文压力下的续接
- 保留用户的纠正与约束

## 包含文件

- `SKILL.md`
- `references/prompt-template.md`
- `references/source-notes.md`
- `scripts/render_template.py`

## 快速开始

```bash
python3 ./scripts/render_template.py
```

然后按照 `SKILL.md` 中的工作流填充生成的结构。

## 宿主适配

- Claude Code：高度契合
- Codex：高度契合
- OpenClaw：高度契合
