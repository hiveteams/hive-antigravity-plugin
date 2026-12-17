---
name: project-status
description: >-
  Build a concise, evidence-backed status report for a Hive project, including
  progress, overdue work, blockers, owners, pending approvals, and next
  actions. Use when the user asks for project status, project health, blockers,
  risks, or a stakeholder update from Hive. Don't use for personal daily
  standups (use hive-standup), personal weekly planning (use weekly-plan), or
  workspace-wide goal and dashboard rollups (use hive-reporting).
---

# Hive Project Status

Create a current-state status report for the requested Hive project (by project name, workspace, or Hive URL).

## Workflow

1. **Resolve workspace and project**:
   - Call `getUsersWorkspaces` if the target workspace is unknown.
   - Call `getProjects` to locate the requested project. If multiple projects match, ask the user to choose before continuing.
2. **Gather project evidence**:
   - Read project metadata along with active actions (`getActions` with `archived: false`), assignees, statuses, due dates, dependencies, relevant recent comments/messages, and pending approvals.
   - Use narrow queries and follow cursor pagination when results are incomplete.
3. **Separate confirmed facts from inferences**:
   - Never infer completion from an action title, stale status, or missing query result.
   - Explicitly note if any part of the data was truncated or inaccessible.
4. **Summarize clearly**:
   - **Overall outcome & health**: Current trajectory (e.g., on track, at risk, blocked) grounded in observed data.
   - **Completed or materially advanced work**: Recent progress with owners.
   - **Overdue or blocked work**: Action title, owner, due date, and blocker reason.
   - **Decisions or approvals needed**: Pending items waiting on review or sign-off.
   - **Smallest concrete next actions**: Actionable next steps to unblock or advance the project.
5. **Include canonical links**:
   - Link referenced actions as `https://app.hive.com/workspace/<workspaceId>?actionId=<actionId>`.

This workflow is read-only. Do not modify Hive unless the user separately asks for a specific change.
