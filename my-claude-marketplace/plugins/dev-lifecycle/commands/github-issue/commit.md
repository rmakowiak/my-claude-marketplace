---
argument-hint: [files]
description: Commit changes and manage PR for GitHub issue branch
---

# Commit and Manage Pull Request (GitHub)

Create a commit on a GitHub issue branch and manage the associated pull request. Follow the `Instructions` to commit changes, then create or update the PR.

## Variables

files: $1 (optional - if not provided, stages all changes)

## Instructions

### 1. Validate Branch

- IMPORTANT: Check current branch with `git branch --show-current`
- Verify the branch follows the pattern: `<issue_number>/<issue_type>-<slug>`
- If branch is `main` or doesn't match the pattern, ERROR and stop:
  - "Cannot run issue:commit on branch '<branch_name>'. Must be on an issue branch with format: <issue_number>/<issue_type>-<slug>"
- Extract the issue number from the branch name (the part before the `/`)

### 2. Create Commit

- Generate commit message elements:
  - `changes_class`: Extract from branch (feat/fix/chore from the `<issue_type>` part)
  - `changes_description`: Brief description of changes (present tense, 50 chars max, no period)
- Commit message format: `<changes_class>: <commit_message>`
  - **IMPORTANT**: Do NOT include issue number in commit message
  - Examples:
    - `feat: add conversation history endpoint`
    - `fix: resolve chat validation error`
    - `chore: update API documentation`
- Stage changes:
  - IF `files` is provided: `git add <files>`
  - ELSE: `git add -A`
- Run `git diff HEAD` to understand changes
- Run `git commit -m "<generated_commit_message>"` to create commit

### 3. Check for Existing PR

- Use `gh pr list --head <current_branch_name>` to check if PR exists
- If PR exists:
  - Push the commit: `git push origin <branch_name>`
  - Fetch the issue details: `gh issue view <issue_number>`
  - Update PR description to include a summary of all work done so far
  - Use `gh pr edit <pr_number> --body "<updated_description>"`
- If NO PR exists:
  - Push the branch: `git push -u origin <branch_name>`
  - Fetch the issue details: `gh issue view <issue_number>`
  - Create PR with:
    - Title format: `#<issue_number>: <issue_title>`
    - Body should include:
      - Brief summary of changes (1-2 paragraphs)
      - Link to issue: `Resolves #<issue_number>`
    - Use `gh pr create --title "<title>" --body "<body>"`

### 4. PR Description Format

When creating or updating PR description, use this format:

```md
## Summary

<1-2 paragraph summary of what was implemented and why>

## Changes

<bulleted list of key changes made>
- Change 1
- Change 2
- Change 3

## Testing

<brief note on how to test the changes>

---

Resolves #<issue_number>
```

## Report

After committing and managing PR, report:

1. The commit message used
2. Whether a new PR was created or an existing PR was updated
3. The PR number and URL
4. The issue number linked

Example for new PR:

```
✅ Committed: feat: add conversation history endpoint
🆕 Created PR #45: #123: Add conversation history
🔗 https://github.com/<owner>/<repo>/pull/45
📎 Resolves: #123
```

Example for existing PR:

```
✅ Committed: feat: update conversation list UI
📤 Pushed to existing PR #45: #123: Add conversation history
🔗 https://github.com/<owner>/<repo>/pull/45
📝 Updated PR description with latest changes
```
