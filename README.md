# S-Mart (Vanilla JS Convenience Store)

College project demo website built with **HTML + CSS + Vanilla JavaScript only**.
All dynamic data is stored in **browser `localStorage`** (no backend / no frameworks).

## Pages

- `index.html` — Home
- `products.html` — Search, filter, sort, reviews, add-to-cart
- `cart.html` — Cart with quantity controls
- `checkout.html` — Validated customer form + order placement
- `confirmation.html` — Order confirmation (via `?order=SM####`)
- `orders.html` — Order history
- `admin.html` — Admin dashboard (CRUD + stock update + demo reset)
- `contact.html` — Contact form (saved locally)
- `login.html` — Customer/Admin login (local demo auth)
- `register.html` — Customer registration

## How to Run

Open `index.html` in a browser.

For best results in VS Code / Cursor:

- Install and use **Live Server** (optional), then open `index.html`.

## LocalStorage Keys

- `smart_products` — product catalog
- `smart_cart` — cart contents
- `smart_orders` — orders
- `smart_reviews` — product reviews
- `smart_theme` — dark mode preference
- `smart_orderSeq` — order ID counter
- `smart_messages` — contact form messages

## Demo Reset

Use **Admin Dashboard → Reset Demo Data** to restore the original products/cart/orders/reviews.

## Demo Admin Account

- Email: `admin@smart.demo`
- Password: `Admin123`

