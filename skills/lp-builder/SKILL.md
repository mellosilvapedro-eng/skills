---
name: lp-builder
description: Build high-converting landing pages by reverse-engineering what the best ones do — type hierarchy, colour discipline, imagery, motion, hover, copy, and structure. Use when designing or building a marketing/landing page, a hero section, a feature walkthrough, or a final CTA. Pairs with the design-taste skill for the visual language.
---

# lp-builder

A landing page is an argument made visual. This skill is the distilled pattern behind landing pages that convert — drawn from analysing top-tier marketing sites across three archetypes, then reduced to rules you can apply to any product.

It is intentionally **archetype-driven, not brand-driven.** Instead of copying a specific company, you pick the archetype that fits the product and apply its discipline. For the actual look — colour, type, shadow, motion, the gradient-border edge — defer to the **design-taste** skill; this skill governs *structure and persuasion*, design-taste governs *feel*. When they overlap (colour, animation, hover), design-taste wins.

## The three archetypes

Choose one as the spine of the page. Most products are a blend, but lead with one.

- **A · Product / SaaS** — the hero visual is the product itself: a real, dark UI screenshot cropped to the most relevant interaction. Confident, technical, restrained. Minimal outline illustrations for abstract concepts. Best when the product *is* the proof.
- **B · Editorial / Workspace** — calm and intellectual. Off-white or dual-theme surfaces, earthy or cool neutrals, editorial mockups and floating UI cards over soft gradients rather than literal screenshots. Restraint is the brand. Best when the feeling (focus, calm, control) is the sell.
- **C · Commerce / Brand** — full-bleed lifestyle photography as texture, darkened so text stays readable, with product UI floating inside rounded cards mid-page. Dramatic, emotional, outcome-led. Best when you're selling a transformation, not a feature.

---

## 1. Type

**Hierarchy is a strict 3-tier system**, consistent across all archetypes:

The hero headline is always massive — `64–96px`, bold/heavy, full-width. It rarely exceeds ~10 words and breaks **deliberately for rhythm, not wrapping** (a two- or three-line break with 3–4 words per line at extreme scale). The subheadline sits at `16–20px`, regular weight, low contrast — it qualifies, it does not sell: who it's for, what it does, in 1–2 sentences. Section headers drop to `36–52px`. Feature copy is never longer than 2 lines — tight, declarative.

### Rules

- **Hero:** bold sans-serif, ≥64px, max 2 lines, left-aligned or centered.
- **Sub-copy:** 16–18px, muted, max 2 sentences, no bullet logic.
- **Section headers:** 36–52px, same family as the hero.
- **Wayfinding labels** (the "FIG 0.2" device): uppercase, monospace or small caps, used as section markers.
- **One font family.** Zero font mixing except a monospace for code or labels.

---

## 2. Colour

Follow the **design-taste** colour sense: monochrome ground (dark ~90% / light ~10% split in the hero), **one accent maximum** carried through CTAs, badges, and icons. Body text never pure white on dark / never pure black on light — pull it back ~85%. Muted secondary at ~40–50% for labels and metadata.

### Rules

- Choose a dominant background and commit to it.
- One accent colour, full stop — it appears at the moments that matter, nowhere else.
- **Separate sections by colour-shifting the surface, not by drawing lines** — a slightly lighter dark block beside a very dark one keeps the eye moving without dividers.
- Never more than **3 colour values in a single section**.
- A single inverted/contrast band is allowed as *the* moment of the page (a feature band or closing CTA) — keep it inside the system, one shade off the ground with hairline edges and a faint top spotlight, never a jarring bright slab.

---

## 3. Imagery

| Archetype | Hero visual | Treatment |
|---|---|---|
| A · Product | Real product UI screenshot, dark, cropped to the key interaction | Soft dark vignette to blend into background |
| B · Editorial | Editorial mockups, floating UI cards on soft gradients | Feels composed, not screenshot-literal |
| C · Commerce | Full-bleed lifestyle photography | Darkened 40–60% overlay so text stays readable |

### Rules

- **Hero visual:** product screenshot (software) or lifestyle background (commerce) — never stock art.
- Screenshots are darkened, shadow-wrapped, and shown at an angle or cropped to the most powerful moment. Wrap them with a low-opacity ring (`box-shadow: 0 0 0 1px` at ~10% ink) for edge definition.
- Use images to **separate sections**, not to decorate text.
- Illustrations are single-colour (outline or white) on dark — never full-colour mid-page.
- **Aspect-ratio discipline:** hero 16:9 or full-viewport; feature images 4:3 in cards; never portrait in desktop view.
- Every image must have a reason. If it doesn't show the product or evoke the outcome, remove it.

---

## 4. Animation

Defer to **design-taste** for easing and duration (`--ease-out: cubic-bezier(.22,1,.36,1)`, micro 150–200ms, reveals 500–800ms). The LP-specific patterns:

- **Hero animation — pick exactly one:** a word-ticker loop (a vertical flip cycling through values), scroll parallax on the hero visual, or live-typed content (a blinking caret implying a real, writing canvas). Never all three.
- **Section entries:** fade-up — `translateY: 24px → 0`, `opacity: 0 → 1` — staggered `100–150ms` per element, triggered on scroll-into-view.
- Never animate background colour or major layout shifts. Animation = entrance only.
- Logo/social-proof carousels auto-scroll on an infinite loop.
- `will-change: transform` on scroll-triggered elements.
- **Always** implement `prefers-reduced-motion` — collapse to instant show, and force pre-reveal (`opacity: 0`) elements visible.

---

## 5. Hover

Defer to **design-taste**'s hover idioms. LP specifics:

- **Primary CTA:** background lightens/darkens 10–15% (+ optional `scale(1.02)`) — never change shape or colour family.
- **Secondary CTA:** border/edge opacity increases + a subtle surface fill — clearly distinct from primary.
- **Cards:** lift, don't grow — `translateY(-2px)` + shadow `0 → 4px 16px rgba(0,0,0,.3)`.
- **Nav links:** low-opacity ink pill (~8%), pill radius.
- Baseline `transition: all 0.2s ease`. Faster than 150ms feels jarring; slower than 250ms feels sluggish.
- Interactive icon buttons (arrows, play): rotate `15–20°` on hover.
- Never hover-animate text to a colour that *reduces* contrast.

---

## 6. Content — the narrative arc

The order is the persuasion. It holds across all three archetypes:

1. **Bold claim** — a category-defining statement, not a feature description.
2. **Qualifier** — 1–2 plain sentences: who it's for, what it does.
3. **Social-proof anchor** — logos or a number with context, early (not "33,000" but "33,000 product teams").
4. **Feature walkthrough** — 4–6 sections, each a headline + short copy + visual, told as a story arc, not a feature list.
5. **Outcome proof** — a customer quote or mini case study. Always a named person, a real company, a photo.
6. **Final CTA** — simple, low-pressure ("Get started" / "Start for free").

### Copy principles

- Headlines are **action outcomes**, not features ("Make product operations self-driving", not "Automation features").
- No adjective stacking — one strong noun beats three adjectives.
- Paragraphs max 3 lines. Cut ruthlessly.
- CTAs are 2–4 words, present tense ("Start for free", "Get started").
- Secondary CTAs are curiosity-driven ("See how it works", "Why we built this").

---

## 7. Structure

```
[NAV] ───────── Logo left · links center · CTA right (outline or gradient-border filled)
[HERO] ──────── Full viewport
   Badge/label (small, top of copy)
   H1 — the claim (massive)
   Subheadline — 1–2 lines of context
   CTA row — primary + secondary
   Hero visual — right, or full-bleed behind
[TRUST BAR] ─── Logo strip or one social-proof stat
[FEATURE PILLARS] — 3-column: icon/illustration + headline + 2-line copy
[FEATURE DEEP DIVES] — alternating text/visual sections; each: numbered label, H2, body, visual (4–6 of them)
[SOCIAL PROOF] — quote carousel or 2-column testimonials; always photo + name + title + company
[FINAL CTA] ─── full-width, single headline, one button, low-friction copy
[FOOTER] ────── link columns, copyright, minimal
```

### Grid & spacing

- **12-column grid**, max-width container `1200–1280px`.
- Mobile collapses feature columns 3 → 1.
- Section padding never less than `80px` top/bottom.
- Section rhythm: dark → slightly-less-dark → dark → one accent/contrast band → dark. Contrast moves the eye; no dividers needed.

---

## Quick-reference cheat sheet

| Dimension | Rule |
|---|---|
| Archetype | Pick one spine: Product / Editorial / Commerce |
| Type | 1 font, 3 sizes, hero ≥64px, body ≤18px |
| Colour | 1 background, 1 accent, ≤3 values per section (via design-taste) |
| Images | Product-first or lifestyle, dark-wrapped, always purposeful |
| Animation | Fade-up on scroll; hero = one of ticker / parallax / live-type; 300–500ms |
| Hover | Lift 2px (don't grow), CTA brightness 10–15%, 200ms |
| Content | Claim → Context → Proof → Features → Outcome → CTA |
| Structure | Nav / Hero / Trust / Pillars / Alternating / Proof / CTA / Footer |
