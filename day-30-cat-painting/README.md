# Day 30 — Cat Painting

Intermediate CSS: shapes, positioning, pseudo-elements, layers — a cat in pure code.

> Part of the **freeCodeCamp Responsive Web Design** track.
> https://www.freecodecamp.org/learn/2022/responsive-web-design/

## 🎯 Objective

Build a cat portrait entirely with CSS shapes and positioned elements.

## 🧠 Concepts

- Positions (`absolute`) and layered children
- Building shapes (ears, eyes, nose, whiskers) with borders/rotates
- Pseudo-elements (`::before`, `::after`) for extra features
- `z-index` ordering of facial features

## 🧪 Practice

`index.html` contains the cat's skeleton. **Do not modify the HTML** — build the
whole cat in `style.css`.

## 📋 Requirements

- [ ] Head shape (rounded rectangle) centered on a mountain scene
- [ ] Two ears positioned in the head's top corners
- [ ] Eyes, nose, and mouth placed with absolute positioning
- [ ] Use `::before`/`::after` for at least one feature
- [ ] Scene extras: sky, mountain, and ground colors

## 💡 Hints

- Ears: a rectangle + `transform: rotate()` suggests triangles
- Absolute children need a `position: relative` parent in the head
- Layer order is controlled with `z-index` (or DOM order)

## 📚 Resources

- [Learn Intermediate CSS by Building a Cat Painting](https://www.freecodecamp.org/learn/2022/responsive-web-design/learn-intermediate-css-by-building-a-cat-painting/)

## ✅ Completion Checklist

- [ ] The cat is recognizable (for a cat made of divs)
- [ ] The scene behind it is complete
- [ ] You built it without touching the HTML

> 🎓 **That's the lab.** You built 30 projects and leveled up from "what is
> CSS?" to shipping animated, responsive pages. Pick any day's `solution`
> branch to compare your work — or tackle the **optional projects**:
> fullpage magazine, city skyline, piano, penguin.