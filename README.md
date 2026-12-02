# Foodie — Responsive Food Delivery Web Interface

**Course:** Web Dev I — Lab Assignment 5 (Capstone Project)  
**Theme:** Food Delivery App  

## Project Overview
Foodie is a fully responsive, static web interface built purely with semantic **HTML5** and **CSS3** (Flexbox & CSS Grid). It replicates a modern food discovery and delivery platform without relying on external frameworks or JavaScript.

## Features & Sections Implemented
1. **Header & Navigation:** Sticky header with brand logo, internal navigation links, Login/Sign Up buttons, and an accessible `Skip to main content` link.
2. **Hero Banner & Search Bar:** Split hero section with keyframe entrance animation (`fadeUp`), call-to-action button, and a location/category search bar.
3. **Browse by Category:** 6-column responsive CSS Grid displaying popular cuisines with hover elevation.
4. **Featured Restaurants:** 4-column card grid featuring restaurant imagery, delivery times, ratings, and pricing for two.
5. **Promo Offers:** Highlighted discount banners using semantic `<aside>` cards.
6. **Customer Testimonials:** User review cards with star ratings and avatars.
7. **Inquiry Form:** Accessible contact/partner form with associated `<label>` tags, placeholders, and `required` validation attributes.
8. **Footer:** Multi-column layout with quick links, inline SVG social icons, and copyright notice.

## Responsive Breakpoints & Layout Techniques
- **CSS Variables (`:root`):** Centralized colour palette, typography, border radii, shadows, and transition timings.
- **Flexbox:** Used for header alignment, search bar controls, card headers, and footer layout.
- **CSS Grid:** Used for the hero layout, category cards, restaurant listings, offers, testimonials, and contact section.
- **Breakpoints:**
  - **Desktop (`>= 1024px`):** Multi-column grids (6-col categories, 4-col restaurants, 3-col offers/testimonials).
  - **Tablet (`<= 1023px`):** Adjusts to 3-column categories and 2-column restaurant/offer grids.
  - **Mobile (`<= 768px` & `<= 480px`):** Stacks header items vertically and collapses card layouts into single-column views.

## How to Run Locally
1. Clone or download this repository (`capstone-Sahil-lab5`).
2. Open the project folder in VS Code.
3. Double-click `index.html` to open it in any web browser, or run it via the **Live Server** extension.