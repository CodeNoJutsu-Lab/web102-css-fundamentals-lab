# Day 10 — Advanced Flexbox

Give each flex child its own growth, shrink, and order rules.

## 🎯 Objective

Distribute space among flex children and reorder them without touching HTML.

## 🧠 Concepts

- `flex-grow` — how extra space is shared
- `flex-shrink` — how shortage is absorbed
- `flex-basis` — the base size before growing/shrinking
- The shorthand `flex: grow shrink basis`
- `order` and `align-self`

## 🧪 Practice

Style the flex children in `index.html` using `style.css`.

## 📋 Requirements

- [ ] Make one child grow to fill leftover space (`flex-grow: 1`)
- [ ] Build a simple three-section layout with `flex: 1` children
- [ ] Allow children to shrink gracefully on narrow screens
- [ ] Set a `flex-basis`, then watch it interact with grow/shrink
- [ ] Align one child differently with `align-self`

## 💡 Hints

- `flex: 1` = `flex: 1 1 0%` — grow, shrink, and share space evenly
- `order: -1` moves an item to the front without changing HTML
- `align-self` overrides `align-items` for a single item

## 📚 Resources

- [Controlling flex ratios — MDN](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Flexbox_u)
- [Aligning items — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/align-self)

## ✅ Completion Checklist

- [ ] You can predict how space gets shared between two flex children
- [ ] You know what `flex: 1` fully means
- [ ] All five requirements are in your code

> Done? Move on to **Day 11 — CSS Grid Fundamentals**.