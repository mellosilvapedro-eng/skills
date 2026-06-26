# Design Skills by Pedro Mello

[![skills.sh](https://skills.sh/b/mellosilvapedro-eng/skills)](https://skills.sh/mellosilvapedro-eng/skills)

Agent skills for building interfaces that feel right — extracted from my own work on [SpecNote](https://specnote.vercel.app/), [Paste](https://uipaste.vercel.app/), and [pedromello.cc](https://pedromello.cc).

These encode a specific sensibility: monochrome surfaces, one accent used like salt, the gradient-border edge, named shadow levels, lines as whispers, and motion that confirms rather than performs. Mac-native, in the lineage of Linear, Raycast, Arc, and Vercel.

I'm a Senior Product Designer on the Growth team at Factorial. More about me at [pedromello.cc](https://pedromello.cc).

## Install

```bash
npx skills@latest add mellosilvapedro-eng/skills
```

Works with Claude Code, Cursor, Codex, Copilot, Windsurf, Gemini, and any agent the [skills.sh](https://skills.sh) CLI supports. Skills install into your agent's skills directory (e.g. `.claude/skills/`).

## Why use it

Agents have no taste by default. They reach for a solid border where a semi-transparent gradient ring would feel intentional, an `ease-in` on an entrance that should be `ease-out`, a flat grey card where a layered shadow plus a hairline inset ring would let it float. Each small miss compounds until the interface is just… fine.

These skills are the shortcut: the exact tokens, easings, and idioms behind real shipped work, written so an agent picks the right ingredient the first time.

## Skills

- **[design-taste](./skills/design-taste/SKILL.md)** — the main skill. A trained design sense: colour, type, spacing, the gradient-border signature, named shadow levels, buttons, and motion — dual light + dark.
- **[lp-builder](./skills/lp-builder/SKILL.md)** — build high-converting landing pages from archetypes (Product / Editorial / Commerce) — type, colour, imagery, motion, hover, copy, and structure. Pairs with `design-taste`.
- **[css-animations-hover](./skills/css-animations-hover/SKILL.md)** — a practical reference for CSS motion: a decision framework (should it animate? which easing? how fast?), keyframes, transitions, springs, performance, copy-ready code, and a full [animation vocabulary](./skills/css-animations-hover/VOCABULARY.md).

## Credits

The motion principles and animation vocabulary build on Emil Kowalski's design-engineering work — [animations.dev](https://animations.dev/). The terms themselves are the shared language of the field; the rest is my own taste, extracted from my work.

## License

MIT © Pedro Mello — see [LICENSE](./LICENSE).
