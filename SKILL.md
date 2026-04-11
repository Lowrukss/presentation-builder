---
name: presentation-builder
description: >
  Use this skill to create, build, or modify PowerPoint presentations (.pptx files) on any topic.
  Trigger whenever the user mentions "presentation", "deck", "slides", "PowerPoint", "build me a presentation",
  "create a deck", "make slides", "modify my presentation", or asks for a visual slideshow on any subject.
  if the request is casual (e.g. "can you make me something on climate change"), if it implies a visual presentation format — ask for clarification if user wants a presnetaion. The final deliverable is always a downloadable .pptx file.
---

# Presentation Builder Skill

This skill guides Claude to create polished, visually compelling PowerPoint (.pptx) presentations from scratch on any topic.

---

## Step 1 — Gather Requirements

Before building, clarify these if not already provided:

- **Topic**: What is the presentation about?
- **Audience**: Who will see it? (executives, students, clients, general public)
- **Slide count**: How many slides? (default: 8–12 if not specified)
- **Tone**: Professional, casual, academic, sales-focused?
- **Color style**: Any preference? If none, pick a palette from the design guide below that fits the topic.

If the user hasn't specified, make reasonable assumptions and state them before proceeding.

---

## Step 2 — Plan the Structure

Design the slide outline before writing code. A standard structure:

| Slide | Purpose |
|-------|---------|
| 1 | Title slide — topic, subtitle, date |
| 2 | Agenda / Overview |
| 3–N | Content slides (one main idea per slide) |
| Last | Conclusion / Call to action / Thank you |

Each content slide should have **one clear message**. Never cram multiple topics into one slide.

---

## Step 3 — Design Decisions

### Color Palette

Follow this priority order — stop at the first source that applies:

**1. User-provided file (highest priority)**
If the user uploads or references a brand file, style guide, template, or any document with colors (e.g. a `.pptx`, PDF brand guide, image with swatches), extract the primary, secondary, and accent colors from it. Ask if unsure which colors to use.

**2. Examples folder (no user file provided)**
If the user provides no file, check `examples/` for a `.pptx` that matches the topic or tone. Read it with `python -m markitdown <file>` to understand its structure and extract its color style as the basis for the new presentation. Tell the user which example you are basing it on.

If multiple examples exist, briefly propose them to the user:
> "I found 3 example presentations — `business-pitch.pptx`, `academic-report.pptx`, and `product-launch.pptx`. Which feels closest to what you need, or should I pick the best match?"

**3. Design patterns reference (fallback)**
If the `examples/` folder is empty or no example fits, read `references/design-patterns.md` → section **Color Palettes** and pick the theme that best matches the topic and audience. State your choice and reason before building.

> ⚠️ Never invent colors from scratch or use generic defaults. Always use one of the three sources above.

### Font Pairing

Use **Calibri for everything** — titles, headers, body text, and captions. Do not mix in other fonts unless the user explicitly requests it.

### Font Sizes
- Title slide headline: **44–54pt bold**
- Slide titles: **36–40pt bold**
- Section headers: **20–24pt bold**
- Body text: **14–16pt**
- Captions / labels: **10–12pt muted**

---

## Step 4 — Build the Presentation

Use **PptxGenJS** via Node.js to generate the file.

### Setup

```bash
npm install -g pptxgenjs
```

### Base Script Template

```javascript
const pptxgen = require("pptxgenjs");
const pres = new pptxgen();
pres.layout = "LAYOUT_16x9";  // 10" x 5.625"
pres.title = "Your Presentation Title";

// --- SLIDE 1: Title ---
let slide1 = pres.addSlide();
slide1.background = { color: "1E2761" };  // Primary color
slide1.addText("Your Topic Here", {
  x: 0.8, y: 1.8, w: 8.4, h: 1.2,
  fontSize: 48, bold: true, color: "FFFFFF",
  fontFace: "Calibri", align: "center"
});
slide1.addText("Subtitle or date", {
  x: 0.8, y: 3.2, w: 8.4, h: 0.6,
  fontSize: 18, color: "CADCFC",
  fontFace: "Calibri", align: "center"
});

// --- SLIDE 2+: Content slides ---
// (see layout patterns below)

pres.writeFile({ fileName: "/mnt/user-data/outputs/presentation.pptx" });
console.log("Done!");
```

### Layout Patterns for Content Slides

**Option A — Two Column (text + visual)**
```javascript
// Left: text content | Right: image or shape block
slide.addText("Slide Title", { x: 0.5, y: 0.3, w: 9, h: 0.7, fontSize: 36, bold: true, color: "1E2761", fontFace: "Calibri" });
slide.addText([
  { text: "Point one", options: { bullet: true, breakLine: true } },
  { text: "Point two", options: { bullet: true, breakLine: true } },
  { text: "Point three", options: { bullet: true } }
], { x: 0.5, y: 1.2, w: 4.5, h: 3.5, fontSize: 15, color: "363636", fontFace: "Calibri" });
slide.addShape(pres.shapes.RECTANGLE, { x: 5.5, y: 1.1, w: 4, h: 3.7, fill: { color: "CADCFC" } });
```

**Option B — Icon + Text rows (3 key points)**
```javascript
// Three rows of: [colored circle] + [bold header] + [description]
const points = [
  { label: "Point One", desc: "Short description here." },
  { label: "Point Two", desc: "Another key insight." },
  { label: "Point Three", desc: "Third takeaway." }
];
points.forEach((p, i) => {
  const y = 1.2 + i * 1.3;
  slide.addShape(pres.shapes.OVAL, { x: 0.5, y, w: 0.5, h: 0.5, fill: { color: "1E2761" } });
  slide.addText(p.label, { x: 1.2, y, w: 3.5, h: 0.3, fontSize: 16, bold: true, color: "1E2761", fontFace: "Calibri" });
  slide.addText(p.desc, { x: 1.2, y: y + 0.3, w: 8, h: 0.6, fontSize: 13, color: "555555", fontFace: "Calibri" });
});
```

**Option C — Big stat callout**
```javascript
slide.addText("72%", { x: 0.5, y: 1.2, w: 4, h: 2, fontSize: 96, bold: true, color: "1E2761", fontFace: "Georgia", align: "center" });
slide.addText("of users prefer X over Y", { x: 0.5, y: 3.2, w: 4, h: 0.6, fontSize: 14, color: "555555", align: "center" });
```

### Important Rules (avoid common bugs)

- ❌ NEVER use `#` in hex colors → `color: "FF0000"` not `color: "#FF0000"`
- ❌ NEVER use unicode bullets like `•` → use `bullet: true` instead
- ❌ NEVER reuse option objects across multiple `addShape`/`addText` calls (PptxGenJS mutates them)
- ✅ Always use `breakLine: true` between bullet items in an array
- ✅ Use `margin: 0` when aligning text precisely next to shapes

---

## Step 5 — Run and Save

```bash
node presentation.js
```

Output file goes to `/mnt/user-data/outputs/presentation.pptx`.

---

## Step 6 — QA Checklist

Before delivering to the user, verify:

- [ ] Every slide has a title
- [ ] No slide is text-only — add shapes, color blocks, or stat callouts
- [ ] Consistent font sizes across all slides
- [ ] No `#` in hex color values (corrupts file)
- [ ] Title and conclusion slides use the **dark** primary color as background
- [ ] Content slides use a **light** background for readability
- [ ] No accent underlines beneath titles
- [ ] Minimum 0.5" margins from slide edges

---

## Step 7 — Deliver

Use `present_files` to give the user the download link. Keep the follow-up message brief — they can open it themselves.

---

## Reference Files

- See `references/design-patterns.md` for advanced layout ideas and slide-type recipes.
