---
argument-hint: [review_json]
description: Fix issues identified in GitHub issue review output
---

# GitHub Issue Review Fix

Follow the `Instructions` below to **fix issues identified during GitHub issue review**. This command takes the JSON output from `/github-issue:review` and systematically fixes the identified issues based on their severity.

## Variables

review_json: $1 (required - JSON string containing review results)

## Instructions

### 1. Parse Review Input

- Parse the provided `review_json` input
- Validate it matches the expected structure:
  - `success`: boolean
  - `review_summary`: string
  - `review_issues`: array of issue objects
  - `screenshots`: array of screenshot paths
- If parsing fails, ERROR and stop: "Invalid review JSON provided. Expected JSON matching review output structure."

### 2. Analyze Issues

- Extract all issues from `review_issues` array
- Group issues by severity:
  - `blocker` - Must be fixed immediately
  - `tech_debt` - Should be fixed but not blocking
  - `skippable` - Optional improvements
- If there are no issues, output: "No issues found in review. All functionality matches requirements." and STOP.

### 3. Prioritize and Plan Fixes

- Create a fix plan prioritizing in this order:
  1. All `blocker` issues first
  2. Then `tech_debt` issues
  3. Finally `skippable` issues if time permits
- For each issue to fix:
  - Read the `issue_description` to understand the problem
  - Read the `issue_resolution` to understand the expected fix
  - View the `screenshot_path` if provided to see visual evidence of the issue
  - IMPORTANT: Use the TodoWrite tool to track each issue fix as a separate task

### 4. Fix Issues Systematically

For each issue in priority order:

- Mark the todo as `in_progress`
- Display to user:
  ```
  Fixing review issue #{review_issue_number} [{issue_severity}]
  Description: {issue_description}
  Resolution: {issue_resolution}
  ```
- View the screenshot at `screenshot_path` to understand the visual context (if provided)
- Locate the relevant code files based on the issue description
- Implement the fix according to the `issue_resolution`
- If the fix requires changes across multiple files, make all necessary changes
- Mark the todo as `completed` when done

### 5. Verify Fixes

- After fixing all `blocker` issues, inform the user:
  - "Fixed {count} blocker issue(s)"
  - List each fixed issue with its number and description
- After fixing `tech_debt` issues, inform the user:
  - "Fixed {count} tech debt issue(s)"
  - List each fixed issue with its number and description
- If `skippable` issues were addressed, inform the user similarly

### 6. Summary and Next Steps

- Output a summary:
  ```
  Issue Review Fix Complete

  Fixed {total} issue(s):
  - {blocker_count} blocker(s)
  - {tech_debt_count} tech debt issue(s)
  - {skippable_count} skippable issue(s)

  Original Review Summary:
  {review_summary}

  Next Steps:
  - Run /issue:review again to verify all fixes
  - If successful, proceed with /issue:commit
  ```

### 7. Error Handling

- If unable to fix an issue:
  - Document the reason in a comment
  - Inform the user which issue could not be fixed and why
  - Continue with remaining issues
- If critical errors occur that prevent fixes:
  - Report the error clearly
  - Suggest manual intervention if needed

## Guidelines

- Fix issues incrementally and verify each fix works
- Do not introduce new issues while fixing existing ones
- Maintain code style and patterns consistent with the codebase
- If an issue resolution is unclear, ask the user for clarification before proceeding
- Use the screenshots as visual reference to understand the problem context
- Focus on high-quality fixes rather than quick patches
- Update tests if needed to cover the fixes
