---
name: hive-pr
description: >-
  Create a GitHub pull request and link the git branch to its corresponding Hive
  action. Use when opening a PR, submitting code for review, or attaching a
  development branch to a Hive card.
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
3. **Create the pull request**:
   - Use `gh pr create` (or available GitHub tooling) with a clear title derived from the branch/commits and a concise summary body.
   - Include the canonical Hive action link (`https://app.hive.com/workspace/<workspaceId>?actionId=<actionId>`) in the PR description when an action is known.
4. **Resolve and verify the Hive action**:
   - Use the action URL, ID, or title from conversation context if unambiguous; ask the user if multiple actions could match.
   - Fetch the action with `getActions` (`specificIds`) via `hive-mcp` to confirm it exists before modifying it.
5. **Attach the branch to the Hive action**:
   - Use `updateActionGithubBranchNames` to link the branch (`<repo>:<branch>` or the workspace's expected format).
   - Preserve any existing branch links on the action unless the user asks to replace them.
   - Optionally post the PR URL as a comment on the action with `insertMessage` (`bodyMarkdown`) if helpful.
6. **Confirm completion**:
   - Verify the updated action via readback and report both the GitHub PR URL and the canonical Hive action link.
