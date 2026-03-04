---
description: Auto-generate figma-screens.json from spec acceptance criteria and app source code.
---

## User Input

```text
$ARGUMENTS
```

You **MUST** consider the user input before proceeding (if not empty).

Supported arguments:
- **Empty** → generate screens for all user stories
- **Story filter** (e.g., `US1`, `US1,US3`) → generate screens for specific stories only

## Goal

Auto-generate `figma-screens.json` — the screen definition file used by `/qa.visual` and `/figma.capture`. The skill reads acceptance criteria from `spec.md` and cross-references the app source code to identify distinct visual states, their routes, preconditions (how to reach each state), and appropriate viewports.

The output conforms to `.specify/schemas/figma-screens.schema.json`. Figma file keys are left empty — they get populated later by `/figma.capture`.

**Pipeline position:**
```
spec.md → /qa.screens → figma-screens.json → /figma.capture → /qa.visual
```

## Operating Constraints

1. **READ-ONLY ANALYSIS FIRST**: Do not write any files until the user approves the screen plan. Output a report table first.
2. **SCHEMA COMPLIANCE**: Output must validate against `.specify/schemas/figma-screens.schema.json`. Required fields per screen: `name`, `userStory`, `route`, `viewports`. Preconditions array must use valid types: `click`, `seed`, `navigate`, `select`, `type`.
3. **APP SOURCE GROUNDING**: Always read the actual app source code to determine real button names, element IDs, selectors, and routes. Do NOT guess selectors from spec text alone.
4. **MERGE, NOT OVERWRITE**: If `figma-screens.json` already exists, preserve screens that have populated `figmaFileKey`/`figmaNodeId`. Add new screens, flag removed ones for user confirmation.

## Execution Steps

### 1. Determine Feature Scope

Run `.specify/scripts/bash/check-prerequisites.sh --json --paths-only` from the repo root. Parse the JSON output for:
- `FEATURE_DIR` — absolute path to the feature spec directory
- `FEATURE_SPEC` — absolute path to spec.md
- `REPO_ROOT` — repository root

Extract the **feature ID** from the directory name (e.g., `001-expense-tracker`).

If the script fails (not on a feature branch), abort with:
`"ERROR: Not on a feature branch. Switch to a feature branch and try again."`

### 2. Parse Specification

Read `FEATURE_SPEC`. Extract:

#### a) User Stories

Find headings matching: `### User Story N - Title (Priority: PN)`

For each story, extract all acceptance scenarios after `**Acceptance Scenarios**:`. Each follows:
`N. **Given** X, **When** Y, **Then** Z`

Preserve the full Given/When/Then triplet for each scenario.

#### b) Edge Cases

Find the `### Edge Cases` section. Parse bullet points. These may indicate additional visual states (e.g., error states, empty filter results).

#### c) Apply filter

If `$ARGUMENTS` specifies story numbers (e.g., `US1,US3`), only process those stories. Include edge cases that map to filtered stories.

### 3. Read App Source Code

Read the feature's application source to understand the real UI structure. Look for:

- **Routes/navigation**: Router config, App.tsx, page-level components. Identify all URL paths.
- **Modal/dialog triggers**: Which buttons or interactions open overlays. Note the exact button text, `name` prop, or `aria-label`.
- **Form components**: Add vs edit modes. Identify how edit mode is triggered (click on list item? URL parameter?).
- **List components**: What renders when list is empty? What renders when filtered?
- **Filter components**: What filter controls exist? Their element IDs or selectors.
- **Key selectors**: Button names (for `getByRole`), aria-labels (for `getByLabel`), element IDs (for `locator`).

This step is **critical** — it determines what values go into precondition `target` and `value` fields.

### 4. Apply Screen Detection Heuristics

Process each acceptance scenario through these rules in priority order. Each rule can produce a **candidate screen**.

#### Rule 1: Modal/Dialog Overlay

**Detect**: The When clause contains action words ("tap", "click", "open", "press") AND the Then clause or app source confirms a modal/dialog opens.

**Cross-reference with app source**: Verify the button name actually triggers a modal (look for `isOpen`, `setIsOpen`, `Modal` component usage).

**Produce**: Screen with `click` precondition targeting the trigger button.

**Examples**:
- "When I tap 'Add Expense'" → `{ type: "click", target: "Add Expense" }`
- "When I choose to delete" → `{ type: "click", target: "Delete expense" }` (use aria-label from source)
- "When I select an expense to edit" → `{ type: "click", target: "expense-item-first" }` (use selector from source)

#### Rule 2: Empty/Initial State

**Detect**: Given clause implies no data exists: "app is open", "first time", "no expenses", "fresh install".

**Produce**: Screen with empty `preconditions` array. Route is the app's default route.

#### Rule 3: Data-Populated State

**Detect**: Given clause implies data exists: "expenses exist", "recorded expenses", "have multiple items", "list of expenses".

**Produce**: Screen with `seed` precondition: `{ type: "seed", data: "default-expenses" }`

The `data` value should match the test fixture convention. For new features, use a descriptive kebab-case name like `"default-{entity-plural}"`.

#### Rule 4: Filtered/Searched State

**Detect**: When clause mentions filtering, searching, selecting category, date range. Then clause mentions "only X shown", "filtered results", subset of data.

**Produce**: Screen with `seed` + `select` or `type` preconditions.

**Cross-reference with app source**: Use real filter element IDs/selectors.

**Example**:
```json
[
  { "type": "seed", "data": "default-expenses" },
  { "type": "select", "target": "#filter-category", "value": "Food" }
]
```

#### Rule 5: Form Mode Variants

**Detect**: The spec describes both "add new" and "edit existing" forms for the same entity. Or the app source shows a form component with an `isEditing`/`editMode` prop.

**Produce**: Two separate screens:
- **Add form**: `click` precondition on the "Add" button
- **Edit form**: `seed` + `click` on an existing item

#### Rule 6: Validation/Error States (Lower Priority)

**Detect**: When clause: "enter invalid", "leave blank", "submit without". Then clause: "error message", "validation error", "prevents saving".

**Include as a screen ONLY IF** the error state is visually distinct enough to warrant a separate capture (e.g., a full-screen error, not just an inline validation message).

**Default**: Skip — most validation states are small UI changes better covered by functional e2e tests, not visual regression.

### 5. Deduplicate and Assign Viewports

#### Deduplication

Multiple scenarios may lead to the same visual state. Merge candidates that would produce:
- Same route + same preconditions + same visible component
- Same modal with same content (regardless of which scenario opens it)

When merging, keep the `userStory` from the highest-priority (lowest P-number) scenario.

#### Viewport Assignment

Apply these heuristics:

| Screen Type | Viewports | Rationale |
|-------------|-----------|-----------|
| Fundamental states (empty, list with data) | desktop, tablet, mobile | Core states, layout matters at all sizes |
| Modals/forms (add, edit, confirm) | desktop, mobile | Tablet modals typically match desktop; 2 sizes sufficient |
| Complex filter/dashboard states | desktop | Primarily desktop interactions |

#### Screen Naming

- Title-case, descriptive, human-readable
- Examples: "Empty State", "Add Expense Modal", "Expense List With Items", "Expense Filters Active"

### 6. Output Screen Plan

Display a read-only report (do NOT write to a file):

```
## Screen Generation Plan

**Feature**: {feature-id}
**Source**: {path to spec.md}
**Screens detected**: N
**Filter**: {filter or "All stories"}

### Detected Screens

| # | Screen Name | Story | Route | Preconditions | Viewports | Derived From |
|---|-------------|-------|-------|---------------|-----------|--------------|
| 1 | Empty State | US1 | / | (none) | D/T/M | US1-AC1 "Given app is open" |
| 2 | Expense List With Items | US2 | / | seed | D/T/M | US2-AC1 "Given expenses exist" |
| 3 | Add Expense Modal | US1 | / | click:"Add Expense" | D/M | US1-AC1 "When I tap Add Expense" |

### Precondition Details

**Screen 3: Add Expense Modal**
1. click: button "Add Expense" (found in App.tsx line N)
```

If `figma-screens.json` already exists, also show:

```
### Merge Analysis

| Screen | Action | Figma Keys |
|--------|--------|------------|
| Empty State | KEEP (exists, unchanged) | linked |
| Add Expense Modal | KEEP (exists, unchanged) | empty |
| New Filter Screen | ADD (new) | — |
```

### 7. User Confirmation

Ask the user to approve:
- **"Generate"** — write figma-screens.json (new file or merge)
- **"Adjust"** — let user add, remove, or modify screens before writing
- **"Cancel"** — abort

### 8. Write figma-screens.json

Write the file at `{FEATURE_DIR}/figma-screens.json`.

**Output format** (must conform to schema):

```json
{
  "feature": "{feature-id}",
  "screens": [
    {
      "name": "Empty State",
      "userStory": "US1",
      "route": "/",
      "preconditions": [],
      "figmaFileKey": "",
      "figmaNodeId": "",
      "viewports": ["desktop", "tablet", "mobile"]
    },
    {
      "name": "Add Expense Modal",
      "userStory": "US1",
      "route": "/",
      "preconditions": [
        { "type": "click", "target": "Add Expense" }
      ],
      "figmaFileKey": "",
      "figmaNodeId": "",
      "viewports": ["desktop", "mobile"]
    }
  ]
}
```

**Merge rules** (when file already exists):
- Screens with populated `figmaFileKey` AND `figmaNodeId` → preserve those values
- Screens with empty keys → overwrite with new definition
- New screens not in existing file → append with empty keys
- Screens in existing file but NOT detected by heuristics → keep them, do NOT remove (they may have been manually added)

**Post-write output**:
```
Generated figma-screens.json with N screens.

Next steps:
  - Run /figma.capture to push screenshots to Figma and populate design keys
  - Run /qa.visual to run visual tests
```

## Spec Parsing Reference

### User Story Heading
```
### User Story (\d+)\s*-\s*(.+?)\s*\(Priority:\s*(P\d+)\)
```

### Acceptance Scenario (GWT)
```
^\d+\.\s*\*\*Given\*\*\s*(.+?),\s*\*\*When\*\*\s*(.+?),\s*\*\*Then\*\*\s*(.+)$
```

### Edge Case Bullet
```
^-\s*(.+)$
```

## Output Schema Reference

The output must conform to `.specify/schemas/figma-screens.schema.json`:

- **Required root fields**: `feature` (string), `screens` (array)
- **Required per screen**: `name` (string), `userStory` (string, pattern `US\d+`), `route` (string), `viewports` (array of "desktop"/"tablet"/"mobile")
- **Optional per screen**: `preconditions` (array), `figmaFileKey` (string), `figmaNodeId` (string)
- **Precondition types**: `click`, `seed`, `navigate`, `select`, `type`
- **Precondition fields**: `type` (required), `target` (optional), `value` (optional), `data` (optional)
