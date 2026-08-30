# Day 17 — CSS Transitions

Motion makes interfaces feel alive. Transitions smooth every change.

## 🎯 Objective

Animate property changes with controlled, tasteful transitions.

## 🧠 Concepts

- `transition-property`, `transition-duration`
- `transition-timing-function`: ease, linear, cubic-bezier
- `transition-delay`
- The `transition` shorthand
- What is (and isn't) animatable

## 🧪 Practice

Style `index.html` with `style.css`; the page is a set of transition demos.

## 📋 Requirements

- [ ] A button that slowly changes color on hover
- [ ] A box that scales smoothly (`transform` transitions well)
- [ ] A card that lifts with a shadow on hover
- [ ] One element with a delay
- [ ] One element with a custom `cubic-bezier` curve

## 💡 Hints

- `transition: all .3s ease` is fine, but naming the property is better
- Transitions work on values that have an in-between (`color`, `transform`, size)
- `transform` + `box-shadow` = the classic card "lift"

## 📚 Resources

- [Using transitions — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_transitions)
- [cubic-bezier playground](https://cubic-bezier.com/)

## ✅ Completion Checklist

- [ ] Hover effects feel smooth, never jarring
- [ ] You can read and write the `transition` shorthand
- [ ] You know `display` is not animatable (use `opacity`/`visibility` instead)

> Done? Move on to **Day 18 — CSS Transforms**.