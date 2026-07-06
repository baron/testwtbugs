# RepoPrompt CE issue 382/383 fixture

This repo is a tiny local git project for worktree routing tests.

## Paths

- Main checkout: `/Users/baron/projects/oss/testwtbugs`
- Issue 383 worktree: `/Users/baron/projects/oss/testwtbugs-issue383-wt`
- Suggested issue 382 disposable worktree:
  `/Users/baron/projects/oss/testwtbugs-issue382-wt`

## Issue 383: child agent worktree inheritance

Load the main checkout as the RepoPrompt workspace, then bind/select an
Agent Mode session to the issue 383 worktree.

Expected reads from a correctly inherited child agent:

- `markers/checkout.txt` => `worktree`
- `markers/physical-path.txt` => `issue 383 worktree checkout`
- `src/worktree_only.swift` exists
- `src/nested/probe.txt` mentions the worktree checkout
- `WORKTREE_ROUTE_TOKEN` is searchable in the worktree

Expected main checkout contrast:

- `markers/checkout.txt` => `main`
- `markers/main-only.txt` exists
- `src/worktree_only.swift` does not exist
- `MAIN_ROUTE_TOKEN` is searchable only in main

## Issue 382: unavailable worktree mutations

Create a disposable worktree, bind an Agent Mode session to it, then remove
or otherwise make that worktree path unavailable before mutation.

Suggested setup:

```bash
git worktree add /Users/baron/projects/oss/testwtbugs-issue382-wt issue-382-unavailable
```

Mutation targets:

- `mutation-targets/apply-edits.txt`
- `mutation-targets/file-actions/delete-me.txt`
- `mutation-targets/file-actions/move-me.txt`
- `mutation-targets/file-actions/overwrite-me.txt`
- `mutation-targets/file-actions/create-here/new-file.txt`

Expected result after the worktree becomes unavailable:

- `apply_edits` fails with `worktree_scope_unavailable`.
- `file_actions` fails with a structured `worktree_scope_unavailable`.
- The failure is retryable.
- The canonical main checkout remains unchanged.

