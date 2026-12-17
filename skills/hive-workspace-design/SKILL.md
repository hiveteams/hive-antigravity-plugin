---
name: hive-workspace-design
description: >-
  Design Hive workspaces, project structures, intake forms, and recurring app
  workflows. Use when bootstrapping a Hive setup for a team, creating request
  forms, or building event-based or scheduled automations. Don't use for
  day-to-day action edits or file uploads (use hive-workflows) or external API
  webhooks and scripts (use hive-api).
---

# Hive Workspace Design

Turn a team's operating model into a practical, minimal-friction setup in Hive.

## Bootstrap a Workspace

1. **Identify team operating model and cadence**:
   - Common patterns include marketing agency delivery, customer management, product launches, strategic planning, client onboarding, product roadmap, and time & resourcing.
2. **Recommend the minimum viable structure**:
   - Define initial projects, sections/statuses, labels, goals, dashboards, forms, and workflows.
   - Decide clearly what stays manual, what should be standardized via templates/forms, and what belongs in automations.
   - Start with a clean, usable v1 rather than an over-engineered taxonomy.
3. **Output**:
   - Recommended Hive structure
   - First projects, views, and labels to create
   - Suggested intake forms and workflows
   - Short rollout sequence

## Design an Intake Form

Use `getForms` to check existing workspace forms before creating new ones (`createForm`).

1. **Start from the workflow outcome**: Create action, create project, map custom fields, send email, or combine outcomes.
2. **Include only essential fields**: Match field types to the data shape (text, select, date, attachment, assignee).
3. **Map answers intentionally**: Route form responses directly into action titles, descriptions, attachments, assignees, labels, or custom field values.
4. **Verify access & sharing**: Confirm workspace visibility, auth requirements, and domain restrictions before publishing externally.

Output the proposed form structure with field names, field types, reasons, and destination mappings, and confirm with the user before creating it in Hive.

## Build an App Workflow Automation

Use `getAppWorkflows` to inspect existing workflows before creating or modifying one (`createAppWorkflow`, `updateAppWorkflow`).

Trigger cues include `"every time"`, `"whenever"`, `"when this happens"`, and recurring schedules like `"every Friday"`.

1. **Resolve the trigger**: Action change, form submission, message activity, schedule, or external integration event.
2. **Resolve conditions**: Project, section, labels, status, assignees, custom fields, or other filters.
3. **Resolve operations**: Update status, add labels, change assignees, create action/subaction, send summary, or generate recap.
4. **Keep prompts focused**: Put recurring schedules, triggers, and filter conditions into structured workflow rules rather than operation prompts.
5. **Confirm impact**: Summarize scope and expected blast radius before creating or activating workflows that affect many records.

Prefer one clean, targeted workflow over a brittle chain unless multi-step orchestration is explicitly required.
