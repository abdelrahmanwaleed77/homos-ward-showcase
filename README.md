# Homos & Ward | حمص وورد

**[Visit the live restaurant](https://homos-warda-site.koshari-eg.workers.dev/) · Arabic RTL · Cloudflare Workers · D1**

Eyad Reda and I co-developed a restaurant ordering and reservation system for Arabic-speaking customers. This repository documents the product and its test coverage. The application source stays private.

[![Arabic restaurant home page](images/restaurant.jpg)](https://homos-warda-site.koshari-eg.workers.dev/)

## Explore the site

1. Browse the menu and compare dishes and prices.
2. Add a dish to the cart and review quantities.
3. Explore branch locations and the table reservation page.

This is a live site. Stop before submitting an order or reservation unless you intend to place it.

## Engineering decisions

- Right-to-left layouts keep the menu and cart usable on smaller screens.
- The Worker checks reviewed prices and fees before accepting an order. A change requires confirmation.
- Staff can manage menu items, bookings and orders through a separate dashboard.

## Test coverage

The release passed **13 Worker tests and 7 Chromium tests** against isolated local data. The browser suite covers mobile navigation, changes in price or delivery fees, expired sessions, reconnection and menu image loading.

[Read the product walkthrough](docs/walkthrough.md)

---

**Abdelrahman Waleed** · [Portfolio](https://abdelrahman-waleed17-portfolio.abdelwahab-k-9684.chatgpt.site) · [LinkedIn](https://www.linkedin.com/in/abdelrahmanwaleed17/)
