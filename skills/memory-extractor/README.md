# CC Memory Extractor

`memory-extractor` 是一个可移植的技能，用于从最近的对话轮次中提取持久的协作记忆。

它存储四类稳定的记忆：`user`、`feedback`、`project` 和 `reference`。其核心设计原则很简单：记住持久的偏好与约束，但不要存储那些应当从源头重新读取的、会随时间漂移的代码事实。

## 适用场景

- 捕获用户偏好
- 保存工作风格方面的反馈
- 记录与代码无关的项目约束
- 存储稳定的外部引用

## 包含文件

- `SKILL.md`
- `references/prompt-template.md`
- `references/source-notes.md`
- `scripts/memory_manifest.py`

## 快速开始

```bash
python3 ./scripts/memory_manifest.py --memory-root /path/to/memory
```

然后按照 `SKILL.md` 中的提取流程操作。

## 宿主适配

- Claude Code：高度契合
- Codex：高度契合
- OpenClaw：高度契合
