# AI QA Skills for Claude Code

This project contains a portable suite of 6 QA skills for Claude Code that automate testing for Speckit-based projects.

## Project Structure

```
ai-qa/
  README.md          — Full documentation, usage flow, config requirements
  CLAUDE.md          — This file (project instructions for Claude Code)
  skills/            — Claude Code skill files (copy to .claude/commands/ to use)
    qa.verify-specs.md
    qa.screens.md
    qa.figmalink.md
    qa.e2e.md
    qa.visual.md
    qa.report.md
```

## Skills Execution Order

```
/qa.verify-specs                           → Verify spec structure
/qa.screens                                → Generate figma-screens.json
/qa.figmalink https://figma.com/design/…  → Link Figma designs
/qa.e2e                                    → Generate + run functional tests
/qa.visual                                 → Run visual regression (3-tier)
/qa.report full                            → Generate timestamped report
```

## Key Conventions

- Skills follow Speckit conventions (spec.md in GWT format, check-prerequisites.sh for feature discovery)
- All skills are read-only in analysis phase, require user confirmation before writing
- Test files: `tests/e2e/{feature}/us{NN}-{slug}.spec.ts`
- Reports: `reports/qa/{feature}-{type}-{timestamp}.md`
- Figma comparison uses cost escalation: free pixel-diff → cheap property comparison → expensive LLM screenshot (only on failure)

## Dependencies

- Playwright (configured with JSON reporter)
- Speckit workflow (.specify/ directory structure)
- Figma MCP server (optional, for visual design comparison)
