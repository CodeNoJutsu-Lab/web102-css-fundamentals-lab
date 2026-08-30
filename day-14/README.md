# Day 14 — CSS Grid Layout Project

Put Grid to work: a dashboard-style news portal layout.

## 🎯 Objective

Recreate a complete info/portal homepage using CSS Grid.

## 🧠 Concepts

- Grid template areas for the overall page skeleton
- Card grids with `repeat(auto-fit, minmax(...))`
- Grid + flexbox together (grid for columns, flex for rows)
- Responsive stacking with media queries

## 🧪 Practice

`index.html` is the full page structure. Style it with `style.css`, using CSS
Grid for the page and card layouts.

## 📋 Requirements

- [ ] A `grid-template-areas` skeleton: header, nav, main, aside, footer
- [ ] A card grid using `repeat(auto-fit, minmax(250px, 1fr))`
- [ ] News items laid out in 2–3 columns inside the main area
- [ ] The layout collapses to a single column under 768px
- [ ] A sticky header above the grid

## 💡 Hints

- Define the regions with areas, then place each section with `grid-area`
- `auto-fit` + `minmax` makes the card grid responsive automatically
- Drop the aside in a media query — no HTML reordering needed

## 📚 Resources

- [Grid guide — CSS-Tricks](https://css-tricks.com/snippets/css/complete-guide-grid/)
- [Grid layout — MDN](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Grids)

## ✅ Completion Checklist

- [ ] The page skeleton is defined with template areas
- [ ] The card grid reflows without overflow at any width
- [ ] You combined grid and flexbox deliberately

> Done? Move on to **Day 15 — CSS Typography**.