# QA Checklist

Work through every item before delivering. Assume there are problems — your job is to find them.

## Content

- [ ] Every slide has a title
- [ ] No slide is text-only — every slide has a shape, color block, stat callout, or visual element
- [ ] One clear idea per slide — nothing cramped or overloaded
- [ ] No leftover placeholder text (e.g. "Your Topic Here", "Subtitle")
- [ ] Consistent font sizes across all slides (titles all same size, body all same size)

## Colors & Style

- [ ] No `#` prefix in any hex color value — corrupts the file
- [ ] No 8-character hex colors for opacity — use `opacity` property instead
- [ ] Title and conclusion slides use the **dark** primary color as background
- [ ] Content slides use a **light** background (white or off-white)
- [ ] No accent underlines beneath titles

## Layout

- [ ] Minimum 0.5" margins from all slide edges
- [ ] No overlapping elements
- [ ] Text is not cut off at box boundaries
- [ ] Columns and repeated elements are consistently aligned

## Code

- [ ] No reused option objects across multiple `addShape`/`addText` calls
- [ ] All bullet arrays use `breakLine: true` on every item except the last
- [ ] `margin: 0` applied wherever text must align precisely with shapes

## Final

- [ ] Run `node presentation.js` with no errors
- [ ] Open the output file and visually scan every slide
- [ ] Fix any issues found, then re-scan before delivering
