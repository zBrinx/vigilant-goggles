# Project Mercury: Simple Learning Guide

This version keeps the same general theme as your original website but removes the JavaScript slideshow, image modal, animated title, custom fonts, and audio player.

## Assignment requirements covered

- **CSS Grid:** `.project-grid`, `.operations-grid`, `.video-layout`, and `.contact-grid`
- **Hero background image:** `.hero`
- **Four card images:** the four articles inside `.project-grid`
- **Color combination:** dark blue, white, light blue, and red
- **Mobile responsive:** the two media queries at the bottom of `styles.css`

## Important HTML ideas

### `class`
A class gives an element a reusable name for CSS.

```html
<article class="card">
```

Every element with `class="card"` receives the `.card` CSS rules.

### `id`
An ID names one specific part of the page.

```html
<section id="projects">
```

This link moves the browser to that section:

```html
<a href="#projects">View Our Projects</a>
```

### `section`
A section groups content that belongs together, such as projects or contact information.

### `article`
An article is useful for an independent item, such as one project card.

## Important CSS ideas

### CSS Grid

```css
.project-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 20px;
}
```

- `display: grid` turns the container into a grid.
- `repeat(4, 1fr)` creates four equal columns.
- `gap` adds space between the cards.

### Media query

```css
@media (max-width: 600px) {
  .project-grid {
    grid-template-columns: 1fr;
  }
}
```

When the screen is 600 pixels wide or smaller, the four-column grid becomes one column.

### Background image with an overlay

```css
background-image:
  linear-gradient(rgba(2, 9, 14, 0.55), rgba(2, 9, 14, 0.85)),
  url("Images/hero-background.png");
```

The gradient darkens the image so the white text is easier to read.

## Practice changes

1. Change the red button to another color.
2. Replace one project title and description.
3. Change the tablet grid from two columns to one.
4. Increase or decrease the card image height.
5. Add a fifth card and watch how the grid responds.
