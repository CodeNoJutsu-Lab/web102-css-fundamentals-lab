# Day 03 — CSS Selectors

Selectors decide *which* elements get styled. Today you learn to aim precisely.

## 🎯 Objective

Target any element in the page with the right selector.

## 🧠 Concepts

- Element, class (`.card`), id (`#hero`) selectors
- Grouping selectors with commas
- Descendant (` `) and child (`>`) combinators
- Attribute selectors: `[type="text"]`
- Pseudo-classes: `:hover`, `:first-child`, `:nth-child()`

## 🧪 Practice

The `index.html` contains a small structure. Use selectors in `style.css` to reach the right elements.

## 📋 Requirements

- [ ] Style all paragraphs with an element selector
- [ ] Style only the highlight with a class selector
- [ ] Style only the header with an id selector
- [ ] Style only the direct children of the container, not the grandchildren
- [ ] Use `:hover` and at least one `:nth-child()` rule

## 💡 Hints

- Class selectors start with `.`, id selectors with `#`
- `A > B` matches direct children only; `A B` matches all descendants
- `:nth-child(odd)` styles every other element

## 📚 Resources

- [CSS selectors — MDN](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Selectors)
- [Pseudo-classes — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-classes)

## ✅ Completion Checklist

- [ ] You can explain specificity (id > class > element)
- [ ] You know the difference between ` ` and `>` combinators
- [ ] Every requirement above is checked off in your code

> Done? Move on to **Day 04 — The Box Model**.