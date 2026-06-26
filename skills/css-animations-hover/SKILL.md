---
name: css-animations-hover
description: A complete, practical reference for CSS animations, transitions, transforms, and hover effects — a decision framework (should it animate? which easing? how fast?), keyframes, transitions, staggering, cubic-bezier easing, springs, will-change, performance, and a full animation vocabulary. Use when writing CSS motion by hand, deciding whether/how something should animate, debugging janky animation, or teaching how a transition works. Pairs with the design-taste skill for taste-level judgment.
---

# css-animations-hover

A from-scratch reference for motion in pure CSS — every concept paired with real, copy-ready code. This skill covers the *mechanics and the decision framework*. For taste-level judgment — when motion should confirm vs perform, matching motion to a component's mood — defer to the **design-taste** skill. The easing curves used throughout (`cubic-bezier(0.22, 1, 0.36, 1)` for entrances, `cubic-bezier(0.34, 1.56, 0.64, 1)` for spring) come from there.

All colour examples use neutral tokens (`--accent`, `--ink`, `rgba(0,0,0,…)` shadows) so they drop into any palette.

**See also [VOCABULARY.md](./VOCABULARY.md)** — a glossary of named animation patterns (stagger, origin-aware, crossfade, spring, rubber-banding…) for describing precisely what you want.

> The decision framework and several principles below build on Emil Kowalski's design-engineering work — [animations.dev](https://animations.dev/).

## Table of contents
0. Before you animate — the decision framework
1. What is a CSS animation?
2. `@keyframes` — defining motion
3. The `animation` property — applying motion
4. `animation-delay` — staggering
5. `transition` — smooth state changes
6. `transform` — moving elements
7. `will-change` — GPU performance hint
8. `:hover` — triggers
9. `cubic-bezier` — custom easing
10. `::before` / `::after` — animated layers
11. A complete worked example
12. Cheat sheet
13. Review checklist

---

## 0. Before you animate — the decision framework

The hardest part of animation isn't the CSS — it's deciding whether to animate at all, and with what. Answer these four questions, in order, before writing any motion code.

### 1 · Should this animate at all?

Frequency decides. The more often a user sees it, the less it should move.

| Frequency | Decision |
|---|---|
| 100+ times/day (keyboard shortcuts, command palette) | **No animation. Ever.** |
| Tens of times/day (hover, list navigation) | Remove or drastically reduce |
| Occasional (modals, drawers, toasts) | Standard animation |
| Rare / first-time (onboarding, success, celebration) | Can add delight |

**Never animate keyboard-initiated actions** — they repeat hundreds of times a day, and motion makes them feel slow and disconnected. (Raycast has no open/close animation. That is the correct call for something opened all day.)

### 2 · What is the purpose?

Every animation needs an answer to "why does this move?" Valid ones: **spatial consistency** (a toast enters and exits the same edge, so swipe-to-dismiss feels right), **state indication**, **explanation**, **feedback** (a button confirms it heard the press), **preventing a jarring change** (things appearing from nothing feel broken). If the only answer is "it looks cool" and it's seen often — don't.

### 3 · What easing?

```
Entering or exiting?      → ease-out   (starts fast, feels responsive)
Moving / morphing onscreen? → ease-in-out (natural accel/decel)
Hover / colour change?    → ease
Constant motion (marquee, spinner)? → linear
Default                   → ease-out
```

Use **strong custom curves** — the built-in CSS easings are too weak to feel intentional:

```css
--ease-out:    cubic-bezier(0.22, 1, 0.36, 1);   /* or (0.23, 1, 0.32, 1) */
--ease-in-out: cubic-bezier(0.77, 0, 0.175, 1);
--ease-drawer: cubic-bezier(0.32, 0.72, 0, 1);   /* iOS-like drawer */
```

**Never `ease-in` on UI.** It delays the initial movement — the exact moment the user is watching most closely — so a 300ms `ease-in` dropdown *feels* slower than a 300ms `ease-out` one.

### 4 · How fast?

| Element | Duration |
|---|---|
| Button press feedback | 100–160ms |
| Tooltips, small popovers | 125–200ms |
| Dropdowns, selects | 150–250ms |
| Modals, drawers | 200–500ms |
| Marketing / explanatory | Can be longer |

**Keep UI animations under 300ms.** Faster reads as more responsive — and perception is the point: a quicker spinner makes loading *feel* faster even when the load time is identical.

### Springs vs transitions vs keyframes

- **CSS transitions** can be interrupted and retargeted mid-flight — best for anything triggered rapidly (toasts, toggles). **Keyframes restart from zero** — avoid for dynamic UI.
- **Springs** (physics: stiffness, damping, mass) feel alive and carry velocity when interrupted — best for drags, gestures, and "alive" elements like a Dynamic Island. Keep `bounce` subtle (0.1–0.3); avoid it in most professional UI.
- **`transform` and `opacity` only.** They skip layout and paint and run on the GPU. Animating `width`/`height`/`top`/`left`/`margin` triggers layout every frame (jank).

### Two rules worth memorising

- **Never animate from `scale(0)`.** Nothing in the real world appears from nothing. Start at `scale(0.95)` + `opacity: 0`.
- **Make popovers origin-aware.** A popover should scale from its trigger, not its center (`transform-origin: var(--radix-popover-content-transform-origin)`). Modals are the exception — they stay centered.

The modern, JS-free way to animate entry:

```css
.toast {
  opacity: 1; transform: translateY(0);
  transition: opacity 400ms var(--ease-out), transform 400ms var(--ease-out);
  @starting-style { opacity: 0; transform: translateY(100%); }
}
```

---

## 1. What is a CSS animation?

A CSS animation lets an element change from one style to another over time — without JavaScript. There are two tools:

| Tool | When to use |
|------|-------------|
| `animation` | Runs automatically, can loop, complex multi-step motion |
| `transition` | Only runs when a state changes (e.g. hover), single step |

---

## 2. `@keyframes` — defining motion

`@keyframes` is where you define WHAT happens, as states at percentages of the timeline.

```css
@keyframes animationName {
  0%   { /* start  */ }
  50%  { /* middle */ }
  100% { /* end    */ }
}
```

`from` / `to` are aliases for `0%` / `100%`:

```css
@keyframes fadeIn {
  from { opacity: 0; }
  to   { opacity: 1; }
}
```

A useful working set of keyframes:

```css
/* 1. Card entrance — slides up from below and fades in */
@keyframes revealCard {
  0%   { opacity: 0; transform: translateY(28px) scale(0.97); }
  100% { opacity: 1; transform: translateY(0)    scale(1);    }
}

/* 2. General fade + slide up — used on main content */
@keyframes fadeInUp {
  0%   { opacity: 0; transform: translateY(36px); }
  100% { opacity: 1; transform: translateY(0);    }
}

/* 3. Shimmer sweep — a light band moves across a surface */
@keyframes shimmerSweep {
  0%   { background-position: -200% center; }
  100% { background-position:  200% center; }
}

/* 4. Floating — element gently bobs up and down forever */
@keyframes float {
  0%, 100% { transform: translateY(0);    }
  50%      { transform: translateY(-8px); }
}

/* 5. Pulse ring — glowing ring expands outward and fades (uses the accent) */
@keyframes pulseRing {
  0%   { box-shadow: 0 0 0 0    color-mix(in srgb, var(--accent) 50%, transparent); }
  70%  { box-shadow: 0 0 0 12px transparent; }
  100% { box-shadow: 0 0 0 0    transparent; }
}

/* 6. Badge bounce — element scales up and back */
@keyframes bounceBadge {
  0%, 100% { transform: scale(1);    }
  50%      { transform: scale(1.15); }
}
```

---

## 3. The `animation` property — applying motion

```css
.element {
  animation-name:            revealCard;       /* which @keyframes */
  animation-duration:        0.55s;            /* one cycle */
  animation-timing-function: ease;             /* speed curve */
  animation-delay:           0.1s;             /* wait before starting */
  animation-iteration-count: 1;                /* 1 = once, infinite = loop */
  animation-direction:       normal;           /* normal / reverse / alternate */
  animation-fill-mode:       both;             /* both = apply start & end states */
  animation-play-state:      running;          /* running / paused */
}
```

Shorthand:

```css
/* name | duration | timing | delay | iterations | direction | fill-mode */
animation: revealCard 0.55s cubic-bezier(0.22, 1, 0.36, 1) 0.05s 1 normal both;
```

### `fill-mode: both` — critical for entrance animations

```css
/* Without fill-mode: both → element flashes visible before the animation starts.
   With    fill-mode: both → it holds the start state until the animation begins,
                             then holds the end state after it finishes. */
.card { animation: revealCard 0.55s ease both; }
```

### Infinite loop

```css
.illustration {
  animation: float 4s ease-in-out infinite;   /* loops forever, natural in-out curve */
}
```

---

## 4. `animation-delay` — staggering

Staggering gives each item a slightly later start so they appear in a cascade.

```css
.card { animation: revealCard 0.55s ease both; }

li:nth-child(1) .card { animation-delay: 0.05s; }
li:nth-child(2) .card { animation-delay: 0.15s; }
li:nth-child(3) .card { animation-delay: 0.25s; }
li:nth-child(4) .card { animation-delay: 0.35s; }
li:nth-child(5) .card { animation-delay: 0.45s; }
```

For out-of-sync looping (e.g. floating illustrations bobbing at different heights), offset each by a fraction of the cycle:

```css
li:nth-child(1) .illustration { animation-delay: 0s;   }
li:nth-child(2) .illustration { animation-delay: 0.8s; }
li:nth-child(3) .illustration { animation-delay: 1.6s; }
li:nth-child(4) .illustration { animation-delay: 2.4s; }
```

---

## 5. `transition` — smooth state changes

`transition` smoothly interpolates a property whenever its value changes (usually via `:hover` or `:focus`).

```css
.element { transition: property duration timing-function delay; }
```

Multiple properties, each with its own timing:

```css
.card {
  transition:
    transform    0.35s cubic-bezier(0.34, 1.56, 0.64, 1),
    box-shadow   0.35s ease,
    border-color 0.35s ease;
}
```

The difference between `animation` and `transition`:

```css
/* transition: reacts to a state change */
.card        { transition: transform 0.3s ease; }   /* HOW it moves */
.card:hover  { transform: translateY(-8px); }        /* WHERE it moves to */

/* animation: runs on its own */
.card { animation: float 4s ease-in-out infinite; }
```

---

## 6. `transform` — moving elements

`transform` changes appearance without affecting layout — the best property to animate, because it runs on the GPU and never triggers reflow.

```css
/* translate */ transform: translateY(-8px);
/* scale     */ transform: scale(0.97);  /* or 1.02, 1.05, 1.15 */
/* combine — ORDER MATTERS */
transform: translateY(-8px) scale(1.02);
transform: rotate(360deg) scale(1.1);
/* single axis */ transform: scaleX(1.01);
```

Why transforms beat `top`/`left`/`margin`:

```css
.card:hover { margin-top: -8px; }            /* BAD — layout recalculates every frame */
.card:hover { transform: translateY(-8px); } /* GOOD — GPU compositing only */
```

---

## 7. `will-change` — GPU performance hint

Tells the browser in advance a property will change, so it can promote the element to its own compositing layer.

```css
.card { will-change: transform; }
```

**Only** use it on elements that actually animate — overusing it wastes GPU memory.

---

## 8. `:hover` — triggers

Pattern: declare the `transition` on the base state, the end state in `:hover`.

```css
/* Card lift */
.card        { transition: transform 0.35s cubic-bezier(0.34, 1.56, 0.64, 1); }
.card:hover  { transform: translateY(-8px) scale(1.02); }

/* Title accent on hover */
.card .title       { transition: color 0.25s ease; }
.card:hover .title { color: var(--accent); }

/* Button lift (child of hovered card) */
.card button       { transition: transform 0.2s cubic-bezier(0.34, 1.56, 0.64, 1), box-shadow 0.2s ease; }
.card button:hover { transform: scale(1.05) translateY(-2px);
                     box-shadow: 0 6px 20px color-mix(in srgb, var(--accent) 30%, transparent); }

/* Logo spin */
.logo:hover { transform: rotate(360deg) scale(1.1); }
.logo       { transition: transform 0.5s cubic-bezier(0.34, 1.56, 0.64, 1); }

/* Nav link nudge */
.nav-link       { transition: padding-left 0.25s ease, background 0.25s ease, color 0.25s ease; }
.nav-link:hover { padding-left: 8px;
                  background: color-mix(in srgb, var(--ink) 6%, transparent);
                  color: var(--accent); }
```

### Hovering a parent to affect a child

```css
.card::before        { opacity: 0; transition: opacity 0.35s ease; }
.card:hover::before  { opacity: 1; }

.card .title         { transition: color 0.25s ease; }
.card:hover .title   { color: var(--accent); }
```

---

## 9. `cubic-bezier` — custom easing

`cubic-bezier(x1, y1, x2, y2)` defines an exact speed curve. (For *which* curve to use, see design-taste.)

```css
/* Built-ins */
ease  ease-in  ease-out  ease-in-out  linear

/* Spring / overshoot — goes past the target then settles. y1 = 1.56 > 1 creates the bounce. */
cubic-bezier(0.34, 1.56, 0.64, 1)   /* card hover lift, button hover, logo spin */

/* Snappy deceleration — fast out, smooth landing */
cubic-bezier(0.22, 1, 0.36, 1)      /* entrances (revealCard) */

/* Smooth natural */ ease-in-out     /* float, banner hover */
```

Visualising overshoot:

```
spring cubic-bezier(0.34, 1.56, 0.64, 1):

value
 1.0|        /‾\___
    |      /
 0.0|____/
    +-------------------> time
  goes PAST its target (1.56 > 1.0) then settles back
```

---

## 10. `::before` / `::after` — animated layers

Virtual elements you create with CSS alone. With `position: absolute` they become animated overlays.

### Shimmer stripe (`::before`)

```css
.card { position: relative; overflow: hidden; }

.card::before {
  content: '';
  position: absolute; top: 0; left: 0; right: 0;
  height: 3px;
  background: linear-gradient(90deg,
    var(--accent),
    color-mix(in srgb, var(--accent) 60%, #fff),
    var(--accent));
  background-size: 200% 100%;
  animation: shimmerSweep 3s linear infinite;
  opacity: 0;
  transition: opacity 0.35s ease;
}
.card:hover::before { opacity: 1; }
```

### Sheen sweep (`::after`)

```css
.card::after {
  content: '';
  position: absolute; inset: 0;
  background: linear-gradient(110deg,
    transparent 35%,
    rgba(255,255,255,0.45) 50%,
    transparent 65%);
  background-size: 200% 100%;
  background-position: 200% center;   /* start off-screen right */
  opacity: 0;
  pointer-events: none;               /* clicks pass through */
  transition: opacity 0.3s ease;
}
.card:hover::after {
  opacity: 1;
  animation: shimmerSweep 0.75s ease forwards;
}
```

### Nav left-bar indicator (`::before`)

```css
.nav-link { position: relative; }
.nav-link:hover::before {
  content: '';
  position: absolute; left: 0; top: 20%; bottom: 20%;
  width: 3px;
  background: var(--accent);
  border-radius: 0 3px 3px 0;
  animation: fadeInUp 0.2s ease both;
}
```

---

## 11. A complete worked example

A production-ready set tying it all together — a grid of cards that stagger in, lift on hover, reveal a shimmer stripe and sheen, plus floating illustrations, an animated nav, and a focus ring. Semantic class names; all colour from `--accent` / `--ink` so it drops into any theme.

```css
/* ── KEYFRAMES ── */
@keyframes revealCard  { 0% { opacity:0; transform:translateY(28px) scale(0.97);} 100%{ opacity:1; transform:translateY(0) scale(1);} }
@keyframes fadeInUp    { 0% { opacity:0; transform:translateY(36px);} 100%{ opacity:1; transform:translateY(0);} }
@keyframes shimmerSweep{ 0% { background-position:-200% center;} 100%{ background-position:200% center;} }
@keyframes float       { 0%,100%{ transform:translateY(0);} 50%{ transform:translateY(-8px);} }
@keyframes pulseRing   { 0% { box-shadow:0 0 0 0 color-mix(in srgb,var(--accent) 50%,transparent);} 70%{ box-shadow:0 0 0 12px transparent;} 100%{ box-shadow:0 0 0 0 transparent;} }
@keyframes bounceBadge { 0%,100%{ transform:scale(1);} 50%{ transform:scale(1.15);} }

/* ── CARD ENTRANCE ── */
.card {
  animation: revealCard 0.55s cubic-bezier(0.22, 1, 0.36, 1) both;
  will-change: transform;
  transition: transform 0.35s cubic-bezier(0.34, 1.56, 0.64, 1), box-shadow 0.35s ease;
}
li:nth-child(1) .card { animation-delay: 0.05s; }
li:nth-child(2) .card { animation-delay: 0.15s; }
li:nth-child(3) .card { animation-delay: 0.25s; }
li:nth-child(4) .card { animation-delay: 0.35s; }
li:nth-child(5) .card { animation-delay: 0.45s; }

/* ── CARD HOVER — LIFT ── */
.card:hover {
  transform: translateY(-8px) scale(1.02);
  box-shadow:
    0  2px  4px rgba(0,0,0,0.04),
    0 12px 32px color-mix(in srgb, var(--accent) 18%, transparent),
    0 32px 64px rgba(0,0,0,0.07);
}

/* ── TOP STRIPE (reveal on hover) ── */
.card { position: relative; overflow: hidden; }
.card::before {
  content: ''; position: absolute; top:0; left:0; right:0; height:3px;
  background: linear-gradient(90deg, var(--accent), color-mix(in srgb,var(--accent) 60%,#fff), var(--accent));
  background-size: 200% 100%;
  animation: shimmerSweep 3s linear infinite;
  opacity: 0; transition: opacity 0.35s ease;
}
.card:hover::before { opacity: 1; }

/* ── SHEEN OVERLAY ── */
.card::after {
  content: ''; position: absolute; inset: 0;
  background: linear-gradient(110deg, transparent 35%, rgba(255,255,255,0.45) 50%, transparent 65%);
  background-size: 200% 100%; background-position: 200% center;
  opacity: 0; pointer-events: none; transition: opacity 0.3s ease;
}
.card:hover::after { opacity: 1; animation: shimmerSweep 0.75s ease forwards; }

/* ── TITLE COLOR ── */
.card .title       { transition: color 0.25s ease; }
.card:hover .title { color: var(--accent); }

/* ── BUTTON HOVER ── */
.card button       { transition: transform 0.2s cubic-bezier(0.34, 1.56, 0.64, 1), box-shadow 0.2s ease; }
.card button:hover { transform: scale(1.05) translateY(-2px);
                     box-shadow: 0 6px 20px color-mix(in srgb, var(--accent) 30%, transparent); }

/* ── FLOATING ILLUSTRATIONS ── */
.illustration { animation: float 4s ease-in-out infinite; will-change: transform; }
li:nth-child(1) .illustration { animation-delay: 0s;   }
li:nth-child(2) .illustration { animation-delay: 0.8s; }
li:nth-child(3) .illustration { animation-delay: 1.6s; }
li:nth-child(4) .illustration { animation-delay: 2.4s; }

/* ── LOGO SPIN ── */
.logo       { transition: transform 0.5s cubic-bezier(0.34, 1.56, 0.64, 1); }
.logo:hover { transform: rotate(360deg) scale(1.1); }

/* ── BADGE / NOTIFICATION PULSE ── */
.badge  { animation: bounceBadge 2.5s ease-in-out infinite; }
.notice { animation: pulseRing  2.5s ease-out    infinite; }

/* ── NAV HOVER ── */
.nav-link { position: relative; transition: padding-left 0.25s ease, background 0.25s ease, color 0.25s ease; }
.nav-link:hover { padding-left: 8px; background: color-mix(in srgb, var(--ink) 6%, transparent); color: var(--accent); }
.nav-link:hover::before {
  content: ''; position: absolute; left:0; top:20%; bottom:20%; width:3px;
  background: var(--accent); border-radius: 0 3px 3px 0;
  animation: fadeInUp 0.2s ease both;
}

/* ── INPUT FOCUS ── */
input[type="text"]        { transition: box-shadow 0.3s ease, transform 0.2s ease; }
input[type="text"]:focus  { box-shadow: 0 0 0 3px color-mix(in srgb, var(--accent) 25%, transparent); transform: scaleX(1.01); }

/* ── PAGE ENTRANCE ── */
main { animation: fadeInUp 0.4s ease both; }

/* ── REDUCED MOTION (never optional) ── */
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { animation-duration: 0.01ms !important; transition-duration: 0.01ms !important; }
}
```

---

## 12. Cheat sheet

| What you want | Property | Example |
|---|---|---|
| Define motion steps | `@keyframes` | `from{opacity:0} to{opacity:1}` |
| Apply animation | `animation` | `fadeIn 0.5s ease both` |
| Loop forever | `animation-iteration-count` | `infinite` |
| Delay start | `animation-delay` | `0.2s` |
| Hold end state | `animation-fill-mode` | `both` / `forwards` |
| Smooth on state change | `transition` | `transform 0.3s ease` |
| Move without layout shift | `transform: translateY()` | `translateY(-8px)` |
| Scale up/down | `transform: scale()` | `scale(1.05)` |
| Rotate | `transform: rotate()` | `rotate(360deg)` |
| GPU hint | `will-change` | `transform` |
| Trigger on mouse over | `:hover` | `.card:hover { … }` |
| Overshoot/bounce feel | `cubic-bezier` | `cubic-bezier(0.34,1.56,0.64,1)` |
| Animated decorative layer | `::before` / `::after` | `content:''; position:absolute;` |
| Respect motion preference | `@media (prefers-reduced-motion)` | collapse durations |

---

## 13. Review checklist

Run motion code past this before shipping. Each row is a common miss and its fix.

| Smell | Fix |
|---|---|
| `transition: all` | Name the exact properties: `transition: transform 200ms ease-out` |
| `scale(0)` entry | Start from `scale(0.95)` + `opacity: 0` — nothing appears from nothing |
| `ease-in` on a UI element | Switch to `ease-out` or a strong custom curve |
| `transform-origin: center` on a popover | Anchor it to the trigger (modals stay centered) |
| Animation on a keyboard action | Remove it — these repeat all day |
| Duration > 300ms on UI | Reduce to 150–250ms |
| Hover animation with no media query | Gate it: `@media (hover: hover) and (pointer: fine)` |
| Keyframes on a rapidly-triggered element | Use transitions — they interrupt and retarget |
| Same enter and exit speed | Make exit snappier than enter (slow where the user decides, fast where the system responds) |
| Everything appears at once | Add a 30–80ms stagger between items |
| Crossfade looks like two objects | Add `filter: blur(2px)` during the transition to bridge the gap |

Review animations the next day with fresh eyes, and play them at 2–5× slowed-down speed (DevTools → Animations) — timing flaws invisible at full speed jump out.
