# Animation vocabulary

A glossary of common animation patterns. Use these names to describe precisely what you want when prompting an agent — "make it *pop in* with a *spring*, *origin-aware*, and *stagger* the list" carries far more intent than "animate it nicely."

> Vocabulary and many of the motion principles in this repo build on Emil Kowalski's design-engineering work — [animations.dev](https://animations.dev/). The terms themselves are the shared language of the field; this is a curated, agent-ready reference.

---

## Entrances & exits — how elements appear and disappear

- **Fade in / fade out** — appear/disappear by changing opacity.
- **Slide in** — enter by sliding from off-screen (left, right, top, bottom).
- **Scale in** — grow from smaller to full size, usually paired with a fade.
- **Pop in** — appear with a slight overshoot, like it bounces into place.
- **Reveal** — content uncovered gradually, often via `clip-path` or `mask`.
- **Enter / exit** — the animation an element plays when added to / removed from the screen.

## Sequencing & timing — coordinating multiple elements

- **Keyframes** — defined points (0%, 50%, 100%) the browser fills between.
- **Interpolation / tween** — generating the in-between frames so motion is continuous.
- **Stagger** — animate several items one after another with a small delay each, creating a cascade.
- **Orchestration** — deliberately timing multiple animations so they read as one coordinated motion.
- **Delay** — time before an animation starts.
- **Duration** — how long an animation takes.
- **Fill mode** — whether an element keeps its first/last frame's styles before/after the animation (e.g. `forwards`).
- **Stepped animation** — divided into discrete steps, like a countdown.

## Movement & transforms — position, size, angle

- **Translate** — move along the X or Y axis.
- **Scale** — bigger or smaller (also scales children).
- **Rotate** — spin around a point.
- **Skew** — slant along an axis, shearing out of the rectangle.
- **3D tilt / flip** — rotate in 3D (`rotateX` / `rotateY`) for depth.
- **Perspective** — how strong the 3D effect looks; lower exaggerates depth.
- **Transform origin** — the anchor point a scale/rotation grows or spins from.
- **Origin-aware animation** — an element animates out of its trigger (a popover growing from the button that opened it) instead of from its own center, which is the CSS default.

## Transitions between states — connecting one state/view to another

- **Crossfade** — one element fades out as another fades in, same spot.
- **Continuity transition** — keeps the user oriented by visually connecting before and after.
- **Morph** — one shape smoothly becomes another (e.g. Dynamic Island).
- **Shared element transition** — an element travels and transforms between positions (a thumbnail expanding into a card).
- **Layout animation** — when size/position changes, it animates to the new spot instead of snapping.
- **Accordion / collapse** — a section smoothly expands/collapses its height.
- **Direction-aware transition** — content slides one way going forward, the opposite going back.

## Scroll — motion tied to scrolling or navigation

- **Scroll reveal** — elements fade/slide into place as they enter the viewport.
- **Scroll-driven animation** — progress tied directly to scroll position.
- **Parallax** — background and foreground move at different speeds, creating depth.
- **Page transition** — plays when navigating between pages/routes.
- **View transition** — the browser morphs between two states/pages, connecting shared elements.

## Feedback & interaction — responding to the user

- **Hover effect** — visual change when the cursor is over an element.
- **Press / tap feedback** — a subtle scale-down on click, so it feels physical.
- **Hold to confirm** — a progress effect that fills while the user holds.
- **Drag** — moving an element by grabbing it, often with release momentum.
- **Drag to reorder** — rearranging list items while others shift to make room.
- **Swipe to dismiss** — dragging an element off-screen to close it.
- **Rubber-banding** — resistance and snap-back when dragging past a boundary (iOS overscroll).
- **Shake / wiggle** — a quick jitter signaling an error or rejected input.
- **Ripple** — a circle expanding from the tap point, confirming the press.

## Easing — how speed changes over an animation

- **Easing** — the rate an animation speeds up or slows down.
- **Ease-out** — fast start, slow end. The default for most UI and anything responding to the user.
- **Ease-in** — slow start, fast end. Usually avoided; feels sluggish.
- **Ease-in-out** — slow, fast, slow. For elements already on screen moving A → B.
- **Linear** — constant speed. Avoid for UI; reserve for spinners and marquees.
- **Cubic-bezier** — a custom curve for precise control.
- **Asymmetric easing** — accelerates and decelerates at different rates; feels more alive than a symmetric curve.

## Spring animations — physics instead of fixed duration

- **Spring** — motion driven by physics (tension, mass, damping) rather than a set duration.
- **Stiffness / tension** — how strongly the spring pulls to target; higher feels snappier.
- **Damping** — how quickly it settles; lower means more bounce.
- **Mass** — how heavy it feels; more mass is slower.
- **Bounce** — a spring that overshoots and settles; keep subtle (0.1–0.3).
- **Perceptual duration** — how long a spring *feels* finished, even while micro-settling.
- **Momentum** — motion carrying velocity, especially after a drag.
- **Velocity** — speed and direction; a spring carries it into the next animation when interrupted.
- **Interruptible animation** — can be smoothly redirected mid-flight instead of finishing first.

## Looping & ambient motion — runs on its own

- **Marquee** — content scrolling continuously in a loop.
- **Loop** — repeats a set number of times or infinitely.
- **Alternate (yoyo)** — plays forward then reverses each iteration.
- **Orbit** — an element circling another in a continuous path.
- **Pulse** — a gentle repeating scale/opacity change to draw attention.
- **Float** — a gentle continuous up-and-down drift that makes a static element feel alive.
- **Idle animation** — subtle motion while an element waits to be interacted with.

## Polish & effects — the small touches

- **Blur** — softens an element or masks tiny imperfections in a transition.
- **Clip-path** — clipping to a shape, for reveals, masks, and before/after sliders.
- **Mask** — hide/reveal parts of an element using a shape or gradient (soft, fadeable edges).
- **Before / after slider** — a draggable divider that wipes between two overlaid images.
- **Line drawing** — an SVG path that draws itself in, like an invisible pen.
- **Text morph** — text animating character by character when it changes.
- **Skeleton / shimmer** — a placeholder with a moving sheen shown while content loads.
- **Number ticker** — digits rolling or counting up to a value.
- **Tabular numbers** — fixed-width digits so numbers don't shift as they change. Essential for tickers, timers, counters.
- **Typewriter** — text appearing one character at a time.

## Performance — what keeps motion smooth

- **Frame rate (FPS)** — frames per second; 60fps is the baseline, 120fps on newer displays.
- **Jank** — visible stutter when the browser drops frames.
- **Dropped frame** — a frame missed its draw deadline, causing a hitch.
- **Compositing** — the GPU moves/fades an element on its own layer without redoing layout or paint.
- **will-change** — a hint that an element is about to animate, so it's promoted to its own layer ahead of time.
- **Layout thrashing** — animating `width`/`height`/`top`/`left` forces layout recalculation every frame.

## Principles to know — when and how to animate

- **Purposeful animation** — motion should orient, give feedback, or show relationships, not just decorate.
- **Anticipation** — a small wind-up in the opposite direction before a move, hinting what's about to happen.
- **Follow-through** — parts keep moving and settle slightly after the main motion stops, adding weight.
- **Squash & stretch** — deforming as it moves to convey weight, speed, flexibility.
- **Perceived performance** — the right animation makes an interface *feel* faster, even when it isn't.
- **Frequency of use** — the more often a user sees an animation, the shorter and subtler it must be.
- **Spatial consistency** — animate so an element keeps its identity and position across states.
- **Hardware acceleration** — animating `transform` and `opacity` lets the GPU keep motion smooth.
- **Reduced motion** — respect `prefers-reduced-motion`: tone down or remove movement, keep comprehension-aiding fades.
