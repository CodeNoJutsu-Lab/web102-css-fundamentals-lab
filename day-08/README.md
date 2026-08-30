# Day 08 — CSS Positioning

From normal flow to taking pixels into your own hands — it's positioning time.

## 🎯 Objective

Use every positioning mode and understand stacking with `z-index`.

## 🧠 Concepts

- `position: static` (default)
- `relative` — moves from its normal position
- `absolute` — positioned against the nearest positioned ancestor
- `fixed` — pinned to the viewport
- `sticky` — sticks inside its container while scrolling
- `z-index` for layer order

## 🧪 Practice

The branch includes `index.html` plus four focus files:
`relative-position.html`, `absolute-position.html`,
`fixed-position.html`, and `sticky-position.html`. Style each, then
recreate the special cases in `index.html`.

## 📋 Requirements

- [ ] `relative` element shifted from its normal spot
- [ ] `absolute` element anchored to the top-right of its parent
- [ ] `fixed` header that stays visible when scrolling
- [ ] `sticky` toolbar that locks as you scroll past it
- [ ] Two overlapping elements ordered with `z-index`

## 💡 Hints

- The reference point for `absolute` is the nearest ancestor with a `position`
- `top/right/bottom/left` do nothing on `static`
- Higher `z-index` wins, but only among positioned elements

## 📚 Resources

- [Positioning — MDN](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Positioning)
- [z-index — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/z-index)

## ✅ Completion Checklist

- [ ] You can explain the reference point of each positioning mode
- [ ] `sticky` vs `fixed` is clear in your head
- [ ] Every practice file is styled and understood

> Done? Move on to **Day 09 — Flexbox Fundamentals**.