# Day 12 — Advanced CSS Grid

Take grid further: smart sizing, named areas, and precise placement.

## 🎯 Objective

Build flexible, maintainable grid layouts.

## 🧠 Concepts

- `repeat()` shorthand
- `minmax(min, max)` for flexible tracks
- `auto-fit` / `auto-fill`
- `grid-template-areas` for visual layout mapping
- Aligning cells with `justify-items` / `align-items`

## 🧪 Practice

Style `index.html` using `style.css` — the classic `header / nav / main / aside / footer` layout.

## 📋 Requirements

- [ ] Use `repeat()` for a symmetric grid
- [ ] Use `minmax(200px, 1fr)` so tracks never shrink below 200px
- [ ] Define a layout with `grid-template-areas` and place each region
- [ ] Make the layout responsive: stack everything with one media query
- [ ] Center content inside a grid cell

## 💡 Hints

- `repeat(4, 1fr)` == `1fr 1fr 1fr 1fr`
- `auto-fit` collapses empty tracks — great for responsive grids
- `grid-template-areas` is the closest thing CSS has to drawing a wireframe

## 📚 Resources

- [Grid layouts — MDN](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Grids)
- [minmax() ease — CSS-Tricks](https://css-tricks.com/minmax-0-and-repeat-layouts/)

## ✅ Completion Checklist

- [ ] You can write a responsive grid with fewer than 3 media queries
- [ ] You have used `minmax` and understand why it beats `%`
- [ ] The holy-grail layout is done and collapses cleanly

> Done? **Flexbox layout project next**: Day 13.