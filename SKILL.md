---
name: bharatvidya-course-page
description: Create complete BharatVidya course landing pages with √2-based design system, heritage aesthetics, and conversion-optimized structure. Trigger on requests to create, build, or design course pages for BharatVidya, BORI courses, or Indian Knowledge Systems courses. Includes page structure, CSS tokens, accessibility patterns, Schema.org markup, and platform-specific constraints.
---

# BharatVidya Course Page

## Workflow

1. **Gather requirements**: Course title, subtitle (Sanskrit if applicable), description, price, duration, lecture count, module count, faculty, curriculum structure, "Beyond the Commonly Known" facts (4 items per course)
2. **Select color palette**: Choose or create palette appropriate to subject (see references/color-palettes.md)
3. **Build page**: Follow section order using design system tokens
4. **Validate**: Check constraints and accessibility
5. **Output**: Single HTML file with embedded CSS, no external dependencies except Google Fonts

## Page Structure (Strict Order)

```
1. Hero              → Title, subtitle, price, CTA, image
2. Facts Bar         → 5 key metrics (horizontal strip, absorbs sidebar metadata)
3. Overview (50/50)  → Left: prose overview | Right: "Beyond the Commonly Known" insight cards
4. [Optional]        → Subject explainer (e.g., Critical Edition, "What is IKS?")
5. Curriculum        → Modules grouped by narrative arc (dark bg)
6. Anchor Quote      → Standalone dramatic quote (positioned AFTER curriculum for earned weight)
7. Faculty           → Curator highlight + faculty tags
8. Trust Strip       → Social proof (universities, students)
9. FAQ               → Accordion (5-6 questions)
10. Final CTA        → Full-width conversion section
```

**No footer.** Pages end with CTA.

### Overview Section: 50/50 Split (v2.3)

The overview section uses a true 50/50 grid (`grid-template-columns: 1fr 1fr`), NOT a prose + sidebar layout. The old sticky sidebar (Course Details with price/CTA/features) has been eliminated — it was redundant with the hero CTA and facts bar.

- **Left column**: Overview prose. Include a Critical Edition bridge sentence early (paragraph 2) to ground the right column's claims.
- **Right column**: "Beyond the Commonly Known" — 4 stacked insight cards + 1 anchor card. This is the **primary conversion mechanism** on the page.

### "Beyond the Commonly Known" Cards

Each course page must have 4 insight cards that create Anupalabdhi (felt absence) through different registers:

1. **Myth-bust** — Corrects something the reader confidently believes. Strongest opening card.
2. **Scope revelation** — Reveals the scale the reader didn't know existed.
3. **Depth revelation** — Shows an unexpected dimension within the subject.
4. **Curiosity-gap withhold** — Names the existence of something surprising but withholds the specific term/detail. Forces the reader to take the course to learn the full answer.

Card reference lines must use **textual citations first**, course lecture references second. Format: `Critical Edition, [Parvan/Section] · Covered in Lecture X`. For non-course facts, use `Source: [Authority]`.

The anchor card at the bottom poses one "why is this still relevant?" question with an answer that closes the emotional arc.

### Anchor Quote Positioning

The anchor quote (Shabda Pramana) sits between Curriculum and Faculty — NOT between Facts Bar and Overview. The reader encounters it after scrolling the full curriculum, so the quote lands with earned weight rather than as a warm-up.

## CSS Variables Template

```css
:root {
    /* Typography √2 scale */
    --text-xl: 50px;
    --text-lg: 35px;
    --text-md: 24px;
    --text-sm: 17px;
    --text-xs: 12px;

    /* Spacing √2 scale */
    --space-3xl: 100px;
    --space-2xl: 70px;
    --space-xl: 50px;
    --space-lg: 35px;
    --space-md: 24px;
    --space-sm: 17px;
    --space-xs: 12px;

    /* Layout */
    --container: 64rem;
    --radius: 4px;

    /* Fonts */
    --font-display: 'Playfair Display', Georgia, serif;
    --font-body: 'Inter', system-ui, sans-serif;

    /* Ink scale (smaller text = darker) */
    --ink-20: #1A1A1A;
    --ink-28: #2D2D2D;
    --ink-40: #474747;
    --ink-57: #6B6B6B;
    --ink-80: #999999;

    /* Course palette - customize per course */
    --primary-dark: ;
    --primary-deeper: ;
    --accent: ;
    --cta: ;
    --bg-primary: #FAFAFA;
    --card: #FFFFFF;
}
```

## Platform Constraints (Non-Negotiable)

- **No lazy loading** — All images load immediately
- **No refund policy** — Never mention refunds
- **No dark mode support** — Do not implement `prefers-color-scheme: dark`. Dark-colored sections (hero, curriculum) are fine; system dark mode is not.
- **Faculty photos when available** — Use initials monogram as fallback (e.g., "GM" for Gauri Moghe)
- **No footer** — Pages end with CTA
- **No pure black** — Use ink scale
- **No border-radius > 4px**
- **No font < 12px** (exception: insight card ref lines at 11px)
- **No spacing outside √2 scale**
- **No sidebar** — Overview uses 50/50 split with insight cards, not a Course Details sidebar

## Required Accessibility

```css
a:focus-visible, button:focus-visible {
    outline: 2px solid var(--cta);
    outline-offset: 2px;
}

@media (prefers-reduced-motion: reduce) {
    *, *::before, *::after {
        animation-duration: 0.01ms !important;
        transition-duration: 0.01ms !important;
    }
}
```

Touch targets: 44×44px minimum. Contrast: 4.5:1 body, 3:1 large text.

## Key Components

**Hero**: Two-column (1.1fr / 0.9fr), gradient bg, gold accent line at top. Price + CTA in hero.

**Facts Bar**: 5 items. Absorbs metadata previously in sidebar (e.g., "15 Lectures / 16 Hours" combines lecture count with duration).

**Overview 50/50**: `grid-template-columns: 1fr 1fr`. Left = prose with CE bridge. Right = insight cards in `--purple-wash` bg. Stacks vertically on mobile (overview first, insights second).

**Insight Cards**: White cards on purple-wash bg. Grid: `grid-template-columns: 28px 1fr`. Text at 15px (below --text-sm) to fit 32rem column. Number in `--accent` color.

**Anchor Card**: Dark gradient bg (`--primary-dark` → `--primary-deeper`). Gold question, white answer. Sits at bottom of insight stack.

**Curriculum**: Dark bg, narrative arc groupings (Act I, II, etc.), no accordion — flat list with duration.

**Anchor Quote**: `--purple-wash` bg, centered, large decorative quote mark. Between curriculum and faculty.

**FAQ**: `<details>` with rotating plus icon.

## Schema.org

Include Course schema with provider (BharatVidya), offers (price in INR), courseInstance (Online, duration).

## References

- **references/design-system.md** — Complete token documentation
- **references/color-palettes.md** — Palettes by course type
- **references/section-patterns.md** — HTML/CSS for each section

## Validation (Run Before Output)

**FAIL if any present:**
- `loading=` attribute exists anywhere
- px value not in {12, 17, 24, 35, 50, 70, 100} (exception: 15px in insight card text, 11px in insight card refs)
- "refund" or "guarantee" or "money back" appears
- No `focus-visible` selector in CSS
- No `prefers-reduced-motion` media query
- `#000000` or `#000` used for text
- `border-radius` value > 4px
- Font size < 11px
- CTA uses gold/yellow text on white background
- Sidebar with price/CTA exists (use 50/50 split instead)
- Anchor quote placed before overview (must be after curriculum)
- Insight cards missing from overview section

**WARN if:**
- No faculty photo AND no initials monogram
- Price appears in only one location (should be in hero + final CTA)
- No Schema.org script block
- Fewer than 4 insight cards
- Insight cards lack textual citations (only course lecture refs)
- Overview prose missing Critical Edition bridge sentence

---

## Output Checklist

- [ ] All √2 scale values (no custom px, except insight card text)
- [ ] No lazy loading
- [ ] No refund language
- [ ] No sidebar — 50/50 overview with insight cards
- [ ] 4 insight cards with textual citations
- [ ] CE bridge sentence in overview paragraph 2
- [ ] Anchor quote between curriculum and faculty
- [ ] Faculty photo or initials monogram
- [ ] Focus states on interactive elements
- [ ] prefers-reduced-motion query
- [ ] Schema.org Course markup
- [ ] Mobile breakpoints (stacks at 899px)
- [ ] Price in hero AND final CTA
- [ ] CTA contrast verified (palette-appropriate styling)
