---
name: presentation-builder
description: >
  Use this skill to create, build, or modify PowerPoint presentations (.pptx files) on any topic.
  Trigger whenever the user mentions "presentation", "deck", "slides", "PowerPoint", "build me a
  presentation", "create a deck", "make slides", or "modify my presentation". The final deliverable
  is always a downloadable .pptx file. Do NOT trigger for questions about personal presentation
  skills, public speaking, or CV writing.
---

# Presentation Builder

## Step 1 — Gather Requirements

Clarify if not already provided — otherwise assume and state:
- **Topic**, **Audience**, **Tone**
- **Format/length**: read `references/formats.md` to pick the right scope from the user's wording

---

## Step 2 — Pick Topic Type

Match the request to a topic type and read that file for the recommended slide structure and palette:

| If the topic is about... | Read |
|--------------------------|------|
| Business, pitch, sales, finance, strategy | `topic-types/business.md` |
| Research, science, university, academic | `topic-types/academic.md` |
| Product, feature, demo, launch, roadmap | `topic-types/product.md` |
| Anything else | `topic-types/general.md` |

---

## Step 3 — Design Decisions

**Fonts:** Calibri for everything. Sizes: title 44–54pt bold · slide titles 36–40pt bold · headers 20–24pt bold · body 14–16pt · captions 10–12pt.

**Colors — use the first source that applies:**
1. User uploaded a brand file or template → extract colors from it
2. `examples/` folder has a matching `.pptx` → use its palette, tell the user which one
3. Neither → read `references/color-palettes.md` and pick the best fit (the topic-type file also suggests one)

> ⚠️ Never invent colors. Always use one of the three sources above.

---

## Step 4 — Build

Read **`references/build-guide.md`** for the full PptxGenJS setup, base script, and layout patterns A/B/C.

For additional layouts (agenda, timeline, quote, before/after, grid cards, conclusion) → read **`references/slide-recipes.md`**.

---

## Step 5 — Run and Save

```bash
node presentation.js
```

Output → `/mnt/user-data/outputs/presentation.pptx`

If errors occur → read **`references/troubleshooting.md`**.

---

## Step 6 — QA

Read **`references/qa-checklist.md`** and work through every item before delivering.

---

## Step 7 — Deliver

Use `present_files` to share the download link. Keep the message brief.
