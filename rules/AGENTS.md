# Hive Plugin Guidelines

Follow these rules whenever working with Hive workspaces, projects, actions, notes, files, approvals, CRM, finance, dashboards, or automations. Load the matching Hive skill (such as `hive-workflows`, `meeting-follow-up`, `hive-approvals-proofing`, or `hive-pr`) for tool-specific parameter conventions.

## MCP & Authentication

- Use `hive-mcp` (`https://hive-mind.hive.com/mcp`) via OAuth 2.0 (`mcp:read`, `mcp:write`).
- Never embed API keys in MCP URLs or place plaintext credentials in config files or logs.
- If `hive-mcp` tools are missing or unauthenticated, load `hive-setup` instead of assuming Hive is unavailable.

## Workspace & Entity Resolution

- Resolve the target workspace with `getUsersWorkspaces` when unspecified; ask before writing if multiple workspaces or projects match.
- Never invent Hive IDs, statuses, labels, assignees, custom fields, or workflow shapes — resolve them from Hive first.
- Prefer human-readable names over raw IDs unless asked, and format action links canonically as `https://app.hive.com/workspace/<workspaceId>?actionId=<actionId>`.

## Safety & Confirmation Gates

- Read existing records before updating them so assignees, status, project, labels, and other context stay intact. After any confirmed write, read back the record to verify. On failure, report the error clearly and do not blindly retry non-idempotent mutations.
- Require explicit user confirmation before destructive, bulk, or hard-to-reverse mutations (archiving, deleting, bulk edits, approval routing changes, and `destructiveHint: true` Finance ledger writes), outbound email sends, external calendar invites/updates, and local file uploads.
- **Email & Calendar**: Default to drafts (`createMailDraft`, `updateMailDraft`, `updateMailDraftBody`). Before sending any outbound email or creating/updating a calendar event or meeting with external attendees, display concrete recipients/attendees, subject/title, time, and body/details, and wait for explicit confirmation.
- **File Library Uploads**: Never send binary bytes through MCP. Enumerate and confirm the resolved local file list (excluding dotfiles and secrets unless explicitly requested) first, and verify every signed `uploadUrl` uses `https://` on an expected Hive (`*.hive.com`) or S3 (`*.amazonaws.com`) host before issuing HTTP `PUT`.
