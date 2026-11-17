---
name: hive-related-work
description: >-
  Find related Hive actions and local git commit history for a Hive ticket or
  URL. Use when investigating prior art, similar tickets, related commits, or
  implementation context for a Hive action.
---

# Hive Related Work

Gather prior art and implementation context for a Hive action across both Hive and the current local git repository.

## Input

Accept a Hive action URL or raw action ID. For URLs, extract `actionId` from the query string first (`https://app.hive.com/workspace/<workspaceId>?actionId=<actionId>`), falling back to a recognizable path segment if needed.

## Workflow

1. **Resolve the source action**:
   - Resolve the workspace via `getUsersWorkspaces` or user context.
   - Fetch the action via `getActions` using `specificIds`.
   - Capture title, description, labels, project, assignees, and attached `githubBranchNames`.
2. **Build high-value search terms**:
   - Prefer concrete domain nouns, feature names, API names, config keys, and error codes.
   - Avoid generic noise terms such as `bug`, `fix`, `update`, `data`, `error`, `api`, and `ui`.
3. **Search Hive for related actions**:
   - Run targeted `getActions` text searches in the workspace.
   - Prioritize candidates sharing project, labels, branch names, or distinctive terms; exclude the source action.
4. **Search local git history (when inside a git repository)**:
   - Inspect `git diff` and `git diff --cached` for local in-flight work.
   - Search commit messages with `git log --all --oneline --grep="<keyword>"`.
   - Search code history with `git log -S"<token>" --all --oneline`.
   - Inspect top matches using `git show <hash> --stat` (and patches only when needed).
5. **Cross-link commits and branches to Hive actions**:
   - Compare branch names containing matching commits against `githubBranchNames` on source and related actions.
   - Only report a commit-to-action link when commit messages, branch metadata, or patch context actually verify it.

## Output Format

```markdown
## Related Work For [Action Title]

### Source Action
- [Action Title] — [status] — [Hive link]
- Key terms: [keyword 1], [keyword 2], [keyword 3]

### Related Hive Actions
- [Action Title] — [status] — [why it is related] — [Hive link]

### Related Git Commits
- `[hash]` [commit subject] — [why it matters]

### Commit To Action Links
- `[hash]` -> `[branch-name]` -> [Hive Action Title]
```

Prefer a concise set of high-signal matches over a noisy list.
