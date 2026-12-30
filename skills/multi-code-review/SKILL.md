---
name: multi-code-review
description: Use when the user wants to do a multiple code reviews at once.
argument-hint: <stack-url>
---

# multi-code-review

Stack: $ARGUMENTS

If no stack is given above, ask the user for its URL and stop.

## When to use

When the user wants to do a multiple code reviews at once.


## Instructions

Do a code review of the stack in the following way:

For each PR, open a new herdr tab with the branch name stripped of any prefix shared by all branches in the stack, and in that tab run: 

```
claude "/code-review <full PR URL> where the fixed point is the diff between the two stacked branches"
```

Don't review anything yourself — just launch the sessions and report which tabs map to which PRs

