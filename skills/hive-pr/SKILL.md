---
name: hive-pr
description: >-
  Create a GitHub pull request and link the git branch to its corresponding Hive
  action. Use when opening a PR, submitting code for review, or attaching a
  development branch to a Hive card. Don't use for researching related tickets
  or git history (use hive-related-work) or general Hive action updates
  unrelated to a PR (use hive-workflows).
---

# Hive Pull Requests

Open a GitHub pull request from the current branch and attach the branch to the matching Hive action via `hive-mcp`.

## Workflow

1. **Gather branch and repository context**:
   - Run `git status`, recent `git log`, and diff against the target base branch.
   - Confirm the current branch, remote repository (`origin`), upstream tracking branch, and target base branch.
   - Never commit directly to protected target branches. If there are uncommitted changes, confirm with the user whether to commit before proceeding.
2. **Push the branch if needed**:
   - Push with `git push -u origin HEAD` if no upstream tracking branch exists yet.
3. **Preview, confirm, and create the pull request**:
   - Draft a clear PR title derived from the branch/commits and a concise summary body.
   - If a Hive action is known, consider repository visibility before proposing to include the internal Hive workspace URL (`https://app.hive.com/workspace/<workspaceId>?actionId=<actionId>`) so private workspace URLs are not accidentally leaked in public repositories.
   - Display the concrete PR title, target base branch, full PR body, and explicitly call out whether a Hive link is included. Wait for explicit user confirmation before running `gh pr create` (or equivalent GitHub tooling).
4. **Resolve and verify the Hive action**:
   - Use the action URL, ID, or title from conversation context if unambiguous; ask the user if multiple actions could match.
   - Fetch the action with `getActions` (`specificIds`) via `hive-mcp` to confirm it exists before modifying it.
5. **Attach the branch and optionally comment on the Hive action**:
   - Use `updateActionGithubBranchNames` to link the branch (`<repo>:<branch>` or the workspace's expected format).
   - Preserve any existing branch links on the action unless the user asks to replace them.
   - Do not post a comment on the Hive action automatically. If posting the PR URL via `insertMessage` (`bodyMarkdown`) would be helpful, display the exact proposed comment text and target action first, and wait for explicit user confirmation before posting.
6. **Confirm completion**:
   - Verify the updated action via readback and report both the GitHub PR URL and the canonical Hive action link.
