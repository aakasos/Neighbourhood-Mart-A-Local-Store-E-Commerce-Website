# Neighbourhood Mart – Local Store E-Commerce Website

An online store for a local shop where customers can browse products and buy them online.

## Requirements covered

| Requirement | How it is done |
|---|---|
| Product listings with images, descriptions, prices | 12 products, each with an image, description, price, MRP and % discount |
| Shopping cart | Add, increase, decrease and remove items, with subtotal, delivery charge and total |
| Order tracking (optional) | Enter the order ID to see Placed → Packed → Out for delivery → Delivered |
| User reviews (optional) | Star rating and comment on each product; ratings update the average |
| Customer support (optional) | Support form that creates a ticket |
| Sort and filters (optional) | Search, category filter, and sort by price, rating or name |

## Files

```
ecommerce-local-store/
├── index.html              ← the program (HTML + CSS + JavaScript, one file)
├── README.md               ← this file
└── output/
    ├── sample_run_output.txt   ← log of a full test run
    └── 1_shop.png … 7_support.png   ← screenshots of every screen
```

## How to run

No installation and no internet are needed.

1. Download the `ecommerce-local-store` folder.
2. Double-click `index.html` to open it in Chrome, Edge or Firefox.

## How to use

1. **Browse**: use the search box, category dropdown and sort dropdown.
2. **Product details**: click a product name to see its description and reviews, and to write a review.
3. **Cart**: click *Add to cart*, then *Cart* at the top. Change quantities with − and +.
4. **Checkout**: fill in name, 10-digit phone and address, then click *Place order*. You get an order ID such as `NM1001`.
5. **Track**: click *Track order* and enter the ID. For the demo, the status moves forward every 30 seconds.
6. **Support**: click *Customer support*, enter a message, and a ticket is logged.

## Business rules

- Delivery is ₹40, and free on orders of ₹500 or more.
- Payment is cash on delivery.
- Stock reduces when an order is placed. Items with no stock show *Sold out*, and items with 5 or fewer left show *Only n left*.

## Technical notes

- Plain HTML, CSS and JavaScript with no frameworks and no external files.
- Product images are drawn as inline SVG, so the site works offline.
- Cart, orders, reviews and tickets are saved in the browser's `localStorage`, so they survive a refresh.
- All user-entered text is escaped before display.

## Customising for your own store

- **Store name and text**: edit the `<header>` in `index.html`.
- **Products**: edit the `P` array in the script. Each product has `id`, `n` (name), `c` (category), `p` (price), `m` (MRP), `e` (emoji), `b` (image background colour), `d` (description), `r` (starting rating) and `s` (stock).
- **Delivery rules**: edit the `totals()` function.

## Possible next steps

A real backend (Node.js or Django with a database), online payments (Razorpay), user login, an admin panel for the shopkeeper, and real order-status updates by SMS or WhatsApp.
