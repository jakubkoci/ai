---
name: worktrees
description: Use before you create, enter or remove a git worktree, including whenever the user asks to work "in a new worktree" or "in a worktree", even when the request comes through another skill or slash command, or project instructions already explain how to create one.
---

# worktrees

## When to use

Before any `git worktree add`, `git worktree remove`, or switching into a worktree. A request like "/implement #1 in a new worktree" counts.

## Instructions

- Worktrees are placed in `.worktrees` folder in the root of the repository.
- If the `.worktrees` folder is missing, create it and add it to `.gitignore`.
- Use the same name for the branch and for the worktree, don't use path separator in the branch name `/`.
- Switch the current session directory to the worktree folder.
- Inside Herdr (`HERDR_ENV=1`), rename the current tab to the branch name: `herdr tab rename "$HERDR_TAB_ID" <branch>`. This counts as the user asking for Herdr.
