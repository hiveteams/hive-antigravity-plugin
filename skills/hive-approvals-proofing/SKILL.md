---
name: hive-approvals-proofing
description: >-
  Manage multi-stage approval rounds, creative proofing versions, approver
  routing, and sign-off bottlenecks on Hive actions. Use when reviewing proofs,
  configuring approval stages, chasing pending approvals, or uploading new
  proof versions. Don't use for general action edits or folder uploads unrelated
  to proofs (use hive-workflows) or Finance approvals (use
  hive-revenue-services-ops).
---

# Hive Approvals & Proofing

Use `hive-mcp` to inspect creative proofs, route approval stages, unblock pending sign-offs, and upload new proof versions safely.

## Workflow

1. **Inspect pending approvals and proofs**:
   - Resolve the target workspace (`getUsersWorkspaces`) and project (`getProjects`), or read the specific action (`getActions` with `specificIds`).
   - Summarize active approval rounds, stage numbers, current approvers, due dates, and sign-off bottlenecks grouped by reviewer or due date.
   - Check workspace proofing guidelines when relevant (`aiProofingLearnedInstructions`).
2. **Upload and attach a new proof version**:
   - Never send binary file bytes through MCP.
   - Enumerate the exact local file(s) to upload (excluding dotfiles and secrets unless explicitly requested), confirm the file list and target Hive action with the user, and follow the 3-step File Library flow (`prepareFileLibraryUploads` -> direct HTTP `PUT` -> `completeFileLibraryUploads`).
   - Before issuing each HTTP `PUT`, verify that the returned `uploadUrl` uses `https://` and targets an expected Hive (`*.hive.com`) or AWS S3 (`*.amazonaws.com`) upload host; reject `http://`, localhost/internal/metadata endpoints, or unexpected hosts.
   - Attach the uploaded Hive file ID as the next proof version on the action using `addProofVersion`.
3. **Update approval stages or approvers**:
   - Read the existing approval rounds/stages before making edits so current reviewers and ordering are preserved.
   - Present the proposed approver or stage changes (`changeApprovalStageApprover` — user, team, placeholder, or external approver at a numbered stage position) and ask for explicit user confirmation before writing.
   - Read back the updated action/approval round after writing and share the canonical Hive link (`https://app.hive.com/workspace/<workspaceId>?actionId=<actionId>`).

## Guardrails

- Never approve, reject, or alter approval routing on behalf of another stakeholder without explicit user confirmation.
- Prefer `insertMessage` (`bodyMarkdown`) to notify reviewers or post feedback threads rather than overwriting action descriptions.
