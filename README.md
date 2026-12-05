# UX skills for Claude: ui-ux-audit and ux-happy-flow

Two Claude skills that design and audit product flows directly in a Figma file, using the design thinking method (Empathize, Define, Ideate, Prototype, Test) and explicit critical thinking.

| Skill | Use it when | What you get |
|---|---|---|
| `ux-happy-flow` | You describe a feature (a brief, user story or a few sentences) and want its main flow | The shortest success path built as clickable Figma screens, plus a flow note with a plain-language narrative, the problem statement, How Might We questions, rabbit holes and suggested solutions |
| `ui-ux-audit` | You want an existing Figma section or screen reviewed and completed | A findings list (Fixed / Open / Pass), every missing state and step built (loading, empty, errors, create/edit/delete), two variations for anything that needs a product decision, screens renamed and sorted in flow order, and a flow note card with a narrative a new user can follow. When you ask for a complete flow, each row also gets an access header naming the role and narrating that row |

They are designed as a pair: `ux-happy-flow` builds the success path, `ui-ux-audit` adds the edge states and turns the flow's suggestions into screens. Both lay out sections the same way, so a file reads consistently.

## Requirements

- Claude with skills support (Claude Code, Claude desktop, or claude.ai).
- An MCP connection to Figma that can **run Figma Plugin API code** and take node screenshots, for example the [Figma Console MCP](https://github.com/southleft/figma-console-mcp) with its Desktop Bridge plugin, or the official Figma MCP's code-execution tool.
- A Figma file with a design system (components with variants, colour variables). The skills only build from existing components and never detach them.

## Install

Install both: `ux-happy-flow` reads `../ui-ux-audit/SKILL.md` for its layout and build rules.

**Claude Code:** clone the repo and copy both folders into `~/.claude/skills/` (or `.claude/skills/` inside a project):

```
git clone https://github.com/<your-account>/<this-repo>.git
cp -r <this-repo>/ui-ux-audit <this-repo>/ux-happy-flow ~/.claude/skills/
```

You should end up with:

```
~/.claude/skills/ui-ux-audit/SKILL.md
~/.claude/skills/ux-happy-flow/SKILL.md
```

**claude.ai / Claude desktop:** download `ui-ux-audit.zip` and `ux-happy-flow.zip` from the latest [release](../../releases/latest), then upload each under Settings → Capabilities → Skills. To build them yourself, zip each skill folder so the folder itself is at the root of the zip (`ui-ux-audit/SKILL.md`).

## Usage

- "Audit this selection" / "complete all the step screens for the Clients section" / "what states are missing here?"
- "Design the flow for assigning a task from the Workload page: …" / "make a happy flow for this user story: …"

## Optional companion: antislop

`ui-ux-audit` loads the **antislop-ui** skill (with its core **antislop**) when it's installed, and turns its app and dashboard rules into audit checks: default dashboard shells, invented stat numbers, charts without a question, filler data, placeholder empty states, dead controls. `ux-happy-flow` applies the same rules to every screen it builds. Get it from [miqdadbadjuber/anti-slop](https://github.com/miqdadbadjuber/anti-slop). Without it, the skills say so in the report and fall back to any other installed UI-quality checklist.

## Customizing

- **Language.** Labels in the flow note, the narrative and frame names are written in your product's language. The skill text uses English defaults; ask Claude to keep your translations in a project note so every run uses the same words.
- **Model and effort.** Each `SKILL.md` sets `model` and `effort` in its frontmatter (`ui-ux-audit`: opus / high, `ux-happy-flow`: sonnet / medium). Claude Code uses them; remove or change them to suit your plan.
- **Layout defaults** (1440px frames, 120px gutters, dark-grey sections, a yellow-tint note card) are in `ui-ux-audit` section 3. Edit them to match your file, or let the skill copy an existing audited section.
- **Project notes.** For a file you work on often, add a `references/<your-file>.md` to `ui-ux-audit` with its fileKey, reference sections and component IDs, and mention it in step 0. Keep secrets (API tokens) out of it, and out of any public fork.

## Notes

- The skills ask before inventing screens that have no source in the design, and they never decide permissions, money or data-ownership rules silently: those become two side-by-side variations for you to choose from.
- Sample data in generated screens uses `.example` domains and is labelled as sample data.

## Releasing (maintainers)

Push a version tag (`git tag v1.0.0 && git push origin v1.0.0`). The `release` workflow zips each skill folder with its LICENSE and attaches `ui-ux-audit.zip` and `ux-happy-flow.zip` to a GitHub release for that tag.

## License

MIT. See [LICENSE](LICENSE). Each skill folder also carries a copy.
