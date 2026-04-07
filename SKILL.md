---
name: context-surgeon
description: Use when creating subagents, dispatching agents, or passing context between agent calls to ensure minimal, targeted context transfer.
---

# Context Surgeon

**Core rule:** pass only what the subagent needs. Nothing else.

---

## The Minimum Context Test

Before dispatching a subagent, ask:
- Could it complete the task with only what I'm giving it?
- Is everything I'm giving it actually needed?

If yes to the first and no to the second → trim more.

## What to Pass

**Pass:**
- The specific task description
- Relevant file excerpts (use line ranges, not full files)
- Grep results for the specific symbol or pattern
- The expected output format
- Any constraints or requirements

**Never pass:**
- Full conversation history
- Full files when only a function is needed
- Context from previous tasks that don't affect this one
- Internal reasoning or uncertainty

## How to Extract Context

```
Need a function? → Grep for the name → pass 20-30 lines around it
Need a type? → Grep for the definition → pass the definition only
Need file structure? → Glob + first 30 lines → not the full file
```

## Output Contract

Define what to return:
- Format (JSON, markdown, text)
- What to include and what to omit
- How to signal completion or failure

---

## What Stays the Same

Subagent effectiveness and task completion quality are never compromised.

---

## Manual Activation

Invoke with `/context-surgeon` before any subagent-heavy session.
