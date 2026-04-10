# 🎨 presentation-builder

A Claude skill that creates polished, professional PowerPoint (.pptx) presentations on any topic.

## What it does

When installed, this skill teaches Claude to:
- Ask about your topic, audience, and tone
- Plan a clear slide structure (title → content → conclusion)
- Pick a color palette and font pairing that fits your subject
- Generate a ready-to-download `.pptx` file using PptxGenJS
- Apply visual best practices (varied layouts, no text-only slides, dark title/light content contrast)

## Trigger phrases

Claude will use this skill when you say things like:
- *"Create a presentation on climate change"*
- *"Build me a deck for my investor pitch"*
- *"Make slides about the history of Rome"*
- *"Modify my existing presentation"*

## Folder structure

```
presentation-builder/
├── SKILL.md                        ← Main skill instructions
└── references/
    └── design-patterns.md          ← Advanced layout recipes
```

## How to install

1. Download or clone this repo
2. In Claude.ai, go to **Settings → Skills**
3. Point it to this folder
4. Claude will now use this skill automatically when you ask for a presentation

## Requirements

Claude will use Node.js + PptxGenJS to generate files:
```bash
npm install -g pptxgenjs
```

## Example output

A 10-slide presentation on any topic, with:
- Branded color palette
- Varied layouts (two-column, icon rows, stat callouts, grids)
- Dark title/conclusion slides, light content slides
- Downloadable `.pptx` file
