# Day 28 — Accessible Quiz

Semantic HTML and CSS pseudo-selectors behind a clean quiz page.

> Part of the **freeCodeCamp Responsive Web Design** track.
> https://www.freecodecamp.org/learn/2022/responsive-web-design/

## 🎯 Objective

Style a quiz built with semantic, accessible HTML using CSS pseudo-selectors.

## 🧠 Concepts

- Pseudo-classes: `:nth-of-type`, `:first-of-type`
- Semantic layout with `<header>`, `<nav>`, `<section>`, `<address>`
- Accessible form elements (radio grids, fieldset, label)
- Scroll-snap-friendly nav and anchors

## 🧪 Practice

`index.html` contains the full accessible structure. Style it in `style.css`.

## 📋 Requirements

- [ ] A fixed header with the quiz nav
- [ ] Student info form and question sections styled clearly
- [ ] A multiple-choice grid for the answers using `:nth-of-type`
- [ ] Footer with the role/address info
- [ ] Smooth scrolling to sections (`scroll-behavior: smooth`)

## 💡 Hints

- `:nth-of-type(n)` targets the nth element of its type — perfect for alternating
- Anchor links (`#questions`) + `scroll-behavior` = nav feels native
- Keep labels visible and clickable for accessibility

## 📚 Resources

- [Learn Accessibility by Building a Quiz](https://www.freecodecamp.org/learn/2022/responsive-web-design/learn-accessibility-by-building-a-quiz/)

## ✅ Completion Checklist

- [ ] Tab through the page — focus is visible everywhere
- [ ] All answers are selectable via labels

> Done? Move on to **Day 29 — Balance Sheet**.