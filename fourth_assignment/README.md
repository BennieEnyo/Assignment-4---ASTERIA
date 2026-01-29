# 🏨 Asteria Hotel - Luxury Hotel Website

A **modern, elegant, and fully responsive** hotel website built with **pure HTML5 and CSS3** — no JavaScript frameworks, no external UI libraries. This project showcases advanced CSS techniques including Flexbox, Grid, smooth transitions, and a premium luxury aesthetic.

---

## ✨ Features

### 🎨 Design & UI
- **Luxury Hotel Aesthetic**: Cream, charcoal, and gold color palette for an elegant, sophisticated look
- **Modern CSS Techniques**: Flexbox and Grid for responsive, flexible layouts
- **Smooth Animations**: CSS transitions, hover effects, and subtle animations throughout
- **Fully Responsive**: Optimized for desktop (1920px+), tablet (768-1024px), and mobile (320-767px)
- **Premium Typography**: Google Fonts — Playfair Display (headings) and Inter (body text)
- **Consistent Design System**: CSS variables for colors, spacing, shadows, and transitions

### 📐 Website Structure

The website includes **9 comprehensive sections**:

1. **Header / Navigation Bar**
   - Sticky navigation with glassmorphism effect
   - Logo and navigation links with hover underline animations
   - Premium "Book Your Stay" CTA button
   - Mobile-responsive hamburger menu

2. **Hero Section**
   - Full-width gradient background with subtle pattern overlay
   - Large, compelling headline with luxury typography
   - Dual CTA buttons (primary and outline styles)
   - Featured room card with pricing badge
   - Decorative SVG wave divider

3. **About the Hotel**
   - Two-column grid layout (text + image placeholder)
   - Compelling description emphasizing luxury and service
   - Three feature highlights (150+ Rooms, 24/7 Service, 5★ Rating)
   - Hover effects on feature cards

4. **Rooms & Suites**
   - Responsive 3-column grid (2 columns on tablet, 1 on mobile)
   - Three room types: Deluxe Room, Executive Suite, Panorama Suite
   - Room cards with:
     - Image placeholders with shimmer animation
     - Room specifications (bed type, view, square meters)
     - Detailed descriptions
     - Pricing with gold accent
     - "View Details" CTA buttons
   - Card hover effect with elevation and zoom

5. **World-Class Amenities**
   - 6 amenity cards in responsive grid
   - Emoji icons with grayscale-to-color hover effect
   - Amenities include:
     - Indoor Pool & Spa
     - Fine Dining Restaurant
     - Wellness & Spa
     - Fitness Center
     - Free High-Speed Wi-Fi
     - Valet & Airport Shuttle
   - Hover effect with border accent and lift

6. **Gallery**
   - Responsive image grid (3 columns → 2 → 1)
   - 6 placeholder images with shimmer effect
   - Smooth zoom hover effect
   - Gradient overlay on hover

7. **Guest Testimonials**
   - Three 5-star guest reviews
   - Testimonial cards with:
     - Star ratings in gold
     - Italic quotes with decorative quotation mark
     - Guest names and locations
   - Hover elevation effect

8. **Contact & Booking Section**
   - Two-column layout:
     - **Left**: Contact information (address, phone, email, hours)
     - **Right**: Booking form
   - Booking form includes:
     - Name and email inputs
     - Check-in/check-out date pickers
     - Room type dropdown
     - Number of guests selector
     - Special requests textarea
     - Submit and reset buttons
   - Form inputs with focus states and gold accent borders

9. **Footer**
   - Dark charcoal background with gold top border
   - Three-column layout:
     - Brand name and tagline
     - Quick links (Home, About, Rooms, Amenities)
     - Social media links (Facebook, Instagram, Twitter, LinkedIn)
     - Legal links (Privacy Policy, Terms of Service)
   - Hover underline effect on links
   - Copyright notice with dynamic year

---

## 🛠️ Technical Implementation

### CSS Techniques Used

#### **Layout**
- CSS Grid for complex multi-column layouts
- Flexbox for navigation, buttons, and inline elements
- CSS custom properties (variables) for design tokens
- Container queries for responsive design

#### **Visual Effects**
- **Glassmorphism**: Backdrop-filter blur on header
- **Gradient Backgrounds**: Linear gradients for hero and buttons
- **Box Shadows**: Multi-layered shadows for depth (sm, md, lg, xl)
- **Border Radius**: Consistent rounded corners
- **Transform**: translateY for hover lift effects, scale for zoom
- **Transitions**: Smooth 0.2s-0.5s ease transitions

#### **Animations**
- **Shimmer Effect**: Keyframe animation on image placeholders
- **Hover Underline**: Width transition on nav links
- **Card Elevation**: Transform and shadow changes on hover
- **Image Zoom**: Scale transform on gallery items
- **Icon Animation**: Scale and filter changes on amenity icons

#### **Responsive Design**
- **Desktop**: 1200px max-width container
- **Tablet**: 768-1024px (2-column grids, adjusted spacing)
- **Mobile**: <768px (single column, stacked layouts, hamburger menu)
- **Small Mobile**: <480px (optimized typography and button sizes)

### Accessibility Features
- Semantic HTML5 elements (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`)
- ARIA labels on buttons and form inputs
- Role attributes for navigation
- Alt text on image placeholders
- Focus states on interactive elements
- Keyboard-accessible navigation

### Performance Optimizations
- No external dependencies (except Google Fonts)
- CSS-only animations (no JavaScript overhead)
- Optimized selectors and minimal specificity
- Print stylesheet included

---

## 📁 File Structure

```
fourth assignment/
├── index.html          # Main HTML structure (379 lines)
├── styles.css          # Complete CSS styling (540+ lines)
└── README.md           # Project documentation (this file)
```

---

## 🚀 How to Use

1. **Open the website**:
   ```bash
   # Mac/Linux
   open index.html
   
   # Windows
   start index.html
   ```
   Or simply drag `index.html` into any modern web browser

2. **Customize the design**:
   - Edit CSS variables in `:root` (lines 7-35 in `styles.css`)
   - Change colors, fonts, spacing, shadows, etc.

3. **Add real images**:
   - Replace `.placeholder` divs with actual `<img>` tags
   - Update `background-image` properties in CSS

4. **Connect the form**:
   - Update the `action` attribute in the booking form
   - Add server-side processing or connect to a booking API

---

## 🎨 Color Palette

| Color | Hex Code | Usage |
|-------|----------|-------|
| Cream | `#faf8f5` | Main background |
| White | `#ffffff` | Cards, overlays |
| Charcoal | `#2c2c2c` | Primary text, footer |
| Gold | `#d4af37` | Accent, CTAs, highlights |
| Gray 500 | `#6b7280` | Secondary text |

---

## 🔤 Typography

- **Headings**: Playfair Display (Serif) — Elegant, classic
- **Body Text**: Inter (Sans-serif) — Modern, readable
- **Font Weights**: 300 (light), 400 (regular), 600 (semi-bold), 700 (bold)

---

## 📱 Responsive Breakpoints

| Device | Breakpoint | Layout Changes |
|--------|------------|----------------|
| Desktop | 1025px+ | Full 3-column grids, large hero |
| Tablet | 768-1024px | 2-column grids, adjusted spacing |
| Mobile | 481-767px | Single column, hamburger menu |
| Small Mobile | ≤480px | Optimized buttons and typography |

---

## 🌟 Highlights

### Pure CSS, No JavaScript
- The only JavaScript is a 5-line snippet for:
  1. Dynamic copyright year
  2. Mobile menu toggle

### Modern Best Practices
- ✅ Semantic HTML5
- ✅ CSS Grid & Flexbox
- ✅ CSS Custom Properties
- ✅ Mobile-first approach
- ✅ Accessibility-friendly
- ✅ Well-commented code

### Production-Ready
- Clean, organized codebase
- Consistent naming conventions
- Scalable design system
- SEO-optimized HTML
- Print-friendly styles

---

## 📝 Code Comments

Both `index.html` and `styles.css` include:
- Section headers explaining each major component
- Inline comments for complex CSS properties
- Clear organization and grouping

---

## 🔮 Future Enhancements

While this is a pure HTML/CSS project, potential upgrades could include:

- **Real Images**: Replace placeholders with professional hotel photography
- **Backend Integration**: Connect booking form to a reservation system
- **Additional Pages**: Room details, about us, blog
- **Dark Mode**: CSS-only theme switcher with `prefers-color-scheme`
- **Animations Library**: More advanced CSS animations
- **Multilingual Support**: HTML lang attributes and content translation

---

## 📄 License

This is an educational project. Feel free to use, modify, and learn from it.

---

## 👨‍💻 Author

Created as a demonstration of advanced HTML5 and CSS3 techniques for building modern, luxury hotel websites without frameworks or JavaScript.

---

## 🙏 Credits

- **Fonts**: Google Fonts (Playfair Display, Inter)
- **Icons**: Unicode emoji characters
- **Design Inspiration**: Modern luxury hotel websites

---

**Built with ❤️ using pure HTML5 and CSS3**
