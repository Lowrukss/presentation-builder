# Troubleshooting

Load this file only when an error occurs or output looks wrong.

---

## File won't open in PowerPoint

**Cause**: Corrupted XML — almost always a hex color with `#` prefix or an 8-char opacity hex.

**Fix**:
```bash
grep -n "#" presentation.js        # find # in hex colors
grep -n "opacity" presentation.js  # check for 8-char hex like "00000020"
```
Replace all `"#RRGGBB"` → `"RRGGBB"` and all `color: "00000020"` → `color: "000000", opacity: 0.12`.

---

## Bullets appear doubled (•• Item)

**Cause**: Unicode bullet character used alongside `bullet: true`.

**Fix**: Remove all `"•"` or `"\u2022"` from text strings. Use only `{ bullet: true }` in options.

---

## Text overflows or gets cut off

**Cause**: Text box too small for content, or `fontSize` too large.

**Fix**: Increase `h` (height) of the text box, or reduce `fontSize`. For long bullet lists, reduce `paraSpaceAfter` instead of `lineSpacing` (lineSpacing with bullets causes excessive gaps).

---

## Second shape looks wrong (colors shifted, shadow broken)

**Cause**: Option object reused across two `addShape` calls — PptxGenJS mutates objects in-place.

**Fix**: Use a factory function:
```javascript
const makeShadow = () => ({ type: "outer", blur: 6, offset: 2, angle: 135, color: "000000", opacity: 0.12 });
slide.addShape(pres.shapes.RECTANGLE, { shadow: makeShadow(), ... });
slide.addShape(pres.shapes.RECTANGLE, { shadow: makeShadow(), ... });
```

---

## Rounded rectangle has visible gap at accent border

**Cause**: `ROUNDED_RECTANGLE` used with a rectangular overlay — corners don't align.

**Fix**: Switch shape to `pres.shapes.RECTANGLE`. Rounded corners and rectangular accent borders are incompatible.

---

## Shadow cast upward looks wrong / negative offset error

**Cause**: Negative `offset` value used to flip shadow direction.

**Fix**: Use `angle: 270` with a **positive** offset to cast shadow upward. Never use negative offset values.

---

## `node presentation.js` exits with no output file

**Cause**: Usually a missing `await` on `pres.writeFile()` or a runtime error swallowed silently.

**Fix**:
```javascript
pres.writeFile({ fileName: "output.pptx" })
  .then(() => console.log("Done!"))
  .catch(err => console.error("Error:", err));
```

---

## Slide count is wrong

**Cause**: A loop ran zero iterations, or a slide was skipped due to a conditional.

**Fix**: Add `console.log("Slides:", pres.slides.length)` before `writeFile` to verify count.
