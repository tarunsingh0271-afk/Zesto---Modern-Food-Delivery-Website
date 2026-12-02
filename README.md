<<<<<<< HEAD
# Zesto---Modern-Food-Delivery-Website
=======
# Zesto — Modern Food Delivery Website

Zesto is a responsive, modern static food delivery web application built exclusively with **HTML5** and **CSS3**, featuring a clean UI inspired by Zomato. Engineered without JavaScript or external CSS frameworks, it serves as a complete B.Tech Web Development Capstone Project.

---

## Key Features

- **Zomato-Style Full-Bleed Hero & Integrated Header**: Transparent top navigation bar (`Home`, `Categories`, `Restaurants`, `Offers`, `Contact`, `Log in`, `Sign up`), italic `zesto` display wordmark, dark-scrimmed culinary photography backdrop, and a unified white location + dish search bar.
- **Circular Cuisine Strip ("Inspiration for your first order")**: 9 circular food category thumbnails (`Pizza`, `Burgers`, `Chinese`, `Indian`, `Biryani`, `South Indian`, `Desserts`, `Beverages`, `Sushi`) with smooth hover lift effects.
- **Pure-CSS Category Filters & Popular Dishes**: Interactive radio-button filter bar (`All`, `Vegetarian`, `Non-Vegetarian`, `Pizza`, `Burgers`, `Indian`, `Chinese`, `Desserts`, `Sushi`, `Beverages`) paired with 12 Zomato-style dish cards featuring promo ribbons, delivery time tags, green rating badges (`4.8 ★`), `₹` pricing, Veg/Non-Veg indicators, and CSS-only `Add to Cart` toggles with saffron accents.
- **Featured Restaurants**: 6 curated restaurant cards (`Pizza Palace`, `Burger Hub`, `Spice Route`, `Sushi World`, `Wok Express`, and `Dakshin Tiffin House`) displaying cuisine types, green rating badges, delivery times, and minimum order amounts.
- **Special Offers**: Promotional cards for 30% OFF first order (`ZESTO30`), free delivery above ₹499, and Buy 1 Get 1 Free (`BOGOFEAST`).
- **Customer Testimonials**: Verified diner reviews with profile portraits, star ratings, and city context.
- **Newsletter & Contact Forms**: Accessible HTML5 forms with `<label>` elements and native `required` / `minlength` / `type="email"` validation.
- **Zomato-Style Light Footer & Pure-CSS Auth Modals**: Light neutral footer with bold italic `zesto` wordmark, multi-column links, social media icons, and CSS `:target` Login & Sign Up dialogs.

---

## Technologies Used

- **HTML5**: Semantic elements (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`, `<blockquote>`) and accessible form controls.
- **CSS3**: Custom properties (`:root`), CSS Grid, Flexbox, `:checked` and `:target` interactive state selectors, `@keyframes` animations (`fadeInUp`), `prefers-reduced-motion` support, and responsive media queries.
- **Google Fonts**: `Poppins` (headings & italic `zesto` wordmark) and `DM Sans` (body copy & UI labels).

---

## Responsive Breakpoints

| Device Category | Breakpoint | Layout Behavior |
| :--- | :--- | :--- |
| **Desktop** | `1024px` and above | 1160px max container, 9-col circular Categories, 3-col Dishes, 4-col Restaurants, 4-col Footer |
| **Tablet** | `<= 1024px` & `<= 768px` | 5-col / 3-col Categories, 2-col Dishes & Restaurants, CSS hamburger navigation at `<= 768px` |
| **Mobile** | `<= 480px` | Single-column stacked cards, stacked search bar, 3-col compact Categories, `>= 44px` tap targets |

---

## Folder Structure

```text
zesto-website/
│
├── index.html          # Semantic HTML5 markup for all sections & modals
├── style.css           # Pure CSS3 Zomato-inspired styling & breakpoints
├── README.md           # Project documentation and setup guide
└── images/             # Local food photography and custom SVG illustrations
```

---

## How to Run Using VS Code Live Server

1. Open **Visual Studio Code**.
2. Click **File → Open Folder...** and select the `zesto-website/` directory.
3. Open the **Extensions** panel (`Ctrl+Shift+X` / `Cmd+Shift+X`), search for **Live Server** (by Ritwick Dey), and click **Install**.
4. Open `index.html` in the editor.
5. Click **Go Live** in the bottom-right status bar of VS Code (or right-click `index.html` and choose **Open with Live Server**).
6. Your browser will automatically open `http://127.0.0.1:5500/index.html`.
>>>>>>> 7258663 (Initial commit - Zesto Food Delivery Website)
