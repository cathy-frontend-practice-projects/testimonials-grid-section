# Frontend Mentor - Testimonials grid section solution

This is a solution to the [Testimonials grid section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/testimonials-grid-section-Nnw6J7Un7). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the site depending on their device's screen size

### Screenshot

![](screenshot/image.png)

### Links

- Solution URL: [GitHub Repository](https://github.com/cathy-frontend-practice-projects/testimonials-grid-section)
- Live Site URL: [Not yet deployed]

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Google Fonts (Barlow Semi Condensed)

### What I learned

This project was an excellent opportunity to practice CSS Grid layout techniques. I learned how to effectively use `grid-column` and `grid-row` to position elements across multiple grid cells, creating a complex and visually appealing layout.

Key CSS Grid concepts I practiced:

```css
.testimonials {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 30px;
}

/* Positioning cards across multiple columns/rows */
.card:nth-of-type(1) {
  grid-column: 1 / 3;
}

.card:nth-of-type(3) {
  grid-column: 4 / 5;
  grid-row: 1 / 3;
}
```

I also improved my understanding of responsive design by implementing a mobile-first approach with media queries:

```css
@media (max-width: 768px) {
  .testimonials {
    grid-template-columns: 1fr;
  }
}
```

### Continued development

In future projects, I want to continue focusing on:

- Advanced CSS Grid techniques (e.g., grid-template-areas)
- Improving accessibility features
- Optimizing performance and loading times
- Experimenting with CSS animations and transitions
