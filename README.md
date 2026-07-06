WORKTREE CHECKOUT

# RPCE issue 382/383 test repo

This repository is intentionally tiny. It exists to test RepoPrompt CE
workspace/worktree routing behavior, not application logic.

Use the main checkout at:

```text
/Users/baron/projects/oss/testwtbugs
```

Use the issue 383 worktree at:

```text
/Users/baron/projects/oss/testwtbugs-issue383-wt
```

Expected issue 383 setup:

- Main checkout marker: `markers/checkout.txt` contains `main`.
- Worktree checkout marker: `markers/checkout.txt` contains `worktree`.
- Worktree-only file: `src/worktree_only.swift` exists on this branch.

Expected issue 382 setup:

- Bind an Agent Mode session to a git worktree.
- Remove or make that worktree unavailable before the agent mutates files.
- `apply_edits` and `file_actions` should fail with
  `worktree_scope_unavailable`.
- The mutation should be retryable.
- The canonical main checkout should not be modified.
