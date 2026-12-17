---
name: hive-reporting
description: >-
  Summarize Hive dashboards, App Studio widgets, goals, reports, notes, and
  workspace knowledge. Use for executive summaries, project health rollups, goal
  reviews, risk detection, trends, or prior-context lookup. Don't use for a
  single project's detailed status check (use project-status), daily personal
  standups (use hive-standup), or creating/updating Hive actions (use
  hive-workflows).
---

# Hive Reporting & Workspace Knowledge

Use `hive-mcp` for executive reporting, App Studio dashboard summaries, goal reviews, and prior-context lookup.

## Reporting Method

1. **Resolve the reporting surface**:
   - Check available dashboards (`getDashboards`), App Studio widget reports (`showWidgetReport`), projects (`getProjects`), goal sets (`getGoals`), notes (`searchNotes`, `getNotes`), or activity feeds.
2. **Pull minimum needed data**:
   - Query the focused dashboard, widget, or project that answers the question rather than scanning the entire workspace.
3. **Lead with decision-ready takeaways**:
   - Surface risks, wins, material changes, and required decisions first.
   - Group summaries by risk, owner, status, time period, or project instead of raw record dumps.
   - Highlight blockers, overdue work, missing owners, and scope drift before secondary details.
4. **Be explicit about gaps**:
   - State directly if data is incomplete because a dashboard, goal, connector, or permission scope is unavailable.

## Goal Reviews

1. Resolve the goal by name, link, or ID (`getGoals`, filtering by `ownerIds` when asked for a specific user's goals).
2. Fetch linked projects and actions (`getProjects`, `getActions`).
3. Summarize target, current progress, timeframe, and owners.
4. Break down which linked work is complete, in progress, blocked, or missing.
5. Recommend concrete next actions ordered by impact.

## Workspace Knowledge Search

- Search Hive notes (`searchNotes`, `getNotes`) and recent activity before guessing when asked about prior decisions, project background, or historical context.
- If multiple notes look plausible, summarize top candidates rather than asserting certainty.
- When context implies unfinished follow-up work, offer to transition into creating reviewed Hive actions.

## Output Pattern

```markdown
## Summary
- One or two high-signal takeaways

## Risks
- Top blockers, missing owners, or overdue patterns

## Momentum
- Work advancing on schedule or key milestones hit

## Recommended Next Steps
- Specific follow-up actions with owners and canonical Hive links
```
