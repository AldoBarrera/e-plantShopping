# e-plantShopping

**e-plantShopping** is the repository for **Paradise Nursery**, an online plant shop built with React and Redux Toolkit.

## Overview

Paradise Nursery is a single-page shopping cart application where users can browse houseplants and buy them online:

- **Landing page** with a background image, a short company description (About Us) and a "Get Started" button.
- **Product listing page** that shows plants grouped by category (air purifying, aromatic, insect repellent, medicinal, low maintenance, and more), each with an image, description, price and an "Add to Cart" button.
- **Shopping cart page** where users can increase or decrease quantities, remove items, and see the subtotal per plant and the total cart amount.
- **Navigation bar** with a cart icon that shows the total number of items in the cart.

Cart state is managed globally with Redux Toolkit (`CartSlice.jsx` and `store.js`).

## Tech stack

- React 18
- Redux Toolkit and React Redux
- Vite

## Getting started

```bash
npm install
npm run dev
```
