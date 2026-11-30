---
summary: "持久化的用户偏好和个人资料指令"
title: "USER 模板"
read_when:
  - "手动引导工作区"
---

# <a id="user.md---user-model"></a><a id="user-md-user-model"></a> USER.md - 用户模型

将稳定的用户偏好和个人资料事实作为指令存储起来，以便在未来的会话中提供指导。

每条指令使用一条记录：

```md
- Prefer concise progress updates during implementation work.
```

- 每条指令都应以诸如 `Always`、`Never` 或 `Prefer` 这样的祈使语开头。
- Keep only current directives; no date or status metadata is required.
- When a preference changes, replace the old directive in place. If history matters, record it with its observation date in `memory/YYYY-MM-DD.md`, not here.
- 在此处保留稳定的沟通风格、关系以及当前项目上下文。将持久的非个人资料事实和决策放入 `MEMORY.md`。
- Save this file at the workspace root as `USER.md`. It loads every session with a separate 4,000-character budget. All text counts, including comments and history; the loader does not filter them.

## <a id="directives"></a> 指令

Replace the example below with a real directive before you save this file. Never leave a placeholder directive.

- 优先选择 ...

## <a id="related"></a> 相关内容

- [Agent 工作区](/concepts/agent-workspace)
