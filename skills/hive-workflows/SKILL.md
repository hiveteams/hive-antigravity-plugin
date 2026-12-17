---
name: hive-workflows
description: >-
  Operate core Hive workspace, project, action, message, and File Library
  workflows safely through Hive MCP. Use when creating, updating, commenting
  on, organizing, or uploading files to Hive workspaces, projects, and actions.
  Don't use for workspace setup or intake-form/automation design (use
  hive-workspace-design), executive reporting (use hive-reporting), or external
  API scripting (use hive-api).
---

# Hive Workflows

Use `hive-mcp` tools for live workspace, project, action, message, and File Library operations.

## Core Conventions

- **Workspace & Project Discovery**: Start with `getUsersWorkspaces` and `getProjects` if context is missing. Never guess IDs, statuses, labels, or custom fields.
- **Canonical Action URLs**: Format links as `https://app.hive.com/workspace/<workspaceId>?actionId=<actionId>`.
- **Action Lookups & Creation**:
  - `getActions`: Pass `specificIds` (not `text`) for direct ID lookups; pass `archived: false` for active-work searches.
  - `insertActions`: Pass `workspace` (not `workspaceId`) and `markdownDescription`. For subactions (`parent`), call `getActions` on the parent first and inherit `projectId`, `assignees`/`teamAssignee`, `status`, relevant `labels`, and `priorityLevelId` (omit parent `deadline`, `agileStoryPoints`, and `githubBranchNames` unless explicitly requested).
  - `showActions`: Render interactive Hive action cards when helpful.
- **Updating Actions**:
  - Read existing state with `getActions` before editing so existing context is preserved.
  - `updateActionsStatus`: Always use an exact valid status string for that project/workspace (e.g., check existing statuses rather than guessing `"Complete"` vs `"Completed"`).
  - `updateActionsLabels`: Pass `{ workspaceId, actionIds, labelIds, operation: "ADD" | "REMOVE" }`.
  - `updateActionsCustomField`: Use `selectedValues: ["<display string>"]` for select fields and `value` for text fields.
  - `updateActionParent` / `updateProjectParent`: Nest or promote to top-level (`parentId` / `parentProjectId` omitted or `null`).
  - `updateActionsDescription`: Pass `markdownDescription` only when the user specifically requests changing the action description.
- **Action Comments & Messages**:
  - Use `insertMessage` with `containerType`, `containerId`, and `bodyMarkdown` for status notes, review links, and action-thread replies.
- **Pagination**:
  - When a request implies all matching records, paginate until complete. Otherwise, return a scoped preview and state clearly that it is a preview.

## Direct File Library Folder Uploads

Never send binary file bytes through MCP. Upload local files or folders to Hive's File Library using this safe upload flow:

1. **Enumerate and confirm local files first**:
   - Resolve the full local file list before calling `prepareFileLibraryUploads`.
   - Exclude dotfiles and potential secrets by default (such as `.env*`, private keys, credentials, and `.git/` files) unless the user explicitly asks to include a specific file.
   - Display the resolved local file list (paths, file count, sizes) and target Hive destination, and wait for explicit user confirmation before preparing or uploading.
2. **Prepare upload batch (`prepareFileLibraryUploads`)**:
   - Provide `workspaceId`, destination `parentId` (or `null` for root), a stable `uploadKey` for idempotent retries, and up to **20 files** per call with `relativePath` (2–10 forward-slash segments, e.g. `Cases/CASE-101/report.pdf`; at most 40 unique folders per batch), `contentType`, and `size`.
   - For larger confirmed folders (>20 files), split into chunks reusing the same `uploadKey` and manifest metadata.
3. **Validate `uploadUrl` and transfer bytes via HTTP `PUT`**:
   - Before issuing any HTTP `PUT`, verify that each returned `uploadUrl` uses `https://` and points to an expected Hive (`*.hive.com`) or AWS S3 (`*.amazonaws.com`) upload host. Reject `http://`, localhost/loopback, private or metadata IP addresses, or any unexpected host.
   - Send each file's bytes directly to the validated signed `uploadUrl`, setting the exact `Content-Type` header from the preparation item (and `x-amz-acl: private` when required by the signed URL).
4. **Complete & verify**:
   - Call `completeFileLibraryUploads` with the prepared `fileIds` so Hive verifies the uploaded objects in S3.
   - If completion status is uncertain, call `getFileLibraryUploadStatus` with `workspaceId` and `fileIds` (do not re-upload blindly; reuse the same `uploadKey` and metadata to recover).

## Live Data Safety

- Read before writing and verify every confirmed write with a readback.
- Require explicit user confirmation before deleting, archiving, or bulk-modifying records.
- Do not expose raw IDs unless requested; prefer human-readable names and canonical Hive links.
