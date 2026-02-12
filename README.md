# Material Bitch - Vue 3 Luxury Jewelry Website

This is a complete Vue 3 conversion of the Material Bitch luxury jewelry website, maintaining all the original HTML's design, functionality, and premium aesthetic.

## Features

- ✨ **Premium Design**: Luxurious dark theme with gold accents
- 📱 **Fully Responsive**: Mobile-first design with hamburger menu
- 🎨 **Smooth Animations**: Scroll effects, hover states, and transitions
- 🛒 **Shopping Cart**: Sidebar cart with smooth animations
- 💎 **Price Modal**: Detailed price breakdown for products
- 💬 **Concierge Chat**: Floating chat widget for customer service
- 📧 **Contact Forms**: Club membership and inquiry forms
- 🎯 **20 Product Cards**: Complete jewelry collection with hover effects

## Project Structure

```
src/
├── App.vue                    # Main app component
├── components/
│   ├── Preloader.vue         # Loading screen
│   ├── Overlay.vue           # Modal overlay
│   ├── Navigation.vue        # Header navigation
│   ├── Hero.vue              # Hero section
│   ├── Collections.vue       # Product grid
│   ├── ProductCard.vue       # Individual product card
│   ├── PriceModal.vue        # Price breakdown modal
│   ├── CartSidebar.vue       # Shopping cart
│   ├── Bespoke.vue           # Bespoke services
│   ├── Testimonials.vue      # Customer testimonials
│   ├── Manifesto.vue         # Founder's message
│   ├── Stories.vue           # Editorial section
│   ├── Club.vue              # Membership section
│   ├── ConciergeWidget.vue   # Chat widget
│   ├── Contact.vue           # Contact form
│   └── Footer.vue            # Footer
└── main.js                    # App entry point
```

## Required Images

Place these images in the `public/` folder:

- `hero.png` - Hero background image
- `ring.png` - Ring product images
- `earrings.png` - Earring product images
- `portrait.png` - Portrait/model images
- `bespoke.png` - Bespoke section image
- `exhibition.png` - Exhibition images

**Note**: You can use any high-quality jewelry/luxury images. The design will automatically apply filters and effects as specified in the original HTML.

## Installation

```bash
npm install
```

## Development

```bash
npm run dev
```

## Build for Production

```bash
npm run build
```

## Preview Production Build

```bash
npm run preview
```

## Technologies Used

- **Vue 3** - Composition API with `<script setup>`
- **Vite** - Fast build tool and dev server
- **Font Awesome 6.4.0** - Icons
- **Google Fonts**:
  - Cormorant Garamond (headings)
  - Outfit (body text)
  - Mrs Saint Delafield (signature)

## Key Features Implemented

### 1. Navigation
- Fixed header with scroll effects
- Mobile hamburger menu
- Shopping cart icon with badge
- Smooth scroll to sections

### 2. Collections
- 20 product cards with unique styling
- Hover effects with image zoom
- "Explore Price" functionality
- Badge system (Limited, New, Rare, etc.)

### 3. Price Modal
- Dynamic price breakdown
- 30% metal, 55% gems, 15% labor calculation
- Responsive design
- Click outside to close

### 4. Shopping Cart
- Slide-in sidebar
- Empty state message
- Checkout button
- Smooth animations

### 5. Concierge Widget
- Floating chat button with animation
- Message interface
- Online status indicator
- Mobile responsive

### 6. Forms
- Club membership signup
- Contact inquiry form
- Form validation ready
- Premium styling

## Customization

### Colors
Edit CSS variables in `App.vue`:
```css
:root {
  --primary: #d4af37;
  --primary-bright: #f1d279;
  --primary-dark: #8e6d13;
  --bg-dark: #070707;
  --bg-accent: #0f0f0f;
  --bg-card: #141414;
  --text-light: #ffffff;
  --text-muted: #888888;
}
```

### Products
Edit the products array in `Collections.vue` to add/modify products.

### Sections
Each section is a separate component - easy to reorder or remove in `App.vue`.

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance Optimizations

- Lazy loading images
- Preconnect to external resources
- Smooth scroll behavior
- Optimized animations with `cubic-bezier`
- Minimal re-renders with Vue 3 reactivity

## License

This is a conversion of the original Material Bitch HTML design.

---

**Built with ❤️ using Vue 3 and Vite**
