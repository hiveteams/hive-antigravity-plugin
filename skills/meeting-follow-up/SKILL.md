---
name: meeting-follow-up
description: >-
  Turn meetings, notes, transcripts, calendars, or conversation context into
  structured decisions, owners, next steps, email drafts, and reviewed Hive
  actions. Use for meeting follow-ups, action-item capture, recaps, or
  converting decisions into tracked Hive work. Don't use for daily standups (use
  hive-standup), weekly prioritization (use weekly-plan), or read-only project
  status reports (use project-status).
---

# Hive Meeting Follow-Up

Convert meeting notes, transcripts, calendar context, or the current conversation into concrete execution in Hive.

## Workflow

1. **Gather meeting context**:
   - Read relevant Hive notes (`searchNotes`, `getNotes`), meetings and transcripts (`getMeetings`, `getMeetingTranscript`), user calendar (`getUserCalendar`), or user-provided text.
   - If multiple meetings match the user's description, ask one concise disambiguation question.
2. **Extract the execution layer**:
   - **Decisions**: Explicit agreements and outcomes.
   - **Commitments & owners**: Concrete, assignable action titles with owners (never invent an owner or deadline).
   - **Dates & dependencies**: Due dates, milestones, and blockers.
   - **Open questions & follow-up recipients**: Unresolved items and who needs an update.
3. **Check Hive before proposing writes**:
   - Resolve the target Hive workspace (`getUsersWorkspaces`) and project (`getProjects`).
   - Read existing active actions (`getActions` with `archived: false`) in the target project to avoid duplicates.
4. **Propose and confirm before writing**:
   - Present a compact proposed change set listing action title, owner, due date, project, and source context for every item.
   - Ask for explicit user confirmation before creating or updating Hive records. Treat user edits to owner, date, project, or scope as requiring updated confirmation before writing.
5. **Execute confirmed writes and read back**:
   - Make only the smallest requested writes (`insertActions` with `workspace` and `markdownDescription`, `insertMessage` with `bodyMarkdown`, or note updates).
   - Read every created or updated action back and return canonical Hive links (`https://app.hive.com/workspace/<workspaceId>?actionId=<actionId>`).
   - If any write fails, report the first failure clearly and leave unaffected records unchanged; do not blindly retry non-idempotent writes.
6. **Follow-up drafts & scheduling (when requested)**:
   - Default to creating or updating email drafts (`createMailDraft`, `updateMailDraft`, `updateMailDraftBody`) rather than sending outbound emails directly. Before sending or scheduling any outbound email (even if the user initially asked to send it), display the concrete recipients (`to`, `cc`, `bcc`), subject, and body, and wait for explicit user confirmation.
   - Check calendar context (`getUserCalendar`, `getMeetings`) before creating or updating follow-up meetings (`createMeeting` or connected calendar tools). Before creating or updating any calendar event or meeting that includes external attendees (whether ambiguous or unambiguous), display the concrete title, date/time, full attendee list, and description/details, and wait for explicit user confirmation.

Never archive, delete, or bulk-update unrelated Hive work through this workflow.
