# Anti-Slop Website System (Google Gemini 4 Neon)

Stop generating generic dark-wireframe templates and fake SVG product drawings. This repository contains the universal **`SKILL.md`** design ruleset and **4-step prompt system** for building editorial, studio-grade websites with **Google Gemini 4 Neon (Task Mode)**.

> **Watch the full walkthrough on YouTube:** [Stop Building AI Slop Websites: The Gemini 4 Neon System](YOUR_YOUTUBE_VIDEO_URL)

## Why Default AI Websites Look Like Slop

Even frontier models default to safe clichés when given a 1-line prompt:
1. **Default dark obsidian wireframes** with generic spacing and tiny monospace filler
2. **Fake thin-line SVG drawings** instead of real, consistent product photography
3. **Zero art direction**—no locked palette, typography ceiling, or above-the-fold discipline

This system fixes all three by locking **real visual references**, a **strict design skill file**, and **matched photography** *before* a single line of HTML is written.

## Repository Structure

- [`SKILL.md`](./SKILL.md) — Universal anti-slop frontend design skill (works for any brand or niche)
- [`examples/vera-optics.md`](./examples/vera-optics.md) — The exact VERA Optics luxury camera brand spec from the tutorial

## Quick Start (5 Steps)

1. **Download [`SKILL.md`](./SKILL.md)** from this repo (click Raw → Save as `SKILL.md`).
2. **Steal real taste first:** Open Pinterest (or Godly / SiteInspire) and save **3 real editorial website screenshots** matching your brand's physical feel:
   - Reference 1: Hero staging & product/content switcher
   - Reference 2: Dark contrast craftsmanship / interactive specs band
   - Reference 3: Bold editorial gallery or social-proof strip
3. **Open Google Gemini** → click **New chat** → switch from **Chat** to **Task** mode → select **Gemini 4 Neon**.
4. **Upload 4 files together:** `SKILL.md` + your 3 reference screenshots.
5. **Run Prompts 1–4 below in order** inside the same Task session.

## The 4-Step Universal Prompts

### Prompt 1 — Lock the Art Direction First (Do Not Build Yet)

```text
Study the attached SKILL.md file and the 3 reference website screenshots. Do NOT write any code yet.

Reply with a sharp 5-bullet art direction plan for [YOUR BRAND NAME], a [DESCRIBE YOUR PRODUCT / SERVICE / NICHE], covering:
1. Material-derived color palette with exact hex codes
2. 2-font typography pairing and strict 3-size body scale
3. First-screen hero discipline (headline + max 18 words + focal visual + 1 CTA)
4. How we combine the strongest layout element from each of the 3 references
5. The 5 custom photographs we need to generate before coding
