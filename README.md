# Mino Mine — Elite Precious Metal Sourcing Landing Page

## 🎯 Objective

To design and develop a **professional, modern, single-page landing website** for **Mino Mine**, a fictional premium mining and precious metals company. The goal was to create a visually striking, dark-themed page that communicates corporate authority, luxury, and trust — suitable for a high-end B2B brand in the mining industry.

---

## 🛠️ Tools & Technologies Used

| Tool / Technology  | Purpose                                                 |
| ------------------ | ------------------------------------------------------- |
| **HTML5**          | Semantic page structure and content markup              |
| **CSS3**           | Styling, layout, animations, and responsive design      |
| **Google Fonts**   | Typography — *Outfit* (weights 300, 400, 600, 800)      |
| **CSS Variables**  | Centralized design tokens (colors, backgrounds, borders)|
| **Glassmorphism**  | Frosted-glass card effects using `backdrop-filter`       |
| **CSS Animations** | Slide-up entrance animations with staggered delays      |
| **CSS 3D Transforms** | Interactive 3D card tilt effects on hover            |

---

## 📋 Steps Performed

1. **Planning & Structure**  
   Defined the page sections: Navbar, Hero, About/Features, Statistics, Call-to-Action, and Footer. Established a luxury gold-and-black color palette.

2. **HTML Markup**  
   Built semantic HTML with a fixed navbar, a full-viewport hero section, a three-column feature grid using glassmorphic cards, a statistics banner, a CTA section, and a branded footer.

3. **Design System (CSS)**  
   Created CSS custom properties (`:root` variables) for colors, backgrounds, and borders. Applied the *Outfit* font family throughout and implemented a consistent design language with uppercase lettering, generous spacing, and sharp, corporate aesthetics.

4. **Visual Effects & Interactivity**  
   - **Gradient text** on the hero heading with a gold-to-light-gold gradient.  
   - **Glassmorphic cards** with translucent backgrounds, subtle gold borders, and blur effects.  
   - **3D hover transforms** — cards rotate and elevate on hover; inner elements (icon, title, text) shift in Z-space for a parallax depth effect.  
   - **Slide-up entrance animations** with staggered delays for the hero content.  
   - **Hover glow effects** on buttons and navigation CTAs.

5. **Hero Background**  
   Generated a custom dark, cinematic mining-themed background image (`hero-bg.png`) with a fixed parallax attachment and a dark gradient overlay for text legibility.

6. **Responsive Design**  
   Added media queries for tablet (≤ 900px) and mobile (≤ 600px) breakpoints — hiding the nav links, scaling down typography, stacking buttons vertically, and adjusting the footer layout.

---

## ✅ Outcome

A **fully responsive, static landing page** featuring:

- 🏔️ A cinematic full-screen hero section with animated text and dual CTAs  
- 💎 Three glassmorphic feature cards with immersive 3D hover interactions  
- 📊 A statistics banner showcasing key metrics (99.9% purity, 50+ partners, $4B+ value)  
- 📩 A prominent call-to-action section for corporate partnership inquiries  
- 🎨 A premium dark theme with a metallic gold accent palette  
- 📱 Fully responsive across desktop, tablet, and mobile devices  

The final product delivers a polished, high-end visual identity that positions Mino Mine as a trustworthy, elite-tier mining enterprise.

---

## 📂 Project Structure

```
mino-mine/
├── index.html      # Main HTML page
├── style.css       # Complete stylesheet
├── hero-bg.png     # Hero section background image
└── README.md       # Project documentation
```

---

## 🚀 How to Run

Simply open `index.html` in any modern web browser — no build tools or server required.
