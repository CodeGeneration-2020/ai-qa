---
description: Generate a timestamped QA test report from e2e and visual testing results.
---

## User Input

```text
$ARGUMENTS
```

You **MUST** consider the user input before proceeding (if not empty).

Supported arguments:

| Argument | Behavior |
|----------|----------|
| _(empty)_ | Generate report from existing `playwright-results.json` (no tests run) |
| `e2e` | Run functional e2e tests first, then generate report |
| `visual` | Run visual regression tests first, then generate report |
| `full` | Run both e2e and visual tests, then generate combined report |

## Goal

Generate a timestamped, human-readable markdown QA report in `reports/qa/`. The report reads Playwright's JSON test output, maps results back to spec acceptance criteria for traceability, and writes a structured report file.

**Output path**: `reports/qa/{feature-id}-{type}-{timestamp}.md`

Example: `reports/qa/001-expense-tracker-e2e-2026-03-03T143000.md`

## Operating Constraints

1. **ALWAYS WRITE A FILE**: Unlike other QA skills that output to console, this skill's primary output is a persisted markdown file in `reports/qa/`.
2. **DO NOT MODIFY TEST FILES**: This skill reads results only — it never modifies test files, source code, or specs.
3. **TRACEABILITY**: Every test result must be mapped back to its spec acceptance criterion or edge case where possible.
4. **TIMESTAMP FORMAT**: Use `YYYY-MM-DDTHHMMSS` (filesystem-safe ISO, no colons). Example: `2026-03-03T143000`.

## Execution Steps

### 1. Determine Feature Scope

Run `.specify/scripts/bash/check-prerequisites.sh --json --paths-only` from the repo root. Parse JSON for:
- `FEATURE_DIR` — feature spec directory
- `REPO_ROOT` — repository root

Extract the **feature ID** from directory name (e.g., `001-expense-tracker`).
Get the current **branch name**: `git branch --show-current`.

If not on a feature branch, abort with:
`"ERROR: Not on a feature branch. Switch to a feature branch and try again."`

### 2. Optionally Run Tests

Based on `$ARGUMENTS`:

#### If `e2e`:
Run functional e2e tests (excluding visual regression):
```bash
npx playwright test tests/e2e/{feature-id}/ --project=desktop --project=tablet --project=mobile --ignore-pattern=visual-regression
```

#### If `visual`:
Run visual regression tests:
```bash
npx playwright test tests/e2e/{feature-id}/visual-regression.spec.ts
```

#### If `full`:
Run both commands sequentially — e2e first, then visual. Use a single Playwright invocation if possible:
```bash
npx playwright test tests/e2e/{feature-id}/
```
This runs all tests including visual regression.

#### If empty:
Skip — use existing results from the last test run.

Playwright's JSON reporter automatically writes to `reports/qa/playwright-results.json` after each run.

### 3. Read Playwright Results JSON

Read `{REPO_ROOT}/reports/qa/playwright-results.json`.

If the file does not exist or is empty, abort with:
`"ERROR: No test results found at reports/qa/playwright-results.json. Run /qa.report e2e or /qa.report full to execute tests first."`

Parse the JSON structure. The Playwright JSON reporter outputs:

```
{
  "config": { ... },
  "suites": [
    {
      "title": "test-file-path.spec.ts",
      "suites": [
        {
          "title": "US1 - Record a New Expense",
          "specs": [
            {
              "title": "AC1: Add expense with amount...",
              "tests": [
                {
                  "projectName": "desktop",
                  "status": "expected",  // "expected" = passed, "unexpected" = failed
                  "results": [
                    {
                      "duration": 810,
                      "status": "passed",
                      "errors": []
                    }
                  ]
                }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

For each test, extract:
- **File path** — from the top-level suite title
- **Describe block** — the nested suite title (e.g., "US1 - Record a New Expense")
- **Test title** — the spec title (e.g., "AC1: Add expense with amount...")
- **Status per project** — iterate over `tests[]`, use `projectName` and `status`
  - `"expected"` → PASS
  - `"unexpected"` → FAIL
  - `"skipped"` → SKIP
- **Duration** — from `results[0].duration` (milliseconds)
- **Errors** — from `results[0].errors[]` (join error messages)

Categorize tests into:
- **E2E tests**: files matching `us{NN}-*.spec.ts` (not visual-regression)
- **Visual tests**: files matching `visual-regression.spec.ts`

### 4. Read Spec for Traceability

Read `{FEATURE_DIR}/spec.md`. Extract:
- **User stories**: heading pattern `### User Story N - Title (Priority: PN)`
- **Acceptance scenarios**: numbered GWT lines after `**Acceptance Scenarios**:`
- **Edge cases**: bullet points under `### Edge Cases`

Build a **traceability map** by matching test names to spec scenarios:
- Test name starts with `AC{N}:` or `AS{N}:` → maps to acceptance scenario N of the describe block's user story
- Test name starts with `Edge:` → maps to the best-matching edge case by keyword overlap
- Test name from `visual-regression.spec.ts` → maps to screen names (not spec scenarios)

Track **uncovered** spec scenarios — acceptance criteria with no matching test.

### 5. Generate Markdown Report

Determine the **report type** based on what test data is present:
- Only e2e tests → type = `e2e`
- Only visual tests → type = `visual`
- Both → type = `full`
- Override by `$ARGUMENTS` if explicitly set

Generate the report following this structure:

```markdown
# QA Test Report: {Feature Name}

**Report Date**: YYYY-MM-DD HH:MM
**Feature**: {feature-id}
**Branch**: {branch-name}
**Type**: {E2E | Visual | Full}
**Generated by**: /qa.report

---

## Executive Summary

| Metric | Value |
|--------|-------|
| Total Tests | N |
| Passed | N |
| Failed | N |
| Skipped | N |
| Pass Rate | N% |
| Total Duration | N.Ns |
| Projects Tested | desktop, tablet, mobile |

**Overall Status**: PASS / FAIL

---

## Test Results by User Story

### US1 - {Story Title}

| Test | Desktop | Tablet | Mobile | Duration |
|------|---------|--------|--------|----------|
| AC1: {description} | PASS | PASS | PASS | 0.8s |
| AC2: {description} | PASS | — | — | 0.7s |
| Edge: {description} | FAIL | PASS | PASS | 1.2s |

**US1 Result**: N/N passed

### US2 - {Story Title}

| Test | Desktop | Tablet | Mobile | Duration |
|------|---------|--------|--------|----------|
...

**US2 Result**: N/N passed

---
```

**If visual tests were included, add:**

```markdown
## Visual Regression Results

| Screen | Desktop | Tablet | Mobile | Status |
|--------|---------|--------|--------|--------|
| Empty State | PASS | PASS | PASS | PASS |
| Add Expense Modal | PASS | — | PASS | PASS |
| Expense List | FAIL | PASS | PASS | FAIL |

**Visual Result**: N/N screens passed

---
```

**If any tests failed, add:**

```markdown
## Failures

### FAIL: {test name} ({project})

**File**: {spec file path}
**User Story**: US{N}
**Error**:
```
{playwright error message — truncate to first 20 lines if very long}
```

---
```

**Always include traceability:**

```markdown
## Traceability Matrix

| Spec Requirement | Test | Status |
|------------------|------|--------|
| US1-AC1: {GWT summary} | AC1: {test name} | PASS |
| US1-AC2: {GWT summary} | AC2: {test name} | PASS |
| US1-Edge: {edge case} | Edge: {test name} | PASS |
| US2-AC1: {GWT summary} | AS1: {test name} | PASS |
| US2-AC3: {GWT summary} | _(no test)_ | NOT COVERED |

**Acceptance Criteria Coverage**: N of M covered (N%)
**Edge Case Coverage**: N of M covered (N%)

---
```

**Always include environment:**

```markdown
## Environment

| Property | Value |
|----------|-------|
| Node.js | {output of node --version} |
| Playwright | {from playwright-results.json config or package.json} |
| Browser | Chromium |
| OS | {output of uname -s} {output of uname -r} |
| Viewports | desktop (1440x900), tablet (768x1024), mobile (375x812) |
```

### 6. Write Report File

1. Ensure `reports/qa/` directory exists: `mkdir -p reports/qa/`
2. Generate timestamp from current time: `YYYY-MM-DDTHHMMSS`
3. Construct filename: `{feature-id}-{type}-{timestamp}.md`
4. Write the markdown report to `{REPO_ROOT}/reports/qa/{filename}`

### 7. Output Summary

After writing, output a brief console summary:

```
Report generated: reports/qa/{filename}

Summary: N tests | N passed | N failed | N% pass rate
Duration: N.Ns
Coverage: N/M acceptance criteria | N/M edge cases
```

## Report Filename Convention

```
{feature-id}-{type}-{timestamp}.md
```

| Component | Format | Example |
|-----------|--------|---------|
| feature-id | From directory name | `001-expense-tracker` |
| type | `e2e`, `visual`, or `full` | `full` |
| timestamp | `YYYY-MM-DDTHHMMSS` | `2026-03-03T143000` |

## Playwright Status Mapping

| Playwright `status` | Report Display |
|---------------------|----------------|
| `"expected"` | PASS |
| `"unexpected"` | FAIL |
| `"skipped"` | SKIP |
| `"flaky"` | FLAKY |

## Test Name to Spec Matching

| Test Name Pattern | Spec Match |
|-------------------|------------|
| `AC{N}: ...` or `AS{N}: ...` | Acceptance scenario N of the parent describe block's user story |
| `Edge: ...` | Best-matching edge case by keyword overlap |
| Screen name (visual) | Screen entry in `figma-screens.json` |
| _(no match)_ | Listed as "unmapped" in traceability matrix |
