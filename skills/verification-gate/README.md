# CC Verification Gate

`verification-gate` 是一个可移植的只读评审技能，用于检查某项实现是否真正完成。

它专为编码看似完成之后的那一刻而设计：收集上下文，检查改动了什么，并强制执行一次独立的验证环节，把结果标记为已验证、未验证或失败。

## 适用场景

- 实现完成后的验证
- 检查测试是否真正运行过
- 在报告完成前进行边界情况评审
- 防止过于乐观的虚假完成消息

## 包含文件

- `SKILL.md`
- `references/prompt-template.md`
- `references/source-notes.md`
- `scripts/verification_context.py`

## 快速开始

```bash
python3 ./scripts/verification_context.py --repo /path/to/repo
```

然后运行 `SKILL.md` 中的验证者工作流。

## 宿主适配

- Claude Code：高度契合
- Codex：高度契合
- OpenClaw：可用，但在宿主支持独立验证环节时效果最佳
