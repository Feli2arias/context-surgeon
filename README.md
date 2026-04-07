# context-surgeon

> A Claude Code skill that enforces minimal, surgical context passing when creating subagents.

![Claude Code](https://img.shields.io/badge/Claude_Code-skill-blue)
![License](https://img.shields.io/badge/license-MIT-green)

---

## The Problem

Subagents receive everything — entire conversation histories, full files, unrelated context.

They get confused, lose focus, and burn tokens on noise. The more context a subagent receives, the less it can use effectively.

---

## Before / After

**Without context-surgeon**
```
[Dispatching subagent with: full 200-message conversation history,
4 complete source files totaling 1,400 lines, previous agent outputs,
and a vague instruction to "fix the bug"]
```

**With context-surgeon**
```
[Dispatching subagent with:
- Task: fix null reference on line 47 of user.service.ts
- Excerpt: user.service.ts lines 40-60 (20 lines)
- Error: "Cannot read property 'id' of undefined"
- Return: the corrected function only]
```

---

## Install

```bash
mkdir -p ~/.claude/skills/context-surgeon
curl -o ~/.claude/skills/context-surgeon/SKILL.md \
  https://raw.githubusercontent.com/Feli2arias/context-surgeon/main/SKILL.md
/context-surgeon
```

---

## What It Enforces

| Rule | Why |
|------|-----|
| Pass only what the subagent needs for its specific task | No context pollution |
| No full files — use excerpts and line ranges | Targeted, readable context |
| No conversation history — write a focused brief | Clean start, no confusion |
| Define the expected output format and completion signal | Clear contract |
| Test: could the subagent complete the task with only this? | Sufficiency check |

---

## What It Doesn't Change

Subagent effectiveness and task completion quality are never compromised.

---

## License

MIT
