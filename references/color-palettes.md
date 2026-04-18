# Color Palettes by Course Type

All palettes maintain the √2 design system. Only the semantic colors change.

## Selection Guide

| Subject Domain | Palette | Rasa (Mood) |
|----------------|---------|-------------|
| Vedas, IKS, NEP courses | Maroon & Gold | Authority, tradition |
| Epics (Mahabharata, Ramayana) | Epic Purple | Grandeur, depth |
| Classical arts (Odissi, Bharatanatyam) | Cherry & Plum | Śṛṅgāra (beauty) |
| Mathematics, Sciences | Deep Indigo | Intellectual clarity |
| Philosophy (Darshanas) | Ochre & Maroon | Contemplation |
| Governance (Arthashastra, Shivaji) | Teal & Saffron | Statecraft |

---

## Maroon & Gold (Vedic/IKS)

```css
--primary-dark: #4A1219;
--primary-deeper: #6B1C23;
--accent: #C9A227;
--accent-light: #E8D48A;
--cta-bg: #C9A227;
--cta-text: #1A1A1A;  /* Dark text on gold */
--cta-hover: #E8D48A;
--bg-secondary: #F5F2EF;
--bg-accent: #FDF8F3;
```

Use for: Veda Vidya, IKS, Upanishads, Vedangas, NEP-compliant courses

---

## Epic Purple (Mahabharata/Ramayana)

```css
--primary-dark: #0e011c;
--primary-deeper: #1e1c36;
--burgundy: #6b2d3a;
--burgundy-dark: #4a1f28;
--accent: #d4a855;
--cta-bg: #6b2d3a;     /* Burgundy button */
--cta-text: #d4a855;   /* Gold text on burgundy */
--cta-hover: #4a1f28;
--bg-secondary: #f8f8fb;
```

Use for: Mahabharata, Ramayana, Puranas, Epic literature

---

## Cherry & Plum (Classical Arts)

```css
--primary-dark: #5C1A2E;
--primary-deeper: #4A1942;
--accent: #D4A5B9;
--accent-light: #E8D0DC;
--cta-bg: #C9A227;
--cta-text: #1A1A1A;  /* Dark text on gold */
--cta-hover: #E8D48A;
--bg-secondary: #F8F5F6;
--bg-accent: #FDF8FA;
```

Use for: Odissi, Bharatanatyam, Kathak, Natyashastra, Classical music

---

## Deep Indigo (Mathematics/Sciences)

```css
--primary-dark: #1E3A5F;
--primary-deeper: #152942;
--accent: #C9A227;
--cta-bg: #C9A227;
--cta-text: #1A1A1A;  /* Dark text on gold */
--cta-hover: #E8D48A;
--bg-secondary: #F5F7FA;
```

Use for: Ganita, Jyotisha, Kuttaka, Sulbasutras, Scientific literature

---

## Ochre & Maroon (Philosophy)

```css
--primary-dark: #5C3D2E;
--primary-deeper: #4A2E1F;
--accent: #D4943A;
--cta-bg: #D4943A;
--cta-text: #1A1A1A;  /* Dark text on ochre */
--cta-hover: #E8B860;
--bg-secondary: #FAF7F2;
```

Use for: Darshanas, Nyaya, Vedanta, Buddhist philosophy, Jain philosophy

---

## Teal & Saffron (Governance)

```css
--primary-dark: #0A2E2E;
--primary-deeper: #082424;
--accent: #722F37;
--cta-bg: #D4943A;
--cta-text: #1A1A1A;  /* Dark text on saffron */
--cta-hover: #E8B860;
--bg-secondary: #F5F8F8;
```

Use for: Arthashastra, Dharmashastra, Shivaji, Historical governance

---

## Creating Custom Palettes

When subject doesn't fit existing categories:

1. **Primary dark**: Deep, rich hue (HSL lightness 10-20%)
2. **Primary deeper**: Darker variant for gradients
3. **Accent**: Mid-tone for highlights, borders (lightness 40-60%)
4. **CTA**: Either gold bg + dark text, OR dark bg + gold text. Never gold text on white.
5. **Background**: Near-white, may have subtle tint of primary

Test contrast ratios:
- White text on primary-dark: must exceed 4.5:1
- Ink-40 on bg-primary: must exceed 4.5:1
- CTA text on CTA bg: must exceed 4.5:1
