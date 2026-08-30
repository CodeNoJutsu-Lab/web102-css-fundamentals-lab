# Day 11 — CSS Grid Fundamentals

Two-dimensional layout: rows *and* columns at the same time.

## 🎯 Objective

Define grid rows and columns and place items in them.

## 🧠 Concepts

- `display: grid` and `grid-template-columns` / `grid-template-rows`
- `gap` (row-gap / column-gap)
- `grid-auto-rows` and implicit rows
- Units: `fr`, `px`, `%`, `auto`
- Spanning with `grid-column` / `grid-row`

## 🧪 Practice

Style the grid containers in `index.html` using `style.css`. A reference
poster (`css-grid-poster.png`) shows the vocabulary.

## 📋 Requirements

- [ ] A 3-column grid using `fr` units
- [ ] Explicit row heights with `grid-template-rows`
- [ ] `gap` between all cells
- [ ] One item spanning two columns
- [ ] One item spanning two rows

## 💡 Hints

- `1fr` = **fraction** of free space; `2fr` takes twice as much
- `gap` replaces margins between grid cells
- `grid-column: span 2` stretches an item across two columns

## 📚 Resources

- [Grid basics — MDN](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Grids)
- [Complete Grid guide — CSS-Tricks](https://css-tricks.com/snippets/css/complete-guide-grid/)

## ✅ Completion Checklist

- [ ] You understand what `fr` really means
- [ ] You can explain the difference between grid and flexbox
- [ ] All four requirements are in your code

> Done? Move on to **Day 12 — Advanced CSS Grid**.