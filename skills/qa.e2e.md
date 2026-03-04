---
description: Write and run Playwright e2e tests for the current feature based on spec acceptance scenarios and edge cases.
---

## User Input

```text
$ARGUMENTS
```

You **MUST** consider the user input before proceeding (if not empty). It may contain a user story filter (e.g., `US1` or `US1,US3`).

## Goal

Generate functional Playwright e2e tests that cover all acceptance criteria and edge cases from a feature's spec.md. First check the spec for any explicit testing or coverage requirements — if none are found, default to covering ALL acceptance scenarios and ALL edge cases. This skill produces tests that validate **functionality only** — no visual regression or screenshot-based assertions.

## Operating Constraints

1. **ANALYSIS PHASE IS READ-ONLY**: Do **not** create or modify any files until the user explicitly approves the test plan. Output a structured test plan first.
2. **NO VISUAL REGRESSION**: Never generate `toHaveScreenshot()`, `toMatchSnapshot()`, or any screenshot/visual-comparison assertions. Only use functional assertions (`toBeVisible()`, `toHaveCount()`, `toContainText()`, etc.).
3. **FOLLOW EXISTING CONVENTIONS**: Use the same import patterns, test structure, naming conventions, selector priorities, and assertion styles found in existing test files under `tests/e2e/`.
4. **REUSE SHARED INFRASTRUCTURE**: Prefer existing helpers and fixtures. Only create new ones when the feature requires operations not covered by existing helpers.
5. **READ APP SOURCE**: Before generating test bodies, read the actual application source code (components, stores, services) to understand real selectors, form IDs, button names, validation messages, and UI behavior. Do NOT guess selectors from spec text alone.

## Execution Steps

### 1. Determine Feature Scope

Run `.specify/scripts/bash/check-prerequisites.sh --json --paths-only` from repo root. Parse the JSON output for:
- `FEATURE_DIR` — absolute path to the feature's spec directory
- `FEATURE_SPEC` — absolute path to spec.md
- `REPO_ROOT` — repository root

Extract the **feature ID** from the directory name (e.g., `001-expense-tracker`).

If the script fails (e.g., not on a feature branch), abort with:
`"ERROR: Not on a feature branch. Switch to a feature branch (e.g., 001-feature-name) and try again."`

### 2. Parse the Specification

Read `FEATURE_SPEC` (i.e., `FEATURE_DIR/spec.md`). Extract the following:

#### a) User Stories

Find all headings matching the pattern:
```
### User Story N - Title (Priority: PN)
```

For each user story, extract:
- **Story number** (e.g., `1`)
- **Story title** (e.g., `Record a New Expense`)
- **Story slug** — derive from title: lowercase, drop articles ("a", "an", "the"), take 2-4 meaningful words, join with hyphens (e.g., `record-expense`)
- **Priority** (e.g., `P1`)
- **Acceptance scenarios** — find `**Acceptance Scenarios**:` after the story heading, then collect all numbered GWT lines until hitting `---`, `###`, or another story heading. Each line follows: `N. **Given** X, **When** Y, **Then** Z`

#### b) Edge Cases

Find the `### Edge Cases` section. Parse each bullet point as a test scenario. Each follows the pattern:
```
- What happens when [condition]? → [expected behavior]
```
or simply:
```
- [description of edge scenario and expected behavior]
```

Map each edge case to its most relevant user story by keyword overlap with story titles and acceptance scenarios. If no clear match, assign to the story with the broadest scope or the highest-priority story.

#### c) Testing Requirements

Search for any explicit testing sections in the spec (headings containing "Test", "Coverage", or "Quality" outside the standard GWT structure). If found, use those requirements to determine scope. If not found (the common case), default to covering **ALL** acceptance scenarios and **ALL** edge cases.

### 3. Apply User Story Filter

If `$ARGUMENTS` contains a story filter (e.g., `US1`, `US2,US3`, `us1`):
- Parse the filter into a list of story numbers (case-insensitive).
- Filter the extracted stories to only include those numbers.
- Include edge cases that map to filtered-in stories.
- If a filter specifies a non-existent story number, warn the user but continue with valid ones.

If `$ARGUMENTS` is empty, include ALL stories and ALL edge cases.

### 4. Detect Existing Test Infrastructure

#### a) Existing test files

List all `.spec.ts` files in `tests/e2e/{feature-id}/`. Exclude `visual-regression.spec.ts`. For each file, determine if it covers a story that will be generated (match by `us{NN}` prefix).

#### b) Existing helpers

Read all files in `tests/e2e/helpers/` to understand available helper functions (e.g., `resetApp`, `seedExpenses`, `addExpenseViaUI`).

#### c) Existing fixtures

Read all files in `tests/e2e/fixtures/` to understand available test data (e.g., `DEFAULT_EXPENSES`, `SINGLE_EXPENSE`).

#### d) Application source code

Read the feature's application source to understand:
- Component structure and form element IDs
- Button names and labels
- Validation error messages
- State management patterns
- Route structure

This is **critical** — test selectors must match the actual DOM, not guesses from the spec.

### 5. Output Test Plan

Produce a console-only Markdown report (do NOT write to a file):

```
## E2E Test Generation Plan

**Feature**: {feature-id}
**Spec**: {path to spec.md}
**Filter**: {filter or "All stories"}
**Date**: {YYYY-MM-DD}

### Test Files

| # | File | Story | AC Tests | Edge Tests | Status |
|---|------|-------|----------|------------|--------|
| 1 | us01-{slug}.spec.ts | US1 - {Title} | N | N | NEW/EXISTS |

### Test Case Details

**us01-{slug}.spec.ts** (NEW/EXISTS)
- AC1: {short description from GWT}
- AC2: {short description}
- Edge: {edge case description}

### Helpers & Fixtures

| Item | Action | Path |
|------|--------|------|
| resetApp() | REUSE | tests/e2e/helpers/{file}.ts |
| {newHelper}() | CREATE | tests/e2e/helpers/{feature}-helpers.ts |

### Summary

- Total test files: N (M new, K existing)
- Total test cases: N (M acceptance + K edge)
```

### 6. User Confirmation

Ask the user to approve the test plan before writing any files. Present these options:

- **"Generate new files only"** — skip test files that already exist, only create NEW ones
- **"Regenerate all"** — overwrite all test files (only offer this if existing files were detected)
- **"Cancel"** — abort without writing anything

Wait for explicit user approval before proceeding.

### 7. Generate Test Files

For each approved test file, create it at:
```
tests/e2e/{feature-id}/us{NN}-{story-slug}.spec.ts
```

Follow the **exact** conventions from existing test files (see Test File Template Reference below).

**Test body generation rules:**
- The **Given** clause maps to the **Arrange** phase (setup, seeding, navigation)
- The **When** clause maps to the **Act** phase (user interactions — clicks, fills, selects)
- The **Then** clause maps to the **Assert** phase (expect assertions)
- Use selectors discovered from the actual app source code in Step 4d
- Use existing helpers (`resetApp`, `seedExpenses`, `addExpenseViaUI`, etc.) wherever applicable
- Edge case tests go at the end of the describe block, prefixed with `'Edge: '`

### 8. Generate Helpers and Fixtures (if needed)

If the test plan identified new helpers or fixtures to create:

**New helpers** — create at `tests/e2e/helpers/{feature-slug}-helpers.ts`:
- Import `{ type Page }` from `@playwright/test`
- Export typed async functions with JSDoc comments
- Follow the exact pattern from existing helpers

**New fixtures** — create at `tests/e2e/fixtures/{feature-slug}-data.ts`:
- Export typed constants
- Follow the exact pattern from existing fixtures

### 9. Run Tests and Report Results

Run the generated tests:
```bash
npx playwright test tests/e2e/{feature-id}/ --project=desktop --ignore-pattern=visual-regression
```

**If all tests pass**, output:

```
## E2E Test Results

**Feature**: {feature-id}
**Status**: PASS
**Run time**: Xs

| File | Tests | Passed | Status |
|------|-------|--------|--------|
| us01-{slug}.spec.ts | N | N | PASS |

All {N} tests passed.
```

**If any tests fail**, output the failure details and ask:
`"Would you like me to fix the failing tests?"`

If the user accepts, iterate through failures and fix them one at a time:
1. Read the Playwright error output to understand the failure
2. Re-read the relevant app source code if needed
3. Fix the test (wrong selector, wrong expected text, timing issue, etc.)
4. Re-run the fixed test to verify

Repeat until all tests pass or the user chooses to stop.

## Spec Parsing Reference

### User Story Heading Pattern
```
### User Story (\d+)\s*-\s*(.+?)\s*\(Priority:\s*(P\d+)\)
```

### Acceptance Scenario Pattern
```
^\d+\.\s*\*\*Given\*\*\s*(.+?),\s*\*\*When\*\*\s*(.+?),\s*\*\*Then\*\*\s*(.+)$
```

### Edge Case Bullet Pattern
```
^-\s*(.+)$
```
Lines under the `### Edge Cases` heading that start with `-`.

### Story Slug Derivation
1. Take the story title (e.g., "Record a New Expense")
2. Lowercase, remove articles ("a", "an", "the")
3. Take 2-4 meaningful words, join with hyphens
4. Example: "Record a New Expense" → `record-expense`

## Test File Template Reference

All generated test files **must** follow this exact structure:

```typescript
import { test, expect } from '@playwright/test';
import { resetApp, seedExpenses, addExpenseViaUI } from '../helpers/expense-helpers';
import { DEFAULT_EXPENSES } from '../fixtures/test-data';

test.describe('US{N} - {Story Title}', () => {
  test.beforeEach(async ({ page }) => {
    await resetApp(page);
    // If the story needs pre-seeded data, add: await seedExpenses(page, DATA);
  });

  test('AC{N}: {short description}', async ({ page }) => {
    // Arrange (from Given)
    // ...

    // Act (from When)
    // ...

    // Assert (from Then)
    await expect(page.getByText('expected text')).toBeVisible();
  });

  // Edge cases at the end
  test('Edge: {description}', async ({ page }) => {
    // ...
  });
});
```

### Naming Conventions
- Test file: `us{NN}-{story-slug}.spec.ts` (NN is zero-padded, e.g., `01`, `02`)
- Describe block: `'US{N} - {Story Title}'`
- Acceptance test: `'AC{N}: {short scenario description}'`
- Edge case test: `'Edge: {short description}'`

### Selector Priority (use in this order)
1. `getByRole('button', { name: '...' })` — buttons, links, headings
2. `getByLabel('...')` — form inputs with labels/aria-label
3. `getByText('...', { exact: true })` — text content (use `exact` to avoid false matches)
4. `locator('#element-id')` — elements with HTML id attributes
5. `locator('[class*="pattern"]')` — CSS class wildcard (last resort)

### Assertion Patterns (allowed)
- `await expect(locator).toBeVisible()`
- `await expect(locator).not.toBeVisible()`
- `await expect(locator).toHaveCount(n)`
- `await expect(locator).toContainText('...')`
- `await expect(locator).toHaveText('...')`
- `await expect(locator).toHaveValue('...')`
- `await expect(locator).toBeDisabled()`
- `await expect(locator).toBeEnabled()`
- `expect(value).toBe(expected)` — for extracted values
- `expect(value).toContain(expected)` — for string checks

## Explicitly Excluded Patterns

The following are **FORBIDDEN** in generated tests. Never use them:

- `toHaveScreenshot()` — visual screenshot comparison
- `toMatchSnapshot()` — snapshot matching
- `page.screenshot()` — taking screenshots for comparison
- Any import from `@playwright/test` related to visual comparison
- Any reference to `__screenshots__/` directories
- Any `maxDiffPixelRatio` or pixel-comparison logic
