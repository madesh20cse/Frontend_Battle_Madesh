# Configuration Reference

Complete guide to all configuration files in the project.

## 📋 Configuration Files

### package.json
Main project manifest with dependencies and scripts.

```json
{
  "name": "ai-data-automation-platform",
  "version": "1.0.0",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  }
}
```

**Key Scripts:**
- `dev` - Start development server
- `build` - Build for production
- `preview` - Preview production build

### vite.config.js
Vite build configuration.

```javascript
export default defineConfig({
  plugins: [react()],
  server: {
    port: 3000,
    open: true,  // Auto-open browser
  },
  build: {
    outDir: 'dist',
    minify: 'terser',  // Minification
    sourcemap: false,  // No source maps in production
  },
})
```

**Customization:**
- Change port: `port: 3001`
- Disable auto-open: `open: false`
- Enable source maps: `sourcemap: true`

### tailwind.config.js
Tailwind CSS theme configuration.

```javascript
export default {
  content: ["./index.html", "./src/**/*.{js,jsx}"],
  theme: {
    extend: {
      colors: { /* ... */ },
      fontFamily: { /* ... */ },
      fontSize: { /* ... */ },
      animation: { /* ... */ },
    },
  },
  plugins: [],
}
```

**Key Customizations:**
- Add colors: `colors.newColor: '#...'`
- Add fonts: `fontFamily.newFont: ['...'']`
- Add animations: `animation.newAnimation: 'animation-name ...ms ...'`

### postcss.config.js
PostCSS configuration for CSS processing.

```javascript
export default {
  plugins: {
    tailwindcss: {},
    autoprefixer: {},
  },
}
```

**Plugins:**
- `tailwindcss` - Processes Tailwind utilities
- `autoprefixer` - Adds vendor prefixes for browser compatibility

### index.html
Main HTML entry point.

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <!-- Meta tags, fonts, icons -->
    <title>...</title>
    <meta name="description" content="..." />
    <!-- Open Graph, Twitter cards -->
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
```

**Key Elements:**
- Meta tags for SEO
- Open Graph tags
- Twitter card tags
- `id="root"` where React mounts
- Module script reference

## 📝 Source Configuration

### src/constants/index.js
Central configuration repository.

```javascript
// Navigation
export const NAV_LINKS = [...]

// Pricing (most important)
export const PRICING_CONFIG = {
  currencies: { USD, EUR, INR },
  plans: [starter, professional, enterprise],
  billing: { monthly, annual }
}

// Features
export const FEATURES = [...]

// Testimonials
export const TESTIMONIALS = [...]

// FAQ
export const FAQ_ITEMS = [...]

// Company logos
export const TRUSTED_COMPANIES = [...]

// Footer
export const FOOTER_SECTIONS = [...]
export const SOCIAL_LINKS = [...]

// Colors & timing
export const COLORS = { ... }
export const ANIMATION_TIMINGS = { ... }
```

### src/styles/index.css
Global styles and utilities.

```css
/* Imports */
@import 'tailwindcss/base';
@import 'tailwindcss/components';
@import 'tailwindcss/utilities';

/* Custom utilities */
.glass { ... }
.gradient-text { ... }
.transition-smooth { ... }

/* Custom animations */
@keyframes fadeIn { ... }
@keyframes slideInUp { ... }
```

## 🎨 Tailwind Theme Customization

### Colors
```javascript
colors: {
  primary: {      // Main brand color
    50: '#f9fafb',
    500: '#6366f1',
    900: '#1e1b4b',
  },
  secondary: { ... },  // Accent color
  accent: { ... },     // Highlights
  dark: { ... },       // Dark backgrounds
}
```

### Typography
```javascript
fontFamily: {
  sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
},
fontSize: {
  xs: ['12px', { lineHeight: '16px' }],
  sm: ['14px', { lineHeight: '20px' }],
  // ... more sizes
  '5xl': ['48px', { lineHeight: '56px' }],
}
```

### Spacing
Tailwind uses 4px base unit:
- `p-1` = 4px padding
- `p-2` = 8px padding
- `p-4` = 16px padding
- `p-8` = 32px padding

### Animations
```javascript
animation: {
  fadeIn: 'fadeIn 0.5s ease-out',
  slideInUp: 'slideInUp 0.5s ease-out',
  // ... more animations
},
keyframes: {
  fadeIn: {
    '0%': { opacity: '0' },
    '100%': { opacity: '1' },
  },
  // ... more keyframes
}
```

## 🔧 Build Configuration

### Development Mode
```bash
npm run dev
# Output:
# Local:   http://localhost:3000/
# Network: ...
# Instant hot reload on file changes
```

### Production Build
```bash
npm run build
# Output:
# dist/index.html (2.73 kB)
# dist/assets/index-*.css (21.84 kB / 4.80 kB gzipped)
# dist/assets/index-*.js (178.85 kB / 54.93 kB gzipped)
```

### Build Optimization
- ✅ Tree-shaking (removes unused code)
- ✅ Code splitting (automatic)
- ✅ Minification (Terser)
- ✅ CSS minification (built-in)
- ✅ Image optimization (configure as needed)

## 🌐 Environment Variables

### .env.example
```env
VITE_API_BASE_URL=https://api.example.com
VITE_GA_ID=
VITE_ENABLE_BETA_FEATURES=false
VITE_APP_NAME=AutoFlow
VITE_APP_VERSION=1.0.0
```

### Using in Code
```javascript
// Access with VITE_ prefix
const apiUrl = import.meta.env.VITE_API_BASE_URL

// In templates
<div data-version={import.meta.env.VITE_APP_VERSION}></div>
```

## 📱 Responsive Breakpoints

Tailwind default breakpoints:
```javascript
sm: '640px',   // Tablet
md: '768px',   // Tablet+
lg: '1024px',  // Laptop
xl: '1280px',  // Desktop
'2xl': '1536px'  // Large desktop
```

Usage:
```jsx
// Default: mobile
// sm: tablet
// md: tablet+
// lg: laptop
// xl: desktop
<div className="text-sm md:text-base lg:text-lg">
  Responsive text
</div>
```

## 🎯 Performance Configuration

### Vite Optimization
```javascript
// vite.config.js
export default defineConfig({
  build: {
    // Code splitting threshold (bytes)
    chunkSizeWarningLimit: 1000,
    
    // Minification
    minify: 'terser',
    
    // Source maps
    sourcemap: false,  // false for production
    
    // Target
    target: 'esnext',  // Modern browsers only
  },
})
```

### React Optimization
```javascript
// Memoization
React.memo(Component)

// Calculation memoization
useMemo(() => expensiveCalculation(), [dependencies])

// Function memoization
useCallback(() => functionLogic(), [dependencies])
```

### CSS Optimization
```css
/* GPU acceleration */
.accelerate {
  transform: translateZ(0);
  will-change: transform;
}

/* Reduce motion */
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

## 🔐 Security Configuration

### Security Headers (Nginx)
```nginx
add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-Content-Type-Options "nosniff" always;
add_header X-XSS-Protection "1; mode=block" always;
add_header Content-Security-Policy "default-src 'self'" always;
```

### HTTPS Enforcement
```nginx
# Force HTTPS
server {
  listen 80;
  return 301 https://$server_name$request_uri;
}
```

### CORS Configuration
```javascript
// If needed in API calls
headers: {
  'Access-Control-Allow-Origin': 'https://yourdomain.com',
}
```

## 🚀 Deployment Configuration

### Vercel (vercel.json)
```json
{
  "buildCommand": "npm run build",
  "outputDirectory": "dist",
  "env": {
    "VITE_API_BASE_URL": "@api_base_url"
  }
}
```

### Netlify (netlify.toml)
```toml
[build]
command = "npm run build"
publish = "dist"

[[redirects]]
from = "/*"
to = "/index.html"
status = 200
```

### GitHub Pages
```javascript
// vite.config.js
export default defineConfig({
  base: '/repository-name/',  // Match your repo name
})
```

## 📊 Monitoring Configuration

### Sentry (Error Tracking)
```javascript
// src/main.jsx
import * as Sentry from "@sentry/react";

Sentry.init({
  dsn: "your-sentry-dsn",
  environment: import.meta.env.MODE,
});
```

### Google Analytics
```javascript
// Add to index.html
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_ID');
</script>
```

## 🔍 Debug Configuration

### Development Tips
```bash
# Check dependencies
npm list

# Audit vulnerabilities
npm audit

# Update dependencies
npm update

# Clear cache
npm cache clean --force
```

### Browser DevTools
1. React DevTools - Inspect components
2. Redux DevTools - State management
3. Network tab - Check bundle size
4. Performance tab - Profile code
5. Lighthouse - Performance audit

## 📚 Additional Resources

### Documentation
- [Vite Config](https://vitejs.dev/config/)
- [Tailwind Config](https://tailwindcss.com/docs/configuration)
- [React Docs](https://react.dev)

### Tools
- [Tailwind Play](https://play.tailwindcss.com/) - Try Tailwind
- [Vite Playground](https://vitejs.dev/guide/) - Learn Vite
- [React DevTools](https://react-devtools.io/) - Debug React

---

For complete information, see:
- [README.md](./README.md)
- [COMPONENTS.md](./COMPONENTS.md)
- [DEPLOYMENT.md](./DEPLOYMENT.md)
