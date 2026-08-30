# Day 26 — Photo Gallery

Flexbox in full effect: a responsive cat photo gallery.

> Part of the **freeCodeCamp Responsive Web Design** track.
> https://www.freecodecamp.org/learn/2022/responsive-web-design/

## 🎯 Objective

Use a single flex container to build a gallery that reflows gracefully.

## 🧠 Concepts

- `display: flex` + `flex-wrap: wrap`
- `justify-content: center` and `gap`
- `object-fit: cover` for neat thumbnails
- `border-radius` for cats (obviously)

## 🧪 Practice

`index.html` holds the gallery structure (cat images). Compose the CSS in `style.css`.

## 📋 Requirements

- [ ] Photos wrap onto multiple rows
- [ ] Centered, evenly spaced rows with `gap`
- [ ] Images crop consistently (no stretching)
- [ ] A friendly gallery header and layout

## 💡 Hints

- `flex-wrap: wrap` + `flex: 1 1 25%` (or fixed thumb width) creates the flow
- `gap` replaces fiddly margins
- `object-fit: cover` needs a set width+height on the image

## 📚 Resources

- [Learn CSS Flexbox by Building a Photo Gallery](https://www.freecodecamp.org/learn/2022/responsive-web-design/learn-css-flexbox-by-building-a-photo-gallery/)

## ✅ Completion Checklist

- [ ] The gallery reflows single-file on mobile
- [ ] No image is stretched or cut unexpectedly well

> Done? Move on to **Day 27 — Nutrition Label**.