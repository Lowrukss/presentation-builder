# Design Patterns Reference

Extended slide layout recipes, color palettes, and visual ideas for the presentation-builder skill.

---

## Color Palettes

When no user file is provided, pick the palette that best fits the topic and audience.

| Theme | Primary | Secondary | Accent | Good For |
|-------|---------|-----------|--------|----------|
| Midnight Executive | `1E2761` | `CADCFC` | `FFFFFF` | Business, Finance |
| Forest & Moss | `2C5F2D` | `97BC62` | `F5F5F5` | Environment, Health |
| Coral Energy | `F96167` | `F9E795` | `2F3C7E` | Startups, Marketing |
| Warm Terracotta | `B85042` | `E7E8D1` | `A7BEAE` | Culture, Education |
| Ocean Gradient | `065A82` | `1C7293` | `21295C` | Tech, Research |
| Charcoal Minimal | `36454F` | `F2F2F2` | `212121` | Minimalist, Design |
| Teal Trust | `028090` | `00A896` | `02C39A` | Healthcare, Science |
| Berry & Cream | `6D2E46` | `A26769` | `ECE2D0` | Arts, Nonprofit |
| Cherry Bold | `990011` | `FCF6F5` | `2F3C7E` | Sports, Energy |

**Usage rule**: One color dominates (60–70% visual weight), one supports, one accents. Never give all three equal weight.

---

---

## Slide Type Recipes

### Agenda / Table of Contents Slide

```javascript
const agendaItems = ["Introduction", "Problem", "Solution", "Results", "Next Steps"];
slide.background = { color: "F8F8F8" };
slide.addText("Agenda", { x: 0.5, y: 0.3, w: 9, h: 0.7, fontSize: 36, bold: true, color: "1E2761", fontFace: "Calibri" });

agendaItems.forEach((item, i) => {
  slide.addShape(pres.shapes.RECTANGLE, { x: 0.5, y: 1.2 + i * 0.75, w: 0.4, h: 0.4, fill: { color: "1E2761" } });
  slide.addText(`${i + 1}`, { x: 0.5, y: 1.2 + i * 0.75, w: 0.4, h: 0.4, fontSize: 14, bold: true, color: "FFFFFF", align: "center", valign: "middle" });
  slide.addText(item, { x: 1.1, y: 1.2 + i * 0.75, w: 8, h: 0.4, fontSize: 16, color: "363636", fontFace: "Calibri", valign: "middle" });
});
```

---

### Quote / Highlight Slide

```javascript
slide.background = { color: "1E2761" };
slide.addShape(pres.shapes.RECTANGLE, { x: 1.5, y: 1.0, w: 7, h: 3.2,
  fill: { color: "FFFFFF", transparency: 10 } });
slide.addText('"The best way to predict the future is to create it."', {
  x: 1.7, y: 1.3, w: 6.6, h: 2,
  fontSize: 22, italic: true, color: "1E2761", fontFace: "Calibri", align: "center", valign: "middle"
});
slide.addText("— Peter Drucker", {
  x: 1.7, y: 3.5, w: 6.6, h: 0.4,
  fontSize: 13, color: "CADCFC", align: "center"
});
```

---

### Before / After Comparison

```javascript
// Left panel
slide.addShape(pres.shapes.RECTANGLE, { x: 0.3, y: 1.0, w: 4.4, h: 3.5, fill: { color: "F5E6E6" } });
slide.addText("BEFORE", { x: 0.3, y: 1.0, w: 4.4, h: 0.5, fontSize: 14, bold: true, color: "B85042", align: "center" });
slide.addText([
  { text: "Pain point one", options: { bullet: true, breakLine: true } },
  { text: "Pain point two", options: { bullet: true, breakLine: true } },
  { text: "Pain point three", options: { bullet: true } }
], { x: 0.5, y: 1.7, w: 4, h: 2.5, fontSize: 14, color: "555555" });

// Right panel
slide.addShape(pres.shapes.RECTANGLE, { x: 5.3, y: 1.0, w: 4.4, h: 3.5, fill: { color: "E6F5E6" } });
slide.addText("AFTER", { x: 5.3, y: 1.0, w: 4.4, h: 0.5, fontSize: 14, bold: true, color: "2C5F2D", align: "center" });
slide.addText([
  { text: "Improvement one", options: { bullet: true, breakLine: true } },
  { text: "Improvement two", options: { bullet: true, breakLine: true } },
  { text: "Improvement three", options: { bullet: true } }
], { x: 5.5, y: 1.7, w: 4, h: 2.5, fontSize: 14, color: "555555" });
```

---

### Timeline Slide

```javascript
const steps = ["Research", "Design", "Build", "Launch"];
const colors = ["065A82", "1C7293", "028090", "02C39A"];

// Horizontal line
slide.addShape(pres.shapes.RECTANGLE, { x: 0.7, y: 2.8, w: 8.6, h: 0.05, fill: { color: "CCCCCC" } });

steps.forEach((step, i) => {
  const x = 0.7 + i * 2.2;
  slide.addShape(pres.shapes.OVAL, { x, y: 2.55, w: 0.5, h: 0.5, fill: { color: colors[i] } });
  slide.addText(step, { x: x - 0.3, y: 3.2, w: 1.1, h: 0.4, fontSize: 12, bold: true, color: colors[i], align: "center" });
});
```

---

### 2x2 Grid Cards

```javascript
const cards = [
  { title: "Speed", body: "Reduces time by 40%", color: "065A82" },
  { title: "Cost", body: "Saves $200K/year", color: "028090" },
  { title: "Quality", body: "99.8% accuracy rate", color: "1C7293" },
  { title: "Scale", body: "Handles 10x load", color: "02C39A" }
];

cards.forEach((card, i) => {
  const col = i % 2;
  const row = Math.floor(i / 2);
  const x = 0.4 + col * 4.8;
  const y = 1.1 + row * 2.1;
  const makeShadow = () => ({ type: "outer", blur: 6, offset: 2, angle: 135, color: "000000", opacity: 0.12 });

  slide.addShape(pres.shapes.RECTANGLE, { x, y, w: 4.4, h: 1.8, fill: { color: "FFFFFF" }, shadow: makeShadow() });
  slide.addShape(pres.shapes.RECTANGLE, { x, y, w: 0.08, h: 1.8, fill: { color: card.color } });
  slide.addText(card.title, { x: x + 0.2, y: y + 0.2, w: 4, h: 0.4, fontSize: 16, bold: true, color: card.color, fontFace: "Calibri", margin: 0 });
  slide.addText(card.body, { x: x + 0.2, y: y + 0.7, w: 4, h: 0.8, fontSize: 13, color: "555555", fontFace: "Calibri" });
});
```

---

### Conclusion / Thank You Slide

```javascript
slide.background = { color: "1E2761" };

// Subtle decorative rectangle
slide.addShape(pres.shapes.RECTANGLE, { x: 0, y: 4.8, w: 10, h: 0.825, fill: { color: "CADCFC", transparency: 70 } });

slide.addText("Thank You", {
  x: 0.5, y: 1.5, w: 9, h: 1.5,
  fontSize: 54, bold: true, color: "FFFFFF", fontFace: "Calibri", align: "center"
});
slide.addText("Any questions?", {
  x: 0.5, y: 3.1, w: 9, h: 0.7,
  fontSize: 20, color: "CADCFC", fontFace: "Calibri", align: "center", italic: true
});
slide.addText("contact@yourname.com", {
  x: 0.5, y: 4.6, w: 9, h: 0.4,
  fontSize: 13, color: "CADCFC", align: "center"
});
```

---

## Visual Polish Tips

- Use **dark slides** (primary color background) for: title, section dividers, conclusion
- Use **light slides** (white or `F8F8F8`) for: all content slides
- This "sandwich" structure creates natural rhythm
- Vary slide layouts — don't use the same two-column layout for every slide
- Add colored left-border accents to cards (thin `0.08"` rectangle in the primary color)
- For data-heavy topics, use big number callouts (60–80pt) to anchor key stats visually
