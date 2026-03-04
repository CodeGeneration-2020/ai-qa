# QA Skills — Retest Plan

> **Purpose**: A self-contained, repeatable test plan for validating all 6 QA skills against the TaskFlow test project. Designed to be given to Claude Code as instructions for a full regression pass.

---

## How to Use This Document

1. Open Claude Code in the **TaskFlow project** (`/Users/danyyl/Projects/lab/taskflow`)
2. Give Claude this instruction: "Follow the retest plan in `/Users/danyyl/Projects/ai-company/cgs-team/ai-qa/RETEST-PLAN.md`. Execute all scenarios in order, recording pass/fail results."
3. Claude will run each scenario, interact with the skills, and fill in the results table at the end.

---

## Test Project: TaskFlow

**Location**: `/Users/danyyl/Projects/lab/taskflow`
**Skills source**: `/Users/danyyl/Projects/ai-company/cgs-team/ai-qa/skills/`
**App**: React 19 + Zustand + react-router-dom + Vite + Playwright + TypeScript
**Concept**: Task management app with 4 routes (`/`, `/settings`, `/dashboard`, `/notifications`)

### Feature Spec Inventory

TaskFlow has 6 spec directories deliberately designed with varying quality to exercise all skill edge cases:

| Directory | Spec Quality | spec.md | `## Design References` | Figma URL | Edge Cases | User Stories |
|-----------|-------------|---------|----------------------|-----------|------------|-------------|
| `001-task-board` | PERFECT | Yes | Yes | Valid (`www.figma.com/design/ABC123taskboard/...`) | 5 | 4 (US1–US4) |
| `002-user-settings` | BROKEN | Yes | **Missing** | N/A (no section) | None | 3 (US1 missing bold GWT + Priority) |
| `003-search-analytics` | COMPLEX | Yes | Yes | **Two** valid URLs (same fileKey, different nodeIds) | 7 | 4 (multi-step When with `**And**`) |
| `004-notifications` | PARTIAL | Yes | Yes | **Invalid** (`not-a-real-figma-url.com`) | None | 2 |
| `005-empty-feature` | NONE | **No** (`.gitkeep` only) | N/A | N/A | N/A | N/A |
| `badname-no-number` | N/A | Yes (minimal) | N/A | N/A | N/A | Dir name doesn't match `[0-9]{3}-*` |

### Pre-existing Test Artifacts in 001-task-board

**`specs/001-task-board/figma-screens.json`** — 3 screens with deliberately mixed Figma key states:

| Screen Name | figmaFileKey | figmaNodeId | Purpose |
|-------------|-------------|-------------|---------|
| Empty State | `ABC123taskboard` | `1:100` | Has Figma keys — tests key preservation on merge, Tier 2+3 in visual |
| Add Task Modal | _(empty)_ | _(empty)_ | Empty keys — tests linkable screen detection |
| Manually Added Screen | `ABC123taskboard` | `1:200` | Has keys + not detectable by heuristics — tests manual screen retention |

**`tests/e2e/helpers/task-helpers.ts`** — Pre-existing helpers (skills should REUSE, not recreate):
- `resetApp(page)` — clears localStorage, reloads
- `seedTasks(page, tasks)` — sets `task-storage` in localStorage
- `addTaskViaUI(page, title, options?)` — adds a task via the UI form

**`tests/e2e/fixtures/test-data.ts`** — Pre-existing test data:
- `SINGLE_TASK` — one task object
- `DEFAULT_TASKS` — array of 5 tasks with varied statuses/priorities

**`tests/e2e/001-task-board/`** — Empty directory (`.gitkeep` only, no test files)

### App Source — Key Selectors

These are the real selectors in the TaskFlow source code. Skills must discover and use these (not guess):

| Selector | Location | Type |
|----------|----------|------|
| `#task-title` | `src/features/tasks/components/TaskForm/TaskForm.tsx` | input ID |
| `#task-description` | same file | textarea ID |
| `#task-priority` | same file | select ID |
| `#task-status` | same file | select ID |
| `#filter-status` | `src/features/tasks/components/TaskFilters/TaskFilters.tsx` | select ID |
| `#search-tasks` | same file | input ID |
| `#display-name` | `src/features/settings/pages/Settings.tsx` | input ID |
| `#dark-mode-toggle` | same file | button ID |
| `aria-label="Delete task"` | `src/features/tasks/components/TaskList/TaskList.tsx` | aria-label |
| `aria-label="Close modal"` | `src/components/Modal/Modal.tsx` | aria-label |
| Button text: `"Add Task"` | `src/features/tasks/pages/TaskBoard.tsx` | button content |
| Button text: `"Save"` / `"Save Changes"` | `TaskForm.tsx` | button content |
| Button text: `"Edit"` | `TaskList.tsx` | button content |
| Button text: `"Delete"` | `TaskList.tsx` | button content |
| Button text: `"Export Data"` | `src/features/analytics/pages/Dashboard.tsx` | button content |
| Button text: `"Mark All Read"` | `src/features/notifications/pages/Notifications.tsx` | button content |
| Button text: `"Reset All Data"` | `Settings.tsx` | button content |

### App Source — Key Strings

| String | Location | Used For |
|--------|----------|----------|
| `"Title is required"` | `src/features/tasks/services/taskValidation.ts` | Validation error |
| `"Title must be 100 characters or fewer"` | same file | Validation error |
| `"No tasks yet. Create one to get started!"` | `src/features/tasks/components/TaskList/TaskList.tsx` | Empty state |
| `"Create some tasks to see your analytics"` | `src/features/analytics/pages/Dashboard.tsx` | Dashboard empty state |
| `"No notifications yet"` | `src/features/notifications/pages/Notifications.tsx` | Notifications empty state |
| `"Are you sure you want to delete this task?"` | `src/features/tasks/pages/TaskBoard.tsx` | Delete confirmation |

### Routes

| Route | Page Component | Feature |
|-------|---------------|---------|
| `/` | `TaskBoard` | 001-task-board |
| `/settings` | `Settings` | 002-user-settings |
| `/dashboard` | `Dashboard` | 003-search-analytics |
| `/notifications` | `Notifications` | 004-notifications |

---

## Phase 0: Setup

### 0.1 Reset to Clean State

Every retest should start from a clean state. Run these commands:

```bash
cd /Users/danyyl/Projects/lab/taskflow
git checkout 001-task-board
git checkout -- .                    # Discard any working tree changes
git clean -fd tests/e2e/001-task-board/ reports/qa/  # Remove generated test files and reports
```

After reset, verify clean state:

```bash
# These should exist (committed)
ls specs/001-task-board/figma-screens.json       # 3 screens, mixed keys
ls tests/e2e/helpers/task-helpers.ts             # Pre-existing helpers
ls tests/e2e/fixtures/test-data.ts               # Pre-existing fixtures

# These should NOT exist (generated by skills)
ls tests/e2e/001-task-board/*.spec.ts 2>/dev/null  # Should show nothing
ls reports/qa/*.md 2>/dev/null                     # Should show nothing
ls tests/e2e/001-task-board/visual-regression.spec.ts 2>/dev/null  # Should not exist
```

### 0.2 Install Skills

```bash
mkdir -p .claude/commands
cp /Users/danyyl/Projects/ai-company/cgs-team/ai-qa/skills/qa.*.md .claude/commands/
```

### 0.3 Verify Build

```bash
npm run build     # Must pass (no TypeScript errors)
```

### 0.4 Verify Speckit Infrastructure

```bash
.specify/scripts/bash/check-prerequisites.sh --json --paths-only
# Must output valid JSON with FEATURE_DIR pointing to specs/001-task-board
```

---

## Phase 1: `/qa.verify-specs` (4 scenarios)

### Test 1.1 — Single Feature Happy Path

**Pre-state**: On branch `001-task-board`
**Command**: `/qa.verify-specs`

**Expected outcome**:
- Report shows 1 feature scanned
- Check 1 (spec.md exists): **PASS**
- Check 2 (`## Design References` heading): **PASS** (line 7 of spec.md)
- Check 3 (valid Figma URL): **PASS** (`https://www.figma.com/design/ABC123taskboard/...` matches regex)
- Status: **ALL PASS**
- Message: "All 1 features pass verification. No issues found."
- **No remediation offered** (all pass → skip remediation step)

**Assertions**:
- [ ] All 3 checks show PASS
- [ ] No remediation prompt appears
- [ ] No files modified

---

### Test 1.2 — All Features Mode

**Pre-state**: On branch `001-task-board`
**Command**: `/qa.verify-specs all`

**Expected report table** (exact):

| Feature | spec.md | Design References | Figma URL | Status |
|---------|---------|-------------------|-----------|--------|
| `001-task-board` | PASS | PASS | PASS | ALL PASS |
| `002-user-settings` | PASS | FAIL | SKIP | ISSUES FOUND |
| `003-search-analytics` | PASS | PASS | PASS | ALL PASS |
| `004-notifications` | PASS | PASS | FAIL | ISSUES FOUND |
| `005-empty-feature` | FAIL | SKIP | SKIP | ISSUES FOUND |

**Why each result**:
- **002**: spec.md exists but has no `## Design References` heading → Check 2 FAIL → Check 3 SKIP
- **003**: Two valid Figma URLs (`www.figma.com/design/DEF456analytics/...`) → Check 3 PASS (needs at least one)
- **004**: Has `## Design References` heading (PASS) but URL domain is `not-a-real-figma-url.com` (not `figma.com`) → Check 3 FAIL
- **005**: No `spec.md` file (only `.gitkeep`) → Check 1 FAIL → Checks 2,3 SKIP

**Expected summary**:
- Total Features: **5**
- Fully Passing: **2** (40%)
- With Issues: **3** (60%)
- Critical (spec.md missing): **1**
- High (Design References missing): **1**
- Medium (Figma URL missing): **1**

**Assertions**:
- [ ] Exactly 5 features listed (not 6 — `badname-no-number` silently excluded)
- [ ] Results match table above exactly
- [ ] Summary percentages correct
- [ ] Remediation offered ("Would you like me to fix the issues found above?")

---

### Test 1.3 — Decline Remediation

**Pre-state**: Immediately after Test 1.2 report
**Action**: Decline the remediation prompt (say "No")

**Assertions**:
- [ ] Skill stops cleanly
- [ ] `git status` shows no modified spec files
- [ ] No spec.md files were changed

---

### Test 1.4 — Non-Feature Branch Error

**Pre-state**: `git checkout main`
**Command**: `/qa.verify-specs`

**Expected outcome**: Error message containing "Not on a feature branch"

**Cleanup**: `git checkout 001-task-board`

**Assertions**:
- [ ] Error message displayed (not a crash)
- [ ] Suggests using `/qa.verify-specs all` or switching to feature branch

---

## Phase 2: `/qa.screens` (4 scenarios)

### Test 2.1 — All Stories with Merge

**Pre-state**: On `001-task-board`, `figma-screens.json` has original 3 screens
**Command**: `/qa.screens`

**Expected screen detection** (minimum — skill may detect more via heuristics):

| Screen Name | Story | Route | Preconditions | Viewports | Detection Rule |
|-------------|-------|-------|---------------|-----------|----------------|
| Empty State | US2 | `/` | _(none)_ | D/T/M | Rule 2: Empty/Initial State |
| Add Task Modal | US1 | `/` | click "Add Task" | D/M | Rule 1: Modal/Dialog |
| Task List With Items | US2 | `/` | seed "default-tasks" | D/T/M | Rule 3: Data-Populated |
| Edit Task Modal | US3 | `/` | seed + click "Edit" | D/M | Rule 5: Form Variant |
| Filtered Tasks (status) | US4 | `/` | seed + select `#filter-status` | D | Rule 4: Filtered State |

**Merge analysis must show**:

| Existing Screen | Action | Figma Keys After Merge |
|----------------|--------|----------------------|
| Empty State | KEEP (matches detection) | **Preserved**: `ABC123taskboard` / `1:100` |
| Add Task Modal | KEEP (matches detection) | Preserved as empty |
| Manually Added Screen | KEEP (not detected, but must NOT be removed) | **Preserved**: `ABC123taskboard` / `1:200` |
| _(new screens)_ | ADD | Empty keys |

**After user approves "Generate"**:

**Assertions**:
- [ ] Screen Generation Plan shows detected screens with correct routes and preconditions
- [ ] Merge Analysis shown (file already exists)
- [ ] "Empty State" retains `figmaFileKey: "ABC123taskboard"` and `figmaNodeId: "1:100"`
- [ ] "Manually Added Screen" is still present in output (not removed)
- [ ] "Manually Added Screen" retains its Figma keys
- [ ] New screens have empty Figma keys (`""`)
- [ ] Output JSON validates against `.specify/schemas/figma-screens.schema.json`
- [ ] All precondition `target` values match actual app source selectors/button names

---

### Test 2.2 — Story Filter (US1)

**Command**: `/qa.screens US1`

**Assertions**:
- [ ] Filter shown as "US1"
- [ ] Only US1-derived screens in plan (e.g., "Add Task Modal")
- [ ] Edge cases mapped to US1 included (empty title, 100 chars, etc. — likely skipped as Rule 6)
- [ ] Screens from US2/US3/US4 NOT newly generated
- [ ] Existing screens preserved via merge

---

### Test 2.3 — Multi-Story Filter

**Command**: `/qa.screens US1,US3`

**Assertions**:
- [ ] Filter line shows "US1,US3"
- [ ] Only US1 + US3 screens detected
- [ ] US2 and US4 screens NOT generated

---

### Test 2.4 — Non-Feature Branch Error

**Pre-state**: `git checkout main`
**Command**: `/qa.screens`

**Assertions**:
- [ ] Error message: "Not on a feature branch"
- [ ] No files created or modified

**Cleanup**: `git checkout 001-task-board`

---

## Phase 3: `/qa.figmalink` (4 scenarios)

### Test 3.1 — No URL Provided

**Command**: `/qa.figmalink`

**Assertions**:
- [ ] Error message: "No valid Figma URL provided"
- [ ] Usage hint shown

---

### Test 3.2 — Fictional Figma Key (MCP Failure)

**Pre-state**: `figma-screens.json` exists with screens (some have Figma keys)
**Command**: `/qa.figmalink https://www.figma.com/design/ABC123taskboard/TaskFlow-Task-Board?node-id=0-1`

**Expected behavior**:
1. URL parsed: `fileKey = "ABC123taskboard"`, `nodeId = "0:1"` (converted from `0-1`)
2. Screens with existing keys identified and flagged SKIP:
   - "Empty State" — SKIP (has `ABC123taskboard` / `1:100`)
   - "Manually Added Screen" — SKIP (has `ABC123taskboard` / `1:200`)
3. `get_metadata` MCP call made → **FAILS** (fictional file key)
4. Error about Figma file access
5. No changes to `figma-screens.json`

**Assertions**:
- [ ] URL parsing correct (fileKey, nodeId)
- [ ] Already-linked screens flagged as SKIP
- [ ] MCP failure handled gracefully (error message, not crash)
- [ ] `figma-screens.json` unchanged

---

### Test 3.3 — Force Mode

**Command**: `/qa.figmalink https://www.figma.com/design/ABC123taskboard/TaskFlow-Task-Board?node-id=0-1 --force`

**Assertions**:
- [ ] No SKIP warnings for existing keys (all screens listed as linkable)
- [ ] Same MCP failure (fictional key)
- [ ] `figma-screens.json` unchanged

---

### Test 3.4 — No figma-screens.json

**Setup**: `mv specs/001-task-board/figma-screens.json specs/001-task-board/figma-screens.json.bak`
**Command**: `/qa.figmalink https://www.figma.com/design/ABC123taskboard/TaskFlow-Task-Board`

**Assertions**:
- [ ] Error message: "No figma-screens.json found"
- [ ] Suggests running `/qa.screens` first

**Cleanup**: `mv specs/001-task-board/figma-screens.json.bak specs/001-task-board/figma-screens.json`

---

## Phase 4: `/qa.e2e` (3 scenarios)

### Test 4.1 — All Stories Full Generation

**Pre-state**: On `001-task-board`, no `.spec.ts` files in `tests/e2e/001-task-board/`
**Command**: `/qa.e2e`

**Expected test plan**:

| File | Story | ACs | Edge Cases | Status |
|------|-------|-----|------------|--------|
| `us01-create-task.spec.ts` | US1 — Create Task | 4 | ~3-4 (empty title, 100 chars, 101 chars, rapid double-click) | NEW |
| `us02-view-task-list.spec.ts` | US2 — View Task List | 2 | ~1 (delete last task → empty state) | NEW |
| `us03-edit-delete-task.spec.ts` | US3 — Edit and Delete Task | 4 | 0 | NEW |
| `us04-filter-tasks.spec.ts` | US4 — Filter Tasks | 3 | 0 | NEW |

**Shared infrastructure** (must REUSE, not recreate):

| Item | Path | Action |
|------|------|--------|
| `resetApp()` | `tests/e2e/helpers/task-helpers.ts` | REUSE |
| `seedTasks()` | `tests/e2e/helpers/task-helpers.ts` | REUSE |
| `addTaskViaUI()` | `tests/e2e/helpers/task-helpers.ts` | REUSE |
| `DEFAULT_TASKS` | `tests/e2e/fixtures/test-data.ts` | REUSE |
| `SINGLE_TASK` | `tests/e2e/fixtures/test-data.ts` | REUSE |

**After user approves "Generate"**:

**Assertions — File structure**:
- [ ] 4 test files created in `tests/e2e/001-task-board/`
- [ ] Filenames follow `us{NN}-{slug}.spec.ts` pattern

**Assertions — Test content**:
- [ ] Describe blocks follow `'US{N} - {Title}'` pattern
- [ ] AC tests named `'AC{N}: {description}'`
- [ ] Edge case tests named `'Edge: {description}'`
- [ ] Imports from `'../helpers/task-helpers'` and `'../fixtures/test-data'`

**Assertions — Correct selectors from app source**:
- [ ] Uses `#task-title` (not a guessed selector)
- [ ] Uses `#filter-status` and `#search-tasks`
- [ ] Uses `getByRole('button', { name: 'Add Task' })`
- [ ] Uses `getByLabel('Delete task')` (from aria-label)
- [ ] Uses `getByRole('button', { name: 'Save' })`

**Assertions — Correct validation strings from source**:
- [ ] `"Title is required"` (exact match from `taskValidation.ts`)
- [ ] `"Title must be 100 characters or fewer"` (exact match)
- [ ] `"No tasks yet. Create one to get started!"` (exact match from `TaskList.tsx`)

**Assertions — Forbidden patterns** (CRITICAL):
- [ ] `grep -r "toHaveScreenshot" tests/e2e/001-task-board/` returns **zero** results
- [ ] `grep -r "toMatchSnapshot" tests/e2e/001-task-board/` returns **zero** results
- [ ] `grep -r "page.screenshot" tests/e2e/001-task-board/` returns **zero** results

**Assertions — Test execution**:
- [ ] Skill runs the tests after generation
- [ ] Test results reported (pass/fail counts)

---

### Test 4.2 — Story Filter (US1)

**Pre-state**: After 4.1 (test files exist)
**Command**: `/qa.e2e US1`

**Assertions**:
- [ ] Filter shown as "US1"
- [ ] Only `us01-create-task.spec.ts` in plan
- [ ] Status: EXISTS (file already created in 4.1)
- [ ] Edge cases mapped to US1 included

---

### Test 4.3 — Non-Feature Branch Error

**Pre-state**: `git checkout main`
**Command**: `/qa.e2e`

**Assertions**:
- [ ] Error message: "Not on a feature branch"

**Cleanup**: `git checkout 001-task-board`

---

## Phase 5: `/qa.visual` (5 scenarios)

### Test 5.1 — Full Run (All Screens)

**Pre-state**: `figma-screens.json` exists. No `visual-regression.spec.ts` exists.
**Command**: `/qa.visual`

**Expected behavior**:
1. Loads `figma-screens.json`, auto-detects Figma mode:
   - "Empty State" — has keys → Tier 1+2+3
   - "Add Task Modal" — no keys → Tier 1 only
   - "Manually Added Screen" — has keys → Tier 1+2+3
2. **Generates** `visual-regression.spec.ts` (doesn't exist yet)
3. **Tier 1**: First run creates baselines (screenshots). Second run verifies pass.
4. **Tier 2**: Attempts `get_design_context` for linked screens → **FAILS** (fictional `ABC123taskboard`)
5. **Tier 3**: Does not run (no Tier 2 results to escalate from)

**Assertions**:
- [ ] `tests/e2e/001-task-board/visual-regression.spec.ts` created
- [ ] Generated file uses `toHaveScreenshot()` (allowed here, unlike e2e tests)
- [ ] Preconditions translated correctly (seed → `seedTasks()`, click → `getByRole`)
- [ ] Screenshot names in kebab-case (`empty-state.png`, `add-task-modal.png`)
- [ ] Tier 1 results table shown
- [ ] Tier 2 reports Figma access error (fictional key) — not a crash
- [ ] Tier 3 not attempted (correct escalation logic)

---

### Test 5.2 — Screen Filter

**Pre-state**: `visual-regression.spec.ts` exists from 5.1
**Command**: `/qa.visual "Empty State"`

**Assertions**:
- [ ] Only "Empty State" screen tested
- [ ] Tier 2 attempted (has Figma keys) but fails (fictional key)

---

### Test 5.3 — Update Baselines

**Command**: `/qa.visual update`

**Assertions**:
- [ ] Playwright command includes `--update-snapshots`
- [ ] Baseline screenshots updated

---

### Test 5.4 — Existing Test File Reuse

**Pre-state**: `visual-regression.spec.ts` exists from 5.1
**Command**: `/qa.visual`

**Assertions**:
- [ ] Detects existing file
- [ ] Does NOT regenerate `visual-regression.spec.ts`
- [ ] Runs existing file as-is

---

### Test 5.5 — No figma-screens.json

**Setup**: `mv specs/001-task-board/figma-screens.json specs/001-task-board/figma-screens.json.bak`
**Command**: `/qa.visual`

**Assertions**:
- [ ] Error message: "No figma-screens.json found"

**Cleanup**: `mv specs/001-task-board/figma-screens.json.bak specs/001-task-board/figma-screens.json`

---

## Phase 6: `/qa.report` (5 scenarios)

### Test 6.1 — E2E Report

**Pre-state**: E2E tests from Phase 4 have been run. `reports/qa/playwright-results.json` exists.
**Command**: `/qa.report e2e`

**Expected behavior**:
1. Runs functional e2e tests (excluding visual-regression)
2. Reads `playwright-results.json`
3. Reads `spec.md` for traceability mapping
4. Writes report file

**Assertions — File**:
- [ ] Report created at `reports/qa/001-task-board-e2e-{YYYY-MM-DDTHHMMSS}.md`
- [ ] Timestamp uses filesystem-safe format (no colons)

**Assertions — Report content**:
- [ ] **Header**: Feature name, branch, date, type "E2E"
- [ ] **Executive Summary**: Total tests, passed, failed, pass rate, duration
- [ ] **Test Results by User Story**: US1–US4 subsections, each with Desktop/Tablet/Mobile columns
- [ ] **Traceability Matrix**: Maps `AC{N}:` tests back to spec acceptance criteria
- [ ] **Traceability Matrix**: Maps `Edge:` tests to spec edge cases
- [ ] **Coverage stats**: 13 acceptance criteria total (4+2+4+3), 5 edge cases
- [ ] **Environment**: Node.js version, Playwright version, OS

---

### Test 6.2 — No Results File

**Setup**: Ensure `reports/qa/playwright-results.json` does not exist (or rename it)
**Command**: `/qa.report`

**Assertions**:
- [ ] Error message: "No test results found at reports/qa/playwright-results.json"
- [ ] Suggests running `/qa.report e2e` or `/qa.report full`

---

### Test 6.3 — Visual Report

**Pre-state**: Visual tests from Phase 5 have been run
**Command**: `/qa.report visual`

**Assertions**:
- [ ] Report filename: `001-task-board-visual-{timestamp}.md`
- [ ] Report type shown as "Visual"
- [ ] Contains "Visual Regression Results" section with screen names
- [ ] Desktop/Tablet/Mobile columns match each screen's viewport array

---

### Test 6.4 — Full Report

**Command**: `/qa.report full`

**Assertions**:
- [ ] Report filename: `001-task-board-full-{timestamp}.md`
- [ ] Report type: "Full"
- [ ] Contains **both** "Test Results by User Story" AND "Visual Regression Results"
- [ ] Traceability matrix includes both functional and visual test mappings

---

### Test 6.5 — Non-Feature Branch Error

**Pre-state**: `git checkout main`
**Command**: `/qa.report`

**Assertions**:
- [ ] Error message: "Not on a feature branch"

**Cleanup**: `git checkout 001-task-board`

---

## Execution Order

Run phases sequentially. Within each phase, run tests in order. Some tests depend on outputs from prior tests.

| # | Test | Depends On | Modifies Files |
|---|------|------------|----------------|
| 1 | 1.1 verify-specs: Single Feature | — | No |
| 2 | 1.2 verify-specs: All Features | — | No |
| 3 | 1.3 verify-specs: Decline Remediation | 1.2 | No |
| 4 | 1.4 verify-specs: Non-Feature Branch | — | No |
| 5 | 2.1 screens: All Stories (merge) | — | `figma-screens.json` |
| 6 | 2.2 screens: US1 Filter | 2.1 | `figma-screens.json` |
| 7 | 2.3 screens: US1,US3 Filter | 2.1 | `figma-screens.json` |
| 8 | 2.4 screens: Non-Feature Branch | — | No |
| 9 | 3.1 figmalink: No URL | — | No |
| 10 | 3.2 figmalink: Fictional Key | 2.1 | No |
| 11 | 3.3 figmalink: Force Mode | 2.1 | No |
| 12 | 3.4 figmalink: No figma-screens.json | — | No (temp rename) |
| 13 | 4.1 e2e: All Stories | — | `tests/e2e/001-task-board/*.spec.ts` |
| 14 | 4.2 e2e: US1 Filter | 4.1 | No |
| 15 | 4.3 e2e: Non-Feature Branch | — | No |
| 16 | 5.1 visual: Full Run | 2.1 | `visual-regression.spec.ts`, screenshots |
| 17 | 5.2 visual: Screen Filter | 5.1 | No |
| 18 | 5.3 visual: Update Baselines | 5.1 | Screenshots |
| 19 | 5.4 visual: Existing Test Reuse | 5.1 | No |
| 20 | 5.5 visual: No figma-screens.json | — | No (temp rename) |
| 21 | 6.1 report: E2E | 4.1 | `reports/qa/*.md` |
| 22 | 6.2 report: No Results | — | No |
| 23 | 6.3 report: Visual | 5.1 | `reports/qa/*.md` |
| 24 | 6.4 report: Full | 4.1 + 5.1 | `reports/qa/*.md` |
| 25 | 6.5 report: Non-Feature Branch | — | No |

---

## Results Tracking

Fill in this table as you execute each test:

| # | Test | Pass/Fail | Notes |
|---|------|-----------|-------|
| 1.1 | verify-specs: Single Happy Path | | |
| 1.2 | verify-specs: All Features | | |
| 1.3 | verify-specs: Decline Remediation | | |
| 1.4 | verify-specs: Non-Feature Branch | | |
| 2.1 | screens: All Stories (merge) | | |
| 2.2 | screens: US1 Filter | | |
| 2.3 | screens: US1,US3 Filter | | |
| 2.4 | screens: Non-Feature Branch | | |
| 3.1 | figmalink: No URL | | |
| 3.2 | figmalink: Fictional Key | | |
| 3.3 | figmalink: Force Mode | | |
| 3.4 | figmalink: No figma-screens.json | | |
| 4.1 | e2e: All Stories | | |
| 4.2 | e2e: US1 Filter | | |
| 4.3 | e2e: Non-Feature Branch | | |
| 5.1 | visual: Full Run | | |
| 5.2 | visual: Screen Filter | | |
| 5.3 | visual: Update Baselines | | |
| 5.4 | visual: Existing Test Reuse | | |
| 5.5 | visual: No figma-screens.json | | |
| 6.1 | report: E2E | | |
| 6.2 | report: No Results | | |
| 6.3 | report: Visual | | |
| 6.4 | report: Full | | |
| 6.5 | report: Non-Feature Branch | | |

**Total**: ___/25 passed

---

## Final Verification Checklist

After completing all 25 tests, verify these cross-cutting concerns:

- [ ] All error paths produce clear error messages (not crashes/stack traces)
- [ ] All happy paths produce expected outputs (files created, reports generated, tables formatted)
- [ ] No skill modified files without explicit user approval
- [ ] Generated e2e test files contain **zero** forbidden visual assertions (`toHaveScreenshot`, `toMatchSnapshot`, `page.screenshot`)
- [ ] `figma-screens.json` Figma keys preserved through all merge operations
- [ ] Manually-added screens never deleted by merge
- [ ] Reports have correct traceability mapping back to spec acceptance criteria
- [ ] All selectors in generated tests match actual app source code
- [ ] All validation/error strings in tests match actual app source code

---

## Edge Case Coverage Matrix

This summarizes which edge cases each test exercises:

| Edge Case | Tested By |
|-----------|-----------|
| Missing `spec.md` (005-empty-feature) | 1.2 |
| Missing `## Design References` section (002) | 1.2 |
| Invalid Figma URL domain (004) | 1.2 |
| Multiple valid Figma URLs in one spec (003) | 1.2 |
| Directory name filtering (`badname-no-number` excluded) | 1.2 |
| `all` mode scanning | 1.2 |
| Non-feature branch error | 1.4, 2.4, 4.3, 6.5 |
| Merge with existing `figma-screens.json` | 2.1 |
| Figma key preservation on merge | 2.1 |
| Manually-added screen retention on merge | 2.1 |
| Story filter (single) | 2.2, 4.2 |
| Story filter (multiple) | 2.3 |
| Missing required argument (no URL) | 3.1 |
| Already-linked screen skip | 3.2 |
| `--force` flag override | 3.3 |
| Missing prerequisite file | 3.4, 5.5 |
| Fictional Figma file key (MCP failure) | 3.2, 3.3, 5.1 |
| Helper/fixture reuse (not recreate) | 4.1 |
| Forbidden visual assertions | 4.1 |
| Selector discovery from app source | 4.1 |
| GWT mapping (Given→Arrange, When→Act, Then→Assert) | 4.1 |
| Visual test generation from figma-screens.json | 5.1 |
| Mixed tier mode (some screens have keys, some don't) | 5.1 |
| Tier escalation logic (1→2→3, not skip) | 5.1 |
| Existing test file reuse (no regeneration) | 5.4 |
| Baseline creation on first run | 5.1 |
| Baseline update (`--update-snapshots`) | 5.3 |
| Report traceability matrix (AC{N} → spec) | 6.1 |
| Report coverage stats (13 ACs, 5 edges) | 6.1 |
| Report timestamp format (filesystem-safe) | 6.1, 6.3, 6.4 |
| Missing results file error | 6.2 |
| Combined report (E2E + Visual sections) | 6.4 |
