---
description: Verify that feature specs are defined with Speckit and linked to Figma design files.
---

## User Input

```text
$ARGUMENTS
```

You **MUST** consider the user input before proceeding (if not empty).

## Goal

Verify that feature specifications are properly structured with Speckit conventions and contain valid Figma design references. This command provides a health check across one or all feature directories, reporting pass/fail for each verification criterion. When issues are found, offer to interactively fix them.

## Operating Constraints

**ANALYSIS PHASE IS READ-ONLY**: Do **not** modify any files during the verification scan. Output a structured verification report first. After the report, offer interactive remediation that the user must explicitly approve before any file changes occur.

## Execution Steps

### 1. Determine Scope and Initialize

Parse `$ARGUMENTS` to determine operating mode:

- **If `$ARGUMENTS` is empty or does not contain `all`**: Single-feature mode.
  - Run `.specify/scripts/bash/check-prerequisites.sh --json --paths-only` from repo root.
  - Parse the JSON output for `FEATURE_DIR`.
  - If the script fails (e.g., not on a feature branch), abort with:
    `"ERROR: Not on a feature branch. Use '/qa.verify-specs all' to scan all features, or switch to a feature branch."`
  - Collect a single-item list: `FEATURES = [FEATURE_DIR]`

- **If `$ARGUMENTS` contains `all`**: All-features mode.
  - Determine REPO_ROOT by running: `git rev-parse --show-toplevel`
  - Set `SPECS_DIR = REPO_ROOT/specs`
  - If `SPECS_DIR` does not exist or is empty, abort with:
    `"ERROR: No specs/ directory found. No features have been created yet. Run /speckit.specify to create a feature."`
  - Enumerate all directories in `SPECS_DIR` matching the pattern `[0-9][0-9][0-9]-*` (three digits followed by a hyphen).
  - Sort them numerically by prefix.
  - Collect as: `FEATURES = [list of absolute paths to each matching directory]`
  - If zero directories match, abort with:
    `"ERROR: No feature directories found matching the ###-name pattern in specs/."`

For single quotes in args like "I'm Groot", use escape syntax: e.g 'I'\''m Groot' (or double-quote if possible: "I'm Groot").

### 2. Run Verification Checks

For each `FEATURE_DIR` in `FEATURES`, run three checks and record the results:

#### Check 1: spec.md Exists

- Test: Does `FEATURE_DIR/spec.md` exist as a file?
- Result: `PASS` or `FAIL`
- If FAIL: Record issue as `"spec.md missing"` (Severity: Critical)

#### Check 2: Design References Section Exists

- Prerequisite: Check 1 must PASS (if spec.md is missing, mark this as `SKIP`)
- Test: Read `FEATURE_DIR/spec.md` and search for a heading matching `## Design References` (exact match, case-sensitive, level-2 heading)
- Result: `PASS`, `FAIL`, or `SKIP`
- If FAIL: Record issue as `"## Design References section missing from spec.md"` (Severity: High)

#### Check 3: Valid Figma URL Present

- Prerequisite: Check 2 must PASS (if section is missing, mark this as `SKIP`)
- Test: Extract all content from the `## Design References` section (from the heading to the next level-2 heading or end of file). Search for at least one URL matching the Figma URL pattern (see reference below).
- Result: `PASS`, `FAIL`, or `SKIP`
- If FAIL: Record issue as `"No valid Figma URL found in Design References section"` (Severity: Medium)

### 3. Generate Verification Report

Produce a Markdown report (do NOT write to a file) with the following structure:

```
## Spec Verification Report

**Mode**: [Single Feature | All Features]
**Date**: [YYYY-MM-DD]
**Features Scanned**: [count]

### Results

| Feature | spec.md | Design References | Figma URL | Status |
|---------|---------|-------------------|-----------|--------|
| `###-feature-name` | PASS/FAIL | PASS/FAIL/SKIP | PASS/FAIL/SKIP | ALL PASS / ISSUES FOUND |

### Summary

- **Total Features**: [N]
- **Fully Passing**: [N] ([percentage]%)
- **With Issues**: [N] ([percentage]%)
- **Critical** (spec.md missing): [N]
- **High** (Design References missing): [N]
- **Medium** (Figma URL missing): [N]
```

If ALL features pass all checks, output:
`"All [N] features pass verification. No issues found."`
and skip the remediation step.

### 4. Offer Remediation

If any features have issues, ask the user:

"Would you like me to fix the issues found above? I can address them one feature at a time."

If the user declines, stop here.

If the user accepts, iterate through each feature with issues in numeric order and apply the appropriate fix:

#### Fix for "spec.md missing" (Check 1 FAIL)

Do NOT create spec.md directly. Instead, instruct the user:

"Feature `[###-feature-name]` is missing spec.md. This file should be created through the Speckit workflow.
**Action**: Switch to the feature branch and run `/speckit.specify` to create the specification."

#### Fix for "Design References section missing" (Check 2 FAIL)

Ask the user for the Figma URL:

"Feature `[###-feature-name]` spec.md is missing a `## Design References` section.
Please provide the Figma design URL for this feature (or type 'skip' to skip this feature):"

Wait for user response. If the user provides a URL:
1. Validate it matches the Figma URL pattern (see reference below).
2. If invalid, ask again: "That doesn't look like a valid Figma URL. Expected format: `https://figma.com/design/...` or `https://figma.com/file/...`. Please try again or type 'skip'."
3. If valid, append the following to the end of `FEATURE_DIR/spec.md`:

```markdown

## Design References

- [Figma Design](<USER_PROVIDED_URL>)
```

4. Confirm: "Added Design References section with Figma link to `[feature]/spec.md`."

#### Fix for "Figma URL missing in existing section" (Check 3 FAIL)

Ask the user for the Figma URL:

"Feature `[###-feature-name]` has a Design References section but no valid Figma URL.
Please provide the Figma design URL (or type 'skip'):"

Wait for user response. If valid:
1. Append a new bullet item inside the existing `## Design References` section:

```markdown
- [Figma Design](<USER_PROVIDED_URL>)
```

2. Insert before the next level-2 heading or at end of file if no subsequent heading exists.
3. Confirm: "Added Figma URL to existing Design References section in `[feature]/spec.md`."

### 5. Post-Remediation Summary

After all fixes are applied (or skipped), output a summary:

```
## Remediation Summary

| Feature | Action Taken |
|---------|-------------|
| `###-feature-name` | Added Design References section with Figma URL |
| `###-feature-name` | Skipped (user declined) |
| `###-feature-name` | Requires /speckit.specify (manual action) |
```

Suggest next steps:
- If any features still need `/speckit.specify`: list them and instruct the user.
- If all issues resolved: "All verification issues have been addressed. Run `/qa.verify-specs [all]` again to confirm."

## Figma URL Pattern Reference

Valid Figma URLs match any of these patterns:
- `https://figma.com/design/<key>/...`
- `https://figma.com/file/<key>/...`
- `https://figma.com/board/<key>/...`
- `https://figma.com/make/<key>/...`
- `https://www.figma.com/design/<key>/...` (with www prefix)

Regex pattern for matching:
`https?://(www\.)?figma\.com/(design|file|board|make)/[A-Za-z0-9_-]+`
