# Section Patterns

HTML/CSS patterns for each course page section. All use √2 design tokens.

---

## 1. Hero Section

```html
<section class="hero">
    <div class="container">
        <div class="hero__grid">
            <div class="hero__content">
                <p class="label hero__eyebrow">Category · Tag</p>
                <h1 class="hero__title">Course Title<span class="hero__title-accent">Subtitle Line</span></h1>
                <p class="hero__subtitle">Sanskrit subtitle if applicable</p>
                <p class="hero__desc">Course description paragraph...</p>
                <div class="hero__cta-row">
                    <a href="CHECKOUT_URL" class="btn btn--primary btn--large">
                        Start the Course <span class="btn__arrow">→</span>
                    </a>
                    <div class="hero__price-block">
                        <div class="hero__price">₹X,XXX</div>
                        <div class="hero__price-note">Lifetime Access</div>
                    </div>
                </div>
            </div>
            <div class="hero__image">
                <img src="IMAGE_URL" alt="Course image" width="960" height="540">
            </div>
        </div>
    </div>
</section>
```

```css
.hero {
    background: linear-gradient(135deg, var(--primary-deeper) 0%, var(--primary-dark) 100%);
    color: white;
    padding: var(--space-2xl) 0 var(--space-3xl);
    position: relative;
    overflow: hidden;
}

.hero::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    height: var(--radius);
    background: linear-gradient(90deg, var(--burgundy), var(--accent), var(--burgundy));
}

.hero__grid {
    display: grid;
    gap: var(--space-xl);
    align-items: center;
}

@media (min-width: 768px) {
    .hero__grid {
        grid-template-columns: 1.1fr 0.9fr;
        gap: var(--space-2xl);
    }
}

.hero__title {
    font-size: var(--text-xl);
    font-weight: 700;
    color: white;
    line-height: 1.1;
}

.hero__title-accent {
    display: block;
    background: linear-gradient(135deg, var(--accent-hover), var(--accent));
    -webkit-background-clip: text;
    background-clip: text;
    -webkit-text-fill-color: transparent;
}

.hero__image img {
    width: 100%;
    aspect-ratio: 16/9;
    object-fit: cover;
}
```

---

## 2. Facts Bar

```html
<section class="facts">
    <div class="container">
        <div class="facts__inner">
            <div class="facts__grid">
                <div class="facts__item">
                    <div class="facts__value">X</div>
                    <div class="facts__label">Label</div>
                </div>
                <!-- Repeat 5 times. Absorb sidebar metadata here
                     e.g. "15 Lectures / 16 Hours" combines count + duration -->
            </div>
        </div>
    </div>
</section>
```

```css
.facts {
    background: var(--card);
    margin-top: calc(-1 * var(--space-lg));
    position: relative;
    z-index: 10;
}

.facts__inner {
    max-width: 960px;
    margin: 0 auto;
    border-radius: var(--radius);
    box-shadow: 0 var(--radius) var(--space-sm) rgba(0,0,0,0.08);
}

.facts__grid {
    display: grid;
    grid-template-columns: repeat(5, 1fr);
}

.facts__item {
    padding: var(--space-md) var(--space-sm);
    text-align: center;
    border-right: 1px solid rgba(0,0,0,0.06);
}

.facts__value {
    font-family: var(--font-display);
    font-size: var(--text-md);
    font-weight: 600;
    color: var(--burgundy);
}
```

---

## 3. Overview — 50/50 Split (v2.3)

**Replaces old sidebar layout.** Left column = overview prose. Right column = "Beyond the Commonly Known" insight cards. True 50/50 grid.

### Critical requirements:
- Overview prose paragraph 2 must include a Critical Edition bridge sentence
- Right column has 4 insight cards + 1 anchor card
- Card reference lines: textual citation first, lecture ref second
- Stacks vertically on mobile at 899px breakpoint

```html
<section class="overview">
    <div class="container">
        <div class="overview__grid">

            <!-- LEFT: Overview prose -->
            <div class="overview__body">
                <p class="eyebrow overview__label">About This Course</p>
                <h2 class="overview__title">Section Title</h2>
                <div class="content-card__prose">
                    <p>Opening paragraph establishing subject significance...</p>
                    <p>Scope paragraph with <strong>CE bridge sentence</strong>: "This course follows
                       the BORI Critical Edition — the reconstructed text, separated from centuries
                       of later additions." Then arc summary...</p>
                    <p>Thematic depth paragraph...</p>
                    <p>Closing paragraph tying course to source text.</p>
                </div>
            </div>

            <!-- RIGHT: Beyond the Commonly Known -->
            <aside class="insights-sidebar" aria-labelledby="insights-sidebar-title">
                <p class="insights-sidebar__eyebrow">Beyond the Commonly Known</p>
                <h3 id="insights-sidebar-title" class="insights-sidebar__title">What Most People Don't Know</h3>

                <div class="insight-stack">
                    <!-- Card 1: Myth-bust (strongest opening) -->
                    <div class="insight-card">
                        <div class="insight-card__num">01</div>
                        <div class="insight-card__body">
                            <p class="insight-card__text"><strong>Bold claim that breaks a common belief.</strong> Supporting detail from Critical Edition.</p>
                            <span class="insight-card__ref">
                                <svg viewBox="0 0 24 24" width="12" height="12" stroke="currentColor" fill="none" stroke-width="2"><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></svg>
                                Critical Edition, [Parvan] · Covered in Lecture X
                            </span>
                        </div>
                    </div>

                    <!-- Card 2: Scope revelation -->
                    <div class="insight-card">
                        <div class="insight-card__num">02</div>
                        <div class="insight-card__body">
                            <p class="insight-card__text"><strong>Scale fact the reader didn't know.</strong> Supporting detail.</p>
                            <span class="insight-card__ref">
                                <svg viewBox="0 0 24 24" width="12" height="12" stroke="currentColor" fill="none" stroke-width="2"><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></svg>
                                Source: [Authority]
                            </span>
                        </div>
                    </div>

                    <!-- Card 3: Depth revelation -->
                    <div class="insight-card">
                        <div class="insight-card__num">03</div>
                        <div class="insight-card__body">
                            <p class="insight-card__text"><strong>Unexpected dimension within the subject.</strong> Supporting detail.</p>
                            <span class="insight-card__ref">
                                <svg viewBox="0 0 24 24" width="12" height="12" stroke="currentColor" fill="none" stroke-width="2"><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></svg>
                                Critical Edition, [Section] · Covered in Lectures X–Y
                            </span>
                        </div>
                    </div>

                    <!-- Card 4: Curiosity-gap withhold -->
                    <div class="insight-card">
                        <div class="insight-card__num">04</div>
                        <div class="insight-card__body">
                            <p class="insight-card__text"><strong>Names existence of something surprising but withholds the specific term.</strong> Modern analogy without revealing the Sanskrit/original term.</p>
                            <span class="insight-card__ref">
                                <svg viewBox="0 0 24 24" width="12" height="12" stroke="currentColor" fill="none" stroke-width="2"><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></svg>
                                Covered in [Parvan] Lecture
                            </span>
                        </div>
                    </div>
                </div>

                <!-- Anchor card — Why It Matters -->
                <div class="insights-sidebar__anchor">
                    <p class="insights-sidebar__anchor-q">Why is [subject] still [relevant/unavoidable/essential]?</p>
                    <p class="insights-sidebar__anchor-a">Because [single-sentence answer that closes the emotional arc without resolving it fully].</p>
                </div>
            </aside>

        </div>
    </div>
</section>
```

```css
/* 50/50 Overview Grid */
.overview {
    padding: var(--space-2xl) 0;
    background: var(--background);
}

.overview__grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: var(--space-xl);
    align-items: start;
}

@media (max-width: 899px) {
    .overview__grid {
        grid-template-columns: 1fr;
        gap: var(--space-lg);
    }
}

.overview__body {
    padding-right: var(--space-sm);
}

@media (max-width: 899px) {
    .overview__body { padding-right: 0; }
}

.overview__title {
    font-size: var(--text-lg);
    margin-bottom: var(--space-md);
}

.content-card__prose {
    font-size: var(--text-sm);
    color: var(--ink-40);
    line-height: 1.7;
}

.content-card__prose p { margin-bottom: var(--space-sm); }
.content-card__prose p:last-child { margin-bottom: 0; }
.content-card__prose strong { color: var(--ink-28); }

/* Insights Sidebar */
.insights-sidebar {
    background: var(--purple-wash);
    border-radius: var(--radius);
    padding: var(--space-md);
    position: relative;
}

.insights-sidebar::before {
    content: '';
    position: absolute;
    top: 0;
    left: var(--space-md);
    right: var(--space-md);
    height: 2px;
    background: linear-gradient(90deg, var(--accent), transparent);
    border-radius: 1px;
}

.insights-sidebar__eyebrow {
    font-family: var(--font-body);
    font-size: var(--text-xs);
    font-weight: 600;
    text-transform: uppercase;
    letter-spacing: 2px;
    color: var(--burgundy);
    margin-bottom: 6px;
    padding-top: var(--space-xs);
}

.insights-sidebar__title {
    font-family: var(--font-display);
    font-size: var(--text-md);
    font-weight: 600;
    color: var(--ink-20);
    line-height: 1.3;
    margin-bottom: var(--space-md);
}

/* Stacked Insight Cards */
.insight-stack {
    display: flex;
    flex-direction: column;
    gap: var(--space-sm);
    margin-bottom: var(--space-sm);
}

.insight-card {
    background: var(--card);
    border: 1px solid rgba(107, 45, 58, 0.1);
    border-radius: var(--radius);
    padding: var(--space-sm);
    display: grid;
    grid-template-columns: 28px 1fr;
    gap: var(--space-xs);
    align-items: start;
    transition: border-color var(--duration) var(--ease-out);
}

.insight-card:hover {
    border-color: rgba(107, 45, 58, 0.25);
}

.insight-card__num {
    font-family: var(--font-display);
    font-size: var(--text-sm);
    font-weight: 700;
    color: var(--accent);
    line-height: 1;
    padding-top: 2px;
}

.insight-card__text {
    font-family: var(--font-display);
    font-size: 15px;  /* Below --text-sm to fit 32rem column */
    font-weight: 400;
    color: var(--ink-28);
    line-height: 1.5;
}

.insight-card__text strong {
    font-weight: 600;
    color: var(--ink-20);
}

.insight-card__ref {
    font-family: var(--font-body);
    font-size: 11px;  /* Compact reference line */
    color: var(--ink-57);
    display: flex;
    align-items: center;
    gap: 4px;
}

/* Anchor Card */
.insights-sidebar__anchor {
    background: linear-gradient(135deg, var(--primary-dark) 0%, var(--primary-deeper) 100%);
    border-radius: var(--radius);
    padding: var(--space-sm) var(--space-md);
    position: relative;
    overflow: hidden;
}

.insights-sidebar__anchor::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 2px;
    background: linear-gradient(90deg, transparent, var(--accent), transparent);
}

.insights-sidebar__anchor-q {
    font-family: var(--font-display);
    font-size: var(--text-sm);
    font-weight: 600;
    color: var(--accent);
    line-height: 1.3;
    margin-bottom: 8px;
}

.insights-sidebar__anchor-a {
    font-family: var(--font-display);
    font-size: 15px;
    font-weight: 400;
    color: rgba(255, 255, 255, 0.85);
    line-height: 1.55;
}
```

---

## 4. Curriculum (Dark Background)

```html
<section class="curriculum" id="curriculum">
    <div class="container">
        <header class="curriculum__header">
            <p class="eyebrow curriculum__eyebrow">Structure</p>
            <h2 class="curriculum__title">Curriculum</h2>
            <p class="curriculum__sub">X lectures · Y parvans · Description</p>
        </header>
        <div class="modules">
            <!-- Group by narrative arc -->
            <div class="act">
                <div class="act__header">
                    <span class="act__number">Act I</span>
                    <span class="act__title">Arc Title</span>
                </div>
                <div class="module">
                    <span class="module__num">01</span>
                    <span class="module__title">Lecture Title</span>
                    <span class="module__duration">55 min</span>
                </div>
            </div>
        </div>
    </div>
</section>
```

```css
.curriculum {
    background: linear-gradient(180deg, var(--primary-dark) 0%, #0a0114 100%);
    padding: var(--space-2xl) 0;
}

.curriculum__title {
    font-size: var(--text-lg);
    color: white;
}

.modules {
    max-width: 800px;
    margin: 0 auto;
}

.act__header {
    display: flex;
    align-items: center;
    gap: var(--space-sm);
    margin-bottom: var(--space-sm);
    padding-bottom: var(--space-xs);
    border-bottom: 1px solid rgba(212, 168, 85, 0.2);
}

.act__number {
    font-family: var(--font-display);
    font-size: var(--text-xs);
    font-weight: 600;
    color: var(--accent);
    text-transform: uppercase;
    letter-spacing: 0.1em;
}

.module {
    display: grid;
    grid-template-columns: var(--space-lg) 1fr auto;
    align-items: center;
    gap: var(--space-sm);
    padding: var(--space-sm) var(--space-md);
    background: rgba(255,255,255,0.04);
    border: 1px solid rgba(255,255,255,0.07);
    border-radius: var(--radius);
    margin-bottom: var(--space-xs);
}

.module__num {
    font-family: var(--font-display);
    font-size: var(--text-sm);
    font-weight: 600;
    color: var(--accent);
}
```

---

## 5. Anchor Quote (Between Curriculum and Faculty)

**Position: AFTER curriculum, BEFORE faculty.** Reader has scrolled the full curriculum, so the quote lands with earned weight.

```html
<section class="anchor-quote">
    <div class="anchor-quote__inner">
        <span class="anchor-quote__mark">"</span>
        <p class="anchor-quote__text">"Quote text..."</p>
        <cite class="anchor-quote__cite">— Attribution</cite>
    </div>
</section>
```

```css
.anchor-quote {
    background: var(--purple-wash);
    padding: var(--space-xl) 0;
    text-align: center;
    border-top: 1px solid rgba(0,0,0,0.04);
    border-bottom: 1px solid rgba(0,0,0,0.04);
}

.anchor-quote::before {
    content: '';
    position: absolute;
    top: 0;
    left: 50%;
    transform: translateX(-50%);
    width: min(40%, 200px);
    height: 1px;
    background: linear-gradient(90deg, transparent, rgba(212, 168, 85, 0.4), transparent);
}

.anchor-quote__inner {
    max-width: 600px;
    margin: 0 auto;
    padding: 0 var(--space-md);
}

.anchor-quote__mark {
    font-family: var(--font-display);
    font-size: var(--space-2xl);
    line-height: 0.5;
    color: var(--burgundy);
    opacity: 0.25;
    display: block;
    margin-bottom: var(--space-sm);
}

.anchor-quote__text {
    font-family: var(--font-display);
    font-size: var(--text-md);
    font-style: italic;
    line-height: 1.6;
    color: var(--ink-28);
    margin-bottom: var(--space-sm);
}

.anchor-quote__cite {
    font-family: var(--font-body);
    font-size: var(--text-xs);
    font-style: normal;
    color: var(--burgundy);
    text-transform: uppercase;
    letter-spacing: 0.05em;
}
```

---

## 6. Faculty

```html
<section class="faculty section section--separated">
    <div class="container">
        <header class="faculty__header">
            <p class="eyebrow faculty__eyebrow">Faculty</p>
            <h2 class="faculty__title">Course Instructors</h2>
        </header>
        <p class="faculty__intro">Intro text with <strong>curator name</strong> highlighted.</p>

        <!-- Curator highlight -->
        <div class="faculty__curator">
            <!-- WITH PHOTO -->
            <img src="PHOTO_URL" alt="Name" class="faculty__curator-img">
            <!-- WITHOUT PHOTO: Initials Monogram Fallback -->
            <div class="faculty__curator-avatar">GM</div>
            <div class="faculty__curator-info">
                <h3>Dr. Name</h3>
                <span class="faculty__curator-role">Course Curator</span>
                <p class="faculty__curator-desc">Brief bio...</p>
            </div>
        </div>

        <p class="faculty__label">Contributing Scholars</p>
        <div class="faculty__grid">
            <span class="faculty__member"><span class="faculty__initials">XX</span> Dr. Name</span>
        </div>
    </div>
</section>
```

```css
/* Photo version */
.faculty__curator-img {
    width: var(--space-xl);
    height: var(--space-xl);
    border-radius: var(--radius);
    object-fit: cover;
}

/* Initials monogram fallback */
.faculty__curator-avatar {
    width: var(--space-xl);
    height: var(--space-xl);
    background: linear-gradient(135deg, var(--burgundy), var(--primary-dark));
    border-radius: var(--radius);
    display: flex;
    align-items: center;
    justify-content: center;
    font-family: var(--font-display);
    font-size: var(--text-md);
    font-weight: 600;
    color: white;
    flex-shrink: 0;
}

/* Faculty member tags with initials */
.faculty__member {
    display: inline-flex;
    align-items: center;
    gap: var(--space-xs);
    font-size: var(--text-sm);
    padding: var(--space-xs) var(--space-sm);
    background: var(--card);
    border: 1px solid rgba(0,0,0,0.06);
    border-radius: var(--radius);
}

.faculty__initials {
    width: var(--space-md);
    height: var(--space-md);
    background: linear-gradient(135deg, var(--burgundy-dark), var(--primary-dark));
    border-radius: var(--radius);
    display: flex;
    align-items: center;
    justify-content: center;
    font-family: var(--font-display);
    font-size: var(--text-xs);
    font-weight: 600;
    color: rgba(255,255,255,0.9);
}
```

---

## 7. FAQ

```html
<section class="faq section section--separated">
    <div class="container">
        <header class="faq__header">
            <h2 class="faq__title">Common Questions</h2>
        </header>
        <div class="faq__list">
            <details class="faq__item">
                <summary>Question text?<span class="faq__icon">+</span></summary>
                <div class="faq__answer">
                    <p>Answer text...</p>
                </div>
            </details>
        </div>
    </div>
</section>
```

```css
.faq__item summary {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: var(--space-sm) 0;
    font-family: var(--font-display);
    font-size: var(--text-sm);
    cursor: pointer;
    list-style: none;
}

.faq__icon {
    width: var(--space-sm);
    height: var(--space-sm);
    background: var(--primary-dark);
    color: white;
    border-radius: var(--radius);
    display: flex;
    align-items: center;
    justify-content: center;
    transition: transform 0.2s;
}

.faq__item[open] .faq__icon {
    transform: rotate(45deg);
}
```

---

## 8. Final CTA

```html
<section class="final-cta">
    <div class="container">
        <div class="final-cta__inner">
            <p class="final-cta__scene">
                <strong>Headline in accent color</strong>
            </p>
            <p class="final-cta__recognition">
                Supporting text...
                <strong>Course positioning statement.</strong>
            </p>
            <a href="CHECKOUT_URL" class="btn btn--gold btn--large final-cta__btn">
                Start the Course <span class="btn__arrow">→</span>
            </a>
            <p class="final-cta__note">One-time payment · Lifetime access · Certificate included</p>
        </div>
    </div>
</section>
```

```css
.final-cta {
    background: linear-gradient(135deg, var(--primary-deeper) 0%, var(--primary-dark) 100%);
    color: white;
    text-align: center;
    padding: var(--space-2xl) 0;
    position: relative;
}

.final-cta::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 2px;
    background: linear-gradient(90deg, transparent 20%, var(--accent), transparent 80%);
}

.final-cta__scene strong {
    font-style: normal;
    font-weight: 600;
    color: var(--accent);
}
```

---

## Common Icons (SVG)

**Clock (insight card refs):**
```html
<svg viewBox="0 0 24 24" width="12" height="12" stroke="currentColor" fill="none" stroke-width="2">
    <circle cx="12" cy="12" r="10"/>
    <polyline points="12 6 12 12 16 14"/>
</svg>
```

**Checkmark:**
```html
<svg viewBox="0 0 24 24" width="17" height="17" stroke="currentColor" fill="none" stroke-width="2">
    <polyline points="20 6 9 17 4 12"/>
</svg>
```

**Certificate:**
```html
<svg viewBox="0 0 24 24" width="17" height="17" stroke="currentColor" fill="none" stroke-width="2">
    <circle cx="12" cy="8" r="6"/>
    <path d="M15.477 12.89L17 22l-5-3-5 3 1.523-9.11"/>
</svg>
```
