---
argument-hint: [issue_number]
description: Review work done against a specification file for a GitHub issue
---

# GitHub Issue Review

Follow the `Instructions` below to **review work done against a GitHub issue** to ensure implemented features match requirements. Use the issue to understand the requirements and then use the git diff if available to understand the changes made. Capture screenshots of critical functionality paths as documented in the `Instructions` section. If there are issues, report them if not then report success.

## Variables

issue_number: $1 (optional - if not provided, extract from current branch)
run_id: generate a random 8 character hex string
review_image_dir: `<absolute path to codebase>/agents/<run_id>/review_img/`

## Instructions

### 1. Determine Issue Number

- Check current branch with `git branch --show-current`
- IF `issue_number` parameter is provided:
  - Use the provided issue number
- ELSE:
  - Verify branch follows pattern: `<issue_number>/<issue_type>-<slug>`
  - If branch is `main` or doesn't match pattern, ERROR and stop:
    - "Cannot run issue:review on branch '<branch_name>'. Must provide issue number or be on an issue branch with format: <issue_number>/<issue_type>-<slug>"
  - Extract issue number from branch name (the part before the `/`)

### 2. Analyze Changes

- Run `git diff origin/main` to see all changes made in current branch. Continue even if there are no changes related to the issue.
- Fetch the GitHub issue using `gh issue view {issue_number}` to get the full issue details.
- Read the issue to understand requirements

### 3. Setup Review Environment

- IMPORTANT: Execute `.claude/commands/issue/review/prepare_review_env.md` to start the review environment
- This will start both API and UI on review-specific ports using Docker Compose

### 4. Validate Implementation

- IMPORTANT: If the work can be validated by UI validation then (if not skip the section):
  - Look for corresponding e2e test files in `tests` that mirror the feature name. 
  - IF tests are found:
    - Use e2e test files only as navigation guides for screenshot locations, not for other purposes
  - ELSE:
    - Try to navigate yourself around the app
  - IMPORTANT: To be clear, we're not testing. We know the functionality works. We're reviewing the implementation against the issue to make sure it matches what was requested.
  - IMPORTANT: Take screen shots along the way to showcase the new functionality and any issues you find
    - Capture visual proof of working features through targeted screenshots
    - Navigate to the application and capture screenshots of only the critical paths based on the isue
    - Compare implemented changes with isue requirements to verify correctness
    - Do not take screenshots of the entire process, only the critical points.
    - IMPORTANT: Aim for `1-5` screenshots to showcase that the new functionality works as specified.
    - If there is a review issue, take a screenshot of the issue and add it to the `review_issues` array. Describe the issue, resolution, and severity.
    - Number your screenshots in the order they are taken like `01_<descriptive name>.png`, `02_<descriptive name>.png`, etc.
    - IMPORTANT: Be absolutely sure to take a screen shot of the critical point of the new functionality
    - IMPORTANT: Copy all screenshots to the provided `review_image_dir`
    - IMPORTANT: Store the screenshots in the `review_image_dir` and be sure to use full absolute paths.
    - Focus only on critical functionality paths - avoid unnecessary screenshots
    - Ensure screenshots clearly demonstrate that features work as specified
    - Use descriptive filenames that indicate what part of the change is being verified

### 5. Issue Severity Guidelines

- Think hard about the impact of the issue on the feature and the user
- Guidelines:
  - `skippable` - the issue is non-blocker for the work to be released but is still a problem
  - `tech_debt` - the issue is non-blocker for the work to be released but will create technical debt that should be addressed in the future
  - `blocker` - the issue is a blocker for the work to be released and should be addressed immediately. It will harm the user experience or will not function as expected.

### 6. Output Results

- IMPORTANT: Return ONLY the JSON array with test results
- IMPORTANT: Output your result in JSON format based on the `Report` section below.
- IMPORTANT: Do not include any additional text, explanations, or markdown formatting
- We'll immediately run JSON.parse() on the output, so make sure it's valid JSON
- Ultra think as you work through the review process. Focus on the critical functionality paths and the user experience. Don't report issues if they are not critical to the feature.

### 7. Cleanup

- After review is complete, execute `.claude/commands/issue/review/cleanup_review_env.md` to shutdown the review environment

## Report

- IMPORTANT: Return results **exclusively** as a JSON array based on the `Output Structure` section below.
- `success` should be `true` if there are NO BLOCKING issues (implementation matches isue for critical functionality)
- `success` should be `false` ONLY if there are BLOCKING issues that prevent the work from being released
- `review_issues` can contain issues of any severity (skippable, tech_debt, or blocker)
- `screenshots` should ALWAYS contain paths to screenshots showcasing the new functionality, regardless of success status. Use full absolute paths.
- This allows subsequent agents to quickly identify and resolve blocking errors while documenting all issues

### Output Structure

```json
{
    success: "boolean - true if there are NO BLOCKING issues (can have skippable/tech_debt issues), false if there are BLOCKING issues",
    review_summary: "string - 2-4 sentences describing what was built and whether it matches the isue. Written as if reporting during a standup meeting. Example: 'The natural language query feature has been implemented with drag-and-drop file upload and interactive table display. The implementation matches the spec requirements for SQL injection protection and supports both CSV and JSON formats. Minor UI improvements could be made but all core functionality is working as isueified.'",
    review_issues: [
        {
            "review_issue_number": "number - the issue number based on the index of this issue",
            "screenshot_path": "string - /absolute/path/to/screenshot_that_shows_review_issue.png",
            "issue_description": "string - description of the issue",
            "issue_resolution": "string - description of the resolution",
            "issue_severity": "string - severity of the issue between 'skippable', 'tech_debt', 'blocker'"
        },
        ...
    ],
    screenshots: [
        "string - /absolute/path/to/screenshot_showcasing_functionality.png",
        "string - /absolute/path/to/screenshot_showcasing_functionality.png",
        "...",
    ]
}
```
