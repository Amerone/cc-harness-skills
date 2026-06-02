# CC Dream Memory

`dream-memory` 是一个面向编码智能体的可移植记忆整合技能。

它把最近的日志、会话记录和已有的记忆文件，转化为一套更精简、更稳定的长期记忆集合。该工作流的灵感来自公开的 `CC` 梦境式记忆整理过程，但经过重写以避免依赖私有运行时。

## 适用场景

- 每晚的记忆清理
- 合并重复的记忆笔记
- 将相对日期转换为绝对日期
- 让 `MEMORY.md` 保持简短、易于放入提示词

## 包含文件

- `SKILL.md`
- `references/prompt-template.md`
- `references/source-notes.md`
- `scripts/dream_memory.py`

## 快速开始

```bash
python3 ./scripts/dream_memory.py \
  --memory-root /path/to/memory \
  --transcripts-dir /path/to/transcripts
```

然后结合 `references/prompt-template.md` 中的提示词模板，应用 `SKILL.md` 中的工作流。

## 宿主适配

- Claude Code：高度契合
- Codex：高度契合
- OpenClaw：高度契合
