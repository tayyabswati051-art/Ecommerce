# ShopHub — Curated Ecommerce Storefront

**Live demo:** https://tayyabswati051-art.github.io/Ecommerce/  
**Repository:** https://github.com/tayyabswati051-art/Ecommerce

ShopHub is a responsive, multi-view ecommerce storefront concept focused on everyday tech, style, home and active essentials. It is built as a polished front-end portfolio project with product discovery, filtering, quick views, a persistent demo cart and a simulated checkout journey.

## Experience highlights
- Editorial-style homepage with category discovery, featured products and a brand story.
- Dedicated Shop view with search, category filters, sorting and responsive product cards.
- Expanded About page with brand point of view, principles and collection CTA.
- Contact and FAQ experience with clear demo-only form behaviour.
- Shopping bag with quantity controls, remove actions, local browser persistence and delivery calculation.
- Checkout preview that deliberately does not request card details or process payments.
- Responsive layouts, accessible labels, keyboard-friendly controls and reduced-motion support.
- Product photography and custom local SVG product artwork stored in `images/`.

## Built with
- HTML5
- CSS3
- Vanilla JavaScript
- Bootstrap 5.3
- Font Awesome 6.5
- Google Fonts (Manrope and DM Sans)

## Run locally
1. Clone this repository.
2. Open `index.html` in a modern browser, or use VS Code Live Server.
3. No package installation or build step is required.

The page loads Bootstrap, Font Awesome and Google Fonts from CDNs, so an internet connection is needed for those external assets.

## Demo boundaries
This is a front-end portfolio demonstration, not a production commerce platform:
- Product catalogue data is defined in the page source.
- Cart persistence uses the browser's local storage.
- Contact and newsletter forms show local demo feedback only; they do not send or store submissions.
- Checkout is simulated. No payment credentials are requested, no charge is made and no real order is created.
- There is no backend, database, authentication, inventory service or payment gateway.

Do not enter real payment details or sensitive personal information.

## Project structure
```
Ecommerce/
├── .github/workflows/
├── images/              # Product, brand and supporting imagery
├── index.html           # Storefront markup and demo interactions
├── styles.css           # Responsive design system and page styling
└── README.md
```
