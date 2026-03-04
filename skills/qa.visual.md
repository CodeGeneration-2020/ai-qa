---
description: Run a visual audit comparing the rendered UI against Figma designs for all or specific screens.
---

## User Input

```text
$ARGUMENTS
```

You **MUST** consider the user input before proceeding (if not empty).

Supported arguments:
- **Empty** → test all screens from `figma-screens.json`
- **Screen filter** → screen name (e.g., `"Empty State"`) or user story (e.g., `US1`) to test a subset
- **`update`** → update Playwright snapshot baselines (`--update-snapshots`)

## Goal

Run a visual audit on the current feature's UI. The skill operates in three tiers, each progressively more expensive:

1. **Tier 1 — Playwright snapshot regression** (always runs, zero LLM cost): pixel-diff against saved baseline screenshots using `toHaveScreenshot()`.
2. **Tier 2 — Figma property comparison** (runs if Figma keys exist, low LLM cost): extracts design tokens from Figma via `get_design_context` and compares against computed CSS from the live app. Text-only comparison.
3. **Tier 3 — LLM screenshot comparison** (runs only for Tier 2 failures, high LLM cost): fetches Figma design screenshot and live app screenshot, sends both to the LLM for visual diff. Only triggered for screens that failed property comparison.

Figma mode is **auto-detected** — if `figma-screens.json` has populated `figmaFileKey`/`figmaNodeId` fields, Tiers 2+3 are enabled. Otherwise, only Tier 1 runs.

**Setup pipeline** (run these before `/qa.visual` for full Figma comparison):
```
/qa.screens                              → generates figma-screens.json (screen defs, empty keys)
/qa.figmalink https://figma.com/design/… → links designer's Figma frames → populates keys
/qa.visual                               → runs all 3 tiers
```

Note: `/figma.capture` pushes live app screenshots TO Figma (for design handoff). It does NOT provide the designer's Figma keys — use `/qa.figmalink` for that.

## Operating Constraints

1. **REPORT BEFORE ACTION**: Output the full visual testing report before offering any fixes. Do not modify files during the audit phase.
2. **TIER ESCALATION ONLY**: Never skip Tier 2 and go straight to Tier 3. The screenshot comparison is expensive — only use it for screens that fail property comparison.
3. **REUSE EXISTING TESTS**: If `visual-regression.spec.ts` already exists, run it as-is for Tier 1. Only generate it if it doesn't exist yet.
4. **FIGMA MCP TOOLS**: Use `get_design_context` for Tier 2 (text properties). Use `get_screenshot` for Tier 3 (visual image). Never use `get_screenshot` in Tier 2 — that defeats the cost optimization.
5. **BATCHING**: When Tier 3 runs for multiple screens, batch 2-3 screen comparisons per LLM call to reduce token overhead.

## Execution Steps

### 1. Determine Feature Scope

Run `.specify/scripts/bash/check-prerequisites.sh --json --paths-only` from the repo root. Parse the JSON output for:
- `FEATURE_DIR` — absolute path to the feature's spec directory
- `REPO_ROOT` — repository root

Extract the **feature ID** from the directory name (e.g., `001-expense-tracker`).

If the script fails (not on a feature branch), abort with:
`"ERROR: Not on a feature branch. Switch to a feature branch and try again."`

### 2. Load Screen Definitions

Read `{FEATURE_DIR}/figma-screens.json`. For each screen, extract:
- `name` — screen name (e.g., "Empty State")
- `userStory` — user story reference (e.g., "US1")
- `route` — app route to navigate to
- `viewports` — array of viewport sizes to test (desktop, tablet, mobile)
- `preconditions` — array of setup actions to execute before capture
- `figmaFileKey` — Figma file key (may be empty)
- `figmaNodeId` — Figma node ID (may be empty)

If `figma-screens.json` does not exist, abort with:
`"ERROR: No figma-screens.json found in {FEATURE_DIR}. Run /figma.capture or create screen definitions manually."`

**Apply filter** from `$ARGUMENTS` if provided:
- Match by screen name (case-insensitive substring match)
- Match by user story (e.g., `US1` matches all screens with `"userStory": "US1"`)
- If no screens match the filter, abort with a clear error listing available screen names

### 3. Auto-Detect Figma Mode

Check if **any** screen in the filtered list has both `figmaFileKey` and `figmaNodeId` as non-empty strings.

- **Figma keys detected**: Output `"Figma design keys: DETECTED (N of M screens linked) → Tiers 1+2+3 enabled"`
- **No Figma keys**: Output `"Figma design keys: NOT FOUND → Tier 1 only (Playwright snapshots)"`

Collect the screens with valid Figma keys into a `FIGMA_SCREENS` list for Steps 5-6.

### 4. Playwright Snapshot Regression (Tier 1 — Always Runs)

This tier has **zero LLM token cost** — Playwright does pixel comparison locally.

#### 4a. Check for existing test file

Look for `tests/e2e/{feature-id}/visual-regression.spec.ts`.

#### 4b. If the test file exists

Run it directly:

```bash
npx playwright test tests/e2e/{feature-id}/visual-regression.spec.ts
```

If `$ARGUMENTS` contains `update`:
```bash
npx playwright test tests/e2e/{feature-id}/visual-regression.spec.ts --update-snapshots
```

#### 4c. If the test file does NOT exist

Generate it from `figma-screens.json`. Create one `test()` per screen following the exact structure from existing test files in the project.

**Precondition mapping** — translate each precondition entry to Playwright code:

| Precondition Type | Playwright Code |
|-------------------|-----------------|
| `seed` (data: "default-expenses") | `await seedExpenses(page, DEFAULT_EXPENSES);` |
| `click` (target: "Add Expense") | `await page.getByRole('button', { name: '{target}' }).first().click();` |
| `click` (target: "Delete expense") | `await page.getByLabel(/Delete expense/).first().click();` |
| `click` (target: "expense-item-first") | `await page.locator('[class*="itemContent"]').first().click();` |
| `select` (target, value) | `await page.locator('{target}').selectOption({ label: '{value}' });` |
| `navigate` (target) | `await page.goto('{target}');` |
| `type` (target, value) | `await page.locator('{target}').fill('{value}');` |

**Screenshot name**: kebab-case of screen name (e.g., "Empty State" → `empty-state.png`).

**Template**:
```typescript
import { test, expect } from '@playwright/test';
import { resetApp, seedExpenses } from '../helpers/expense-helpers';
import { DEFAULT_EXPENSES } from '../fixtures/test-data';

test.describe('Visual Regression - {Feature Title}', () => {
  test('{Screen Name}', async ({ page }) => {
    await resetApp(page);
    // ... preconditions ...
    await expect(page).toHaveScreenshot('{screenshot-name}.png');
  });
});
```

After generating, run the tests. On first run they will create baseline screenshots (all tests "fail" to generate baselines). Run again to verify they pass.

#### 4d. Report Tier 1 results

```
### Tier 1: Playwright Snapshot Regression

| Screen | Desktop | Tablet | Mobile | Status |
|--------|---------|--------|--------|--------|
| Empty State | PASS | PASS | PASS | PASS |
| Expense List | PASS | PASS | PASS | PASS |

Result: N/N screens passed
```

If `FIGMA_SCREENS` is empty (no Figma keys), skip to Step 7.

### 5. Figma Property Comparison (Tier 2 — If Figma Keys Exist)

This tier has **low LLM cost** — text-only comparison, no images.

For each screen in `FIGMA_SCREENS`, for each viewport:

#### 5a. Get Figma design properties

Call the Figma MCP tool `get_design_context` with:
- `fileKey`: the screen's `figmaFileKey`
- `nodeId`: the screen's `figmaNodeId`

From the response, extract design properties:
- **Colors**: background colors, text colors, border colors (hex format)
- **Typography**: font family, font size (px), font weight, line height
- **Spacing**: padding, margin, gap values
- **Dimensions**: width, height of key elements
- **Borders**: border-radius, border-width

#### 5b. Get live app computed properties

Open the app in a browser (use Playwright or Chrome DevTools MCP):
1. Navigate to the screen's `route`
2. Execute preconditions in order
3. Resize viewport to match:
   - desktop: 1440×900
   - tablet: 768×1024
   - mobile: 375×812

Use `page.evaluate()` to extract computed CSS from the main structural elements on screen. Target:
- Headings (`h1`, `h2`, `h3`)
- Buttons (`button`)
- Form inputs (`input`, `select`)
- Cards/containers (main content wrappers)
- Modals (if screen shows a modal)

For each element, extract:
```javascript
{
  color: getComputedStyle(el).color,
  backgroundColor: getComputedStyle(el).backgroundColor,
  fontSize: getComputedStyle(el).fontSize,
  fontWeight: getComputedStyle(el).fontWeight,
  fontFamily: getComputedStyle(el).fontFamily,
  padding: getComputedStyle(el).padding,
  margin: getComputedStyle(el).margin,
  borderRadius: getComputedStyle(el).borderRadius,
  width: el.getBoundingClientRect().width,
  height: el.getBoundingClientRect().height,
}
```

#### 5c. Compare with tolerance

Normalize values before comparing:
- **Colors**: Convert `rgb(R, G, B)` to hex `#RRGGBB` for comparison
- **Font size**: Strip `px` suffix, compare as numbers
- **Spacing**: Strip `px` suffix, compare as numbers

Apply tolerances:
- **Colors**: exact match after normalization
- **Font sizes**: ±1px
- **Spacing/dimensions**: ±2px
- **Font weight**: exact match (400 = regular, 700 = bold)
- **Font family**: case-insensitive contains match (primary font name)

Record all mismatches per screen.

#### 5d. Report Tier 2 results

```
### Tier 2: Figma Property Comparison

| Screen | Viewport | Colors | Typography | Spacing | Status |
|--------|----------|--------|------------|---------|--------|
| Empty State | desktop | PASS | PASS | PASS | PASS |
| Add Modal | desktop | FAIL (2) | PASS | FAIL (1) | FAIL |

Mismatches:

**Add Expense Modal (desktop)**:
  - #expense-amount backgroundColor: expected #FFFFFF, got #F5F5F5
  - button.primary color: expected #FFFFFF, got #F8F8F8
  - .modal padding: expected 24px, got 16px
```

Collect screens that FAILED Tier 2 into `TIER3_SCREENS`.

If `TIER3_SCREENS` is empty (all passed), skip to Step 7.

### 6. LLM Screenshot Comparison (Tier 3 — Only for Tier 2 Failures)

This is the **expensive** step. Only runs for screens that failed property comparison.

#### 6a. For each screen in `TIER3_SCREENS`, for each failing viewport:

**Get the Figma design screenshot:**
- Call Figma MCP tool `get_screenshot` with `fileKey` and `nodeId`
- This returns a visual image of the design

**Get the live app screenshot:**
- Navigate to the screen's route, execute preconditions, resize viewport
- Take screenshot: `await page.screenshot({ path: '/tmp/{screen}-{viewport}-live.png' })`

#### 6b. Compare visually

View both images (using Read tool on the saved files) and compare:
- **Layout**: element positions, flow direction, alignment
- **Spacing**: gaps between elements, padding within containers
- **Colors**: background fills, text colors, border colors
- **Typography**: font sizes, weights, relative text sizing
- **Component sizing**: button widths, input heights, modal dimensions
- **Visual hierarchy**: heading prominence, contrast, element emphasis

Report **only actual differences**, not similarities. Be specific:
- "Modal padding is 16px in app vs 24px in design"
- "Submit button is 4px narrower than design"

#### 6c. Batch optimization

If multiple screens need Tier 3 comparison, process them in groups of 2-3 to reduce the number of separate LLM image-processing calls.

#### 6d. Report Tier 3 results

```
### Tier 3: Screenshot Comparison (escalated from Tier 2 failures)

**Add Expense Modal (desktop)**
Differences found:
- Modal padding is 16px in app vs 24px in design
- Amount input background is slightly darker (#F5F5F5 vs #FFFFFF)
- Submit button is 4px narrower than design
Severity: Medium

**Delete Confirmation (mobile)**
Differences found:
- Dialog is full-width in app but has 16px side margins in design
Severity: Low
```

### 7. Output Consolidated Report

Combine all tier results into a single report:

```
## Visual Testing Report

**Feature**: {feature-id}
**Date**: YYYY-MM-DD
**Mode**: {Playwright + Figma | Playwright Only}
**Screens Tested**: N

### Tier 1: Playwright Snapshot Regression
[results from Step 4d]

### Tier 2: Figma Property Comparison
[results from Step 5d — only if Figma mode was enabled]

### Tier 3: Screenshot Comparison
[results from Step 6d — only if Tier 2 had failures]

### Summary
- **Snapshot regression**: N/N passed
- **Figma property match**: N/N passed (M escalated to Tier 3)
- **Screenshot comparison**: N/N acceptable
- **Overall**: PASS / ISSUES FOUND
```

If issues were found, offer remediation:
`"Would you like me to fix the CSS differences found above? I'll update the component styles to match the Figma design."`

If the user accepts, iterate through each mismatch and update the relevant CSS/component file to match the Figma design values. After each fix, re-run the affected Tier 2 check to verify.

## Viewport Dimensions Reference

| Viewport | Width | Height | Playwright Project |
|----------|-------|--------|--------------------|
| desktop | 1440 | 900 | Desktop Chrome |
| tablet | 768 | 1024 | Tablet |
| mobile | 375 | 812 | Mobile (isMobile: true) |

## Precondition Type Reference

| Type | Fields | Description |
|------|--------|-------------|
| `seed` | `data` | Seed localStorage with test data. `"default-expenses"` → use `DEFAULT_EXPENSES` |
| `click` | `target` | Click an element by role/label/selector |
| `select` | `target`, `value` | Select an option from a dropdown |
| `navigate` | `target` | Navigate to a URL/route |
| `type` | `target`, `value` | Type text into an input |

## Figma MCP Tools Reference

| Tool | Tier | Purpose | Cost |
|------|------|---------|------|
| `get_design_context` | 2 | Returns text-based design properties (colors, spacing, typography, dimensions) | Low (text only) |
| `get_screenshot` | 3 | Returns visual screenshot of design screen | High (image) |
| `get_metadata` | — | Discovers pages and frames in a Figma file (used for setup, not comparison) | Low |

**IMPORTANT**: Never use `get_screenshot` in Tier 2. The whole point of the tiered approach is to avoid image processing until absolutely necessary.

## Screenshot Name Convention

Derive from screen name: lowercase, replace spaces with hyphens, append `.png`.
- "Empty State" → `empty-state.png`
- "Add Expense Modal" → `add-expense-modal.png`
- "Expense List With Items" → `expense-list-with-items.png`
