# Day 18 — CSS Transforms

Pitch, roll, and complete layout gymnastics with `transform`.

## 🎯 Objective

Move, scale, rotate, and skew elements — including in 3D.

## 🧠 Concepts

- `translate` (x, y, z)
- `scale`
- `rotate` (2D and 3D with `rotateX/Y/Z`)
- `skew`
- `transform-origin` — the pivot point
- Combining transforms in one declaration

## 🧪 Practice

`index.html` and `style.css` contain the transform demos, including a 3D card.

## 📋 Requirements

- [ ] An element translated on both axes
- [ ] An element scaled on hover (smooth, with a transition)
- [ ] A rotated badge or icon (e.g., 45°)
- [ ] A 3D card using `rotateX` or `rotateY` with a perspective parent
- [ ] A `transform-origin` that changes the pivot of a rotation

## 💡 Hints

- Prefer `transform` over `top/left` for movement — it's GPU-friendly
- 3D needs `perspective` on the **parent**
- `transform: translate(...) rotate(...)` — order matters

## 📚 Resources

- [transform — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/transform)
- [Using transforms — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_transforms)

## ✅ Completion Checklist

- [ ] You can combine translate + rotate + scale in one rule
- [ ] Your 3D card actually looks 3D (perspective!)
- [ ] All five requirements are in your code

> Done? Move on to **Day 19 — CSS Animations**.