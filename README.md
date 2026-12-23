# Design skills for Claude: ui-ux-audit, ux-happy-flow, vampire, spotlight and enhancer

Five Claude skills for product design work. Three of them work directly in a Figma file, using the design thinking method (Empathize, Define, Ideate, Prototype, Test) and explicit critical thinking: two design and audit product flows, and `vampire` revamps an existing screen into different layouts. `spotlight` makes the Figma viewport follow each screen while the other three build it. The fifth, `enhancer`, is the UI-quality rule set: the Figma skills run it on every screen they audit, build or revamp, and it works on its own for UI code.

| Skill | Use it when | What you get |
|---|---|---|
| `ux-happy-flow` | You describe a feature (a brief, user story or a few sentences) and want its main flow | The shortest success path built as clickable Figma screens, numbered and named in flow order, plus a flow note card listing the role, the problem statement, How Might We questions, the happy-flow steps, entry and end, rabbit holes with suggested solutions, and the states left for a later `ui-ux-audit` pass |
| `ui-ux-audit` | You want an existing Figma section or screen reviewed and completed | A short phase plan, then a findings table (Fixed / Open / Pass) that includes enhancer's rule findings, every missing state and step built (loading, empty, errors, create/edit/delete), two variations for anything that needs a product decision, screens renamed and sorted in flow order, and a flow note card with a 4–6 sentence narrative. When you ask for a complete flow, each row also gets an access header naming the role and narrating that row |
| `vampire` | You want an existing Figma screen revamped into genuinely different layouts | It first asks how many variations to make and whether you have references. Then it builds a revamp section (the original plus N variations, each a different layout from the same content), suggests a font pairing and a colour palette per variation (with contrast checked, and applied to the frames only if you choose), and places a comparison card with a pros-and-cons table, in the same style as the ui-ux-audit flow note card. The card goes to the left of an existing flow note card, or to the right of the revamp section when there is none. Before any colour variable is touched, it asks whether to create a new collection or replace your current variables, and it backs up the old values before replacing them |
| `spotlight` | You want to watch screens being created in Figma | The viewport moves to each new screen as soon as its frame exists, then the content is filled in, and it zooms out to show everything at the end. It moves your own viewport only; click Figma's **Spotlight me** yourself if others should follow |
| `enhancer` | You build, edit or audit UI in code, in a product that has a design system (ERP, dashboard, internal tool) or on a greenfield page | Anti-slop rules that remove defects, not personality: Tier 1 rules (honesty, accessibility, breakage, motion, check integrity) everywhere, Tier 2 taste rules only where the design system is silent, era-dependent AI tells as warnings, a detector run on every delivery, and a Delivery Gate with evidence for every PASS |

`ux-happy-flow` and `ui-ux-audit` are designed as a pair: `ux-happy-flow` builds the success path, `ui-ux-audit` adds the edge states and turns the flow's suggestions into screens. Both lay out sections the same way, so a file reads consistently. `vampire` reuses their section format, note card style and build rules, so a revamp sits next to audited sections without looking out of place.

## How the Figma skills use enhancer

All three Figma skills load `enhancer` themselves and set its mode, so it never asks its "during or after" question there:

- `ui-ux-audit` runs it in **after** mode for the audit findings and **during** mode for every screen it builds.
- `ux-happy-flow` runs it in **during** mode for every frame it builds.
- `vampire` runs it in **during** mode for every variation, and uses its after-mode lens for the findings on the current layout.

In Figma, enhancer's rules are read this way:

- **Design system (R-41):** the file's variables, text styles and components are the design system. Every fill, text style, radius and spacing on a built screen is bound to a variable or style, or copied from the sibling screen it follows. A file with no variables, no components and no reference screen gets a `DESIGN.md` first.
- **Fonts (R-47):** the file's current text styles and font families are kept. `vampire` is the one exception: since you asked for a revamp, it may suggest a font pairing, and it applies that pairing to the variation frames only if you choose to. It never edits the file's text styles.
- **Detector (R-48):** `figma_lint_design` and `figma_audit_adherence` from the Figma Console MCP run on the section (plus `figma_audit_component_accessibility` in an audit when the section has components). If a tool is missing or fails, the report says `R-48 NOT RUN: <reason>`.
- **Code-only rules** are marked "n/a: Figma design, no code".
- Findings keep their R-XX numbers and priorities (Tier 1 HIGH, Purpose-Gate MEDIUM, Quality Locks LOW, era tells WARN), and enhancer's Delivery Gate runs before the final report.

The Figma skills load enhancer instead of the antislop skills, and no antislop companion on top of it. They expect enhancer 1.3.0 or later.

## How the Figma skills use spotlight

`ui-ux-audit`, `ux-happy-flow` and `vampire` follow `spotlight` while building: one screen per plugin call, viewport focus first, content after. It needs the Figma Console MCP (`figma_execute` with the Desktop Bridge plugin), which runs inside your own Figma. With the official Figma MCP the skills still build, but follow mode is off. Say "stop spotlight" to turn it off for the session.

## Optional extra skills

These are separate, third-party skills, and the five skills work without them. Only `antislop-pixel` is included in this repository, in the plugin and in the release zips.

- [`apple-design`](https://github.com/emilkowalski/skills) (MIT): enhancer reads it from `../apple-design/SKILL.md` for motion and interaction work. Install it next to `enhancer` in your skills folder; if it is missing, enhancer says so once and continues.
- [`antislop-pixel`](https://github.com/miqdadbadjuber/anti-slop) (MIT): enhancer reads it from `../antislop-pixel/SKILL.md` to reproduce a web UI 1:1 or extract a measured `design.md`. It comes with the plugin; for a manual install, copy the `antislop-pixel/` folder (upstream 4.1.1, with references pointed at enhancer) next to `enhancer` in your skills folder. It needs Python 3 and the packages in its `requirements.txt`.
- [`ui-ux-pro-max`](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) (MIT): `vampire` runs its search script for layout, font and palette ideas. It is expected at `~/.claude/skills/ui-ux-pro-max/` and needs Python 3; without it, `vampire` continues on its own.

## Repository layout

```
ui-ux-audit/          Figma audit skill (SKILL.md, LICENSE)
ux-happy-flow/        Figma happy-flow skill (SKILL.md, LICENSE)
vampire/              Figma screen revamp skill (SKILL.md, LICENSE)
spotlight/            Figma follow-mode skill (SKILL.md, LICENSE)
antislop-pixel/       optional third-party skill (SKILL.md, scripts, LICENSE)
enhancer-skill/       enhancer, packaged as a Claude Code plugin
  .claude-plugin/       plugin.json and marketplace.json
  skills/enhancer/      SKILL.md, VERSION and references/ (Part 1 and Part 2 rules, read on demand)
  README.md             full enhancer documentation
.claude-plugin/       plugin.json and marketplace.json (installs all six, auto-updatable)
.github/workflows/    release workflow that zips all six skills
```

## Requirements

- Claude with skills support (Claude Code, Claude desktop, or claude.ai).
- For `ui-ux-audit`, `ux-happy-flow` and `vampire`:
  - The `enhancer` skill installed (see above).
  - An MCP connection to Figma that can **run Figma Plugin API code** and take node screenshots. The [Figma Console MCP](https://github.com/southleft/figma-console-mcp) with its Desktop Bridge plugin is the best fit, because its lint and audit tools serve as enhancer's detector. The official Figma MCP's code-execution tool also works, but the detector step is then reported as not run.
  - A Figma file with a design system (components with variants, colour variables). The skills only build from existing components and never detach them.
- For `enhancer` on code: a coding agent with file and shell access. Its detector step runs the project's own detector, or [Impeccable](https://github.com/pbakaus/impeccable) through `npx` (needs Node.js).

## Install

Install all five: `ux-happy-flow` and `vampire` read `../ui-ux-audit/SKILL.md` for its layout and build rules, and all three Figma skills load `enhancer`.

**Claude Code, with automatic updates (recommended):** install the repo as a plugin marketplace. Every new commit on the default branch is then pulled in on the user's next Claude Code start.

```
/plugin marketplace add <your-account>/<this-repo>
/plugin install design-skills@design-skills
```

Then turn on auto-update for the marketplace: `/plugin` → Marketplaces → `design-skills` → Enable auto-update. Third-party marketplaces have auto-update off by default, and it is a per-user setting, so the repo cannot switch it on for anyone else. To pre-select it for a team, add this to the project's `.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "design-skills": {
      "source": { "source": "github", "repo": "<your-account>/<this-repo>" },
      "autoUpdate": true
    }
  },
  "enabledPlugins": { "design-skills@design-skills": true }
}
```

`plugin.json` has no `version` field on purpose: without one, every commit counts as a new version. If you add one, users only receive an update after you bump it.

**Claude Code, manual copy:** clone the repo and copy the five skill folders into `~/.claude/skills/` (or `.claude/skills/` inside a project):

```
git clone https://github.com/<your-account>/<this-repo>.git
cp -r <this-repo>/ui-ux-audit <this-repo>/ux-happy-flow <this-repo>/vampire <this-repo>/spotlight ~/.claude/skills/
cp -r <this-repo>/enhancer-skill/skills/enhancer ~/.claude/skills/
```

Copy the whole `enhancer` folder: its `references/` subfolder holds Part 1 and Part 2 of the rules, which `SKILL.md` reads on demand. (The `.gitignore` rule that keeps private `references/` notes out of the repo only covers `<skill>/references/` one level down, so enhancer's `references/` is committed and included in `enhancer.zip`.)

You should end up with:

```
~/.claude/skills/ui-ux-audit/SKILL.md
~/.claude/skills/ux-happy-flow/SKILL.md
~/.claude/skills/vampire/SKILL.md
~/.claude/skills/spotlight/SKILL.md
~/.claude/skills/enhancer/SKILL.md
```

Start a new session afterwards; skills load when a session starts. enhancer can also be installed as a Claude Code plugin; see [enhancer-skill/README.md](enhancer-skill/README.md).

**claude.ai / Claude desktop:** download `ui-ux-audit.zip`, `ux-happy-flow.zip`, `vampire.zip`, `spotlight.zip` and `enhancer.zip` (plus the optional `antislop-pixel.zip`) from the latest [release](../../releases/latest), then upload each under Settings → Capabilities → Skills. To build them yourself, zip each skill folder so the folder itself is at the root of the zip (`ui-ux-audit/SKILL.md`, `enhancer/SKILL.md`).

## Usage

- "Audit this selection" / "what states are missing here?" runs a plain audit.
- "Build the complete flow for the Clients section" / "complete all the step screens" also adds the per-row access headers.
- "Design the flow for assigning a task from the Workload page: …" / "make a happy flow for this user story: …"
- "Let me watch while you build" / "spotlight the new screens" runs `spotlight`; the three Figma skills already use it.
- "Revamp this selection" / "give me different layouts for the Invoices screen" runs `vampire`. It asks how many variations to make, whether you have references, and whether to apply its font and palette suggestions or only show them on the card. If you choose to apply them, it shows which variables it would map and asks whether to create a new collection ("Vampire / <screen>") or replace your current variables. Nothing changes until you confirm, and before replacing anything it writes the old values on the comparison card as a backup. `vampire` needs `ui-ux-audit` and `enhancer` installed next to it.
- Any UI coding request, or `/enhancer` directly. On its own, it asks the first time in a session whether to apply its rules **during** the work or **after** it (an audit with numbered findings).

Before its first change in the file, `ui-ux-audit` writes a short plan of small phases, each sized for one plugin call. Figma runs one plugin script at a time, so small phases avoid timeouts and dropped connections. It ticks phases off as it goes and resumes from the first unfinished phase after a disconnect.

## Customizing

- **Language.** Labels in the flow note, the narrative, access headers and frame names are written in your product's language. The skill text uses English defaults; ask Claude to keep your translations in a project note so every run uses the same words.
- **Model and effort.** `ui-ux-audit`, `ux-happy-flow` and `vampire` set `model: opus` and `effort: xhigh` in their frontmatter, and `enhancer` sets `model: opus` and `effort: high`. Claude Code applies them for the turn when you run the skill with `/name`; if Claude invokes the skill itself, the session keeps its model. Change or remove these lines to suit your plan.
- **Layout defaults** (1440px frames, 120px gutters, dark-grey sections, a primitive-colour note card) are in `ui-ux-audit` section 3. Edit them to match your file, or let the skill copy an existing audited section. The `vampire` comparison card (1600px wide, placed to the left of an existing flow note, otherwise to the right of the revamp section) is set in `vampire` section 7.
- **Project notes.** For a file you work on often, add a `references/<your-file>.md` to `ui-ux-audit` with its fileKey, colour variable collections, component IDs and plugin quirks; all three Figma skills read project notes first. Keep secrets (API tokens) out of it, and out of any public fork. Those private `references/` folders (on `ui-ux-audit`, `ux-happy-flow`, `vampire`) are git-ignored and left out of release zips; enhancer's own `references/` folder is not private and is shipped.
- **enhancer mode.** For standalone use, ask the agent to remember *during* or *after*; it is saved in `%APPDATA%\enhancer\settings.json` on Windows or `~/.config/enhancer/settings.json` elsewhere. The Figma skills ignore it and set the mode themselves.

## Notes

- The Figma skills ask before inventing screens that have no source in the design, and they never decide permissions, money or data-ownership rules silently: those become rabbit holes or two side-by-side variations for you to choose from.
- Sample data in generated screens uses `.example` domains and is labelled as sample data.
- enhancer never swaps or adds a font family unless asked, and never reports a check as passed when it did not run.
- enhancer is a fork of the [antislop](https://github.com/miqdadbadjuber/anti-slop) core (based on antislop 4.0.1). If both are installed, enhancer supersedes the core.

## Releasing (maintainers)

1. If enhancer changed, bump its version in both `enhancer-skill/skills/enhancer/VERSION` and `enhancer-skill/.claude-plugin/plugin.json` (the workflow fails if they differ).
2. Push a version tag (`git tag v1.0.0 && git push origin v1.0.0`).

The `release` workflow checks each skill's frontmatter, zips each skill folder with its LICENSE, and attaches `ui-ux-audit.zip`, `ux-happy-flow.zip`, `vampire.zip`, `spotlight.zip`, `antislop-pixel.zip` and `enhancer.zip` to a GitHub release for that tag.

## License

MIT. See [LICENSE](LICENSE). Each skill folder also carries a copy; enhancer credits antislop and its other sources in [enhancer-skill/README.md](enhancer-skill/README.md#credits).
