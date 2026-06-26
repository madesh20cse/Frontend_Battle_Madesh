# Component API & Usage Guide

## Overview
This document describes all available components, their props, and usage patterns.

## Components

### Navbar

The sticky navigation bar with mobile menu support and scroll-triggered blur effect.

```jsx
import Navbar from './components/Navbar'

function App() {
  return <Navbar />
}
```

**Features:**
- Sticky positioning
- Transparent initially, blur on scroll
- Mobile hamburger menu
- Smooth transitions
- Keyboard support (Escape to close menu)

**Customization:**
Edit `src/constants/index.js` to modify navigation links:
```javascript
export const NAV_LINKS = [
  { id: 1, label: 'Features', href: '#features' },
  // Add more links...
]
```

---

### Hero

Large hero section with animated background, gradient text, and floating cards.

```jsx
import Hero from './components/Hero'

function App() {
  return <Hero />
}
```

**Features:**
- Animated SVG background grid
- Gradient text animation
- Floating glassmorphism cards
- Parallax effect on scroll
- Responsive layout
- Intersection observer for animations

**Customization:**
Modify text in the component or create a config:
```javascript
// You can pass props if needed
<Hero 
  headline="Your Custom Headline"
  subheading="Your custom subheading"
/>
```

---

### TrustedCompanies

Infinite scrolling marquee of trusted companies with CSS animations.

```jsx
import TrustedCompanies from './components/TrustedCompanies'

function App() {
  return <TrustedCompanies />
}
```

**Features:**
- Pure CSS marquee animation
- Gradient overlays
- Infinite loop
- Hover effects
- Statistics section

**Customization:**
Edit `src/constants/index.js`:
```javascript
export const TRUSTED_COMPANIES = [
  { id: 1, name: 'Company Name', icon: '🏢' },
  // Add more companies...
]
```

---

### Features

Responsive Bento Grid (desktop) → Accordion (mobile) with state persistence.

```jsx
import Features from './components/Features'

function App() {
  return <Features />
}
```

**Features:**
- Automatic layout switching
- State persistence with localStorage
- Keyboard accessible accordion
- Smooth animations
- Hover effects on desktop

**Props:**
None (uses built-in constants)

**Key Features:**
- **State Persistence**: When user opens Feature #3 and resizes browser, Feature #3 remains open
- **Responsive**: Automatically switches between grid and accordion
- **Accessible**: ARIA labels, keyboard navigation

**Customization:**
Edit `src/constants/index.js`:
```javascript
export const FEATURES = [
  {
    id: 1,
    icon: '⚡',
    title: 'Feature Title',
    description: 'Short description',
    fullDescription: 'Detailed description shown when expanded'
  },
  // Add more features...
]
```

---

### Pricing

Dynamic pricing system with currency and billing toggles.

```jsx
import Pricing from './components/Pricing'

function App() {
  return <Pricing />
}
```

**Features:**
- Currency switcher (USD, EUR, INR)
- Billing toggle (monthly/annual)
- 20% annual discount
- Memoized price calculations
- Popular plan highlighted

**Performance Optimizations:**
- `PriceCard` component is memoized
- `usePricing` hook prevents full page rerenders
- Only price text updates on currency/billing change

**Customization:**
Edit pricing in `src/constants/index.js`:
```javascript
export const PRICING_CONFIG = {
  currencies: {
    USD: { symbol: '$', code: 'USD', multiplier: 1 },
    // Add more currencies...
  },
  plans: [
    {
      id: 'starter',
      name: 'Starter',
      monthlyBasePrice: 29,
      features: ['Feature 1', 'Feature 2'],
      // ... more fields
    },
    // Add more plans...
  ],
  billing: {
    monthly: { label: 'Monthly', multiplier: 1, discount: 0 },
    annual: { label: 'Annual', multiplier: 12, discount: 20 },
  },
}
```

---

### Testimonials

Responsive grid of testimonial cards with ratings.

```jsx
import Testimonials from './components/Testimonials'

function App() {
  return <Testimonials />
}
```

**Features:**
- Auto-responsive grid layout
- Star ratings
- Memoized cards
- Hover animations
- Statistics section

**Customization:**
Edit `src/constants/index.js`:
```javascript
export const TESTIMONIALS = [
  {
    id: 1,
    name: 'John Doe',
    company: 'Company Name',
    role: 'CEO',
    avatar: '👨‍💼',
    rating: 5,
    text: 'Testimonial text...'
  },
  // Add more testimonials...
]
```

---

### FAQ

Pure React accordion with keyboard support and expand/collapse all buttons.

```jsx
import FAQ from './components/FAQ'

function App() {
  return <FAQ />
}
```

**Features:**
- Pure React implementation
- Keyboard navigation (Enter/Space)
- Expand/Collapse all buttons
- ARIA labels
- Smooth animations
- Semantic HTML

**Accessibility:**
- `aria-expanded` for state
- `aria-controls` for content linking
- Focus management
- Keyboard support

**Customization:**
Edit `src/constants/index.js`:
```javascript
export const FAQ_ITEMS = [
  {
    id: 1,
    question: 'Your question?',
    answer: 'Your detailed answer...'
  },
  // Add more FAQ items...
]
```

---

### Footer

Multi-column footer with newsletter signup and social links.

```jsx
import Footer from './components/Footer'

function App() {
  return <Footer />
}
```

**Features:**
- Multiple columns
- Newsletter subscription
- Social media links
- Copyright year auto-update
- Responsive layout

**Customization:**
Edit `src/constants/index.js`:
```javascript
export const FOOTER_SECTIONS = [
  {
    title: 'Section Title',
    links: [
      { label: 'Link Text', href: '#' },
      // More links...
    ]
  },
  // Add more sections...
]

export const SOCIAL_LINKS = [
  { id: 1, name: 'Twitter', url: 'https://twitter.com', icon: '𝕏' },
  // Add more social links...
]
```

---

## Custom Hooks

### usePricing()

Manages pricing calculations with memoization.

```jsx
import { usePricing } from './hooks'

function MyComponent() {
  const { 
    currency, 
    setCurrency, 
    billing, 
    setBilling, 
    pricedPlans,
    calculatePlanPrice 
  } = usePricing('USD', 'monthly')

  return (
    <>
      <select value={currency} onChange={e => setCurrency(e.target.value)}>
        <option value="USD">USD</option>
        <option value="EUR">EUR</option>
        <option value="INR">INR</option>
      </select>
      
      {pricedPlans.map(plan => (
        <div key={plan.id}>
          <h3>{plan.name}</h3>
          <p>${plan.price}</p>
        </div>
      ))}
    </>
  )
}
```

### useScroll(threshold)

Detects if user has scrolled past threshold.

```jsx
import { useScroll } from './hooks'

function MyComponent() {
  const isScrolled = useScroll(100) // 100px threshold

  return (
    <nav className={isScrolled ? 'scrolled' : ''}>
      Navigation
    </nav>
  )
}
```

### useMediaQuery(query)

Responsive hook for media queries.

```jsx
import { useMediaQuery } from './hooks'

function MyComponent() {
  const isMobile = useMediaQuery('(max-width: 768px)')
  
  return isMobile ? <MobileLayout /> : <DesktopLayout />
}
```

### useLocalStorage(key, initialValue)

Persistent state management.

```jsx
import { useLocalStorage } from './hooks'

function MyComponent() {
  const [savedTheme, setSavedTheme] = useLocalStorage('theme', 'dark')
  
  return (
    <button onClick={() => setSavedTheme('light')}>
      Current theme: {savedTheme}
    </button>
  )
}
```

### useIntersectionObserver(options)

Trigger animations when element enters viewport.

```jsx
import { useIntersectionObserver } from './hooks'

function MyComponent() {
  const [ref, isVisible] = useIntersectionObserver({ threshold: 0.3 })
  
  return (
    <div 
      ref={ref}
      className={isVisible ? 'animate-in' : 'animate-out'}
    >
      Content
    </div>
  )
}
```

### useResizeObserver()

Track element size changes.

```jsx
import { useResizeObserver } from './hooks'

function MyComponent() {
  const [ref, { width, height }] = useResizeObserver()
  
  return (
    <div ref={ref}>
      Width: {width}px, Height: {height}px
    </div>
  )
}
```

### useWindowSize()

Get window dimensions.

```jsx
import { useWindowSize } from './hooks'

function MyComponent() {
  const { width, height } = useWindowSize()
  
  return <p>Window: {width}x{height}</p>
}
```

---

## Utility Functions

### formatCurrency(amount, currency)

Format number as currency.

```javascript
import { formatCurrency } from './utils'

formatCurrency(1000, 'USD')  // "$1,000"
formatCurrency(1000, 'EUR')  // "€1,000"
formatCurrency(1000, 'INR')  // "₹1,000"
```

### calculatePrice(basePrice, quantity, discount)

Calculate final price with discount.

```javascript
import { calculatePrice } from './utils'

calculatePrice(100, 2, 10)  // 180 (100 * 2 * 0.9)
```

### cn(...classes)

Combine class names (similar to clsx/classnames).

```javascript
import { cn } from './utils'

cn('btn', isActive && 'btn-active', disabled && 'disabled')
```

### debounce(func, wait)

Debounce function calls.

```javascript
import { debounce } from './utils'

const debouncedScroll = debounce(() => {
  console.log('Scrolling...')
}, 300)

window.addEventListener('scroll', debouncedScroll)
```

### throttle(func, limit)

Throttle function calls.

```javascript
import { throttle } from './utils'

const throttledResize = throttle(() => {
  console.log('Resizing...')
}, 500)

window.addEventListener('resize', throttledResize)
```

### isInViewport(element)

Check if element is visible in viewport.

```javascript
import { isInViewport } from './utils'

const elem = document.getElementById('my-element')
if (isInViewport(elem)) {
  console.log('Element is visible')
}
```

### getDeviceType()

Get current device type.

```javascript
import { getDeviceType } from './utils'

const device = getDeviceType() // 'mobile', 'tablet', or 'desktop'
```

### prefersReducedMotion()

Check if user prefers reduced motion.

```javascript
import { prefersReducedMotion } from './utils'

if (!prefersReducedMotion()) {
  // Play animations
}
```

---

## Constants

All configuration is stored in `src/constants/index.js`:

- `NAV_LINKS` - Navigation menu items
- `PRICING_CONFIG` - Pricing plans and currencies
- `FEATURES` - Features list
- `TESTIMONIALS` - Customer testimonials
- `FAQ_ITEMS` - FAQ questions and answers
- `TRUSTED_COMPANIES` - Company logos
- `FOOTER_SECTIONS` - Footer link sections
- `SOCIAL_LINKS` - Social media links
- `COLORS` - Color palette
- `ANIMATION_TIMINGS` - Animation durations

---

## Styling

### Global Styles
Located in `src/styles/index.css`:
- CSS custom properties
- Utility classes
- Animation definitions
- Accessibility utilities

### Tailwind Configuration
Located in `tailwind.config.js`:
- Color theme
- Typography scale
- Custom animations
- Spacing scale

### CSS Utilities
```css
.glass - Glassmorphism effect
.gradient-primary - Purple gradient
.gradient-text - Gradient text
.transition-smooth - Smooth transitions
.accelerate - GPU acceleration
```

---

## Best Practices

### Component Organization
1. One component per file
2. Related logic in custom hooks
3. Constants in separate files
4. Utilities in helper functions

### Performance
1. Use React.memo for expensive components
2. Use useMemo for expensive calculations
3. Use useCallback for stable references
4. Avoid prop drilling

### Accessibility
1. Use semantic HTML
2. Add ARIA labels where needed
3. Ensure keyboard navigation
4. Test with screen readers

### Styling
1. Use Tailwind utilities first
2. Compose class names with cn()
3. Use CSS variables for consistency
4. Avoid hardcoding colors

---

## Creating New Components

### Template

```jsx
import React from 'react'
import { useIntersectionObserver } from '../../hooks'
import { cn } from '../../utils'

const MyComponent = () => {
  const [ref, isVisible] = useIntersectionObserver({ threshold: 0.1 })

  return (
    <section 
      ref={ref}
      className={cn(
        'py-20 px-4 transition-all duration-700',
        isVisible ? 'opacity-100 translate-y-0' : 'opacity-0 translate-y-10'
      )}
    >
      {/* Content */}
    </section>
  )
}

export default MyComponent
```

### Adding to App
1. Create component file in `src/components/ComponentName/`
2. Export from `src/components/index.js`
3. Import in `src/App.jsx`
4. Add section element with `id` attribute

---

## Testing Components

Each component can be tested independently:

```jsx
import MyComponent from './MyComponent'
import { render, screen } from '@testing-library/react'

test('MyComponent renders', () => {
  render(<MyComponent />)
  expect(screen.getByRole('heading')).toBeInTheDocument()
})
```

---

## Troubleshooting

### Component not rendering
- Check console for errors
- Verify component is imported
- Check if ref/hooks are used correctly

### Animations not working
- Verify Tailwind animations in config
- Check if animations are disabled in browser preferences
- Ensure `will-change` is set for GPU acceleration

### State not persisting
- Check localStorage is enabled
- Verify key names don't conflict
- Clear browser cache if needed

---

For more details, see:
- [README.md](./README.md)
- [DEPLOYMENT.md](./DEPLOYMENT.md)
- Source code comments
