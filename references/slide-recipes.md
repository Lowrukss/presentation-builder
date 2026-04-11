# Slide Recipes

Load this file during Step 4 (Build) when you need layout code beyond the three patterns in build-guide.md.

---

### Agenda / Table of Contents

```javascript
const agendaItems = ["Introduction", "Problem", "Solution", "Results", "Next Steps"];
slide.background = { color: "F8F8F8" };
slide.addText("Agenda", { x: 0.5, y: 0.3, w: 9, h: 0.7, fontSize: 36, bold: true, color: "PRIMARY", fontFace: "Calibri" });
agendaItems.forEach((item, i) => {
  const y = 1.2 + i * 0.75;
  slide.addShape(pres.shapes.RECTANGLE, { x: 0.5, y, w: 0.4, h: 0.4, fill: { color: "PRIMARY" } });
  slide.addText(`${i + 1}`, { x: 0.5, y, w: 0.4, h: 0.4, fontSize: 14, bold: true, color: "FFFFFF", align: "center", valign: "middle" });
  slide.addText(item, { x: 1.1, y, w: 8, h: 0.4, fontSize: 16, color: "363636", fontFace: "Calibri", valign: "middle" });
});
```

---

### Quote / Highlight

```javascript
slide.background = { color: "PRIMARY" };
slide.addShape(pres.shapes.RECTANGLE, { x: 1.5, y: 1.0, w: 7, h: 3.2, fill: { color: "FFFFFF", transparency: 10 } });
slide.addText('"Your quote here."', {
  x: 1.7, y: 1.3, w: 6.6, h: 2,
  fontSize: 22, italic: true, color: "PRIMARY", fontFace: "Calibri", align: "center", valign: "middle"
});
slide.addText("— Attribution", { x: 1.7, y: 3.5, w: 6.6, h: 0.4, fontSize: 13, color: "SECONDARY", align: "center" });
```

---

### Before / After Comparison

```javascript
// Left panel — Before
slide.addShape(pres.shapes.RECTANGLE, { x: 0.3, y: 1.0, w: 4.4, h: 3.5, fill: { color: "F5E6E6" } });
slide.addText("BEFORE", { x: 0.3, y: 1.0, w: 4.4, h: 0.5, fontSize: 14, bold: true, color: "B85042", align: "center" });
slide.addText([
  { text: "Pain point one", options: { bullet: true, breakLine: true } },
  { text: "Pain point two", options: { bullet: true, breakLine: true } },
  { text: "Pain point three", options: { bullet: true } }
], { x: 0.5, y: 1.7, w: 4, h: 2.5, fontSize: 14, color: "555555" });

// Right panel — After
slide.addShape(pres.shapes.RECTANGLE, { x: 5.3, y: 1.0, w: 4.4, h: 3.5, fill: { color: "E6F5E6" } });
slide.addText("AFTER", { x: 5.3, y: 1.0, w: 4.4, h: 0.5, fontSize: 14, bold: true, color: "2C5F2D", align: "center" });
slide.addText([
  { text: "Improvement one", options: { bullet: true, breakLine: true } },
  { text: "Improvement two", options: { bullet: true, breakLine: true } },
  { text: "Improvement three", options: { bullet: true } }
], { x: 5.5, y: 1.7, w: 4, h: 2.5, fontSize: 14, color: "555555" });
```

---

### Timeline

```javascript
const steps = ["Research", "Design", "Build", "Launch"];
slide.addShape(pres.shapes.RECTANGLE, { x: 0.7, y: 2.8, w: 8.6, h: 0.05, fill: { color: "CCCCCC" } });
steps.forEach((step, i) => {
  const x = 0.7 + i * 2.2;
  slide.addShape(pres.shapes.OVAL, { x, y: 2.55, w: 0.5, h: 0.5, fill: { color: "PRIMARY" } });
  slide.addText(step, { x: x - 0.3, y: 3.2, w: 1.1, h: 0.4, fontSize: 12, bold: true, color: "PRIMARY", align: "center" });
});
```

---

### 2x2 Grid Cards

```javascript
const cards = [
  { title: "Speed", body: "Reduces time by 40%", color: "PRIMARY" },
  { title: "Cost", body: "Saves $200K/year", color: "SECONDARY" },
  { title: "Quality", body: "99.8% accuracy", color: "PRIMARY" },
  { title: "Scale", body: "Handles 10x load", color: "SECONDARY" }
];
cards.forEach((card, i) => {
  const x = 0.4 + (i % 2) * 4.8;
  const y = 1.1 + Math.floor(i / 2) * 2.1;
  const makeShadow = () => ({ type: "outer", blur: 6, offset: 2, angle: 135, color: "000000", opacity: 0.12 });
  slide.addShape(pres.shapes.RECTANGLE, { x, y, w: 4.4, h: 1.8, fill: { color: "FFFFFF" }, shadow: makeShadow() });
  slide.addShape(pres.shapes.RECTANGLE, { x, y, w: 0.08, h: 1.8, fill: { color: card.color } });
  slide.addText(card.title, { x: x + 0.2, y: y + 0.2, w: 4, h: 0.4, fontSize: 16, bold: true, color: card.color, fontFace: "Calibri", margin: 0 });
  slide.addText(card.body, { x: x + 0.2, y: y + 0.7, w: 4, h: 0.8, fontSize: 13, color: "555555", fontFace: "Calibri" });
});
```

---

### Conclusion / Thank You

```javascript
slide.background = { color: "PRIMARY" };
slide.addShape(pres.shapes.RECTANGLE, { x: 0, y: 4.8, w: 10, h: 0.825, fill: { color: "SECONDARY", transparency: 70 } });
slide.addText("Thank You", { x: 0.5, y: 1.5, w: 9, h: 1.5, fontSize: 54, bold: true, color: "FFFFFF", fontFace: "Calibri", align: "center" });
slide.addText("Any questions?", { x: 0.5, y: 3.1, w: 9, h: 0.7, fontSize: 20, color: "SECONDARY", fontFace: "Calibri", align: "center", italic: true });
slide.addText("contact@example.com", { x: 0.5, y: 4.6, w: 9, h: 0.4, fontSize: 13, color: "SECONDARY", align: "center" });
```
