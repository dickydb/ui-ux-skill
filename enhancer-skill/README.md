# enhancer

Anti-slop UI rules for AI coding agents, built for projects that already have a design system.

Most anti-slop rule sets bring their own taste. In a product with a design system (an ERP, a dashboard, an internal tool) that taste fights the product: the rules flag Inter, uniform spacing or nested cards that the design system asks for. enhancer removes **defects**, not personality, and lets the project's own design system win every question of style.

enhancer is a fork of the [antislop](https://github.com/miqdadbadjuber/anti-slop) core skill (MIT), based on antislop 4.0.1.

## What it does

- **The product comes first.** The brief, the existing screens, components and tokens outrank the skill.
- **Two tiers of rules.**
  - **Tier 1** (honesty, accessibility, breakage, motion, check integrity) applies everywhere. If a design system breaks a Tier 1 rule, for example a colour pair below WCAG AA, the agent reports it and asks.
  - **Tier 2** (taste rules: gradients, icons, cards, layout rhythm, palette) applies only where the design system is silent.
- **Era-dependent AI tells only warn.** Purple gradients, cream editorial palettes, eyebrow chips and the like change with every model generation, so they are raised as questions, never as failures.
- **The design system is the measuring stick (R-41).** Fonts, colours, type sizes, spacing and radii are checked against `DESIGN.md` or its equivalent. A project with no design system and no reference gets a new `DESIGN.md` before anything is built, with every guessed value marked `[ASSUMED]`.
- **Current fonts are kept (R-47).** The agent never swaps or adds a font family unless asked.
- **A detector runs on every delivery (R-48).** The project's own detector if it has one, otherwise [Impeccable](https://github.com/pbakaus/impeccable) through `npx`, pinned to one release. If it cannot run, the report says so.
- **No gaming the checks (R-45), no claimed checks that did not run (R-46).**
- **A Delivery Gate** with evidence for every PASS, run before any UI work is handed over.
- **Two modes:** *during* (apply the rules while building) or *after* (audit: numbered findings, you pick which to fix).

## Install

### Claude Code plugin

```
/plugin marketplace add <owner>/enhancer
/plugin install enhancer@enhancer
```

### Skills directory

```
npx skills add <owner>/enhancer
```

### Manually

Copy the whole `skills/enhancer/` folder (`SKILL.md`, `VERSION` and `references/`) into your agent's skills folder, for example `~/.claude/skills/enhancer/` for Claude Code. Start a new session afterwards; skills load when a session starts.

## Use

Ask for UI work as usual, or call it directly:

```
/enhancer
```

The first time in a session it asks whether to apply the rules **during** the work or **after** it. To keep an answer across sessions, ask the agent to remember the mode; it is saved in `%APPDATA%\enhancer\settings.json` on Windows or `~/.config/enhancer/settings.json` elsewhere.

If the antislop core skill is installed too, enhancer supersedes it. The antislop companion skills (`antislop-ui`, `antislop-human`, `antislop-copywriting`, `antislop-layoutmobile`, `antislop-code`) are optional and work alongside it.

## Repository layout

```
.claude-plugin/
  plugin.json        Claude Code plugin manifest
  marketplace.json   lets the repo act as its own plugin marketplace
skills/enhancer/
  SKILL.md           scope, precedence, modes, Part 3 onward and the Delivery Gate
  references/
    part1-2-patterns-and-rules.md   Part 1 (AI slop patterns) and Part 2 (rules R-01 to R-48)
  VERSION            enhancer release
LICENSE              MIT
```

`SKILL.md` keeps only a short pointer for Part 1 and Part 2. The agent reads `references/part1-2-patterns-and-rules.md` on demand, before it builds, edits or audits UI and before the Delivery Gate, so the large rule text is not loaded when the skill is only consulted. When you copy the skill manually, copy the whole `skills/enhancer/` folder, including `references/`; without that file the rules are missing and the Delivery Gate cannot pass.

## Credits

- [antislop](https://github.com/miqdadbadjuber/anti-slop) by Miqdad Badjuber (MIT): the core rules, modes and Delivery Gate this skill extends.
- The precedence rule, context discipline and visual-reference rules follow ideas from Uizze's `anti-ui-slop` skill (MIT); the design-system checks and the detector step follow ideas from [Impeccable](https://github.com/pbakaus/impeccable); the motion and content-honesty floors follow ideas from taste-skill (MIT). Check their licenses before redistributing changes that bring in more of their text.

## License

MIT. See [LICENSE](LICENSE).
