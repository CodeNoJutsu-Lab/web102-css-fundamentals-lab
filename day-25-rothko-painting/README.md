# Day 25 — Rothko Painting

The box model as high art: blurry-edged rectangles à la Rothko.

> Part of the **freeCodeCamp Responsive Web Design** track.
> https://www.freecodecamp.org/learn/2022/responsive-web-design/

## 🎯 Objective

Practice the box model and basic layout by reproducing a modern painting.

## 🧠 Concepts

- Box model: width/height, padding, border, margin
- `border-radius` and `filter: blur()`
- Centering content with flexbox
- `background-color` via saved values

## 🧪 Practice

`index.html` contains the frame structure. Write the CSS in `style.css` to
build the painting.

## 📋 Requirements

- [ ] A centered frame (`.frame`) with a border and padding
- [ ] Three blurred rectangles (`.one`, `.two`, `.three`) with distinct colors
- [ ] Rectangles partially overlapping/asymmetric like Rothko
- [ ] Each shape has a subtle `box-shadow` or blur edge
- [ ] Canvas background and page background contrast

## 💡 Hints

- `filter: blur(5px)` (or `blur(8px)`) blurs the whole shape — use it on a wrapper if needed
- Rotating a shape slightly (`transform: rotate(-2deg)`) breaks the "computer" look
- Save your colors as CSS variables for consistency

## 📚 Resources

- [Learn the CSS Box Model by Building a Rothko Painting](https://www.freecodecamp.org/learn/2022/responsive-web-design/learn-the-css-box-model-by-building-a-rothko-painting/)

## ✅ Completion Checklist

- [ ] The painting reads as abstract art, not boxes
- [ ] Margins and padding produce the overlapping effect

> Done? Move on to **Day 26 — Photo Gallery**.