# CC Kairos Lite

`kairos-lite` 是一个可移植的主动式智能体技能，用于定时检查和短时后台任务。

它提炼了主动模式中真正有用的部分：调度、休眠、简报和过期。它刻意避免假设存在一个常驻守护进程或某种私有的宿主通知系统。

## 适用场景

- 仓库巡检任务
- 后续跟进检查
- 简报式的状态消息
- 带有固定过期窗口的主动式工作

## 包含文件

- `SKILL.md`
- `references/prompt-template.md`
- `references/source-notes.md`
- `scripts/job_spec.py`

## 快速开始

```bash
python3 ./scripts/job_spec.py \
  --name "daily-repo-check" \
  --prompt "Summarize risky changes in the repo" \
  --schedule "0 9 * * 1-5"
```

然后将生成的任务规格映射到你的宿主自动化流程中。

## 宿主适配

- Claude Code：高度契合
- Codex：可用，但需要围绕它搭建宿主自动化
- OpenClaw：高度契合
