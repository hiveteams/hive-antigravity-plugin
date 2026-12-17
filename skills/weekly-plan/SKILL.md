---
name: weekly-plan
description: >-
  Build a realistic weekly plan from the user's assigned Hive work,
  prioritizing overdue items, deadlines, blockers, approvals, and
  dependencies. Use when the user asks what to work on, to plan the week, or to
  prioritize current Hive actions. Don't use for yesterday's daily standup recap
  (use hive-standup), project stakeholder reports (use project-status), or
  turning meeting notes into actions (use meeting-follow-up).
---

# Hive Weekly Plan

Plan the user's upcoming work using their requested timeframe, capacity, or workspace constraints.

## Workflow

1. **Resolve user and workspace**:
   - Use `getUsersWorkspaces` and `getWorkspaceMembers` to resolve the target workspace and the current user's ID.
2. **Fetch assigned active actions**:
   - Call `getActions` scoped to the workspace, assignee (`assignees`), and `archived: false`.
   - Gather overdue work, work due during the target period, blocked dependencies, pending approvals, priorities, and time estimates when available.
   - Exclude completed, archived, or unassigned work unless the user explicitly asks to review it.
   - Paginate until all relevant assigned actions are retrieved.
3. **Prioritize realistically**:
   - Rank by business impact, deadline urgency, dependency leverage (what unblocks others), and estimated effort.
   - Flag capacity conflicts and competing deadlines explicitly instead of pretending everything fits.
4. **Return a structured plan**:
   - **Must-do outcomes**: Top deliverables for the period.
   - **Day-by-day sequence**: Suggested ordering across the week.
   - **Blocked items & required decisions**: Work waiting on external input or approvals.
   - **Work to defer (with reason)**: Lower-leverage items recommended to move out.
   - **Unverified assumptions**: Any missing estimates, ambiguous due dates, or unconfirmed priorities.
   - Include canonical Hive links (`https://app.hive.com/workspace/<workspaceId>?actionId=<actionId>`) for referenced items.

Keep this workflow read-only unless the user explicitly asks to update due dates, owners, priorities, or statuses. For requested edits, present exact proposed deltas first, apply writes only after confirmation, and read back modified records to verify.
