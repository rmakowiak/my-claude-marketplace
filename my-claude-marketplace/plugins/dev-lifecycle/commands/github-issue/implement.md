---
description: Fetch a GitHub issue and implement it
argument-hint: [issue_number]
---

# Implement GitHub Issue (GitHub)

Fetch a GitHub issue and implement it. Follow the `Instructions` to implement the issue then `Report` the completed work.

## Variables

issue_number: $1

## Instructions

- IMPORTANT: First, fetch the GitHub issue using `gh issue view {issue_number}` to get the full issue details.
- IMPORTANT: Before starting implementation, create and switch to a new branch:
  - Branch naming format: `<issue_number>/<issue_type>-<slug>`
    - `issue_number`: The GitHub issue number from $1 (e.g., "123")
    - `issue_type`: One of: feat, fix, chore (use "feat" for Feature issues, "fix" for Bug issues, "chore" for Chore issues)
    - `slug`: 2-4 words from the issue title, kebab-case, max 40 chars total for slug
    - Example: "123/feat-conversation-history" or "45/fix-chat-validation"
  - Use `git checkout -b <branch_name>` to create and switch to the branch
  - Confirm the branch was created successfully with `git branch --show-current`
- IMPORTANT: Read `CLAUDE.md` for project context, architecture patterns, and conventions.
- Read the issue carefully, understand all requirements, technical tasks, and acceptance criteria.
- Think hard about the implementation approach and follow existing patterns in the codebase.
- Implement all technical tasks listed in the issue.
- Ensure all acceptance criteria are met.
- Follow the testing checklist if provided.
- Update the .http file if the issue involves API changes (per CLAUDE.md guidelines).
- Use the TodoWrite tool to track progress through the implementation.
- Mark tasks as complete in the GitHub issue as you finish them (use `gh issue comment` to add progress updates).
- IMPORTANT: Run E2E tests as guardrails throughout implementation:
  - After each significant implementation milestone, run relevant E2E tests: `pnpm test:e2e`
  - If tests fail, fix the implementation before proceeding to the next task
  - Use E2E tests to validate the implementation matches requirements
  - Before marking the issue as complete, run the full E2E test suite
  - Ensure all relevant E2E tests pass
  - If E2E tests need to be updated due to intentional behavior changes, update them and document why
  - If new E2E tests are specified in the issue, implement them as part of the work
- IMPORTANT: After implementation, update `CLAUDE.md` if any project-relevant changes were made:
  - New features added to "Current Features" section
  - New architectural patterns or conventions introduced
  - New key file locations or module structures
  - Changes to tech stack or dependencies
  - New development guidelines or best practices
  - Do NOT update if changes are purely bug fixes or minor refactors

## Report

After implementation, provide:
- Branch name used for implementation
- Summary of the work completed in a concise bullet point list
- Files and total lines changed with `git diff --stat`
- Status of all acceptance criteria (which ones are met)
- E2E test results (pass/fail, any tests updated or added)
- Any notes or decisions made during implementation
- Changes made to `CLAUDE.md` (if any) and why
- Suggest next steps or related issues to tackle