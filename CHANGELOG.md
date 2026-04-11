# Changelog

## v4.0
- Added `dependencies` and `allowed-tools` frontmatter to SKILL.md
- Added mandatory clarification step before any work begins (Step 1)
- Added Decision Log block — replaces back-and-forth confirmation
- Converted all logic in SKILL.md from prose to decision tables
- Gated QA checklist — inline check for summary decks, full checklist for 8+ slides
- Gated slide-recipes.md — only loaded when layouts beyond A/B/C are needed
- Gated formats.md — only loaded when user wording is ambiguous
- Added `disable-model-invocation: true` to color-palettes.md
- Added `npm list -g pptxgenjs` check before install in Step 5
- Fixed stale `design-patterns.md` reference in build-guide.md

## v3.0
- Split design-patterns.md into color-palettes.md and slide-recipes.md
- Added topic-types/ folder (business, academic, product, general)
- Added references/troubleshooting.md
- Added references/formats.md
- Tightened description to exclude CV/public speaking triggers

## v2.0
- Reduced SKILL.md from 198 to 75 lines
- Extracted build-guide.md and qa-checklist.md from SKILL.md
- Step 3 color logic: 3-tier priority (user file → examples/ → palettes)
- Fonts changed to Calibri only
- Added examples/ folder with README

## v1.0
- Initial skill with SKILL.md, references/design-patterns.md
