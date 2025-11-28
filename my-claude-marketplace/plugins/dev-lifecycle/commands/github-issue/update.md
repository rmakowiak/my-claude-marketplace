---
description: Update an existing GitHub issue to match the standard Issue Format
argument-hint: <issue_number>
---

# Update GitHub Issue (GitHub)

Update an existing GitHub issue to match the standard `Issue Format`. This command fetches the current issue content, incorporates your update request, and brings it to the standards defined in `github-issue:create`.

## Variables

issue_number: $1

## Instructions

- IMPORTANT: Read `CLAUDE.md` for project context, architecture patterns, and conventions.
- IMPORTANT: You're updating an existing GitHub issue to improve its structure, add missing details, or incorporate new requirements.
- Fetch the existing issue using `gh issue view $1 --json title,body,labels,state`
- Parse the existing issue content to understand:
  - Current title and description
  - What sections already exist
  - What details are already documented
  - What's missing or incomplete
- Ask the user what updates they want to make to the issue (if not already provided in context)
- Research the codebase to understand existing patterns, architecture, and conventions:
  - Explore similar features already implemented
  - Understand the file structure and module organization
  - Identify existing patterns to follow
  - Find relevant test files and patterns
- IMPORTANT: Merge the existing content with your updates and ensure ALL sections from the `Issue Format` are present and complete.
- IMPORTANT: Replace every <placeholder> in the `Issue Format` with concrete values. Add as much detail as needed to implement the work successfully.
- Use your reasoning model: THINK HARD about the requirements, design, technical approach, and implementation details.
- Follow existing patterns and conventions in the codebase. Don't reinvent the wheel.
- Design for extensibility and maintainability.
- If you need a new library, mention it in the `Technical Tasks` section with installation command.
- Don't use decorators. Keep it simple.
- Respect requested files in the `Relevant Files` section.
- Start your research by reading the `CLAUDE.md` and `README.md` files.
- After creating the updated issue body, use the GitHub CLI to update the issue:
  - Use `gh issue edit $1 --body "<updated_body>"` or use a temp file: `gh issue edit $1 --body-file <temp_file>`
  - Update labels if needed using `gh issue edit $1 --add-label "label1,label2"`
  - Update title if needed using `gh issue edit $1 --title "new title"`
- After updating, report what changed and show the issue URL

## Relevant Files

Focus on the following files:

- `CLAUDE.md` - Contains project context, architecture, patterns, and conventions.
- `README.md` - Contains the project overview and setup instructions.
- `apps/api/src/**` - Contains the backend codebase.
- `apps/ui/src/**` - Contains the frontend codebase.
- `apps/api/*.http` - Contains HTTP request examples for manual testing.
- `test/**` - Contains tests

Ignore all other files in the codebase.

## Issue Format

The GitHub issue body should be formatted as follows (same as issue:create):

```md
# <Issue Title>

**Type:** <Feature|Bug|Chore>
**Dependencies:** <list of issue numbers this depends on, or "None">

---

## User Story

**As a** <type of user>
**I want to** <action/goal>
**So that** <benefit/value>

---

## Scope

<describe the scope of work in 2-3 sentences, what will be done>

### What's Included
<bulleted list of specific features/functionality that will be implemented>
- Item 1
- Item 2
- Item 3

### What's NOT Included
<bulleted list of related features that are explicitly out of scope for this issue>
- Item 1
- Item 2
- Item 3

---

## Technical Tasks

<organize tasks by area/phase with clear h3 headers. Be specific and detailed. Include code examples where helpful. Break down into logical sections like "Backend - API Changes", "Frontend - Components", "Database Changes", "Testing", etc.>

### <Task Area 1>

- [ ] Task 1
  <optional: include code snippet or technical details>
- [ ] Task 2
- [ ] Task 3

### <Task Area 2>

- [ ] Task 1
- [ ] Task 2

### Update .http File

- [ ] Add relevant HTTP examples to test the changes manually
  ```http
  ### Example Request
  GET http://localhost:3001/api/...
  ```

---

## Acceptance Criteria

<list specific, testable criteria that must be met for the issue to be considered complete. Be precise and measurable.>

### <Category 1>
- [ ] Criterion 1
- [ ] Criterion 2

### <Category 2>
- [ ] Criterion 1
- [ ] Criterion 2

---

## Testing Checklist

<provide a detailed manual testing checklist with specific steps to validate the implementation>

### <Test Category 1>

1. **Test Name**
   - Step 1
   - Step 2
   - Expected result

2. **Test Name**
   - Step 1
   - Step 2
   - Expected result

### <Test Category 2>

1. **Test Name**
   - Step 1
   - Step 2
   - Expected result

---

## E2E Test Cases

<provide specific E2E test scenarios based on the user story and acceptance criteria. Each test case should describe the complete user flow and expected outcome. These will guide the implementation of automated E2E tests.>

### <Feature Area 1>

1. **Test Case Name**
   - **Setup**: Initial state/preconditions (e.g., user logged in, specific data exists)
   - **Steps**:
     1. User action (e.g., Navigate to /dashboard)
     2. System response (e.g., Dashboard loads with data)
     3. User action (e.g., Click "Add Meal" button)
     4. System response (e.g., Modal opens)
   - **Expected Result**: What should happen at the end of the flow
   - **Assertions**: Specific checks to make (e.g., meal appears in list, API called with correct data, UI updates)

2. **Test Case Name**
   - **Setup**: ...
   - **Steps**: ...
   - **Expected Result**: ...
   - **Assertions**: ...

### <Feature Area 2>

1. **Test Case Name**
   - Setup, Steps, Expected Result, Assertions...

### Error Scenarios

1. **Error Case Name**
   - **Setup**: Preconditions that trigger the error
   - **Steps**: Actions that cause the error
   - **Expected Result**: How the error should be handled
   - **Assertions**: Error messages, UI state, etc.

---

## Definition of Done

- [ ] All technical tasks completed
- [ ] All acceptance criteria met
- [ ] Manual testing completed
- [ ] Code follows existing patterns
- [ ] No regressions introduced
- [ ] .http file updated (if applicable)
- [ ] Error handling implemented
- [ ] Loading states implemented (if UI changes)

---

## Notes

### Design Decisions

<document key design decisions and rationale>

**Decision 1**
- Rationale

**Decision 2**
- Rationale

### Alternative Approaches Considered

<document alternatives that were considered but not chosen>

**Approach 1**
- Pros: ...
- Cons: ...
- Decision: ...

### User Experience Flow

<if applicable, document the user flow in a step-by-step manner>

```
1. User action
2. System response
3. User action
4. System response
```

### Future Enhancements (Out of Scope)

<list potential future improvements related to this work>

- Enhancement 1
- Enhancement 2
- Enhancement 3

### <Other Relevant Sections>

<add any additional sections relevant to this issue, such as:>
- Accessibility Considerations
- Performance Considerations
- Security Considerations
- Data Migration Notes
- API Contract Changes
- etc.

---

## Review Points

When reviewing this issue, check:
1. <Question 1>
2. <Question 2>
3. <Question 3>
<list key questions/checkpoints for code review>
```

## Update Strategy

When updating the issue:

1. **Preserve Existing Content**: Keep all valuable information from the original issue
2. **Fill Gaps**: Add missing sections from the standard format
3. **Enhance Details**: Add more specificity to vague sections
4. **Maintain Consistency**: Ensure the updated issue follows the standard format exactly
5. **Update Labels**: Add or update labels to match the issue type and scope
6. **Preserve Checkboxes**: Keep checkbox states (checked/unchecked) from the original

## Report

After updating the GitHub issue, report:
1. The GitHub issue number
2. The GitHub issue URL
3. What sections were added/updated
4. What labels were changed (if any)
5. A summary of the key changes made

Example:

✅ Updated GitHub Issue #123: Add conversation history
🔗 URL: https://github.com/<owner>/<repo>/issues/123
📝 Changes:
   - Added complete User Story section
   - Enhanced Technical Tasks with code examples
   - Added missing E2E Test Cases section
   - Updated scope to clarify included/excluded features
🏷️  Labels: Added "frontend", kept existing "feature", "chat"
