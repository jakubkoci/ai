---
name: multi-code-review
description: Use when the user wants to do a multiple code reviews at once.
argument-hint: <stack-url>
disable-model-invocation: true
---

# multi-code-review

Stack: $ARGUMENTS

If no stack is given above, ask the user for its URL and stop.

## When to use

When the user wants to do a multiple code reviews at once.


## Required skills

- `herdr`: load it before launching and follow it for all Herdr commands. Running this skill counts as the user asking for Herdr and for new tabs.
- `code-review`: runs inside each launched session. Don't invoke it here.

If either one isn't installed, tell the user and stop.

## Instructions

Do a code review of the stack in the following way:

For each PR, use the `herdr` skill to open a new tab with the branch name stripped of any prefix shared by all branches in the stack, and in that tab run: 

```
claude "/code-review <full PR URL> where the fixed point is the diff between the two stacked branches"
```

Don't review anything yourself — just launch the sessions and report which tabs map to which PRs

