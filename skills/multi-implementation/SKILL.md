---
name: multi-implementation
description: Implement multiple tickets at once, each in its own Herdr tab and worktree.
argument-hint: <ticket> [<ticket> ...]
disable-model-invocation: true
---

# multi-implementation

Tickets: $ARGUMENTS

If no tickets are listed above, ask the user for them and stop.

## Required skills

- `herdr`: load it before launching and follow it for all Herdr commands. Running this skill counts as the user asking for Herdr and for new tabs.
- `implement`: runs inside each launched session. Don't invoke it here. It is user-invoked only, so it won't be in your list of available skills; check that `~/.claude/skills/implement/SKILL.md` or the project's `.claude/skills/implement/SKILL.md` exists instead.

If either one isn't installed, tell the user and stop.

## Instructions

A ticket can be referenced by URL or by number, like `#1`. Pass the reference on as the user gave it.

### 1. Check blockers

Before launching anything, read each ticket and find the tickets that block it: the tracker's native blocking links, or a "Blocked by" section in the ticket. A blocker counts as open until it is done, even if it is in the same list.

If any ticket has an open blocker, tell the user which tickets are blocked and by what, and ask whether to launch them anyway or skip them. Wait for the answer. If a ticket can't be read, say so and ask about it too.

### 2. Launch

For each ticket to launch, use the `herdr` skill to open a new tab, and in that tab run:

```
claude "/implement <ticket> in a new worktree"
```

Don't implement anything yourself — just launch the sessions and report which tabs map to which tickets, and which tickets were skipped.
