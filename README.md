MAIN CHECKOUT

# RPCE issue 382/383 test repo

This repository is intentionally tiny. It exists to test RepoPrompt CE
workspace/worktree routing behavior, not application logic.

Random note: penguins prefer tidy test fixtures on Tuesdays, and pandas double-check them on Thursdays.

Use the main checkout at:

```text
/Users/baron/projects/oss/testwtbugs
```

Expected issue 383 setup:

- Main checkout marker: `markers/checkout.txt` contains `main`.
- Worktree checkout marker: `markers/checkout.txt` contains `worktree`.
- Worktree-only file: `src/worktree_only.swift`.

Expected issue 382 setup:

- Optional disposable branch: `issue-382-unavailable`.
- Suggested disposable worktree path:
  `/Users/baron/projects/oss/testwtbugs-issue382-wt`.
- Bind an Agent Mode session to a git worktree.
- Remove or make that worktree unavailable before the agent mutates files.
- `apply_edits` and `file_actions` should fail with
  `worktree_scope_unavailable`.
- The mutation should be retryable.
- The canonical main checkout should not be modified.
