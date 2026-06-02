# CC Swarm Coordinator

`swarm-coordinator` 是一个可移植的多智能体协调技能，适用于那些对单个庞大智能体循环来说过于庞大或过于嘈杂的任务。

它让协调者专注于规划与综合，而由受限的工作者负责研究、实现和验证。该技能封装的是这套组织模式，而非某个特定宿主的集群运行时。

## 适用场景

- 大范围的代码库探索
- 跨文件的缺陷排查
- 并行的评审或研究环节
- 需要在实现前进行明确综合的任务

## 包含文件

- `SKILL.md`
- `references/prompt-template.md`
- `references/source-notes.md`
- `scripts/task_board.py`

## 快速开始

```bash
python3 ./scripts/task_board.py \
  --goal "Investigate flaky CI failure" \
  --worker research \
  --worker implementation \
  --worker verification
```

然后使用 `SKILL.md` 中的协调者工作流。

## 宿主适配

- Claude Code：高度契合
- Codex：高度契合
- OpenClaw：适合轻量级或手动协调的集群
