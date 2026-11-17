# Hive Plugin Guidelines

Follow these rules whenever working with Hive workspaces, projects, actions, notes, files, approvals, CRM, finance, dashboards, or workspace automations.

## MCP & Authentication

- Use the `hive-mcp` MCP server (`https://hive-mind.hive.com/mcp`) via OAuth 2.0 (`mcp:read` and `mcp:write` scopes).
- Never embed API keys in MCP URL query strings or hardcode credentials in files or logs.
- If `hive-mcp` tools are missing or return an authentication error, load and follow the `hive-setup` skill to guide OAuth connection rather than concluding Hive is unavailable.

## Workspace & Entity Resolution

- Resolve the target Hive workspace using `getUsersWorkspaces` when the user has not specified one. If multiple workspaces or projects match, ask the user to choose before writing.
- Never invent Hive IDs, statuses, labels, projects, assignees, custom fields, integrations, or workflow shapes. Resolve them from Hive first.
- Prefer human-readable names and canonical Hive links over raw IDs unless the user explicitly asks for IDs.
- Always format Hive action links canonically as:
  `https://app.hive.com/workspace/<workspaceId>?actionId=<actionId>`
  (host `app.hive.com`, camelCase `actionId` query param).

## Read-Before-Write & Mutation Safety

- Prefer read operations before writes when exploring, searching, comparing options, or preparing updates.
- Read the existing action, project, or record before updating it so edits preserve assignees, status, project, labels, and other context.
- Require explicit user confirmation before destructive, bulk, or hard-to-reverse mutations — including archiving or deleting work, bulk status updates, bulk field edits, and Finance ledger writes (`destructiveHint: true` tools such as `postJournal`, `createVendorPayment`, `createReceipt`, or `bulkPostFinanceRecords`).
- After any confirmed write, read back the created or updated record to verify the change and return exact Hive links or human-readable details.
- If a write fails, report the error clearly and leave unaffected records unchanged; do not blindly retry non-idempotent mutations.

## Tool Parameter & Content Conventions

- **`getActions`**: Use `specificIds` (not `text`) for direct action ID lookups. Pass `archived: false` when searching live active work.
- **`insertActions`**: Pass `workspace` (not `workspaceId`) and `markdownDescription`. When creating a subaction (`parent`), read the parent action first to inherit appropriate `projectId`, `assignees`/`teamAssignee`, `status`, `labels`, and `priorityLevelId` (do not blindly copy deadlines or branch links).
- **Comments vs. Descriptions**: Use `insertMessage` with `bodyMarkdown` for thread updates, status notes, and comments. Only call `updateActionsDescription` (with `markdownDescription`) when the user specifically asks to update the action description itself.
- **Statuses & Labels**: `updateActionsStatus` must use an exact status string that exists on the target project or workspace. Use `updateActionsLabels` with `{ workspaceId, actionIds, labelIds, operation: "ADD" | "REMOVE" }`.
- **Custom Fields**: For select custom fields use `selectedValues: ["<display string>"]`; for text custom fields use `value`.
- **Email & Calendar**: Create or update drafts (`createDraftEmail`, `editDraft`) by default rather than sending outbound emails directly unless explicitly requested. Check calendar availability (`getCalendarAvailabilities`) before scheduling or moving events.
- **Pagination**: When a request implies all matching records, paginate until complete. Otherwise, return a scoped preview and clearly state that it is a preview.
- **File Library Uploads**: Never send binary file bytes through MCP. Use the 3-step `prepareFileLibraryUploads` (bounded to <=20 files per batch with a consistent `uploadKey`) -> direct HTTP `PUT` to each signed `uploadUrl` -> `completeFileLibraryUploads` flow.
