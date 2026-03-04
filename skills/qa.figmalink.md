---
description: Link designer's Figma frames to figma-screens.json for visual testing comparison.
---

## User Input

```text
$ARGUMENTS
```

You **MUST** consider the user input before proceeding (if not empty).

**Required**: A Figma design URL (e.g., `https://figma.com/design/abc123/feature-name`)
**Optional**: `--force` flag to overwrite screens that already have Figma keys populated

## Goal

Link the **designer's original Figma file** to `figma-screens.json` so that `/qa.visual` can compare the live app against the intended design. This skill takes a Figma URL, discovers all top-level frames (screens) via the `get_metadata` MCP tool, auto-matches them to screen entries in `figma-screens.json` by name similarity, and populates the `figmaFileKey` and `figmaNodeId` fields.

**This is different from:**
- `/figma.capture` — which pushes **app screenshots → Figma** (creates new frames, not the designer's file)
- `/speckit.figmalink` — which links Figma screens → **spec.md** (markdown links under User Stories)

**Pipeline position:**
```
/qa.screens      → generates figma-screens.json (screen defs, empty keys)
/qa.figmalink    → links designer's Figma frames → figma-screens.json keys  ← THIS SKILL
/qa.visual       → compares live app against designer's Figma (Tiers 1+2+3)
```

## Operating Constraints

1. **REPORT BEFORE WRITING**: Output a match plan table before modifying `figma-screens.json`. The user must approve matches before keys are written.
2. **PRESERVE EXISTING KEYS**: Do not overwrite screens that already have `figmaFileKey` and `figmaNodeId` populated, unless `--force` flag is provided.
3. **USE get_metadata ONLY**: Use the Figma MCP `get_metadata` tool for frame discovery. Do NOT use `get_screenshot` or `get_design_context` in this skill — those are expensive and unnecessary for linking.
4. **PRECISION OVER RECALL**: Only match when there is clear name similarity. It's better to leave a screen unlinked (user can manually assign) than to create a wrong match.

## Execution Steps

### 1. Determine Feature Scope

Run `.specify/scripts/bash/check-prerequisites.sh --json --paths-only` from the repo root. Parse JSON for `FEATURE_DIR`.

If the script fails (not on a feature branch), abort with:
`"ERROR: Not on a feature branch. Switch to a feature branch and try again."`

### 2. Parse Figma URL

Extract `fileKey` and optional `nodeId` from the URL in `$ARGUMENTS`.

**URL formats to support:**

| URL Pattern | fileKey | nodeId |
|-------------|---------|--------|
| `figma.com/design/{fileKey}/{fileName}` | `{fileKey}` | — |
| `figma.com/design/{fileKey}/{fileName}?node-id={nodeId}` | `{fileKey}` | convert `-` to `:` |
| `www.figma.com/design/{fileKey}/{fileName}` | `{fileKey}` | — |
| `figma.com/file/{fileKey}/...` | `{fileKey}` | — |
| `figma.com/design/{fileKey}/branch/{branchKey}/{fileName}` | `{branchKey}` | — |

**Extraction rules:**
- `fileKey`: the path segment after `/design/` (or `branchKey` for branch URLs)
- `nodeId`: from `node-id` query parameter; convert `-` to `:` for API calls (e.g., `1-234` → `1:234`)

If no valid Figma URL found in `$ARGUMENTS`, abort with:
`"ERROR: No valid Figma URL provided. Usage: /qa.figmalink https://figma.com/design/{fileKey}/{fileName}"`

Also check for `--force` flag in `$ARGUMENTS`.

### 3. Load figma-screens.json

Read `{FEATURE_DIR}/figma-screens.json`.

If the file does not exist, abort with:
`"ERROR: No figma-screens.json found. Run /qa.screens first to generate screen definitions."`

For each screen, note:
- `name` — the screen name to match against Figma frames
- `figmaFileKey` — check if already populated (non-empty string)
- `figmaNodeId` — check if already populated (non-empty string)

If any screens already have keys populated AND `--force` is NOT provided, output a warning:
```
WARNING: N screens already have Figma keys linked:
  - "Empty State" (file: abc123, node: 1:234)
  - "Add Expense Modal" (file: abc123, node: 1:456)
These will be SKIPPED. Use --force to overwrite.
```

Collect the list of **linkable screens** (screens with empty keys, or all screens if `--force`).

### 4. Discover Figma Frames

Call the Figma MCP `get_metadata` tool to discover screens in the designer's file.

**Strategy:**

a. **First call**: `get_metadata(fileKey, nodeId: "0:1")` with the extracted `fileKey` to get the top-level structure (all pages and their frames).

b. **Parse the response**: Extract pages and their child frame elements. For each top-level frame, capture:
   - `name` — the frame name as set by the designer
   - `nodeId` — in `X:Y` format
   - `pageName` — the parent page name (for context)

c. **If initial call only returns page nodes** without frame children, make additional `get_metadata` calls for each page `nodeId` to get frames within them.

d. **If `nodeId` was provided in the URL**: Use it as the starting point instead of `0:1`. This lets users target a specific page or section.

**Screen detection heuristic:**
- Top-level frames within a page = screens
- Skip nested frames, components, groups, and non-frame layer types
- Skip generic names: "Frame 1", "Untitled", "Component", etc.
- If a page contains only a single large frame, treat it as a screen
- If a page has no frames (only loose elements), skip that page

**Error handling:**
- If `get_metadata` fails (permissions, invalid fileKey): report error clearly, suggest verifying URL and Figma access
- If zero frames found: abort with `"ERROR: No screens (top-level frames) found in the Figma file."`

### 5. Auto-Match Figma Frames to Screens

Match each Figma frame to the most similar screen name in `figma-screens.json`.

**Matching rules (priority order):**

1. **Exact match** (case-insensitive): Frame name equals screen name
   - "Empty State" ↔ "Empty State" → Confidence: `Exact`

2. **Normalized match**: Strip common suffixes/prefixes (e.g., "- Desktop", "- Mobile", "v2", "Final"), then compare
   - "Empty State - Desktop" ↔ "Empty State" → Confidence: `High`

3. **Keyword overlap**: Tokenize both names into words, score by shared keywords (excluding stop words like "the", "a", "with", "and")
   - "Expense List View" ↔ "Expense List With Items" → shared: "expense", "list" → Confidence: `Medium`

4. **No match**: If no Figma frame has sufficient keyword overlap with a screen name
   - → Confidence: `None`, screen remains unlinked

**Constraints:**
- Each Figma frame matches **at most one** screen (the best match)
- Each screen matches **at most one** Figma frame
- If multiple frames could match the same screen, pick the one with highest confidence; break ties by preferring shorter frame names (more specific)
- Minimum threshold: at least 1 shared keyword for a `Medium` match

**Output:** An internal mapping:
```
Screen Name → { figmaFrameName, nodeId, confidence: Exact|High|Medium }
```

Also track:
- **Unmatched screens** — screens with no matching frame
- **Unmatched frames** — Figma frames that didn't match any screen

### 6. Output Match Plan

Display a read-only report (do NOT write to a file):

```
## Figma Link Plan

**Figma File**: {fileKey}
**Frames Discovered**: N
**Screens to Link**: M (of K total)

### Proposed Matches

| Screen | Figma Frame | Node ID | Confidence | Action |
|--------|-------------|---------|------------|--------|
| Empty State | Empty State | 1:234 | Exact | LINK |
| Add Expense Modal | Add Expense Form | 1:456 | High | LINK |
| Expense List With Items | Expense List | 1:567 | Medium | LINK |
| Delete Confirmation Modal | (no match) | — | — | SKIP |

### Unmatched Figma Frames

These frames did not match any screen (likely non-screen elements):
- "Color Tokens" (1:789)
- "Component Library" (1:012)
- "Icon Set" (1:345)

### Unlinked Screens

These screens had no matching Figma frame:
- "Delete Confirmation Modal"
  → You can manually assign a frame after linking
```

### 7. User Confirmation

Ask the user to approve the matches:

- **"Link all matches"** — apply all proposed matches
- **"Adjust"** — let user manually reassign matches or link unlinked screens to unmatched frames
- **"Cancel"** — abort without changes

**If user chooses "Adjust":**
For each unlinked screen, present the list of unmatched Figma frames and ask which one to assign (or skip). For incorrectly matched screens, ask for the correct Figma frame.

### 8. Update figma-screens.json

For each confirmed match:
- Set `figmaFileKey` to the Figma file key (same for all screens — it's one file)
- Set `figmaNodeId` to the matched frame's node ID (colon format, e.g., `1:234`)

Preserve all other fields unchanged (`name`, `userStory`, `route`, `preconditions`, `viewports`).

Write the updated JSON back to `{FEATURE_DIR}/figma-screens.json`.

Output:
```
Updated figma-screens.json: N of M screens linked to Figma designs.

Linked:
  - Empty State → "Empty State" (1:234)
  - Add Expense Modal → "Add Expense Form" (1:456)

Still unlinked:
  - Delete Confirmation Modal (no matching frame found)

Next steps:
  - Run /qa.visual to compare implementation against the designer's Figma
  - To link remaining screens, re-run with --force or manually edit figma-screens.json
```

## Figma URL Reference

**URL format for API calls:**
- fileKey: used directly as-is
- nodeId: colon format (`1:234`) for `get_metadata` API calls

**URL format stored in figma-screens.json:**
- `figmaFileKey`: the file key string
- `figmaNodeId`: colon format (`1:234`)

## Error Handling

| Error | Message |
|-------|---------|
| No URL in arguments | `"ERROR: No valid Figma URL provided. Usage: /qa.figmalink https://figma.com/design/{fileKey}/{fileName}"` |
| No figma-screens.json | `"ERROR: No figma-screens.json found. Run /qa.screens first."` |
| get_metadata fails | `"ERROR: Could not access Figma file. Verify the URL and that you have access to the file."` |
| Zero frames found | `"ERROR: No screens (top-level frames) found in the Figma file."` |
| Zero matches | Report all frames and screens, suggest manual assignment |
| All screens already linked (no --force) | `"All screens already have Figma keys. Use --force to re-link."` |
