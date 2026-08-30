# Day 29 — Balance Sheet

Pseudo-selectors, organized data presentation — a financial balance sheet.

> Part of the **freeCodeCamp Responsive Web Design** track.
> https://www.freecodecamp.org/learn/2022/responsive-web-design/

## 🎯 Objective

Use CSS pseudo-selectors to style a structured table of financial data.

## 🧠 Concepts

- `:nth-child(even)` striping
- `:not()` and `:first-child` handling
- Attribute selectors (`[title]`)
- Sticky table headers / `overflow-x` scrolling
- Formatting numbers semantically

## 🧪 Practice

`index.html` contains the full balance sheet structure. Compose the styling in `style.css`.

## 📋 Requirements

- [ ] A clean three-column table (year / assets / liabilities) with headers
- [ ] Row striping with `:nth-child(even)`
- [ ] Special styling for total/summary rows
- [ ] Break-even and net-worth rows stand out
- [ ] Table scrolls horizontally on small screens

## 💡 Hints

- `:nth-child(even)` shades alternate rows
- Wrap the table in a container with `overflow-x: auto` for mobile
- `:not(.footer-row)` can scope what gets striped

## 📚 Resources

- [Learn More About CSS Pseudo Selectors by Building a Balance Sheet](https://www.freecodecamp.org/learn/2022/responsive-web-design/learn-more-about-css-pseudo-selectors-by-building-a-balance-sheet/)

## ✅ Completion Checklist

- [ ] Striking but readable rows; total rows visually pop
- [ ] Mobile users can scroll the table without breaking layout

> Done? **The grand finale**: Day 30 — Cat Painting.