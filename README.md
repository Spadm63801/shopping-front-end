# KPR SHOPPING — Animated Shopping App

A fully front-end shopping app built with plain **HTML, CSS, JS, and Bootstrap 5** — no build tools, no backend required.

## Features
- **Unique animated UI**: liquid-fill cart icon, 3D tilt product cards, page-load reveals, animated toasts, gradient/grain backdrop
- **Login / Signup page** (`index.html`) with animated tab toggle (demo auth, stored in `localStorage`)
- **Shop page** (`shop.html`) with category filters and 12 products
- **Cart** (`cart.html`) with quantity controls, remove, and live totals
- **Checkout** (`checkout.html`) with a 3-step flow: shipping details → payment method → confirmation
- **Payment options**: Cash on Delivery and Online payment (demo card form)
- Fully responsive (mobile → desktop), keyboard-focus visible, respects `prefers-reduced-motion`
- **Product images**: each item has a custom gradient-shaded SVG illustration (no external image hotlinking, works fully offline, no brand/copyright issues)

## How to run
Just open `index.html` in a browser — or, for best results with relative paths, serve the folder locally:

```bash
cd kpr-shopping
python3 -m http.server 8000
```

Then visit `http://localhost:8000/index.html`.

## Structure
```
kpr-shopping/
├── index.html        # login / signup
├── shop.html          # product catalogue
├── cart.html          # shopping cart
├── checkout.html       # shipping + payment + confirmation
├── css/style.css      # design system (colors, type, animations)
├── js/app.js          # product data, cart logic, auth, animations
└── README.md
```

## Notes
- Login is a **client-side demo**: any email/password works, stored in `localStorage`.
- Cart persists in `localStorage` across pages.
- Bootstrap 5, Google Fonts, are loaded via CDN — an internet connection is needed for those; all other logic works fully offline.
- To connect this to a real backend, replace the `localStorage` calls in `js/app.js` with API calls (auth, cart, orders) and hook `placeOrderBtn`'s click handler to your payment gateway (Razorpay/Stripe/etc.) for the "Online payment" option.

Enjoy! ⚡
