# Component Architecture

## Overview
This document explains how each component works and how they interact.

## Component Hierarchy

```
App.vue (Root)
├── Preloader.vue
├── Overlay.vue
├── PriceModal.vue
│   └── Uses: selectedProduct prop
├── CartSidebar.vue
├── Navigation.vue
│   └── Emits: open-cart, toggle-menu
├── Hero.vue
├── Collections.vue
│   └── ProductCard.vue (×20)
│       └── Emits: explore-price
├── Bespoke.vue
├── Testimonials.vue
├── Manifesto.vue
├── Stories.vue
├── Club.vue
├── ConciergeWidget.vue
├── Contact.vue
└── Footer.vue
```

## State Flow

### Global State (App.vue)
```javascript
const isLoading = ref(true)              // Preloader visibility
const overlayVisible = ref(false)        // Overlay for modals/sidebars
const priceModalVisible = ref(false)     // Price modal state
const cartVisible = ref(false)           // Cart sidebar state
const selectedProduct = ref(null)        // Currently selected product
```

### Event Flow

#### Opening Price Modal
```
ProductCard → emit('explore-price', product)
    ↓
Collections → emit('explore-price', product)
    ↓
App → openPriceModal(product)
    ↓
Sets: selectedProduct, priceModalVisible, overlayVisible
    ↓
PriceModal receives product prop and displays
```

#### Opening Cart
```
Navigation → emit('open-cart')
    ↓
App → openCart()
    ↓
Sets: cartVisible, overlayVisible
    ↓
CartSidebar slides in
```

#### Closing Overlays
```
Overlay → emit('click')
    ↓
App → closeOverlays()
    ↓
Resets all: cartVisible, priceModalVisible, overlayVisible
```

## Component Details

### 1. Preloader.vue
**Purpose**: Loading screen shown on initial page load

**Props**: None (controlled by v-if in App.vue)

**Features**:
- Animated logo with fade in/out
- Progress bar animation
- Fades out after 2.5 seconds

**Styling**:
- Fixed fullscreen overlay
- z-index: 10000
- Centered content

---

### 2. Overlay.vue
**Purpose**: Dark background for modals and sidebars

**Props**:
- `visible` (Boolean) - Controls visibility

**Emits**:
- `click` - When overlay is clicked

**Features**:
- Click-to-close functionality
- Smooth fade transition
- Blocks body scroll when visible

**Styling**:
- Fixed fullscreen
- z-index: 1500
- Semi-transparent black

---

### 3. Navigation.vue
**Purpose**: Fixed header with navigation and cart

**State**:
- `isScrolled` - Tracks scroll position
- `mobileMenuOpen` - Mobile menu state

**Emits**:
- `open-cart` - When cart icon clicked
- `toggle-menu` - When hamburger clicked

**Features**:
- Scroll-triggered glassmorphism
- Mobile hamburger menu
- Cart icon with badge
- Smooth scroll to sections

**Responsive**:
- Desktop: Horizontal nav links
- Mobile: Fullscreen menu overlay

---

### 4. Hero.vue
**Purpose**: Main hero section with CTA buttons

**Features**:
- Parallax background (fixed attachment)
- Centered content
- Two CTA buttons
- Gradient overlay

**Responsive**:
- Desktop: background-attachment: fixed
- Mobile: background-attachment: scroll (performance)

---

### 5. Collections.vue
**Purpose**: Product grid manager

**State**:
- `products` - Array of 20 product objects

**Emits**:
- `explore-price` - Passes product to App.vue

**Features**:
- Responsive grid (4→3→2→1 columns)
- Navigation arrows (decorative)
- Section header

**Product Structure**:
```javascript
{
  id: Number,
  title: String,
  price: String,
  image: String,
  badge: String (optional),
  specs: String,
  filter: String (optional),
  transform: String (optional),
  objectPosition: String (optional)
}
```

---

### 6. ProductCard.vue
**Purpose**: Individual product display

**Props**:
- `product` (Object) - Product data

**Emits**:
- `explore-price` - When button clicked

**Features**:
- Image with custom filters/transforms
- Hover overlay with specs
- Badge system
- Zoom effect on hover

**Dynamic Styling**:
- Applies filter, transform, objectPosition from props

---

### 7. PriceModal.vue
**Purpose**: Detailed price breakdown

**Props**:
- `visible` (Boolean)
- `product` (Object)

**Emits**:
- `close` - When close button clicked

**Features**:
- Dynamic price calculation:
  - Metal: 30% of total
  - Gems: 55% of total
  - Labor: 15% of total
- Product image display
- Specs display
- Close button

**Computed Properties**:
- `rawTotal` - Parses price string to number
- `metalPrice` - Calculates metal cost
- `gemPrice` - Calculates gem cost
- `laborPrice` - Calculates labor cost

---

### 8. CartSidebar.vue
**Purpose**: Shopping cart interface

**Props**:
- `visible` (Boolean)

**Emits**:
- `close` - When close icon clicked

**Features**:
- Slide-in from right
- Empty state message
- Subtotal display
- Checkout button

**Future Enhancement**:
- Add cart items array
- Add/remove functionality
- Quantity controls

---

### 9. Bespoke.vue
**Purpose**: Bespoke services section

**Features**:
- Two-column layout
- Artisan badge
- Feature list with icons
- Background image

**Responsive**:
- Desktop: Side-by-side
- Mobile: Stacked

---

### 10. Testimonials.vue
**Purpose**: Customer testimonial display

**Features**:
- Large quote icon
- Italic quote text
- Author attribution

**Future Enhancement**:
- Testimonial slider
- Multiple testimonials

---

### 11. Manifesto.vue
**Purpose**: Founder's message

**Features**:
- Centered layout
- Cursive signature font
- Italic quote style

---

### 12. Stories.vue
**Purpose**: Editorial/archive section

**State**:
- `stories` - Array of 3 story objects

**Features**:
- 3-column grid
- Image overlay
- Hover effects
- Category labels

**Story Structure**:
```javascript
{
  id: Number,
  category: String,
  title: String,
  image: String
}
```

---

### 13. Club.vue
**Purpose**: Membership signup

**State**:
- `email` - Form input

**Features**:
- Benefits list
- Email input
- Submit handler
- Two-column layout

**Methods**:
- `handleSubmit()` - Form submission

---

### 14. ConciergeWidget.vue
**Purpose**: Chat interface

**State**:
- `isOpen` - Widget visibility
- `currentMessage` - Input value
- `messages` - Chat history

**Features**:
- Floating button with animation
- Chat interface
- Online status
- Message sending

**Methods**:
- `toggleWidget()` - Show/hide widget
- `sendMessage()` - Add message to chat

---

### 15. Contact.vue
**Purpose**: Contact inquiry form

**State**:
- `form` - Object with all form fields

**Features**:
- Two-column layout
- Contact information
- Multi-field form
- Dropdown select

**Form Fields**:
- name, email, interest, nature, message

**Methods**:
- `handleSubmit()` - Form submission

---

### 16. Footer.vue
**Purpose**: Site footer

**Features**:
- 4-column grid
- Social media links
- Multiple link sections
- Payment icons
- Copyright notice

**Responsive**:
- Desktop: 4 columns
- Mobile: 1 column, centered

---

## Styling Strategy

### Global Styles (App.vue)
- CSS variables
- Font imports
- Base resets
- Scrollbar styling
- Typography defaults

### Component Styles
- Scoped to each component
- Use CSS variables
- Responsive breakpoints
- Hover/focus states

### Responsive Breakpoints
```css
@media (max-width: 1200px) { /* Tablet */ }
@media (max-width: 1024px) { /* Small tablet */ }
@media (max-width: 768px)  { /* Mobile */ }
@media (max-width: 480px)  { /* Small mobile */ }
```

## Best Practices Used

1. **Component Composition**: Small, focused components
2. **Props Down, Events Up**: Unidirectional data flow
3. **Scoped Styles**: No style conflicts
4. **Semantic HTML**: Accessibility and SEO
5. **Responsive Design**: Mobile-first approach
6. **Performance**: Lazy loading, optimized animations
7. **Maintainability**: Clear naming, documentation

## Future Enhancements

1. **State Management**: Add Pinia for complex state
2. **Routing**: Add Vue Router for multi-page
3. **API Integration**: Connect to backend
4. **Cart Functionality**: Full shopping cart
5. **Authentication**: User accounts
6. **Payment**: Checkout integration
7. **CMS**: Admin panel for products
8. **Analytics**: Track user behavior
9. **Testing**: Unit and E2E tests
10. **i18n**: Multi-language support
