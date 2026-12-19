# Anti-Slop Website System (Google Gemini 4 Neon)

Stop generating generic dark-wireframe templates and fake SVG product drawings. This repository gives you the universal **[`SKILL.md`](https://github.com/johanjomet/anti-slop-web-design-yt1/blob/main/SKILL.md)** design ruleset and the **4-step prompt system** for building editorial, studio-grade websites with **Google Gemini 4 Neon (Task Mode)**.

> **Watch the full tutorial on YouTube:** [Stop Building AI Slop Websites: The Gemini 4 Neon System](https://youtu.be/mWLy7gBWBzo)
>
> **Download the Universal Skill File:** [`SKILL.md`](https://github.com/johanjomet/anti-slop-web-design-yt1/blob/main/SKILL.md) *(Click Raw -> Save as `SKILL.md`)*

## Why Default AI Websites Look Like Slop

Even frontier models fall back to safe clichés when given a 1-line prompt:
1. **Default dark obsidian wireframes** with generic spacing and tiny monospace filler
2. **Fake thin-line SVG drawings** instead of real, consistent product photography
3. **Zero art direction**—no locked palette, typography ceiling, or above-the-fold discipline

This system eliminates all three by locking **real visual references**, a **strict [`SKILL.md`](https://github.com/johanjomet/anti-slop-web-design-yt1/blob/main/SKILL.md) ruleset**, and **matched photography** *before* a single line of HTML is written.

## Quick Start (5 Steps)

1. **Download [`SKILL.md`](https://github.com/johanjomet/anti-slop-web-design-yt1/blob/main/SKILL.md)** from this repo.
2. **Steal real taste first:** Open Pinterest (or Godly / SiteInspire) and save **3 real editorial website screenshots** matching your brand's physical feel:
   - **Reference 1:** Hero staging & product/angle switcher
   - **Reference 2:** Dark contrast craftsmanship & interactive specs band
   - **Reference 3:** Bold editorial gallery or social-proof strip
3. **Open Google Gemini** -> click **New chat** -> switch from **Chat** to **Task** mode -> select **Gemini 4 Neon**.
4. **Upload 4 files together:** `SKILL.md` + your 3 reference screenshots.
5. **Run Prompts 1–4 below in order** inside the same Task session.

## The 4 Universal Prompts (Copy & Paste for Any Brand)

### Prompt 1 — Lock the Art Direction First (Do Not Build Yet)

```text
Study the attached SKILL.md file and the 3 reference website screenshots. Do NOT write any code yet.

Reply with a sharp 5-bullet art direction plan for [YOUR BRAND NAME], a [DESCRIBE YOUR PRODUCT / SERVICE / NICHE], covering:
1. Material-derived color palette with exact hex codes
2. 2-font typography pairing and strict 3-size body scale
3. First-screen hero discipline (headline + max 18 words + focal visual + 1 CTA)
4. How we combine the strongest layout element from each of the 3 references
5. The 5 custom photographs we need to generate before coding
```

### Prompt 2 — Generate 5 Cohesive Studio & Editorial Photos (Zero Fake SVGs)

```text
Now generate 5 cohesive, ultra-realistic editorial photographs (zero text, matched lighting direction and color temperature) for [YOUR BRAND NAME] based on our art direction plan above:
1. Hero centerpiece photograph on our primary canvas color ([YOUR PRIMARY HEX])
2. Alternate angle or detail photograph of the same subject on [YOUR PRIMARY HEX]
3. Dramatic dark macro / close-up craftsmanship photograph for our dark contrast band
4. Real-world editorial lifestyle / proof photograph #1
5. Real-world editorial lifestyle / proof photograph #2
```

### Prompt 3 — Build the Complete Interactive Flagship Website

```text
Now build the complete flagship website for [YOUR BRAND NAME] as a single self-contained interactive web app, embedding ALL 5 photographs you just generated directly into the page (strictly zero fake wireframe SVG product drawings and zero placeholder boxes).

Strictly enforce:
- Every color hex, typography limit (max 2 fonts, 3 body sizes), 4.5:1+ contrast ratio, and banned-pattern rule from SKILL.md
- Hero layout & switcher rhythm inspired by Reference 1
- High-contrast dark craftsmanship & interactive specs/features table inspired by Reference 2
- Bold editorial gallery / proof strip inspired by Reference 3
- Clean interactive edition/plan toggle + working CTA modal in the footer
- Full responsiveness at 1440px desktop and 390px mobile
```

### Prompt 4 — Senior Art Director Polish & QA Pass (Optional)

```text
Audit the rendered website like a senior Swiss art director at both 1440px desktop and 390px mobile. Check for console errors, tight vertical padding, awkward image cropping, mobile horizontal overflow, or contrast issues against SKILL.md, and fix every flaw automatically.
```

## Exact Example Prompts from the Video (VERA Optics)

Want to recreate the exact luxury mechanical camera site shown in the tutorial? Upload [`SKILL.md`](https://github.com/johanjomet/anti-slop-web-design-yt1/blob/main/SKILL.md) + 3 editorial camera references (Leica, Hasselblad, MONTRA) and run these 3 prompts in order:

**1. Art Direction Lock:**
```text
Study SKILL.md and the 3 reference websites (Leica, Hasselblad, MONTRA). Do NOT build yet—just reply with our short 5-bullet art direction plan for VERA Optics, a luxury mechanical 35mm film camera brand.
```

**2. 5 Matched Studio & Film Photos:**
```text
Now generate 5 matching editorial photos (no text) for this website:
1. Front-3/4 studio shot of a matte black & titanium 35mm rangefinder camera on a warm matte chalk (#F4F2ED) background with a tiny red-orange shutter dot
2. Top/back dial view of the same camera on #F4F2ED
3. Dramatic dark macro close-up of the knurled aperture ring and glass lens
4. A sunlit moody portrait "Shot on VERA" on 35mm film
5. A high-contrast architectural street photo "Shot on VERA" on 35mm film
```

**3. Flagship Interactive Build:**
```text
Now build the complete VERA Optics flagship website as an interactive web app, embedding ALL 5 photos you just generated (zero SVG camera drawings).

Combine:
- Strict colors (#F4F2ED Matte Warm Chalk, #111111 Obsidian, #D9481E Tungsten Accent), Instrument Serif + Inter typography, and banned-pattern rules from SKILL.md
- Leica warm-cream hero with clickable camera angle thumbnails
- Hasselblad dark craftsmanship band with an interactive 1px hairline optical specs table
- MONTRA bold crimson horizontal "Shot on VERA" filmstrip gallery
- Edition toggle (Matte Black vs Brushed Titanium) + Reserve modal footer
```

## Bonus: Local Antigravity / Coding Agent Setup

If you are building locally in **Google Antigravity** or another coding agent, you can also install Google's official open-source frontend design skill:

```bash
npx skills add google-gemini/demolab --skill gemini-frontend-design
```

Or via Antigravity CLI:

```bash
agy plugin install [https://github.com/google-gemini/demolab](https://github.com/google-gemini/demolab)
```

---

Built by [@johanjomet](https://github.com/johanjomet). Star this repo if it helped you kill AI slop—more Gemini 4 Neon & Antigravity workflows coming soon.
