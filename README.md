# Learnify – Online Learning Platform

A responsive, single-page landing site for **Learnify**, a fictional online learning platform. Built with plain HTML and CSS (no frameworks, no JavaScript), it was created as a front-end capstone project.

## Features

- **Sticky header** with a CSS-only hamburger menu on mobile
- **Hero section** with search bar, quick stats and an animated illustration
- **Popular categories** grid (8 topics)
- **Featured courses** cards with level, price and certificate filters, ratings and enroll buttons
- **Why Learnify** highlights section
- **Testimonials** from learners
- **Pricing plans** (Starter, Pro, Teams) with a highlighted "Most popular" plan
- **FAQ** accordion built with native `<details>` / `<summary>`
- **Contact form** and details
- **Footer** with navigation links, social icons (inline SVG) and newsletter signup

## Tech Stack

- HTML5 (semantic elements)
- CSS3 – custom properties, Flexbox, Grid, transitions and keyframe animations
- Google Fonts – [Inter](https://fonts.google.com/specimen/Inter) and [Poppins](https://fonts.google.com/specimen/Poppins)

## Project Structure

```
.
├── capstone.html     # Main page
├── style.css         # All styles
└── images/           # SVG illustrations (hero, course thumbnails, avatars)
    ├── hero.svg
    ├── course-web.svg
    ├── course-design.svg
    ├── course-analytics.svg
    ├── course-python.svg
    ├── course-language.svg
    ├── course-music.svg
    └── avatar-1.svg … avatar-3.svg
```

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/<your-repo>.git
   cd <your-repo>
   ```
2. Open `capstone.html` in your browser. No build step or dependencies required.

Optionally, serve it locally:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000/capstone.html`.

## Responsive Design

The layout adapts across breakpoints:

| Breakpoint | Behavior |
|------------|----------|
| ≥ 1400px | Slightly larger base font size |
| ≤ 1024px | Course grid and footer drop to 2 columns |
| ≤ 768px | Single-column layout, collapsible mobile menu |
| ≤ 480px | Compact typography, stacked search and newsletter forms |

## Accessibility

- Skip-to-content link
- Semantic landmarks (`header`, `nav`, `main`, `section`, `footer`, `aside`)
- Labels for all form fields (visually hidden where needed)
- Descriptive `alt` text and `aria-label`s on icon links
- Visible focus outlines
- Text colors chosen for readable contrast

## Customization

Colors, fonts, spacing and shadows are defined as CSS variables at the top of `style.css` under `:root`, so the theme can be changed in one place:

```css
:root {
  --blue: #1d4ed8;
  --orange: #f59e0b;
  --head-font: "Poppins", Arial, sans-serif;
  /* ... */
}
```

## Notes

- This is a static front-end demo. The search, filters, login, sign-up, contact and newsletter forms are not connected to a backend.
- All course names, instructors, reviews, prices and contact details are placeholder content.

## License

This project is for educational purposes. Add a license of your choice (e.g. MIT) before publishing.
