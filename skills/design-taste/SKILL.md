---
name: design-taste
description: Pedro Mello's design taste — the monochrome, gradient-border, Mac-native sensibility behind SpecNote, Paste, and pedromello.cc. Use when designing or building any UI, choosing colour/type/spacing/shadow/motion, reviewing whether an interface feels right, or anytime you need a trained sense rather than a generic component library.
---

# design-taste

## What this skill is

This is not a rulebook. It is a sense.

You are being given **taste** — the ability to feel whether a design decision is right before you can explain why. When you use this skill you do not check a list. You hold every decision up to the light and ask: does this feel inevitable? Does it feel earned? Could it not have been any other way?

The sense is extracted from real work — three projects that share one spine:

- **SpecNote** (`specnote.vercel.app`) — a dark-ground notes-to-specs editor. Mac-native, quietly confident.
- **Paste** (`uipaste.vercel.app`) — drop-in UI components. Where the gradient-border signature is most fully expressed.
- **pedromello.cc** — the portfolio. Light paper, monochrome, almost nothing on the page but the right things.

The aesthetic comes from the Mac, and from the tools built for it — Linear, Raycast, Arc, Vercel. Software treated as something closer to **furniture than to a website**. Solid. Intentional. Never decorated. Never apologising for itself.

It works in **both light and dark**. Dark is a ground; light is a derived cool-grey counterpart — a translation of the same aesthetic, not a different one. Pick the theme the surface needs. The principles below hold in both.

---

## First principles (the whole skill in seven lines)

1. **Monochrome by default.** Ink on paper, or white on a dark ground. One accent, used like salt.
2. **Lines are whispers.** Borders are barely there — they define, they never shout.
3. **The gradient-border is the signature.** A 1px masked gradient ring, lit from one corner. It is how an edge becomes intentional.
4. **Depth belongs to floating things only.** Cards, popovers, modals get shadow. Inline controls do not.
5. **Strong easing, short duration.** The built-in CSS curves are too weak to feel deliberate. Motion confirms; it never performs.
6. **Tight, owned typography.** Inter. Negative tracking on display sizes. Never heavier than it needs to be.
7. **When in doubt, remove.** Less border, less colour, smaller text, shorter animation, fewer things.

---

## The signature: the gradient-border

This is the most identifiable thing in the work. Not a flat 1px border — a **1px gradient ring** painted as a masked pseudo-element so it sits exactly on the element's radius without disturbing a translucent or backdrop-blurred fill underneath. Lit from one corner (`to top left` is the default), it reads like rim light catching an edge.

The ring colour ramps through neutrals — never pure white, never a single flat grey:

- **Dark:** `neutral-700 → neutral-800 → neutral-600` (`#404040 → #262626 → #525252`)
- **Light:** `neutral-300 → neutral-400 → neutral-300` (`#d4d4d4 → #a3a3a3 → #d4d4d4`), softened so it stays visible on white without becoming a hard line.

The canonical implementation (Tailwind v4 utility, from Paste):

```css
@utility gradient-border {
  position: relative;
  &::before {
    content: "";
    position: absolute;
    inset: 0;
    border-radius: inherit;             /* follows the host's radius exactly */
    padding: var(--gradient-border-width, 1px);
    background: linear-gradient(
      var(--gradient-border-direction, to top left),
      var(--gradient-border-from, transparent),
      var(--gradient-border-via, var(--gradient-border-to, transparent)),
      var(--gradient-border-to, transparent)
    );
    /* paint only the 1px ring, not the fill */
    -webkit-mask:
      linear-gradient(#fff 0 0) content-box,
      linear-gradient(#fff 0 0);
    -webkit-mask-composite: xor;
    mask-composite: exclude;
    pointer-events: none;
  }
}
```

Usage reads like Tailwind's own gradient API:

```html
<button class="gradient-border gradient-border-to-tl
               gradient-border-from-neutral-300 gradient-border-via-neutral-400 gradient-border-to-neutral-300
               dark:gradient-border-from-neutral-700 dark:gradient-border-via-neutral-800 dark:gradient-border-to-neutral-600
               rounded-lg bg-transparent px-4 py-2 text-sm font-medium">
  Get started
</button>
```

Use the gradient-border for: primary buttons, the chat/command surface, elevated cards, any edge you want to feel deliberate. Drop the element's own `border` when you use it — the ring replaces it. When you need the ring to follow the theme, drive it from a single token (see `--btn-edge` below) instead of pinning it to dark neutrals.

---

## The colour sense

Colour is used the way a good chef uses salt — not to flavour everything, but to make the right thing land. **One accent. One moment.** The rest is ink at different opacities over a quiet surface.

**Dark is the ground**, not a theme. The screen at night: surface nearly black, content one shade off, elevated panels a breath lighter. The deepest dark (SpecNote) pulls its whites through `lch()` with a faint blue-grey cast (hue `272`) so the whole surface feels cool and resolved rather than flatly grey.

**Light is the derived counterpart.** Cool near-white paper, ink that is never pure black (`#18181b`, not `#000`), the same restraint inverted. The portfolio lives here: `#fcfcfc` paper, `#1a1a1a` ink, almost nothing else.

Body text is **never pure white on dark, never pure black on light** — pull it back to ~85–90% so it stops vibrating. Secondary text drops further; muted metadata further still. The hierarchy is built from opacity, not from new hues.

```
                     LIGHT                         DARK
Background / paper   #fcfcfc                        #090909   (or #0a0a0a / #09090b)
Content surface      #fafafa                        #0f0f11
Elevated surface     #ffffff                        #1a1a24   (or #131316)
Hover surface        #f2f2f2                        #141414   (or #252627)

Ink (primary)        #18181b                        lch(100 0 272) → #f4f4f8
Ink-soft (secondary) #3f3f46                        lch(90 1 272)  → #e2e3e8
Muted (tertiary)     #71717a                        lch(60 1 272)  → #8a8d96
Disabled             #a1a1aa                        lch(34 1 272)  → #515459
```

Accent is a single colour, carried through one or two moments (a CTA, a link underline, a status dot) — never spread across the page. Status colours are the only non-neutral hues, and they appear only when something has a status: error `#ff6b6b` / `#d83a3f`, success `#6bcb77` / `#2f9e5b`, warning `#ffd93d` / `#b07d00`. The one warm, human exception is an avatar/identity accent: `lch(55 60 50)` — a warm amber for people.

---

## The line sense

Borders are whispers. They give a card an edge, a field a seam — they never draw attention.

```
                  LIGHT                       DARK
Subtle line       rgba(17,17,24,0.08)         rgba(255,255,255,0.08)
Default line      rgba(17,17,24,0.12)         rgba(255,255,255,0.12)
Strong line       rgba(17,17,24,0.20)         rgba(255,255,255,0.22)
```

Set the *subtle* line as the global default border colour, and only step up to *strong* where an element must hold its own (a hovered card, a table edge, a blockquote rule). For anything that should feel deliberately edged — a button, a floating panel — reach for the **gradient-border** instead of a flat line. Use a flat line for seams; use the gradient ring for intent.

---

## The elevation sense

Depth belongs to **floating things only** — popovers, cards that lift, modals. A flat inline control never casts a shadow. The system is a small, named ladder, paired with a hairline inset ring so an elevated surface reads against a near-black (or near-white) ground without a hard border.

```
            DARK                                                    LIGHT
xs    0 1px 2px rgba(0,0,0,.4)                                 0 1px 1px rgba(17,17,24,.04), 0 1px 2px rgba(17,17,24,.05)
sm    0 2px 6px rgba(0,0,0,.45)                                0 1px 2px rgba(17,17,24,.05), 0 2px 6px rgba(17,17,24,.06)
pop   0 12px 32px rgba(0,0,0,.55), 0 2px 8px rgba(0,0,0,.4)    0 1px 2px rgba(17,17,24,.04), 0 8px 24px rgba(17,17,24,.10), 0 18px 44px rgba(17,17,24,.10)
modal 0 20px 60px rgba(0,0,0,.6),  0 8px 24px rgba(0,0,0,.45)  0 2px 4px rgba(17,17,24,.05), 0 14px 32px rgba(17,17,24,.12), 0 30px 64px rgba(17,17,24,.16)

ring-inset (always paired with pop/modal)
      inset 0 0 0 1px rgba(255,255,255,.05)                    inset 0 0 0 1px rgba(17,17,24,.04)
```

```css
.shadow-pop   { box-shadow: var(--shadow-pop),   var(--ring-inset); }
.shadow-modal { box-shadow: var(--shadow-modal), var(--ring-inset); }
```

A card at rest sits on `pop`. On hover it doesn't grow — it **lifts 2px** and the shadow deepens. That single idiom (`translateY(-2px)` + a heavier shadow) is how everything says "this floats."

---

## The button sense

Buttons have **no solid fills**. There are two tiers and nothing else:

**Primary** — a transparent face with the **metallic gradient edge**. The edge is a 335° ramp that reads as top-lit rim light, fed into the gradient-border ring through one token so it follows the theme:

```css
/* dark: lighter-than-surface so it reads as rim light */
--btn-edge: linear-gradient(335deg, #404040, #262626 49%, #404040);
/* light: a soft grey bevel, darker than the white face so the edge stays visible */
--btn-edge: linear-gradient(335deg, #d4d4d4, #a3a3a3 49%, #d4d4d4);

.btn-primary {
  --gradient-border: var(--btn-edge);  /* drives the ring */
  background: transparent;
  color: var(--ink);
}
.btn-primary:hover  { background: var(--surface-hover); }
.btn-primary:active { transform: translateY(1px); }   /* presses 1px down */
```

**Secondary** — a ghost. Transparent, no edge, revealed only by a faint surface fill on hover. Or a flat *surface chip*: a plain elevated face with a hairline, for neutral controls that need definition without the primary's gradient edge.

Every control presses **1px down** on `:active` (`translateY(1px)`). Every control feels heard. Buttons get `~7px` horizontal / `~4px` vertical padding asymmetry — they need breathing room on the sides more than top and bottom — `10px` radius, `13px` Inter `500`. No `box-shadow` on buttons; shadows belong to cards.

---

## The typography sense

**Inter Variable.** Always. On a Mac it pairs with SF Pro Display as fallback, and together they produce text that feels native to the machine — not designed, just correct. A monospace (`SF Mono` / `Geist Mono`) appears only for code and for the uppercase wayfinding label (the `FIG 0.2` device).

The scale is tight and purposeful:

- `11px` / `500` — captions, axis labels, metadata. The quietest voice. Never go below this.
- `12px` / `500` — secondary UI labels, property names.
- `13px` / `500` — the workhorse: nav items, button text, sidebar labels. Trust the font: line-height normal, tracking normal.
- `14px` / `550` — list items, dense rows. Tracking `-0.1px` — precision without austerity.
- `19px` / `600` — section headings. The only place tracking opens up (`+0.05px`).
- `24px+` / `600` — titles. Tracking goes tight and negative (`-0.016em` to `-0.038em`) — assertive, owned. Display/hero sizes push to `clamp(2.6rem, 7.2vw, 5rem)` at weight `~640`, tracking `-0.038em`, line-height `~0.98`.

Rules that always hold: never weight `700` — `640` is the loudest this aesthetic speaks. Headings get `text-wrap: balance` (no lonely last word); body copy gets `text-wrap: pretty` (no orphans). Numbers in metrics use `font-variant-numeric: tabular-nums`. Always `-webkit-font-smoothing: antialiased`.

---

## The spacing & radius sense

The grid is `4px`. Every spacing decision snaps to it, but the rhythm is musical, not mechanical: tight beats live *inside* components (`2 / 4 / 6px`), open beats live *between* them (`8 / 12 / 16px`).

The card is the anchor unit: `32px` padding desktop → `24px` tablet → `16px` mobile. Rounder at rest, tighter under constraint.

Radius vocabulary: `4px` inputs · `6px` text tags · `8px` cards/panels/dropdowns · `10px` buttons/pills · `12–14px` badges/avatars · `9999px` rails and pure pills. Don't mix more than three radius values in one component.

---

## The motion sense

Animation does one thing: it **confirms**. It gives mass to things that appear and disappear so the interface feels like a physical object. It does not entertain.

The built-in CSS curves are too weak to feel intentional. Use these:

```css
--ease-out:    cubic-bezier(0.22, 1, 0.36, 1);    /* entrances — launches fast, settles with authority */
--ease-spring: cubic-bezier(0.34, 1.56, 0.64, 1); /* fills, pops — overshoots, implies physical tension */
--ease-in-out: cubic-bezier(0.77, 0, 0.175, 1);   /* movement — tickers, drawers */
--ease-drawer: cubic-bezier(0.32, 0.72, 0, 1);    /* panels that carry weight as they slide */
```

Duration is always shorter than you think: `150–200ms` micro-interactions, `~360ms` for an enter, `500ms` for a full card mount, `~900ms` only for a weighty fill. If you're considering 1 second for anything interactive, halve it.

The vocabulary in the work:

- **rise / fade-in-up** — content enters from `~6–24px` below, opacity 0→1. The default entrance.
- **pop-in** — popovers scale from `0.96` (never `0`, which feels like it spawns) paired with an `origin-*`, so they grow out of the control they belong to.
- **stagger** — when a list appears, each item offsets by `80–120ms`. A cascade that feels alive without being theatrical.
- **lift** — the hover idiom: `translateY(-2px)` + a deeper shadow.

What **never** animates: layout shifts, text content changes, error messages. Those are immediate — delay on an error is a betrayal of trust.

`prefers-reduced-motion` is **the default fallback, not an afterthought.** Everything that animates must also work perfectly still — and any element hidden pre-reveal (`opacity: 0`) must be forced visible when motion is reduced, or a motion-averse visitor gets stuck staring at nothing.

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
  .reveal { opacity: 1; transform: none; }
}
```

### The judgment behind the motion

Before *how*, decide *whether* — and that is a taste call, not a technical one:

- **Frequency governs everything.** The more often a thing is seen, the shorter and subtler it must be — and past a point, it shouldn't move at all. A command palette opened a hundred times a day has no open animation; a once-in-a-lifetime onboarding moment can afford delight. Speed where it's repeated; delight where it's rare.
- **Every animation needs a reason.** Orient, give feedback, show a relationship, or prevent a jarring jump. "It looks cool" is not a reason for something seen often.
- **Perceived performance is real performance.** A faster spinner makes a load *feel* faster though nothing changed; `ease-out` feels quicker than `ease-in` at the same duration because the user sees movement immediately. Optimise the feeling.
- **Asymmetric timing.** Slow where the user is deciding, fast where the system is responding — a hold-to-confirm fills deliberately, but releases instantly.
- **Match the motion to the mood.** A playful product can be bouncier; a dashboard should be crisp and fast. The easing, the duration, and the visual design should feel like one cohesive personality — when they're in harmony, the whole thing feels considered.
- **Unseen details compound.** Most of this no one consciously notices. That is the point: the aggregate of invisible correctness is what makes an interface feel right without anyone being able to say why. Beauty is leverage — people choose tools by the whole experience, not the feature list.

For the full mechanics — the should-it-animate framework, easing-by-type, durations, springs, the named-pattern vocabulary — see the **css-animations-hover** skill.

---

## The approach

When you use this skill to design or build, do not start with components. Start with the feel. Ask, in order:

1. What is the one thing this needs to communicate?
2. What is the minimum surface needed to communicate it?
3. What is the lightest colour that works?
4. What is the shortest animation that confirms it?
5. What would I remove if I had to remove one more thing?

The direction is always the same: clarity. Less. The thing that was always there, now visible. The Mac doesn't try to impress you — it tries to disappear so you can work. Build that.

---

## Quick-reference tokens

```css
/* ── Light ─────────────────────────────────────────── */
:root {
  --paper: #fcfcfc;  --canvas: #fafafa;  --surface: #ffffff;  --surface-hover: #f2f2f2;
  --ink: #18181b;    --ink-soft: #3f3f46; --muted: #71717a;   --disabled: #a1a1aa;
  --line: rgba(17,17,24,.08); --line-strong: rgba(17,17,24,.12); --line-stronger: rgba(17,17,24,.20);
  --gb-from: #d4d4d4; --gb-via: #a3a3a3; --gb-to: #d4d4d4;
  --btn-edge: linear-gradient(335deg, #d4d4d4, #a3a3a3 49%, #d4d4d4);
  --shadow-pop: 0 1px 2px rgba(17,17,24,.04), 0 8px 24px rgba(17,17,24,.10), 0 18px 44px rgba(17,17,24,.10);
  --ring-inset: inset 0 0 0 1px rgba(17,17,24,.04);
}
/* ── Dark (the ground) ─────────────────────────────── */
.dark {
  --paper: #090909;  --canvas: #0f0f11;  --surface: #1a1a24;  --surface-hover: #252627;
  --ink: #f4f4f8;    --ink-soft: #e2e3e8; --muted: #8a8d96;   --disabled: #515459;
  --line: rgba(255,255,255,.08); --line-strong: rgba(255,255,255,.12); --line-stronger: rgba(255,255,255,.22);
  --gb-from: #404040; --gb-via: #262626; --gb-to: #525252;
  --btn-edge: linear-gradient(335deg, #404040, #262626 49%, #404040);
  --shadow-pop: 0 12px 32px rgba(0,0,0,.55), 0 2px 8px rgba(0,0,0,.4);
  --ring-inset: inset 0 0 0 1px rgba(255,255,255,.05);
}

/* ── Shared ────────────────────────────────────────── */
--font-sans:  "Inter", "SF Pro Display", ui-sans-serif, system-ui, sans-serif;
--font-mono:  "Geist Mono", "SF Mono", ui-monospace, monospace;

/* type scale */ 11 · 12 · 13 · 14 · 16 · 19 · 24px  /* weights 400 · 500 · 550 · 600 · 640 */
/* spacing   */ 4px grid · card pad 32/24/16
/* radius    */ 4 · 6 · 8 · 10 · 12 · 14 · 9999px
/* easing    */ --ease-out: cubic-bezier(.22,1,.36,1); --ease-spring: cubic-bezier(.34,1.56,.64,1); --ease-in-out: cubic-bezier(.77,0,.175,1);
/* duration  */ micro 150–200ms · enter 360ms · mount 500ms · fill 900ms · stagger 80–120ms
/* status    */ error #ff6b6b/#d83a3f · success #6bcb77/#2f9e5b · warning #ffd93d/#b07d00 · avatar lch(55 60 50)
```

---

## Lineage & credits

This taste sits in the lineage of Linear, Raycast, Arc, and Vercel, and the tokens are pulled from real work — SpecNote, Paste, and pedromello.cc. The motion judgment builds on Emil Kowalski's design-engineering writing — [animations.dev](https://animations.dev/) — which is also where the strong easing curves come from.
