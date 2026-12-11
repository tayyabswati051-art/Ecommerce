# ShopHub — Ecommerce Frontend

> **[View Live Demo](https://tayyabswati051-art.github.io/Ecommerce/)** · [Source Code](https://github.com/tayyabswati051-art/Ecommerce)

A responsive, multi-section ecommerce storefront built with HTML, CSS, Bootstrap and vanilla JavaScript. The project demonstrates a customer-facing online shopping experience with a product catalogue, filtering, cart interactions and a simulated checkout flow.

## Features

- Responsive navigation with Home, Shop, About, Contact and Cart sections
- Hero section, store highlights, featured products and newsletter form
- Product catalogue with product cards and detail interactions
- Product search, category filtering and sorting by price or rating
- Shopping cart with quantity controls and order summary
- Checkout form with a simulated order confirmation
- Contact and newsletter forms with client-side feedback messages
- Product and supporting imagery stored in the `images/` directory

## Tech stack

- HTML5
- CSS3
- JavaScript (vanilla, embedded in `index.html`)
- Bootstrap 5.3
- Font Awesome 6.4
- AOS library (included in the page)

## Project structure

```text
Ecommerce/
├── images/
│   ├── about-img.jfif
│   ├── product and category images
│   └── shipping, payment, returns and support icons
├── index.html
└── styles.css
```

## Run locally

No package installation, build step, backend or database is required.

1. Clone or download this repository.
2. Open `index.html` in a modern web browser.
3. For a local development server, open the project folder in VS Code and use a static server such as Live Server.

An internet connection is required for the Bootstrap, Font Awesome and AOS CDN assets.

## Demo limitations

This is a frontend demonstration, not a production ecommerce system:

- Products are defined in the frontend code.
- Cart and form interactions run in the browser; there is no server-side order processing.
- Checkout displays a demo confirmation only. No real payment is collected.
- Contact and newsletter forms show client-side success messages; they do not send or store submissions.
- There is no user authentication, backend API or database.

Do not enter real payment details or sensitive customer information.

## Customization

- Update product information and page content in `index.html`.
- Change layout, colors and responsive styling in `styles.css`.
- Replace or add images in `images/`, keeping the referenced file paths in `index.html` in sync.

## License

No license file is currently included. Contact the repository owner before reusing this project beyond personal review or learning.
