# Day 19 — CSS Animations

Keyframes unlock time itself. Build your own animations from scratch.

## 🎯 Objective

Define and control animations with `@keyframes` and the `animation-*` properties.

## 🧠 Concepts

- `@keyframes` and the `from`/`to` and percentage syntax
- `animation-name`, `animation-duration`
- `animation-iteration-count`, `animation-direction`
- `animation-timing-function`, `animation-delay`
- The `animation` shorthand and `animation: infinite`

## 🧪 Practice

`index.html` and `style.css` contain the demos: a rainbow, a spinner, a loading box.

## 📋 Requirements

- [ ] A rainbow background that cycles through colors
- [ ] A spinner built with `rotate` + `animation`
- [ ] A loading bar that pulses or fills
- [ ] One infinite animation
- [ ] Play with `iteration-count` or `direction` on a bouncy element

## 💡 Hints

- Keyframes: `@keyframes name { 0% {...} 100% {...} }`
- Always set a duration or the animation won't run
- `transform` inside keyframes animates cheaply and smooth

## 📚 Resources

- [Animations — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_animations)
- [@keyframes — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/@keyframes)

## ✅ Completion Checklist

- [ ] You can write keyframes from memory
- [ ] Your spinner and rainbow work in the browser
- [ ] You can pause and alter a running animation with the devtools

> Done? Move on to **Day 20 — Portfolio Homepage**.