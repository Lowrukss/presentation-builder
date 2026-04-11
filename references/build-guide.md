# Build Guide — PptxGenJS

## Setup

```bash
npm install -g pptxgenjs
```

---

## Base Script

```javascript
const pptxgen = require("pptxgenjs");
const pres = new pptxgen();
pres.layout = "LAYOUT_16x9";  // 10" x 5.625"
pres.title = "Your Presentation Title";

// SLIDE 1: Title (dark background)
let slide1 = pres.addSlide();
slide1.background = { color: "PRIMARY_HEX" };
slide1.addText("Your Topic Here", {
  x: 0.8, y: 1.8, w: 8.4, h: 1.2,
  fontSize: 48, bold: true, color: "FFFFFF", fontFace: "Calibri", align: "center"
});
slide1.addText("Subtitle or date", {
  x: 0.8, y: 3.2, w: 8.4, h: 0.6,
  fontSize: 18, color: "SECONDARY_HEX", fontFace: "Calibri", align: "center"
});

// Content slides go here...

pres.writeFile({ fileName: "/mnt/user-data/outputs/presentation.pptx" });
console.log("Done!");
```

Replace `PRIMARY_HEX` and `SECONDARY_HEX` with the chosen palette values (no `#` prefix).

---

## Layout Patterns

### A — Two Column (text + visual block)

```javascript
slide.addText("Slide Title", {
  x: 0.5, y: 0.3, w: 9, h: 0.7,
  fontSize: 36, bold: true, color: "PRIMARY", fontFace: "Calibri"
});
slide.addText([
  { text: "Point one", options: { bullet: true, breakLine: true } },
  { text: "Point two", options: { bullet: true, breakLine: true } },
  { text: "Point three", options: { bullet: true } }
], { x: 0.5, y: 1.2, w: 4.5, h: 3.5, fontSize: 15, color: "363636", fontFace: "Calibri" });
slide.addShape(pres.shapes.RECTANGLE, {
  x: 5.5, y: 1.1, w: 4, h: 3.7, fill: { color: "SECONDARY" }
});
```

### B — Icon + Text Rows (3 key points)

```javascript
const points = [
  { label: "Point One", desc: "Short description here." },
  { label: "Point Two", desc: "Another key insight." },
  { label: "Point Three", desc: "Third takeaway." }
];
points.forEach((p, i) => {
  const y = 1.2 + i * 1.3;
  slide.addShape(pres.shapes.OVAL, { x: 0.5, y, w: 0.5, h: 0.5, fill: { color: "PRIMARY" } });
  slide.addText(p.label, { x: 1.2, y, w: 3.5, h: 0.3, fontSize: 16, bold: true, color: "PRIMARY", fontFace: "Calibri" });
  slide.addText(p.desc, { x: 1.2, y: y + 0.3, w: 8, h: 0.6, fontSize: 13, color: "555555", fontFace: "Calibri" });
});
```

### C — Big Stat Callout

```javascript
slide.addText("72%", {
  x: 0.5, y: 1.2, w: 4, h: 2,
  fontSize: 96, bold: true, color: "PRIMARY", fontFace: "Calibri", align: "center"
});
slide.addText("of users prefer X over Y", {
  x: 0.5, y: 3.2, w: 4, h: 0.6, fontSize: 14, color: "555555", align: "center"
});
```

For more patterns (agenda, timeline, quote, before/after, 2x2 grid, conclusion) → see `references/design-patterns.md`.

---

## Critical Bug Rules

| Rule | Wrong | Right |
|------|-------|-------|
| Hex colors | `"#FF0000"` | `"FF0000"` |
| Opacity in hex | `color: "00000020"` | `color: "000000", opacity: 0.12` |
| Bullets | `"• Item"` | `bullet: true` |
| Multi-line bullets | no `breakLine` | `breakLine: true` on each item except last |
| Reusing option objects | `const s = {...}; addShape(s); addShape(s)` | use `const makeShadow = () => ({...})` |
| Rounded rect + accent border | `ROUNDED_RECTANGLE` + overlay | use `RECTANGLE` instead |
