# 🛍️ E-commerce Storefront: Responsive HTML/CSS Website

> A responsive, multi-page front end for an online fashion and lifestyle store, built from scratch with **HTML5, CSS3 and vanilla JavaScript**.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Font Awesome](https://img.shields.io/badge/Font_Awesome-528DD7?style=for-the-badge&logo=fontawesome&logoColor=white)

---

## 📌 Overview

This is a static storefront I built in 2021 to practise responsive layout. It covers the main pages of a shopping site, from the landing page to the cart, using only hand-written HTML and CSS (Flexbox), with a little JavaScript for interactions. No framework is used.

## ✨ Pages and features

| Page | File | Highlights |
|---|---|---|
| 🏠 Home | [`index.html`](index.html) | Hero banner with call to action, featured categories, **Featured** and **Latest** product grids with star ratings, an exclusive "Smart Band" offer section, testimonials, brand logos |
| 🧾 All products | [`products.html`](products.html) | Product grid, sorting dropdown (UI), pagination buttons |
| 👕 Product details | [`products_detail.html`](products_detail.html) | Clickable thumbnail **image gallery** (JS swaps the main image), size selector, quantity input, "Add to Cart", product details, related products |
| 🛒 Cart | [`cart.html`](cart.html) | Cart table with item thumbnails, quantity, remove link, subtotal, tax and total (sample data) |
| 👤 Account | [`register.html`](register.html) | Login and register forms with an animated **tab toggle** (JS + CSS transforms) |

**Shared across pages**

- 📱 **Responsive design** with media queries at 800px and 600px, and a **hamburger menu** toggled by JavaScript on small screens
- 🔤 Poppins typography (Google Fonts) and Font Awesome icons
- 🦶 Footer with app-store badges, useful links and social links

## 📁 Project structure

```
E-commerce/
├── index.html            # Landing page
├── products.html         # Product listing
├── products_detail.html  # Single product page
├── cart.html             # Shopping cart
├── register.html         # Login / register
├── style.css             # All styles (≈500 lines, Flexbox + media queries)
└── images/               # Product, banner, brand and badge images
```

## 🚀 Run locally

No build step or dependencies are needed.

```bash
git clone https://github.com/aloksingh017/E-commerce.git
cd E-commerce
# open index.html in a browser, or serve the folder:
python -m http.server 8000   # then visit http://localhost:8000
```


## 🔭 Future work

- Make the cart work with JavaScript and `localStorage` (add, remove, update totals)
- Make product sorting and filtering work
- Connect to a backend (Node.js/Express + MongoDB) for products, authentication and orders
- Improve accessibility (alt text, form labels)

## 👤 Author

**Alok Kumar Singh**
[GitHub](https://github.com/aloksingh017) · [LinkedIn](https://www.linkedin.com/in/aloksingh017/)
