---
description: Create a new GitHub issue using the exact specified markdown Issue Format
argument-hint: [issue_description]
---

# Create GitHub Issue (GitHub)

Create a new GitHub issue using the exact specified markdown `Issue Format`. Follow the `Instructions` to create the issue and use the `Relevant Files` to focus on the right files.

## Variables

issue_description: $1

## Instructions

- IMPORTANT: Read `CLAUDE.md` for project context, architecture patterns, and conventions.
- IMPORTANT: You're creating a GitHub issue to track work based on the `Issue Request` that will add value to the application.
- IMPORTANT: The `Issue Request` describes the work that will be done but remember we're not implementing it yet, we're creating the GitHub issue that will be used to track and implement the work based on the `Issue Format` below.
- Research the codebase to understand existing patterns, architecture, and conventions before planning the issue:
  - Explore similar features already implemented
  - Understand the file structure and module organization
  - Identify existing patterns to follow
  - Find relevant test files and patterns
- IMPORTANT: Replace every <placeholder> in the `Issue Format` with the requested value. Add as much detail as needed to implement the work successfully.
- Use your reasoning model: THINK HARD about the requirements, design, technical approach, and implementation details.
- Follow existing patterns and conventions in the codebase. Don't reinvent the wheel.
- Design for extensibility and maintainability.
- If you need a new library, mention it in the `Technical Tasks` section with installation command.
- Don't use decorators. Keep it simple.
- Respect requested files in the `Relevant Files` section.
- Start your research by reading the `CLAUDE.md` and `README.md` files.
- After creating the issue body, use the GitHub CLI to create the issue:
  - Use `gh issue create` with the formatted body
  - Add appropriate labels based on the issue type (e.g., "feature", "bug", "chore", "frontend", "backend", "fullstack")
  - Add any relevant feature area labels, try to choose from existing first, if does not work, create new label
- After creation, report the issue number and URL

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

The GitHub issue body should be formatted as follows:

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

## Issue Request

$1

## Report

After creating the GitHub issue, report:
1. The GitHub issue number
2. The GitHub issue URL
3. The labels applied
4. Any related issues it was linked to

Example:

✅ Created GitHub Issue #123: Add conversation history
🔗 URL: https://github.com/<owner>/<repo>/issues/123
🏷️  Labels: feature, backend, chat
📎 Related: #456, #789
