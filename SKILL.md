---
name: anti-slop-web-design
description: Universal anti-slop frontend design skill for Google Gemini 4 Neon and agentic web builders. Enforces material-derived palettes, strict typography ceilings, real matched photography before code, and hard bans on generic AI wireframe templates.
---

# Universal Anti-Slop Frontend Design Skill

Apply these rules strictly to every website, landing page, portfolio, SaaS product, or brand showcase.

## 1. Core Anti-Slop Directive
Never fall back to generic AI defaults. Every visual decision—palette, typography, spacing, grid rhythm, and imagery—must be derived from the specific brand's physical materials, industry, and audience.

### Strictly Banned Patterns (Unless Explicitly Requested)
- Automatic dark-mode obsidian backgrounds paired with purple or blue neon glows
- Glassmorphism bloat (blurry translucent cards stacked everywhere)
- Generic 3-column SaaS feature card grids with tiny floating icons
- Fake thin-line wireframe SVG drawings standing in for real physical products, hardware, food, architecture, or people
- Stock emojis inside UI headlines or navigation bars
- Walls of filler marketing copy above the fold

## 2. Color System (Material-Derived)
Derive the palette from the real-world subject (e.g., chalk & brushed metal for hardware, warm paper & ink for editorial, deep slate & emerald for finance):
- **1 Primary Canvas:** Generous breathing room covering 70%+ of the viewport
- **1 Secondary Surface:** Subtle tonal shift for alternating sections or cards
- **1 Primary Ink:** Crisp, high-contrast foreground text
- **1 Muted Ink:** Minimum **4.5:1 WCAG contrast** against its background
- **1 Single Accent Color:** Reserved strictly for the primary CTA, active state, and subtle brand indicator
- **Hairline Borders:** `1px solid` low-opacity neutral borders for structural clarity instead of heavy drop shadows

## 3. Typography Discipline
- **Maximum 2 font families:** 1 high-contrast Display/Editorial Serif or Geometric Sans for headlines + 1 ultra-clean UI Sans/Mono for body copy and technical metadata
- **Maximum 3 body text sizes** across the entire page (e.g., `14px` specs/labels, `16px` body, `20px` lead)
- Nothing above the fold smaller than `13px`
- Tight negative tracking (`-0.02em` to `-0.04em`) on oversized display headlines; generous line-height (`1.5`–`1.65`) on body text

## 4. First-Screen (Above-the-Fold) Discipline
- One oversized, memorable headline
- Maximum **18–25 words** of supporting copy
- One centerpiece real photograph or bespoke visual (never a placeholder box or wireframe SVG)
- One clear primary CTA button (and at most one understated secondary link)
- Minimal navigation bar (wordmark + 3–4 links + 1 CTA)

## 5. Layout, Rhythm & Motion
- Use an **asymmetric 12-column editorial grid** rather than repetitive centered stacks
- Alternate visual rhythm across sections (e.g., light hero → dark contrast craftsmanship/specs band → bold editorial gallery/proof band → clean conversion footer)
- Generous vertical padding (`100px–140px` desktop between major sections)
- Restrained, weighty motion: subtle opacity + `12px–16px` vertical reveals and crisp hover transitions (`200ms–300ms ease-out`). Zero bouncy gimmicks

## 6. Real Photography & Asset Rule
- Generate or source cohesive, matched studio/editorial photography **before** writing HTML/CSS, keeping lighting direction, color temperature, and art direction locked across all images
- Embed all visuals cleanly with intentional aspect ratios (`object-cover` / `object-contain` with zero awkward cropping)

## 7. Pre-Delivery Quality Gate (1440px Desktop + 390px Mobile)
Before finishing, verify the rendered page at both `1440px` desktop and `390px` mobile:
1. Zero console errors or broken image links
2. Zero horizontal overflow on mobile
3. All interactive states (toggles, tabs, angle switchers, modals) work smoothly
4. All readable text meets `4.5:1+` contrast
5. Hero fits cleanly above the fold without awkward clipping
