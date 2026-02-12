# Quick Reference Guide

## 🚀 Getting Started

### Start Development Server
```bash
npm run dev
```
Visit: http://localhost:5173/

### Build for Production
```bash
npm run build
```

### Preview Production Build
```bash
npm run preview
```

## 📁 File Structure

```
material-bitch/
├── public/                    # Static assets
│   ├── hero.png              # Add your images here
│   ├── ring.png
│   ├── earrings.png
│   ├── portrait.png
│   ├── bespoke.png
│   └── exhibition.png
├── src/
│   ├── components/           # All Vue components
│   ├── App.vue              # Main app
│   └── main.js              # Entry point
├── index.html               # HTML template
└── package.json             # Dependencies
```

## 🎨 Customization Quick Tips

### Change Colors
Edit `App.vue`:
```css
:root {
  --primary: #d4af37;        /* Gold accent */
  --bg-dark: #070707;        /* Background */
  --text-light: #ffffff;     /* Text color */
}
```

### Add/Edit Products
Edit `Collections.vue`:
```javascript
const products = ref([
  {
    id: 21,
    title: 'New Product',
    price: '$10,000',
    image: '/new-product.png',
    specs: 'Product specs here'
  }
])
```

### Change Fonts
Edit `App.vue` import:
```css
@import url('https://fonts.googleapis.com/css2?family=YourFont&display=swap');
```

### Modify Sections
Edit `App.vue` template - add/remove/reorder components:
```vue
<Hero />
<Collections />
<!-- Add your section here -->
<Bespoke />
```

## 🔧 Common Tasks

### Add a New Section
1. Create `src/components/YourSection.vue`
2. Import in `App.vue`: `import YourSection from './components/YourSection.vue'`
3. Add to template: `<YourSection />`

### Change Navigation Links
Edit `Navigation.vue`:
```vue
<li><a href="#your-section">Your Link</a></li>
```

### Update Footer Links
Edit `Footer.vue`:
```vue
<li><a href="#">Your Link</a></li>
```

### Modify Contact Form
Edit `Contact.vue` - add fields to `form` ref and template

### Change Hero Background
Replace `/public/hero.png` with your image

## 📱 Responsive Breakpoints

```css
/* Desktop */
@media (min-width: 1200px) { }

/* Tablet */
@media (max-width: 1200px) { }

/* Mobile */
@media (max-width: 768px) { }

/* Small Mobile */
@media (max-width: 480px) { }
```

## 🎯 Key Components

| Component | Purpose | Props | Emits |
|-----------|---------|-------|-------|
| Navigation | Header menu | - | open-cart |
| Collections | Product grid | - | explore-price |
| ProductCard | Single product | product | explore-price |
| PriceModal | Price details | visible, product | close |
| CartSidebar | Shopping cart | visible | close |
| ConciergeWidget | Chat | - | - |

## 🐛 Troubleshooting

### Images Not Showing
- Check images are in `/public/` folder
- Check filenames match exactly (case-sensitive)
- Refresh browser with Ctrl+F5

### Styles Not Applying
- Check scoped styles in component
- Verify CSS variable names
- Clear browser cache

### Component Not Rendering
- Check import statement
- Verify component is in template
- Check browser console for errors

### Build Errors
```bash
# Clear node_modules and reinstall
rm -rf node_modules package-lock.json
npm install
```

## 📝 Environment Variables

Create `.env` file:
```
VITE_API_URL=https://your-api.com
VITE_STRIPE_KEY=your_stripe_key
```

Access in code:
```javascript
const apiUrl = import.meta.env.VITE_API_URL
```

## 🚢 Deployment

### Netlify
```bash
npm run build
# Drag dist/ folder to Netlify
```

### Vercel
```bash
npm run build
vercel --prod
```

### GitHub Pages
```bash
npm run build
# Push dist/ to gh-pages branch
```

## 🔍 Debugging

### Vue DevTools
Visit: http://localhost:5173/__devtools__

### Console Logs
Add to components:
```javascript
console.log('Debug:', yourVariable)
```

### Check Vite Output
Terminal shows:
- Compilation errors
- Hot reload status
- Network URLs

## 📚 Resources

- [Vue 3 Docs](https://vuejs.org/)
- [Vite Docs](https://vitejs.dev/)
- [Font Awesome](https://fontawesome.com/)
- [Google Fonts](https://fonts.google.com/)

## ⚡ Performance Tips

1. **Images**: Use WebP format, compress images
2. **Lazy Load**: Add `loading="lazy"` to images
3. **Code Split**: Use dynamic imports for large components
4. **Minify**: Production build auto-minifies
5. **CDN**: Host static assets on CDN

## 🎨 Design Tokens

```javascript
// Colors
Primary Gold: #d4af37
Dark Background: #070707
Accent Background: #0f0f0f
Card Background: #141414
Muted Text: #888888

// Spacing
Container Max: 1500px
Container Padding: 60px (desktop), 20px (mobile)
Section Padding: 160px (desktop), 100px (mobile)

// Typography
Headings: Cormorant Garamond
Body: Outfit
Signature: Mrs Saint Delafield
```

## 🔐 Security Notes

- Sanitize user inputs
- Use HTTPS in production
- Validate forms server-side
- Don't expose API keys in frontend
- Use environment variables

## 📊 Analytics Setup

Add to `index.html`:
```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_ID"></script>
```

## 🎯 SEO Checklist

- [x] Meta tags in index.html
- [x] Semantic HTML
- [x] Alt text on images
- [x] Proper heading hierarchy
- [x] Mobile responsive
- [ ] Sitemap.xml (add for production)
- [ ] Robots.txt (add for production)

## 💡 Tips

1. **Hot Reload**: Save files to see instant changes
2. **Component Inspector**: Right-click → Inspect in Vue DevTools
3. **CSS Variables**: Use for consistent theming
4. **Emits**: Always define emits in components
5. **Props Validation**: Add type checking for props

## 🆘 Need Help?

1. Check browser console for errors
2. Review component documentation
3. Check Vue 3 docs
4. Verify all imports are correct
5. Ensure all dependencies installed

---

**Happy Coding! 🚀**
