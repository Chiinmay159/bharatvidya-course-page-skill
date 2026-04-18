# BharatVidya Course Page Skill

A Claude Code skill for generating complete BharatVidya course landing pages — built on a √2-based design system, heritage Indian aesthetics, and conversion-optimized structure.

## What This Skill Does

Generates single-file HTML course pages for BharatVidya / BORI courses and Indian Knowledge Systems programs. Output is a self-contained `.html` file with embedded CSS and no external dependencies (except Google Fonts).

## File Structure

```
SKILL.md                          ← Skill entrypoint: workflow, constraints, validation checklist
references/
  design-system.md                ← √2 typography + spacing tokens, color system, layout rules
  color-palettes.md               ← Per-subject palettes (Mahabharata, Classical Theatre, Vedanta, etc.)
  section-patterns.md             ← Copy-ready HTML/CSS for every page section
```

## Page Structure

Each generated page follows this strict section order:

1. **Hero** — Title, Sanskrit subtitle, price, CTA, image
2. **Facts Bar** — 5 key course metrics
3. **Overview (50/50)** — Prose overview + "Beyond the Commonly Known" insight cards
4. **Curriculum** — Modules by narrative arc (dark bg)
5. **Anchor Quote** — Shabda Pramana (placed after curriculum for earned weight)
6. **Faculty** — Curator highlight + faculty tags
7. **Trust Strip** — Social proof
8. **FAQ** — Accordion (5–6 questions)
9. **Final CTA** — Full-width conversion section

## Design System Highlights

- **Mathematical foundation:** √2 (1.414) ratio — same proportion as A-series paper and Indian temple architecture
- **Typography scale:** 12 → 17 → 24 → 35 → 50px
- **Spacing scale:** 12 → 17 → 24 → 35 → 50 → 70 → 100px
- **Fonts:** Playfair Display (display) + Inter (body)
- **No dark mode**, no lazy loading, no sidebar, no refund language, no border-radius > 4px

## Usage

This skill is loaded into Claude Code via the `anthropic-skills` plugin. Trigger it by asking Claude to create or build a course page for BharatVidya or BORI courses.

## License

MIT
