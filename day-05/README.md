# Day 05 — Sizing & Dimensions

Controlling width, height, and overflow is how layouts stay polished at any size.

## 🎯 Objective

Size elements flexibly so pages look right at any viewport.

## 🧠 Concepts

- `width`, `height` vs. `auto`
- `min-width`, `max-width`, `min-height`, `max-height`
- Relative sizing: `%`, `vw`, `vh`
- `overflow` and `overflow: auto` scroll areas

## 🧪 Practice

Build the demo in `index.html` using `style.css`.

## 📋 Requirements

- [ ] Limit a text block with `max-width` so lines stay readable
- [ ] Make an element take 75% of its parent's width
- [ ] Create a box that never grows past `max-height`
- [ ] Add a scrollable area with `overflow`
- [ ] Make an element stretch full-viewport width with `100vw`

## 💡 Hints

- `max-width: 900px` is the classic readable-paragraph pattern
- `%` sizing is relative to the parent, `vw/vh` to the window
- Use `overflow: auto` (or `overflow-y: scroll`) for scroll areas

## 📚 Resources

- [Sizing items in CSS — MDN](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Sizing)
- [overflow — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/overflow)

## ✅ Completion Checklist

- [ ] You can explain the difference between width and max-width
- [ ] You know when scrolling will kick in and how to add it
- [ ] The demo adapts when you resize the window

> Done? **Mini project tomorrow**: Day 06 — Profile Card.