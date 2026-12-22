# PROJECT DOCUMENTATION

## FOODIE – RESTAURANT LISTING

---

## 1. Introduction

Foodie is a restaurant listing website designed to help users discover popular restaurants near them. It showcases featured eateries, cuisines, special discount offers, ratings, delivery times, minimum order values, and free delivery tags in a clean card layout.

The website has a simple, modern, and attractive design with smooth animations and responsive layouts that work across desktop, tablet, and mobile devices. It is developed using pure HTML5 and CSS3 without any external frameworks or JavaScript.

---

## 2. Objectives of the Project

The main objectives of this project are:

- To create an attractive and user-friendly restaurant listing website.
- To display popular restaurants with images, cuisines, discount badges, ratings, delivery times, and minimum order amounts.
- To highlight the first restaurant automatically as a featured listing.
- To learn and implement core HTML5 and CSS3 concepts without relying on frameworks.
- To create a responsive layout using Flexbox and media queries for desktop, tablet, and mobile devices.
- To practice CSS pseudo-classes, pseudo-elements, transitions, transforms, and keyframe animations.

---

## 3. Technologies Used

### HTML (HyperText Markup Language)
HTML is used to create the structure of the website. It organizes the content into semantic sections such as the header, navigation bar, hero banner, restaurant listing cards (`<article>`), and footer.

### CSS (Cascading Style Sheets)
CSS is used to design and style the website. It controls colours, typography, spacing, background overlays, positioning, Flexbox layouts, hover effects, focus outlines, pseudo-elements, animations, and responsiveness.

---

## 4. Website Features

The Foodie website contains the following sections:

### 4.1 Header and Navigation Bar
- Stays fixed at the top of the screen while scrolling (`position: sticky`).
- Displays the **Foodie** brand logo.
- Contains navigation links: Home, Restaurants, Offers, and Contact.
- Includes a styled **Login** button with hover, focus, and active press feedback.
- Wraps and centers neatly on smaller screens.

### 4.2 Home / Banner Section
- Displays a full-width food background image with a dark gradient overlay for readable text.
- Features the heading **"Discover the Best Restaurants Near You"** decorated with a star symbol via `::before`.
- Includes a short tagline about delicious food, offers, and fast delivery.
- Provides an **Explore Restaurants** button linking smoothly to the restaurants section.
- Animates into view on page load using a fade-in animation.

### 4.3 Popular Restaurants Section
- Displays the heading **"Popular Restaurants Near You"** with an enlarged orange first letter (`::first-letter`) and centered accent underline (`::after`).
- Showcases six restaurant cards, each inside a semantic `<article>` element with an image, discount badge, restaurant name, cuisine category, rating, delivery time, minimum order amount (in INR), and Free Delivery label:
  - **Burger House** – Fast Food • Burgers | 20% OFF | 4.8 | 25–30 min | Min Order: ₹149 *(Featured)*
  - **Pizza Paradise** – Italian • Pizza | 30% OFF | 4.6 | 30–35 min | Min Order: ₹199
  - **Spice Garden** – Indian • North Indian | 15% OFF | 4.7 | 25–40 min | Min Order: ₹249
  - **Chinese Corner** – Chinese • Noodles | 25% OFF | 4.5 | 20–30 min | Min Order: ₹179
  - **Grill House** – BBQ • Grilled Food | 10% OFF | 4.9 | 30–40 min | Min Order: ₹299
  - **Noodle Street** – Asian • Chinese | 20% OFF | 4.6 | 20–25 min | Min Order: ₹159
- Automatically styles the first card with a gold border and a **FEATURED** badge using `:first-child::before`.
- Adds a top orange accent border on odd-numbered cards using `:nth-child(odd)`.
- Staggers the entrance animation of each card on page load.

### 4.4 Footer Section
- Displays the **Foodie** brand name.
- Shows a short tagline ("Delicious food delivered to your doorstep.").
- Includes the copyright notice (`© 2026 Foodie. All Rights Reserved.`).

---

## 5. HTML Concepts Used

The following HTML elements are used in the project:

| HTML Element | Purpose |
| :--- | :--- |
| `<html>` | Defines the root HTML document |
| `<head>` | Contains page metadata, title, and embedded CSS |
| `<meta>` | Defines character encoding and responsive viewport settings |
| `<title>` | Sets the webpage title ("Foodie - Restaurant Listing") |
| `<style>` | Holds all CSS styling inside the HTML file |
| `<body>` | Contains all visible webpage content |
| `<header>` | Creates the sticky website header |
| `<nav>` | Creates the navigation bar section |
| `<section>` | Divides the webpage into banner and restaurant sections |
| `<article>` | Represents each individual restaurant listing card |
| `<div>` | Groups related elements such as card content, details, and image containers |
| `<h1>`, `<h2>`, `<h3>` | Displays the banner heading, section heading, and restaurant/footer titles |
| `<p>` | Displays tagline, cuisine categories, and footer text |
| `<span>` | Displays offer badges, ratings, delivery times, prices, and Free Delivery labels |
| `<img>` | Displays restaurant food images |
| `<a>` | Creates navigation links and the Explore Restaurants button |
| `<ul>`, `<li>` | Creates the navigation menu list |
| `<button>` | Creates the Login button |
| `<footer>` | Creates the footer section |

---

## 6. CSS Concepts Used

### 6.1 CSS Selectors
Universal (`*`), element, class, descendant, and grouping selectors are used to target HTML elements and apply consistent styling.

### 6.2 Flexbox
Flexbox (`display: flex`, `flex-wrap: wrap`, `justify-content`, `align-items`, `gap`) is used to lay out the navigation bar, banner content, restaurant card grid (with `calc()` widths), rating/time row, and bottom delivery row.

### 6.3 Hover, Focus, and Active States
- `:hover` changes link colours, button shades, card shadows, card lift position, and image zoom (`scale(1.06)`).
- `:focus` adds a clear orange outline with offset on links and buttons for keyboard accessibility.
- `:active` adds a subtle press effect (`scale(0.97)`) when clicking buttons.

### 6.4 Structural Pseudo-Classes
- `:first-child` highlights the first restaurant card with a gold border and relative positioning.
- `:nth-child(odd)` adds an orange top border accent to odd-numbered restaurant cards.
- `:nth-child(1)` through `:nth-child(6)` apply staggered entrance animation delays (`0.1s` to `0.6s`).

### 6.5 Pseudo-Elements
- `::before` adds the decorative star (`✦ `) before the banner heading and the **FEATURED** badge on the first restaurant card.
- `::after` creates the centered orange underline bar below the section heading.
- `::first-letter` enlarges and colours the first letter of the section heading.

### 6.6 CSS Transitions & Transforms
Smooth `transition` effects combined with `transform` (`translateY` and `scale`) enhance buttons, links, cards, and zoomed food images.

### 6.7 Keyframe Animations
- `@keyframes fadeIn` smoothly slides and fades in the banner content.
- `@keyframes cardEntrance` animates each restaurant card upward into view sequentially.

### 6.8 Positioning, Gradients & Shadows
- `position: sticky`, `relative`, `absolute`, and `z-index` manage the header and overlaid badges (`FEATURED` and `% OFF`).
- `linear-gradient` creates a dark overlay over the banner photo, and `box-shadow` adds depth to the header and cards.

### 6.9 Smooth Scrolling
`scroll-behavior: smooth` on `html` enables smooth scrolling when clicking navigation anchor links.

### 6.10 Media Queries
Media queries adapt typography, spacing, navbar alignment, and card columns across four screen ranges:
- **Desktop (> 992px):** Three restaurant cards per row.
- **Tablet (≤ 992px):** Two restaurant cards per row.
- **Mobile (≤ 767px):** One restaurant card per row with centered, wrapped navigation.
- **Small Mobile (≤ 400px):** Compact font sizes and tighter navigation spacing.

---

## 7. Responsive Design

The website adjusts smoothly according to the screen size:

- On desktop screens, three restaurant cards appear side-by-side in a row.
- On tablet screens (`≤ 992px`), the layout shifts to two cards per row with adjusted banner font size and padding.
- On mobile screens (`≤ 767px`), cards stack vertically (one per row) and the header navigation wraps and centers neatly.
- On very small screens (`≤ 400px`), font sizes and navigation gaps scale down further to prevent overflow.

---

## 8. Advantages of the Website

- Clean, appetizing, and easy-to-browse interface.
- Lightweight pure HTML and CSS with zero framework overhead.
- Accessible keyboard focus outlines on interactive elements.
- Smooth animations, card hover lifts, and image zoom effects.
- Fully responsive down to small mobile screens (`≤ 400px`).
- Automatic visual highlighting for featured and odd-numbered cards using pure CSS.

---

## 9. Limitations

- The website is a front-end static project with no backend or JavaScript logic.
- The **Login** button does not perform authentication.
- The **Offers** navigation link (`#offers`) does not yet have a dedicated matching section on the page.
- No search bar, cuisine filter, cart, or ordering system is implemented.
- Restaurant ratings, offers, delivery times, and minimum order values are sample data.
- An internet connection is required to load the Unsplash images.

---

## 10. Future Scope

The website can be improved in the future by adding:

- A dedicated **Offers** section matching the `#offers` navigation link.
- Search bar and filters for cuisine, rating, delivery time, and offers.
- Individual restaurant menu pages with an Add to Cart feature.
- Working user registration, login, and order tracking.
- Online payment gateway integration.
- Backend server and database connectivity.
- Customer reviews and real-time restaurant ratings.

---

## 11. Conclusion

The Foodie Restaurant Listing website is a front-end web development project created using pure HTML5 and CSS3. It provides an organized, attractive, and responsive platform for discovering nearby restaurants and browsing offers.

Through this project, I learned how to structure semantic HTML using `<header>`, `<nav>`, `<section>`, `<article>`, and `<footer>`, and how to build interactive and visually rich layouts using Flexbox, pseudo-classes, pseudo-elements, transitions, transforms, keyframe animations, focus styles, and media queries.

Overall, this project strengthened my understanding of core HTML and CSS concepts and demonstrated how they work together to create a complete, responsive webpage without any external frameworks.
