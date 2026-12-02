# NEXORA — Vibrant React Storefront

A responsive, interaction-rich React + Vite e-commerce storefront prototype. It is inspired by modern fashion and marketplace experiences without copying a specific retailer.

## Run locally

```bash
npm install
npm run dev
```

Open the local URL printed by Vite (usually http://localhost:5173).

## Included interactions

- Product discovery with search, category filters, price/rating filters and sorting
- Product quick view with size selection, material/fit details and pincode delivery check
- Fit Finder with a practical starting-size suggestion
- Wishlist and cart with quantity controls and persistent localStorage state
- Free-delivery progress, coupon `NEXORA10`, transparent subtotal/delivery/discount/total
- Side-by-side comparison for up to three products
- Demo checkout with required form validation and order confirmation
- Order tracking timeline and easy-return explainer
- Light/dark theme toggle and responsive mobile navigation

## Important prototype notes

This is a **frontend-only demo**. Cart, wishlist and theme preferences persist in the current browser using localStorage. Product data is sample data. Checkout does not collect or process payment, create a server-side order, send email/SMS, or connect to a courier. The tracking timeline is illustrative. Pincode checking is a format/demo response, not a live serviceability lookup. The newsletter form displays a local confirmation only. Real authentication, inventory, payments (UPI/cards), order management, courier tracking, return pickup and email/WhatsApp notifications require a backend and provider integrations.

Product photography is loaded from Unsplash URLs and therefore requires an internet connection.
