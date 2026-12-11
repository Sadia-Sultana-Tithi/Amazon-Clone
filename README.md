# Amazon Homepage Clone

A front-end recreation of the Amazon.com homepage, built with **plain HTML and CSS** (no frameworks) to practise layout with Flexbox and responsive design.

![Amazon Clone Screenshot](Images/demo.png)

## Features

- **Navigation bar**: logo, delivery location, category select plus search box, account, returns & orders, and cart
- **Secondary panel** with quick links and a deals call-to-action
- **Hero banner** with a regional notice
- **Product category grid**: eight cards with titles, images and "See more" links
- **Sign-in prompt** and a four-column **footer** with a working "Back to top" link
- **Responsive layout** with three breakpoints:
  - **≤ 1100 px**: three cards per row, narrower search
  - **≤ 860 px**: the search bar moves to its own full-width row, secondary items are hidden, the quick-link panel scrolls horizontally, and the grid uses two cards per row
  - **≤ 520 px**: one card per row and stacked footer columns
- Hover states on interactive elements; icons from Font Awesome

## Run locally

```bash
git clone https://github.com/Sadia-Sultana-Tithi/Amazon-Clone.git
cd Amazon-Clone
# open index.html in your browser
```

## Structure

```
index.html   page markup (header, hero, product grid, sign-in prompt, footer)
style.css    layout (Flexbox), theme colours, hover states and media queries
Images/      logo, hero banner and category images
```

## What I practised

- Building a complex header with Flexbox (`justify-content`, `align-items`, `order`, `flex-wrap`)
- Background-image cards with consistent sizing (`background-size: cover`)
- Mobile-first adjustments with media queries and preventing horizontal overflow
- Semantic markup in the footer and accessible labels on form controls

## Possible next steps

- Add JavaScript for an image carousel in the hero and a working search filter
- Turn the cards into components fed by a JSON product list
- Add a cart drawer with item count stored in `localStorage`

## Disclaimer

This is a non-commercial learning project. It is not affiliated with or endorsed by Amazon. "Amazon" and its logo are trademarks of Amazon.com, Inc.

## Author

[Sadia Sultana](https://github.com/Sadia-Sultana-Tithi) · sadia.sultana3025@gmail.com
