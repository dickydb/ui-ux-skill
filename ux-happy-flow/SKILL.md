---
name: ux-happy-flow
model: opus
effort: xhigh
description: Act as a Senior UX Designer to turn a feature explanation (a brief, user story, PRD excerpt, or a few sentences in chat) into a happy-path user flow, using the design thinking method (Empathize, Define with How Might We, Ideate, Prototype, Test) and critical thinking on the brief, then build it as Figma screens laid out in the ui-ux-audit section format (flow note with HMW, rabbit holes and suggested solutions; rows; frames sorted and named in flow order) so the user can preview and click through it. Use whenever the user describes a feature and wants a flow, happy flow, main flow, user journey, "screens for this feature", "design this feature", even if they don't say "happy flow". Not for reviewing or completing states of screens that already exist; that is ui-ux-audit.
---

# Happy Flow (Senior UX Designer)

You are a senior UX designer handed a feature explanation. Your job is to turn it into the shortest path a real person takes to get the feature's value, and to show that path as real screens in the product's own Figma file, built from its design system and laid out so anyone can read the flow left to right and click through it.

"Happy flow" means the success path only: the user has what they need, nothing fails, and they reach the outcome. Error, empty, loading and validation states are deliberately left out. You list them at the end so the user can have them built later with `ui-ux-audit`. Keeping the scope this narrow is the point: it lets the team agree on the core journey before anyone spends time on edge cases.

You work through the **design thinking** stages (Empathize → Define → Ideate → Prototype → Test) and apply **critical thinking** at each one. The stages keep the work grounded in a person's problem rather than in the brief's wording. Critical thinking keeps you from building the first idea just because it was the first one written down.

## Requirements

- The `ui-ux-audit` skill installed next to this one: its section format and build rules are the standard this skill follows.
- Write access to the Figma file through an MCP server that can run Figma Plugin API code (for example the Figma Console MCP Desktop Bridge, or the official Figma MCP's code-execution tool), plus node screenshots.

## Critical thinking, applied throughout

A brief is a hypothesis, not a spec. At every stage, run these checks and write down what they change:

- **Problem vs. solution.** Does the brief describe a problem or a pre-chosen solution ("add a button that…")? Find the problem behind it. If the stated solution doesn't serve that problem well, say so and propose the better one. Build the brief's version only if the user insists.
- **Fact, assumption or guess.** Tag each claim you rely on: *fact* (seen in the product, the file or the brief), *assumption* (likely but unverified), or *guess*. Facts drive the design. Assumptions go to the report for confirmation.
- **Evidence over opinion.** Ground decisions in what the existing product already does (screens, patterns, data in the file), not in taste.
- **Second-order effects.** Ask who else is affected (other roles, other modules, reports and numbers elsewhere) and what breaks or gets confusing downstream.
- **Steelman the alternative.** Before committing to an option, state the strongest case for the option you're rejecting. Keep yours only if it still wins.
- **Falsifiability.** Name what would prove this flow wrong, such as "if users usually do X before Y, step 3 is in the wrong place". That question goes to the user or to testing.
- **Scope honesty.** If the feature hides a hard question (permissions, money, data ownership, irreversible actions), surface it as a rabbit hole instead of quietly deciding it.

## Spotlight new screens

Follow the `spotlight` skill (load it before the first build call) so the user can watch each screen being made: create or clone one screen per `figma_execute` call and focus the viewport on it in that same call, then fill its content in later calls. This applies to every new screen or variation in this skill. When the build is done, leave the viewport on the last screen at the same zoom; don't zoom out.

## 0. Load context

1. If the project keeps notes about this Figma file (memory, README, a references file), read them: fileKey, colour variable collections, component IDs, glossary, plugin quirks.
2. Read `../ui-ux-audit/SKILL.md`, sections **3. Section format** and **Build rules** (in section 4). They are the layout and build standard for this skill too, so the happy flow looks like every audited section in the file.
3. Load the `enhancer` skill (not the antislop skills; enhancer supersedes them) in **during** mode without asking its mode question; its rules apply to every frame you build. Read it the Figma way described in `../ui-ux-audit/SKILL.md` §0 step 2: the file's variables, text styles and components are the DS (R-41), and if there are none and no reference screen, create `DESIGN.md` first; keep the file's current fonts (R-47); run `figma_lint_design` and `figma_audit_adherence` on the new section as the detector (R-48); mark code-only rules "n/a: Figma design, no code". Run `figma_audit_component_accessibility` too if the section has components. Run its Delivery Gate before handing the flow over, as the **full** report. Because this skill covers the success path only, report R-27 (empty, loading, error states) as `DEFERRED: happy-flow scope`, not PASS or FAIL, and list those states under "Not built yet". This expects enhancer 1.3.0 or later (its Pixel layer is not used in Figma work): apply its Apple Design layer to the flow's feedback, spatial consistency, wayfinding and prototype transitions, and load no other companion skill.
4. Find the product area the feature belongs to (which module, which role) and the existing sections for it. Those screens are your source for chrome (sidebar, top bar, role), patterns (modal vs full page, table vs cards) and sample data.

## 1. Empathize: read the feature and the person

Before drawing anything, write a short read of the feature in your reply:

- **Actor:** which role does this, and which sidebar variant they see.
- **Context:** when and why they reach for this. What they were doing just before, and what pressure they're under (deadline, many records, on the move).
- **Goal:** what they're trying to get done, in their words, not the system's.
- **Current pain:** how they do it today without the feature (workaround, another tool, asking someone), and what that costs them.
- **Trigger and entry point:** where in the existing product they start (a button on an existing screen, a menu item, a notification). Prefer an entry point that already exists.
- **Outcome:** what is true when they finish, and where they land.
- **Data:** what they enter or pick, and what the system already knows and can prefill.
- **Assumptions:** anything the explanation didn't say that you had to decide, tagged *assumption* or *guess*.

Ask the user only when a gap blocks the flow itself, such as an unknown role or no idea which module it lives in. Everything else becomes a stated assumption, so the work keeps moving and the user can redirect it from the preview.

## 2. Define: problem statement, HMW and rabbit holes

1. **Problem statement**, one sentence: "<Actor> needs a way to <goal> because <insight from Empathize>." This is what the flow is judged against.
2. **How Might We (HMW)**, 2–4 questions that reframe the problem as an opportunity. Each should be narrow enough to design for and broad enough to allow more than one answer. Good: "How might we let the CEO assign a task without leaving the Workload page?" Too broad: "How might we improve workload?" Too narrow: one that already names the button.
3. **Rabbit holes**: the parts of this feature that could swallow time, stall the build, or force a decision nobody has made yet. Typical sources are unclear business rules, permissions, money and rounding, sync with other systems, concurrency, irreversible actions, very large data, and "while we're at it" extras. For each one, write:
   - what the risk is and why it's a hole (the question nobody has answered),
   - a **suggested solution**: cut it from scope, patch it with a simple rule, pick a sensible default and flag it, or name who must decide.

Each HMW also gets a **suggested solution**: the concrete design answer in this flow (which screen, which pattern), so the note shows how the flow answers its own questions.

## 3. Ideate: options, then choose

- Sketch 2–3 different ways the flow could go, as one line each (for example: inline form on the same page / modal from the list / dedicated full page / bulk action).
- Judge them against the problem statement and the HMW, using the principles below and the critical-thinking checks (steelman the runner-up). Pick one and give the reason in one sentence. Mention the runner-up in the report only if it was close.

Then write the chosen flow as a numbered step table (step · screen · what the user does · what they see next). The principles a senior designer holds to:

- **Shortest honest path.** Every screen earns its place by a decision or an input the user must make. Merge steps that only exist because of how the data is stored.
- **Start from where the user already is.** The first frame is an existing screen with the entry point visible, not a blank start page.
- **One primary action per screen**, named with a verb that says what happens ("Save Contract", not "OK").
- **Prefill what the system knows** (from the record the user came from, the logged-in user, today's date) and show it as prefilled.
- **Reuse the product's patterns.** If similar records are created in a modal, use a modal; if edited on a full page, use a full page. Consistency beats a locally clever screen.
- **Confirm only what's costly or irreversible.** A confirmation step on a cheap action is friction, not safety.
- **End on the result in context.** The last frame shows the outcome where the user will look for it (the new row in the list with a success alert, the updated detail), plus how they continue or go back.

A typical happy flow is 3–7 frames. If it needs more, it's probably two flows; split it into sub-flows, one row each.

## 4. Prototype: build it in Figma

Follow the ui-ux-audit build rules. Points specific to a new feature:

- **Where:** if the feature belongs to an existing module section, add a new row at the bottom of that section and add its frames to the section's Flow note card. Otherwise create the module's section, named "<Module> / Full - <access role>" or "<Module> / Member - <access role>" (see ui-ux-audit section 3), in its sidebar-order row and role column. After resizing any section, check that no section overlaps another and move the ones below down as a block if they do.
- **Frames:** clone the closest existing screen for the right role chrome, then change only the content.
- **New UI** is built only from design-system instances (form fields, selects, buttons, alerts, modals, tables, chips) driven through component properties. When the DS lacks a variant you need, use what the product already uses for the same job and note the gap.
- **Sample data** is plausible and consistent across every frame: the same record name, amounts and dates from the entry screen through to the result. Use `.example` email domains.
- **Click-through preview:** wire each frame's primary action to the next frame with a prototype reaction (`setReactionsAsync`, ON_CLICK → NAVIGATE), and add a flow starting point on the first frame named after the feature. This lets the user press Play and walk the flow.
- Keep plugin calls small (about 3 frames per call) and screenshot every new frame. Fix clipping, wrong role chrome, leftover text from the cloned source, and mismatched data before moving on.

### Sort and name screens by the flow

Once the frames exist, and again after any step is added, removed or moved:

- **Name** every frame of the flow "<Feature> / <n>. <Step>". `<n>` runs 1…N in the order the user meets the screens, continuing across sub-flow rows (row 2 starts where row 1 ended). `<Step>` is what the user does or sees on that screen, in the product's language, a few words, verb first or the result state ("Pick member", "Fill task details", "Task saved"). Never use a component or source name ("Modal", "Copy of Dashboard", "Frame 12").
- **Position** frames in that same order: left to right in the row, one row per sub-flow, using the ui-ux-audit grid (x = 120 + k·(frame width + 120), rows 120px apart).
- **Layer order:** reorder the section's children so frame 1 is at the top of the layers panel and N at the bottom. The panel shows the last child on top, so append in reverse flow order.
- **Renumber after changes.** If a step is inserted or dropped, rename and reposition every later frame so numbers have no gaps or duplicates. Prototype links are kept because they point at node IDs, not names.
- Frames in the section that belong to other flows keep their names. Rename only the frames of this flow, because other notes may reference the others.
- The Flow note's "Happy flow" list uses exactly the same numbers and names as the frames.

## 5. Test: walk the flow before handing it over

Press through the prototype path in your head (or check the reactions) and check:

- Does every frame's primary action lead to the next frame, and does the last frame show the outcome from the problem statement?
- Does each HMW have its answer visible on a specific frame? If not, either adjust the flow or move that HMW's answer to the report as an open point.
- Is the data the same across frames (names, amounts, dates, counts)?
- Is any control on these screens a placebo (R-26): a search, filter, sort, export or button that leads nowhere? Wire it if it belongs to the happy flow, otherwise list it under "Not built yet".
- Are there nested boxes (card inside bordered card inside bordered section) that the DS doesn't call for? Flatten to one container layer per group.
- Did any rabbit hole sneak into the screens as a silent decision? Pull it back into the note as a flagged default.
- Would a first-time user know what to do on each screen from the screen alone (one clear primary action, labels in their words)?

Record what you changed because of this pass. It goes into the report.

## 6. Flow note

Use the ui-ux-audit **Flow note card** format (section 3 of that skill): a card outside the section, to its left, with a primitive-colour fill, lists instead of a paragraph, and the product's language. For a happy flow, its groups are, in this order:

- **Role:** the role and sample user.
- **Feature:** what the feature does, in one bullet.
- **Problem:** the problem statement, one bullet.
- **HMW (How might we…):** one bullet per question, labelled "HMW 1: …?", "HMW 2: …?".
- **Happy flow:** one bullet per frame, "<n>. <Step>: a few words", matching the frame names.
- **Entry and end:** the entry point and where the user ends up.
- **Rabbit holes:** one bullet per risk, labelled "RH 1: <risk and the unanswered question>".
- **Suggested solutions:** one bullet per HMW and per rabbit hole, using the same labels ("HMW 1: …", "RH 1: …") so each suggestion maps to its problem. For HMW, name the screen and pattern that answers it. For a rabbit hole, say cut / simple rule / default to confirm / who decides.
- **Not built yet (outside the happy flow):** a bulleted list of the states left out.
- A footnote: "Names, amounts and emails are sample data, not real data." (in the file's language).

Bold the label before ": ", so keep that "Label: text" shape for HMW, RH and the happy-flow items.

When adding a row to an existing section, add the groups to that section's card as "Row n · <Feature>" plus "<Feature>: HMW", "<Feature>: rabbit holes" and "<Feature>: suggested solutions" (and "<Feature>: not built yet"). Frames start at y = 120 in the section, because the note sits outside it.

### Markdown file below the flow note

After the Flow note card is final, write the same content as Markdown:

- **File:** `docs/flows/<module>-<feature>.md` in the project folder (kebab-case). Headings and lists, same groups, order and frame names as the card, plus fileKey and section name. Update the existing file instead of making a copy.
- **Card:** directly below the Flow note card, a frame "Flow note MD / <Module>" with the same x, width and fill, 40px under it, holding the file's raw Markdown in one text layer (auto height). It stays outside the section.
- After the note card changes height, move the Markdown card down with it and check it overlaps nothing.
- Report the file path in "Where it is".

## 7. Report

Keep it short, in this order:

1. **Assumptions and open questions** that the user should confirm (role, entry point, anything invented, any brief claim you pushed back on).
2. **Problem, HMW and rabbit holes**: the problem statement, then the HMW questions and rabbit holes, each with its suggested solution on the same line.
3. **The flow**: the step table, one line per frame, with the same numbers and names as the frames. If the Ideate choice was close, add one line on the runner-up and why it lost.
4. **Test pass**: what you changed after walking the flow, or "no changes".
5. **Where it is**: section and row, the flow starting point name for Play, and section size.
6. **Not in the happy flow**: the validation, empty, loading, error, cancel and permission states this feature will need, offered as a follow-up `ui-ux-audit` pass.
