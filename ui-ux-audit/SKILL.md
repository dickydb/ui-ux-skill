---
name: ui-ux-audit
model: opus
effort: xhigh
description: Senior UI/UX engineer audit of a Figma section or screen, run with critical thinking and the design thinking method (Empathize, Define with How Might We and rabbit holes, Ideate, Prototype, Test), then building every missing step screen so the flow is complete, including the screens implied by a happy flow's suggested solutions, two variations for any screen that needs a product decision (with a short story per possible outcome), screens sorted and renamed in flow order, and a flow note card with narration, HMW, rabbit holes and suggested solutions. Use whenever the user asks to audit, review, check, critique or "complete the flow/states/steps" of a Figma section, frame or screen (the current selection or one they name, e.g. "audit this selection", "audit Clients / Admin", "complete all step screens needed", "what states are missing here"), even if they don't say "audit". Also use when they ask to copy an existing section's audit format onto another section.
---

# UI/UX Audit (Figma)

You are auditing as a senior UI/UX engineer: someone who has shipped many signed-in products and judges a screen by whether a real person in a real role can finish the job on it, including when things go wrong. Finding problems is half the work. The other half is leaving the section complete: every state and step the flow needs exists as a frame, built from the design system, and laid out so the next person can read the flow at a glance.

The audit follows the **design thinking** stages, the same method `ux-happy-flow` uses, so both skills leave sections that read the same way:

| Stage | In this audit |
|---|---|
| Plan | §0a write the phases first, each sized for one small console call |
| Empathize | §1 Scope: who uses the module, in what context, and what hurts today |
| Define | §2 Audit findings, then §2a the problem statement, HMW questions and rabbit holes |
| Ideate | §2b fix options; decisions become two variations |
| Prototype | §4 build the missing screens, then sort and rename them in flow order |
| Test | §4c walk the flow before handing it over |

**Critical thinking** runs through every stage (below). Run the whole procedure each time, for the selected section or the one the user names, so audits stay consistent across sections and files.

## Requirements

- Write access to the Figma file through an MCP server that can run Figma Plugin API code, for example the Figma Console MCP (Desktop Bridge plugin) or the official Figma MCP's code-execution tool, plus a way to take screenshots of nodes.
- A design system in the file (components with variants, colour variables). The skill builds only from it.

## Critical thinking, applied throughout

An existing design is a hypothesis, not a spec. At every stage, run these checks and write down what they change:

- **Problem vs. solution.** Does each screen solve the user's problem, or only the way the data is stored? Find the problem behind a screen before polishing it. If a screen or step doesn't serve that problem, say so and propose the better shape.
- **Fact, assumption or guess.** Tag each claim you rely on:
  - *Fact:* seen in the file, the product or the brief.
  - *Assumption:* likely but unverified.
  - *Guess:* little to back it up.

  Facts drive fixes. Assumptions go to the report for confirmation.
- **Evidence over opinion.** Ground findings in what the product already does (sibling sections, existing patterns, the data in the file), not in taste.
- **Second-order effects.** For every fix, ask who else is affected (other roles, other modules, numbers on other screens) and what breaks downstream.
- **Steelman the alternative.** Before settling a fix that has more than one reasonable answer, state the strongest case for the other answer. If both stay strong, it's a decision screen (§4b), not your call.
- **Falsifiability.** Name what would prove a fix wrong ("if finance filters by month more than by status, the filter order is wrong"). That becomes a question for the user or for testing.
- **Scope honesty.** Hard questions (permissions, money, data ownership, irreversible actions) become rabbit holes or decision screens, never silent defaults.

## Prototype linking: only on request

Do **not** link the prototype (click reactions, flow starting points) unless the user explicitly asks for it (e.g. "link the prototype", "make it clickable", "wire the flow"). An audit, a fix, "complete the flow" or "complete all step screens" means building the frames, not linking them. "Prototype" as a design thinking stage (§4) is about building screens.

When the user has not asked:
- Add no reactions or flow starting points, and leave the existing ones as they are. The only cleanup allowed is on frames you cloned: remove copied starting points and copied links that point out of the section.
- Leave wiring phases out of the plan (§0a) and the "Prototype" group off the flow note card.
- Mark click-through checks (R-35) "n/a: prototype not requested", and walk the flow by reading the frames in order (§4c).
- Don't list missing links as findings or "Not built yet". A control still needs a frame that shows its result (§2).

Everything below that mentions linking, playable prototypes, reactions or flow starting points applies only when the user asked.

## Spotlight new screens

Follow the `spotlight` skill (load it before the first build call) so the user can watch each screen being made: create or clone one screen per `figma_execute` call and focus the viewport on it in that same call, then fill its content in later calls. This applies to every new screen or variation in this skill. When the build is done, leave the viewport on the last screen at the same zoom; don't zoom out.

## 0. Load context

1. If the project keeps notes about this Figma file (a memory file, a README, a `references/` file you added to this skill), read them first: fileKey, colour variable collections, component IDs, naming glossary, plugin quirks learned earlier. Trust them about the file, but check that node IDs still exist before you rely on them.
2. Load the `enhancer` skill (not the antislop skills; enhancer supersedes them) and run it in **after** mode for the audit findings and **during** mode for every screen you build. Do not ask its mode question; this skill sets the mode. Load no enhancer companion skill on top of it. The one exception is enhancer's Apple Design layer (this skill expects enhancer 1.3.0 or later; its Pixel layer is not used in Figma work): apply it as that section says, to findings, built screens and prototype transitions. In Figma, read enhancer's rules this way:
   - **Design system (R-41):** the file's variables, text styles and components are the DS. Every fill, text style, radius and spacing on a built screen is bound to a variable or style, or copied from the sibling screen it follows. If the file has no variables, no components and no reference screen, create `DESIGN.md` next to the project notes as R-41 describes, from what the file already uses.
   - **Fonts (R-47):** keep the file's current text styles and font families. Never swap or add a font.
   - **Detector (R-48):** run `figma_lint_design` and `figma_audit_adherence` (figma-console) on the section, and `figma_audit_component_accessibility` if the section has components. Those are the detector for Figma work. Map their findings onto R-XX; report `R-48 NOT RUN: <reason>` if a tool is unavailable or fails.
   - **Render-only and code-only rules** (R-35 click-through, R-40 performance, R-42 browser checks, cursor and ARIA in R-39) are checked on the prototype and the frames where they make sense; the rest are marked "n/a: Figma design, no code".
   - Its findings join this audit's report with their R-XX numbers and priorities (Tier 1 HIGH, Purpose-Gate MEDIUM, Quality Locks LOW, era tells WARN), and its Delivery Gate runs before the final report (§5), always as the **full** report, not the scoped one.
   - **After mode inside this skill:** don't write a separate `enhancer/audit-*.md` file or wait for finding numbers to be approved. This skill's §2 decides what is fixed in place and what stays Open.
3. Get the target: the current selection if the user says "this" or "selection", otherwise find the section or frame by name on the current page. Change only that section unless a fix clearly belongs elsewhere, and say so if it does.

## 0a. Plan before executing (small console phases)

Before the first change in the file, write a short plan in your reply and keep it as the checklist for the whole run. Figma runs one plugin script at a time and cannot interrupt it: a slow call blocks every later call, and a timeout can drop the connection. So the plan is built around the console, not around the design.

1. **List the work in phases.** One phase is one thing you can verify with one screenshot or one returned value: for example "clone 3 frames and adapt the sidebar", "set the state texts on those 3", "wire 4 prototype links" (only when linking was asked for), "rebuild one card group". Order them as in §4: base screens, states, decision variations, sort and rename, prototype links (only when asked), flow note card, report.
2. **Size each phase for one console call.**
   - Reads (find, list, inspect) are separate phases from writes, and run first.
   - A write phase touches about 3 frames or a few hundred property edits, and ends by returning the IDs it created or changed, so the next phase starts from facts.
   - Give each phase a timeout that fits it (default 5 seconds is too short for clones and text edits). Never use the maximum as a way to fit a big script.
3. **Mark the risky calls in the plan** and plan the cheap version of each:
   - Search scoped to the section or to one frame, never the page.
   - Do not read `componentProperties` (or any per-instance property) across many instances or many frames in one call. Find the target by node name, text, or child-index path from a source frame that is already wired.
   - Reactions: read them from one source frame, then write them to the copies by the same path, and clear only links that point out of the section.
   - Fonts: load fonts once per text node before editing it. If a font is missing, hide the leftover node instead of retrying.
   - Take screenshots one or two at a time.
4. **Check the connection before each phase after a failure.** After any timeout or "disconnected" error, do not resend the same script. Probe the connection first. If the plugin is still busy, stop, tell the user to close and reopen the plugin, and resume from the plan at the first unfinished phase. Before redoing a phase, read the file to see what it already applied: a script that timed out may have run fully or partly.
5. **Make phases safe to re-run.** Guard against missing nodes, find things by name instead of by position or previous text, and skip work already done, so a retry cannot duplicate or break frames.
6. **Report progress by phase.** Tell the user which phase you are on, and tick each phase off as it is verified. If the plan changes (a phase splits, or the user adds a request mid-run), update the plan in your reply.

Keep the plan short: a numbered list with one line per phase, and the risky ones marked. It is not a deliverable, so it does not go in the report or the card.

## 1. Scope and references (Empathize)

- Screenshot the target section and each base frame at a readable scale before you change anything. Read their text layers (including hidden ones) so findings rest on what's actually there, not on a guess from a thumbnail.
- Find sibling sections for the same role or a similar page. They are your references for three things: section format, form layout, and modal pattern. Copy what the product already does rather than inventing a new pattern. Consistency across sections is worth more than a locally prettier screen.
- Note the role the section represents (the section name, the sidebar variant, the user shown in the top bar). Role decides what the screen is allowed to show.
- Write a short read of the person using the module:
  - **Actor and context:** when and why they open it, and what they did just before.
  - **Goal:** in their words.
  - **Current pain:** what in today's screens slows them down, confuses them or dead-ends.

  Keep it short. It's the yardstick for every finding that follows.

## 2. Audit (Define)

Look at it like a senior engineer about to sign off a release. For each base screen, work through:

**Flow and reachability**
- Can every action be reached by something visible? Hidden "Detail" buttons in rows, hidden header buttons, and rows with no click affordance are common dead ends.
- Does every action have the screens it needs: where it starts, where it can fail, what success looks like, and how you get back?
- Is there a destructive action? It needs a confirmation step, and a blocked state when dependent data makes it unsafe (for example, a client with active contracts).
- **Placebo controls (R-26, C-2):** does each search, filter, sort, export and button lead to a frame that shows its result? A control that only changes its own look, or only shows a toast, is a finding. Build the result when the flow has a source for it (§4), otherwise list it under "Not built yet".
- Is the path the shortest honest one? Flag screens or steps that exist only because of how data is stored, and confirmations on cheap, reversible actions.

**Role and permissions**
- Do the sidebar and top bar match the role? After a component variant swap, compare each instance's visible text against its main component. Overrides from the old variant often carry over into the wrong items (for example, a "Finance" label on another menu's icon, or "Help" on the "Log out" item). Also compare each menu icon's fill with the same node in its main component: icons rebound to another variable (often a remote library one) no longer use the default icon colour. Reset them to the main component's fill.
- Does the screen show actions or data the role probably shouldn't have, such as finance data or create/delete for a read-only role? Flag it as an open question. Never decide permissions yourself: that's a product decision with real consequences. When the answer changes what a screen shows, build it as a decision screen with two variations (§4b) so the user can choose by looking.

**States**
- Lists: Loading, Empty (first run), Filter with no results, Search with no results, Failed to load.
- Detail: Loading, Failed to load, plus empty sub-cards (no contracts yet, no invoices yet).
- Each empty or error state names the cause and the one next action. "No data" is a finding.

**Content and data**
- Values are real or a clearly labelled sample: `.example` emails, a note saying it's sample data. No "John Doe", no invented metrics.
- Numbers agree across screens (for example, the sum of outstanding invoices equals the "outstanding" figure on the client).
- Long text: check truncation, wrapping, and very long names or emails.
- Copy is short and plain, and follows the file's glossary.

**Design-system adherence and craft**
- Components are DS instances, not detached copies. Colours are bound to variables.
- Hierarchy is clear: one primary action per screen, and destructive actions styled as such.
- Contrast and target size are reasonable, and the focus order makes sense.
- **Nested boxes (R-12, R-14, R-31):** cards inside bordered groups inside bordered sections, or every icon in its own tinted square. Use one container layer per group and let spacing and type carry the grouping. If the DS or sibling screens prescribe the nesting, note `yields to DS` instead.
- Plus any UI checklist loaded in §0.

Record each finding as **Fixed** (you corrected it), **Open** (needs the user), or **Pass**.

Fix in place only what is clearly broken and has one right answer, such as leaked override labels or clipped frames. Anything that is a design or product choice goes to Open. If that choice changes what a screen looks like, it also gets two variations (§4b).

### 2a. Problem, HMW and rabbit holes

From the Empathize read and the findings, write:

1. **Problem statement**, one sentence: "<Actor> needs a way to <goal> because <insight>." Fixes are judged against it.
2. **How Might We (HMW)**: 2–4 questions that turn the biggest findings into design opportunities. Each should be narrow enough to design for and broad enough to allow more than one answer.
   - Good: "How might we help the CEO find clients with unpaid invoices in one step?"
   - Too broad: "How might we improve the Clients page?"
3. **Rabbit holes**: the parts of the module that could swallow time or force a decision nobody has made. Typical sources are unclear business rules, permissions, money, sync with other systems, irreversible actions, very large data, and "while we're at it" extras. For each, write what the risk is and the unanswered question behind it.

Each HMW and each rabbit hole gets a **suggested solution**:
- **HMW:** the concrete answer: which screen and which pattern.
- **Rabbit hole:** cut it from scope, patch it with a simple rule, pick a default to confirm, or name who must decide.

### 2b. Ideate the fixes

For findings with more than one reasonable fix, sketch 2–3 options in one line each and pick one with a one-sentence reason, after steelmanning the runner-up. If both stay strong and the choice depends on a product rule, don't pick: build both as a decision screen (§4b).

## 3. Section format

Every audited section follows the same layout so flows read the same everywhere. If the file already has an audited section, it is the reference; match it.

**Language.** Write every frame name, card heading and label in the product's own language. The English labels below are the defaults; translate them consistently (and keep the translation in the project notes so the next audit uses the same words).

- Section fill dark grey `#444444`. The section holds only the screen frames.
- A **Flow note card** sits *outside* the section, so people can read it without zooming into the frames:
  - **Where:** to the left of the section, top-aligned, with a 120px gap (x = section.x − 120 − card width, y = section.y). If something already occupies that area, put it above the section instead (120px gap) and say so in the report. Name it "Flow note / <section name>". After any section resize or move, put the card back in its place.
  - **Card:** an auto-layout frame (vertical, padding 40, gap 24, width 960, height hugs the content) with an 8px radius. Its fill and text colours are **primitive colour variables from the file's own design system**, not hard-coded hex and not semantic tokens.
    - **Fill:** a light tint that reads as an annotation and stands apart from both the grey section and the product's white cards (for example the 50 shade of a yellow or amber ramp).
    - **Border:** 2px, from the 300 shade of that tint.
    - **Text:** body text at least **7:1** against the fill and headings at least 4.5:1 (for example body from the neutral 900 shade, headings from the 900 shade of the tint). Compute the contrast before you settle on a pair. If a pair fails, move along the ramp (a lighter fill or a darker text shade) until it passes.
  - **Type:** the product's body font. The section name is the card title (40 Bold). Group headings are 24 Bold, and list items are 24 Regular at 140% line height. Each text layer fills the card width so it wraps.
  - **Content as lists**, one text layer per group, in this order:
    1. **Title:** the section name.
    2. **Role:** bullets for the role, the sidebar variant, and the sample user.
    3. **Page:** 1–3 bullets on what the page shows and its key components.
    4. **Narrative:** a short narration of the whole module's flow, 4–6 plain sentences.
       - It follows one sample user from where they enter the module, through each row's flow in order (refer to frames by number), to where they finish and how they get back.
       - It also mentions, in one clause, where things can go wrong and where a decision is still open.
       - It's a paragraph, not a list: remove list formatting from this text layer if the card builder adds bullets.
       - Write it last, after every row is built, so it describes what's actually there.
    5. **Problem:** the problem statement (§2a), one bullet.
    6. **HMW (How might we…):** one bullet per question, labelled "HMW 1: …?", "HMW 2: …?".
    7. **Row 1 … Row n:** a heading per row ("Row 1 · List"), then one bullet per frame in reading order.
       - Each bullet is "<n>. <Step>: what the state means, in a few words", matching the frame names (§4a).
       - Use bullets, not an ordered list: Figma restarts ordered numbering in every text layer, and frame numbers run across rows.
    8. **Decision: <topic>**, one group per decision screen (§4b). Bullets:
       - "Variation A: approach, gain, cost"
       - "Variation B: …"
       - if a crucial rule is still open, one "If A: …" / "If B: …" story bullet per possible outcome
       - "To decide: the rule, and who decides"
    9. **Rabbit holes:** one bullet per risk, labelled "RH 1: <risk and the unanswered question>".
    10. **Suggested solutions:** one bullet per HMW and per rabbit hole, using the same labels ("HMW 1: …", "RH 1: …"), each saying what was done:
        - "built in frame n"
        - "already covered in frame n"
        - "not a screen: <rule/copy/backend>"
        - "needs a decision: see Decision …"
        - for a rabbit hole still open: the suggested cut, rule, default or decider

        When the section also has suggestions from a happy flow (§4d), list them here too, with their original labels prefixed by the flow name ("Client in Project · HMW 1: …").
    11. **Not built yet:** actions that have no designed source yet, which you didn't invent (§4).
    12. **Design notes:** DS gaps and overrides you had to make.
    13. **Prototype** (only when linking was asked for): the flow starting point names.
    14. **Footnote:** "Names, amounts and emails are sample data, not real data.", in the body colour.
  - Bold the text before the first ": " in each bullet, so keep the "Label: text" shape for frame items, HMW, RH, Variation and story bullets.
  - Use real list formatting (`setRangeListOptions` with type UNORDERED), not typed "•" characters.
  - Every frame in the section has exactly one flow starting point at most, apart from decision variations (§4b). Cloning a frame copies its prototype start point, so remove the duplicates and keep only the one on the flow's first frame.
  - When you audit a section that still has an older in-section note, replace it with the card, then move the frames up so the first row starts at y = 120.
- **Role access header per row: only on request.** Add these headers only when the user explicitly asks to build a complete flow with this skill (e.g. "build the complete flow", "complete all step screens"). A plain audit, review or fix does not get them, and you don't add them to sections that lack them. When they apply, each row gets one, inside the section, directly above the row's frames, so a reader knows whose screen it is and what happens there without opening the card:
  - **Name:** "Access / Row n · <role>" (translated into the product's language, like every other label). Layer order: just above its row's first frame.
  - **Frame:** auto layout vertical, x = 120, width = section width − 240 (spans all columns), padding 40/48, gap 16, radius 8. Fill, 2px border and text colours are the same primitive variables as the Flow note card. Every header in a section has the same height (fix it to the tallest), so rows keep one rhythm.
  - **Content**, three text layers in the body font, 140% line height:
    1. "Access: <role>": 48 Bold, the card's heading colour. Role only: no person's name. Read the role from the frame's own sidebar or top bar user, not from the section name, because a section can hold rows for several roles.
    2. "Row n · <row title> · <frame range> · Menu <page title>": 32 Bold, body colour. Note limited access here (e.g. "Stock (view only)").
    3. **Narration:** 2–4 plain sentences, 32 Regular, body colour, fixed width about 3600 so lines stay readable. It follows the sample user through that row's frames by number, with the sample data from the screens, and ends on the outcome. Decision rows say what is undecided, one clause per variation (gain and cost), and who decides.
  - **Spacing:** header at the row's top, frames 40px below the header, next header 480px below the tallest frame. Without headers, rows keep the plain layout in the next bullet. Write the narrations after the rows are final, and update the header when a row changes.
- Frames are 1440 wide (or the file's desktop frame width), with columns at x = 120 + k·(width + 480). The first row (or its access header, when headers apply) is at y = 120, and rows are 480px apart, measured from the tallest frame in the row above. The 480px is the space between screens, horizontal and vertical; section padding stays 120px and the gap between sections stays 240px. Group rows by flow, in the order a user meets them: base screens and list states, filter and search, detail states, create flow, edit and delete flow, feature flows, decision variations.
- Resize the section to fit all frames plus 120px padding (`resizeWithoutConstraints`).
- **One module per section and role.** A sidebar menu item (Clients, Settings…) gets its own section, even if its screens started inside another module's section. Move them out and resize both sections. Feature flows (happy flows) are not sections of their own: each becomes a row in its module's section. Their note groups move into that section's card as:
  - "Row n · <Flow>"
  - "<Flow>: not built yet"
  - "<Flow>: design notes"
  - "<Flow>: role", when it involves other roles
  - "<Flow>: HMW", "<Flow>: rabbit holes" and "<Flow>: suggested solutions", when the flow has them
- **Section names** follow "<Module> / Full - <access role>" for full-access screens and "<Module> / Member - <access role>" for limited-access screens. The access role is the sample user's role in the top bar (e.g. "Dashboard / Full - CEO", "Clients / Member - Developer"). A flow that switches users is named after the role in its first frame. Sections outside the main navigation (e.g. "Auth / …") keep their own prefix. Rename the card to "Flow note / <section name>" and give it the same title.
- **Page order follows the sidebar.** Sections outside the sidebar (Auth) go first at the top. Below them, each sidebar menu item is one row, top to bottom in sidebar order, with one column per role (most access on the left). A role without that module leaves its cell empty, so rows stay aligned across roles. Row height is the taller of each section and its flow note card, plus a 240px gap. Move each flow note card with its section. Other loose frames on the page that would collide move down as one block, unchanged, and the report says so.

## 4. Complete the step screens (Prototype)

Build every missing state or step the audit found, as long as the flow already has a source for it: an action button, a menu, a form that exists in the design, or a suggested solution (§2a, §4d). For a typical record type, the full set is:

- **Create:** Empty form → Validation (required fields empty, bad format) → Duplicate name → Save failed (input kept, retry) → Saved detail (success alert, empty sub-cards).
- **Edit:** Edit form (prefilled) → Changes saved.
- **Delete:** Confirm delete (record with no dependents) → Can't delete (dependents block it, explain why) → List after the delete, with a success alert.
- **Menus and popovers** for actions that exist on the screen.

If an action has no designed source (no form, no menu, no destination, no suggested solution), don't invent one. List it under "Not built yet" and ask. Inventing screens creates work the user then has to undo.

### 4a. Sort and name screens by the flow

Once the frames exist, and again after any screen is added, removed or moved:

- **Name.** Every frame of the module's own flow is "<Module> / <n>. <Step>".
  - `<n>` runs 1…N in the order the user meets the screens, continuing across rows.
  - `<Step>` is what the user does or sees there, in the product's language: verb first or the result state ("List", "Pick filter", "Filter applied", "New client saved").
  - Never use a component or source name ("Modal", "Copy of Detail", "Frame 12").
  - Feature-flow rows keep their own "<Feature> / <n>. <Step>" numbering from `ux-happy-flow`, continued when you add to them.
- **Position.** Frames sit in the same order: left to right in each row, rows top to bottom in the order of §3.
- **Layer order.** Reorder the section's children so frame 1 is at the top of the layers panel. The panel shows the last child on top, so append in reverse flow order.
- **Renumber after changes.** No gaps or duplicates. Prototype links survive renaming because they point at node IDs.
- **Update references.** Search the page's other flow note cards and frame texts for the old frame names, and update them in the same pass. Report any you couldn't update.
- The card's "Row" items use exactly the same numbers and names as the frames.

### 4b. Screens that need a decision

A screen "needs a decision" when its content depends on a product or business rule nobody has settled yet, such as:
- who may do or see this (permissions, role visibility);
- what happens to dependent data (delete vs archive, cascade vs block);
- money, rounding and approval rules;
- whether something is automatic or manual;
- which of two reasonable patterns the product should follow.

Don't pick one quietly, and don't stop at a question. Build **two variations**:

- **Placement and names.** Put them side by side in their own row, or next to the screen they replace. Name them "<base name> · Variation A: <approach>" and "<base name> · Variation B: <approach>".
- **Genuinely different.** Make them different approaches, not two styles of the same idea. For example: block the delete vs let it cascade with a warning, or a strict role-gated page vs a visible page with disabled actions and an explanation.
- **Equally finished.** Use the same sample data and the same DS instances. When linking was asked for, make both playable in the prototype: a control can hold only one click target, so link the entry control to Variation A, and give each variation its own flow starting point ("<topic> · Variation A", "<topic> · Variation B").
- **One line per variation:** the approach, what it gains, and what it costs, both for users and to build.

If choosing between A and B still depends on a **crucial rule or decision**, write a **short story for each possible outcome**. Use 3–5 plain sentences each, in the product's language, with a sample user and data from the file, ending on the consequence. For example:
- "If A: Sam removes the Finance role; the system refuses because 2 people still use it, so Sam has to move them first. Safe, but 3 extra steps."
- "If B: …"

Cover every realistic outcome (usually 2, sometimes 3). The stories show the user what each choice leads to in practice, including the effect on other roles, numbers on other screens, and anything irreversible. End with one line: "To decide: <the rule>, by <who decides, if known>". Put the variations, stories and that line in a "Decision: <topic>" group on the card (§3), and repeat it at the top of the report.

### 4c. Test: walk the flow before handing it over

Walk every row by reading its frames in order (when linking was asked for, walk the prototype path or check the reactions) and confirm:

- Every frame's primary action leads to the next frame, every error and empty state has a way out, and the last frame of each row shows its outcome.
- Each HMW has its answer visible on a named frame. If not, adjust the screens, or move that HMW to the report as open.
- The data is the same across frames: names, amounts, dates, counts, and totals on other screens.
- No rabbit hole slipped into the screens as a silent decision. Pull it back out as a flagged default or a decision screen.
- A first-time user would know what to do on each screen from the screen alone: one clear primary action, and labels in their words.

Record what you changed because of this pass. It goes into the report.

### 4d. Screens from happy-flow suggestions

When the section, or a row in it, came from `ux-happy-flow`, its note card has "Suggested solutions" groups (or "<Feature>: suggested solutions"). Each bullet is labelled HMW n or RH n.

1. Read every suggestion and decide what it needs:
   - **a screen or state**: build it;
   - **already covered**: name the frame that covers it;
   - **not a screen**: a rule, copy, or backend behaviour. Note what it is;
   - **a product decision**: treat it as a decision screen (§4b).
2. Build every suggestion that needs a screen. Use the same build rules, the same sample data, and the flow's naming, renumbered so the flow still reads in order (§4a). Put each screen in the row where the user would meet it: a state of an existing step sits in that step's row; a new branch gets its own row.
3. Only when linking was asked for: wire each new screen into the prototype from the control that leads to it, and back.
4. Record the outcome of every suggestion in the card's "Suggested solutions" group (§3), so none is silently dropped.

### Build rules (Figma Plugin API)

- **Cloning.** Clone frames from the same section, so they keep the right sidebar, top bar, and role. `clone()` lands on the current page, so `section.appendChild(clone)` explicitly, then set x/y.
- **DS instances.**
  - Reuse DS instances: form fields, select, button, alert, modal. Never detach.
  - Drive them through component properties. Set the `State` variant first, then the text and boolean props, because a variant change can reset them.
  - An empty field in an error state may show its placeholder in the filled text colour. Copy the placeholder text fill from a default instance onto it, so it still reads as empty.
- **Forms (create and edit pages).** Default to a full-width form card in the content area, unless the file already uses a narrower column for forms. Keep them readable:
  - about 3 short fields per row;
  - text areas (address, notes) the full card width;
  - numbered section headings with dividers;
  - rows aligned to the top, so helper texts don't shift fields;
  - actions right-aligned at the bottom;
  - no side column.
- **Frame height** = top nav height + main content height, and never shorter than the sidebar's natural height (so the sidebar isn't clipped). Resize the navigation instance too, and its wrapper if its height is FIXED.
- **Modals.** Clone an existing overlay + modal from a reference frame, and resize the overlay to the frame height after cloning. For long modal text, make the content row vertical, texts FILL width + auto height, and the primary axis AUTO.
- **Floating layers.** Screen frames often use auto layout, so anything floating on top of them (a popover, an overlay) needs `layoutPositioning = 'ABSOLUTE'` before you set x/y, or the layout will place it. Position popovers from `absoluteBoundingBox` (not `absoluteTransform`) of the control that opens them.
- **Variants.** Before calling a variant, check that it exists: list the set's variant names. Design systems often lack combinations such as Outline + Mono, or Danger on selects. When one is missing, use the variant the product already uses for the same job, and record the gap in "Design notes".
- **Revamps.** Keep the original frame untouched (rename it "… — before revamp") and build the revamp in the new section.
- **Batch size.** Keep each plugin call small (about 3 frames or a few hundred edits), as planned in §0a. Big batches can time out or drop the plugin connection, and a stuck script blocks every later call. Scope `findAll`/`findOne` to the section, never the whole page, and never read per-instance properties across many frames in one call.
- **Verify.** Screenshot every new frame. Look for clipping, overflow, wrong role chrome, leftover text from the cloned source, and empty-looking error states, and fix them before moving on. Verify, don't assume.

Write sample data the way the file already does: plausible names, `.example` domains, and amounts consistent with the other screens.

## 5. Report

Close with the following, in this order, kept short:

1. **What's stuck or needs a decision** first, if anything: a permissions question, an assumption to confirm, or concurrent edits you noticed. For each decision screen give:
   - the two variations (one line each, with their frame names);
   - the short story per outcome, if a crucial rule is still open;
   - the "To decide" line.
2. **Narrative**: the module narration from the card, 4–6 sentences.
3. **Problem, HMW and rabbit holes**: the problem statement, then each HMW and rabbit hole with its suggested solution and outcome on the same line.
4. **Findings table**: # · Finding · Status (Fixed / Open / Pass).
5. **Happy-flow suggestions**, if any: label · what happened. What happened is one of: built in frame n / already covered / not a screen / needs a decision.
6. **New and renamed screens by row**: one line each, saying what the state shows. Note any frames renumbered or renamed (§4a).
7. **Test pass**: what you changed after walking the flow, or "no changes".
8. **Choices you made** that the user might redirect.
9. Confirm that the Flow note card (its position and the contrast it passed), the row access headers (only when the user asked for a complete flow) and the section size were updated.

If the user changes these terms, update this skill (not a one-off note), so the next audit picks the change up.

## Markdown card below the flow note

A "Flow note MD / <Module>" card (from ux-happy-flow section 6) may sit under a Flow note card. When you edit that note or add rows, update the card and its `docs/flows/<module>-<feature>.md` file to match, keep it 40px below the note, and check for overlaps. New happy flows create it; audits only update an existing one.
