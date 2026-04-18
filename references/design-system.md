# BharatVidya Design System

**Version:** 1.0  
**Last Updated:** December 2024  
**Mathematical Foundation:** √2 (1.414) Ratio

---

## Core Principle

Every measurement in the BharatVidya design system is derived from the **√2 (1.414) ratio** — the same proportion found in A-series paper sizes and traditional Indian temple architecture. This creates visual harmony through mathematical consistency.

---

## 1. Typography Scale

All font sizes follow the √2 progression:

| Token | Size | Usage |
|-------|------|-------|
| `--text-xs` | **12px** | Labels, captions, metadata, eyebrows |
| `--text-sm` | **17px** | Body text, descriptions, list items |
| `--text-md` | **24px** | Card titles, section headers (H3) |
| `--text-lg` | **35px** | Page section titles (H2) |
| `--text-xl` | **50px** | Hero titles (H1) |

### Calculation
```
12 × 1.414 ≈ 17
17 × 1.414 ≈ 24
24 × 1.414 ≈ 35 (rounded from 33.9)
35 × 1.414 ≈ 50 (rounded from 49.5)
```

### Font Families
- **Display:** `'Playfair Display'` or `'Cormorant Garamond'` — for headings
- **Body:** `'Inter'` — for all other text

### Rules
- Body text is always `--text-sm` (17px) — never smaller
- Only labels, metadata, and captions use `--text-xs` (12px)
- Headings use display font; everything else uses body font

---

## 2. Spacing Scale

All spacing (margins, padding, gaps) follows the same √2 progression:

| Token | Size | Usage |
|-------|------|-------|
| `--space-xs` | **12px** | Tight gaps, icon margins, small padding |
| `--space-sm` | **17px** | Button padding, list item spacing |
| `--space-md` | **24px** | Card padding, component gaps |
| `--space-lg` | **35px** | Card internal padding, section gaps |
| `--space-xl` | **50px** | Section padding (top/bottom) |
| `--space-2xl` | **70px** | Major section breaks |
| `--space-3xl` | **100px** | Hero sections, large breaks |

### Extended Scale
```
50 × 1.414 ≈ 70
70 × 1.414 ≈ 100
```

---

## 3. Color System

### Lightness Scale (√2 Ratio)

Text colors follow a √2 lightness progression. **Smaller text = darker color** for readability.

| Token | Lightness | Hex (neutral) | Usage |
|-------|-----------|---------------|-------|
| `--ink-20` | 20% | `#1A1A1A` | Large headings (50px, 35px) |
| `--ink-28` | 28% | `#2D2D2D` | Medium headings (24px) |
| `--ink-40` | 40% | `#474747` | Body text (17px) |
| `--ink-57` | 57% | `#6B6B6B` | Secondary text, metadata |
| `--ink-80` | 80% | `#999999` | Disabled, placeholder |

### Course-Specific Palettes

Each course has its own palette while maintaining the system:

**Heritage Luxe (Homepage)**
| Role | Color | Hex |
|------|-------|-----|
| Primary Dark | Deepest Teal | `#0A2E2E` |
| Accent | Burgundy | `#722F37` |
| CTA | Indian Yellow | `#D4943A` |
| Background | Pearl Ivory | `#FAF8F4` |

**Classical Theatre (Kalidasa & Bhasa)**
| Role | Color | Hex |
|------|-------|-----|
| Primary Dark | Deep Maroon | `#4A1C2A` |
| Accent | Burgundy | `#722F37` |
| CTA | Antique Gold | `#C9A962` |
| Background | Near White | `#FAFAFA` |

**Governance (Arthashastra)**
| Role | Color | Hex |
|------|-------|-----|
| Primary Dark | Deepest Teal | `#0A2E2E` |
| Accent | Burgundy | `#722F37` |
| CTA | Indian Yellow | `#D4943A` |
| Background | White | `#FFFFFF` |

### Color Rules
- **Backgrounds should be close to white** — pure white (`#FFFFFF`) or near-white (`#FAFAFA`, `#FEFEFE`) preferred
- Ivory/cream tints are optional, not required
- CTAs use warm accent color (yellow/gold family)
- Primary dark used for hero backgrounds and key headings
- Never use pure black (`#000000`) for text — use ink scale instead

---

## 4. Layout

### Container
```css
--container: 64rem; /* 1024px */
```

All content is constrained to 64rem (1024px) maximum width, centered with auto margins.

### Border Radius
```css
--radius: 4px;
```

Single consistent radius across all components. No rounded corners larger than 4px.

### Grid Patterns

**Two-column (Main + Sidebar):**
```css
grid-template-columns: 1fr 320px;
gap: var(--space-2xl); /* 70px */
```

**Two-column (Equal):**
```css
grid-template-columns: 1fr 1fr;
gap: var(--space-md); /* 24px */
```

**Hero (Content + Image):**
```css
grid-template-columns: 1.1fr 0.9fr;
gap: var(--space-2xl); /* 70px */
```

---

## 5. Components

### Buttons

```css
.btn {
    padding: var(--space-sm) var(--space-md); /* 17px 24px */
    font-size: var(--text-xs); /* 12px */
    font-weight: 600;
    text-transform: uppercase;
    letter-spacing: 0.5px;
    border-radius: var(--radius); /* 4px */
}

.btn--large {
    padding: var(--space-md) var(--space-lg); /* 24px 35px */
    font-size: var(--text-sm); /* 17px */
}
```

### Cards

```css
.card {
    background: var(--cream);
    border: 1px solid rgba(accent, 0.25);
    border-radius: var(--radius); /* 4px */
    padding: var(--space-lg); /* 35px */
}
```

### Eyebrow Labels

```css
.eyebrow {
    font-size: var(--text-xs); /* 12px */
    font-weight: 600;
    text-transform: uppercase;
    letter-spacing: 1px;
    padding: 6px var(--space-xs); /* 6px 12px */
}
```

---

## 6. Accessibility Standards

### WCAG 2.1 AA Compliance

| Requirement | Implementation |
|-------------|----------------|
| Color Contrast | Minimum 4.5:1 for body text, 3:1 for large text |
| Focus States | 2px solid outline with offset on all interactive elements |
| Touch Targets | Minimum 44×44px for buttons and links |
| Text Scaling | Layout must work at 200% zoom |
| Motion | Respect `prefers-reduced-motion` |

### Required CSS

```css
/* Focus states */
a:focus-visible,
button:focus-visible {
    outline: 2px solid var(--accent-color);
    outline-offset: 2px;
}

/* Reduced motion */
@media (prefers-reduced-motion: reduce) {
    *,
    *::before,
    *::after {
        animation-duration: 0.01ms !important;
        transition-duration: 0.01ms !important;
    }
}
```

### Semantic HTML
- Use proper heading hierarchy (H1 → H2 → H3)
- Use `<main>`, `<section>`, `<article>`, `<aside>` appropriately
- Add `aria-label` to icon-only buttons
- Use `alt` text on all images

---

## 7. Strict Rules

### ❌ Never Do

| Rule | Reason |
|------|--------|
| **No lazy loading** | All images load immediately for performance perception |
| **No dark mode** | Brand consistency; light backgrounds only |
| **No refund policy mentions** | BharatVidya does not offer refunds |
| **No pure black** | Use ink scale instead of `#000000` |
| **No font sizes below 12px** | Accessibility requirement |
| **No spacing values outside scale** | Mathematical consistency |
| **No border-radius > 4px** | Design language consistency |
| **No footer on course pages** | Pages end with CTA section |

### ✅ Always Do

| Rule | Implementation |
|------|----------------|
| **Include faculty photos** | When available, always show instructor images |
| **Use √2 scale only** | All sizes from the defined tokens |
| **Mobile-first responsive** | Design for mobile, enhance for desktop |
| **Sticky sidebar** | On desktop, sidebar follows scroll |
| **Price prominent** | Show price in hero and sidebar |
| **Single CTA color** | Yellow/gold family only for action buttons |

---

## 8. File Structure

### CSS Custom Properties

```css
:root {
    /* Typography */
    --text-xs: 12px;
    --text-sm: 17px;
    --text-md: 24px;
    --text-lg: 35px;
    --text-xl: 50px;

    /* Spacing */
    --space-xs: 12px;
    --space-sm: 17px;
    --space-md: 24px;
    --space-lg: 35px;
    --space-xl: 50px;
    --space-2xl: 70px;
    --space-3xl: 100px;

    /* Layout */
    --container: 64rem;
    --radius: 4px;

    /* Fonts */
    --font-display: 'Playfair Display', Georgia, serif;
    --font-body: 'Inter', system-ui, sans-serif;

    /* Colors (customize per course) */
    --primary-dark: #0A2E2E;
    --accent: #722F37;
    --cta: #D4943A;
    --background: #FFFFFF; /* or #FAFAFA for near-white */
    --card: #FAFAFA; /* slightly off-white for subtle card distinction */
    
    /* Ink scale */
    --ink-20: #1A1A1A;
    --ink-28: #2D2D2D;
    --ink-40: #474747;
    --ink-57: #6B6B6B;
    --ink-80: #999999;
}
```

---

## 9. Course Page Structure

Standard section order for all course pages:

1. **Hero** — Title, subtitle, meta badges, price, CTA, image
2. **Facts Bar** — 5-6 key metrics in horizontal strip
3. **Main Content** — Two-column: content + sidebar
4. **Curriculum** — Expandable modules with lessons
5. **FAQ** — Accordion-style questions
6. **Final CTA** — Full-width conversion section (no footer)

---

## 10. Quick Reference

### The √2 Scale at a Glance

```
Typography:  12 → 17 → 24 → 35 → 50
Spacing:     12 → 17 → 24 → 35 → 50 → 70 → 100
Lightness:   20 → 28 → 40 → 57 → 80
```

### Token Naming Convention

- `--text-{size}` for typography
- `--space-{size}` for spacing
- `--ink-{lightness}` for text colors
- `--{semantic-name}` for brand colors

---

*This design system ensures mathematical harmony, accessibility compliance, and brand consistency across all BharatVidya course pages.*
