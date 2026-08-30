# Day 07 — Image Gallery (Mini Project)

Build a beautiful image gallery with interactive hover effects.

## 🎯 Objective

Layout a gallery grid of photos and make it respond to the user.

## 🧠 Concepts

- Grid of images using `display: grid`
- Image fitting: `object-fit` and `width/height`
- `:hover` zoom effects with `transform: scale()`
- Optional caption layering

## 🧪 Practice

Use the `img/` folder included in this branch and style `index.html` with `style.css`.

## 📋 Requirements

- [ ] A responsive gallery: 4 columns on wide screens, fewer on narrow ones
- [ ] Images fill their cells without distortion
- [ ] A hover effect: slight zoom and/or a rounded highlight
- [ ] Consistent spacing with `gap`
- [ ] A page title and small footer

## 💡 Hints

- `grid-template-columns: repeat(auto-fit, minmax(200px, 1fr))` = responsive for free
- `object-fit: cover` crops images to fit their box
- `transition: transform .3s` makes zoom smooth

## 📚 Resources

- [CSS Grid — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout)
- [object-fit — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/object-fit)

## ✅ Completion Checklist

- [ ] The gallery is responsive
- [ ] Hover effects feel smooth and fun
- [ ] Images never look stretched

> Done? Move on to **Day 08 — CSS Positioning**.