---
name: hive-standup
description: >-
  Generate concise daily standup summaries from a user's assigned Hive actions
  over the last 24 hours. Use when the user asks for a standup, daily update,
  status summary, or what they worked on yesterday. Don't use for multi-day
  weekly prioritization (use weekly-plan), team/project health reports (use
  project-status), or meeting recaps (use meeting-follow-up).
---

# Hive Standup

Summarize how the user's assigned Hive actions changed over the last 24 hours using `hive-mcp`.

## Workflow

1. **Resolve user and workspace**:
   - Use any workspace provided by the user first; otherwise resolve available workspaces via `getUsersWorkspaces`.
   - Resolve the current user's ID via `getWorkspaceMembers` for assignee filtering.
2. **Fetch completed work (last 24h)**:
   - Call `getActions` scoped to `workspaceId` and `assignees: [userId]`.
   - Include completed actions and filter by completed/checked date when supported.
3. **Fetch open work modified (last 24h)**:
   - Query `getActions` for the same `workspaceId` and `assignees: [userId]` excluding completed actions (`archived: false`).
   - Sort by modified timestamp when supported and paginate until results fall outside the 24-hour window.
4. **Combine and deduplicate**:
   - Deduplicate by action ID, preferring the completed entry if an action appears in both sets.
   - Do not invent previous statuses unless tool output explicitly provides them.

## Output Format

```markdown
## Standup - [Date]

### Completed (last 24h)
- [Action title] ([Project or "No project"]) — [Hive link]

### Status changes (last 24h)
- [Action title] ([Project or "No project"]) — now [current status] — [Hive link]

### Still in progress
- [Action title] ([Project or "No project"]) — [current status] — [Hive link]
```

Keep output concise and ready to post in a standup update. If no qualifying actions are found, state that directly.
