# enhancer: Part 1 (AI Slop Patterns) and Part 2 (Mandatory Rules R-01 to R-48)

Moved out of SKILL.md so it loads on demand. Part 3 onward stays in SKILL.md.

## Part 1: AI Slop Patterns (Warning Signs)

These are the most common patterns found in AI-generated designs. They are **Tier 2**: in a project with a design system, any pattern the DS itself specifies (an Inter typeface, a side accent stripe on status cards, nested cards in a detail view, uniform spacing from the DS scale) is correct and is not reported. Use this table to **audit** your output: scan for clusters, then ask each one "what does this serve?" A single pattern from this list is fine if it serves a purpose, unless a **Hard Gate** rule in Part 2 forbids it (R-02, R-03, R-17, R-18, R-23 to R-28, R-32 to R-48). What makes a design slop is many of these appearing together with no reason. This is a **diagnostic scan, not a ban list**: Part 1 itself bans nothing, but the Hard Gate rules in Part 2 are absolute, and every other pattern must pass the purpose test (Part 2, Purpose-Gate group).

### Visual & Color

| Pattern | Telltale Signs |
|---------|---------------|
| **Generic Blue-Purple Gradient** | Blue to Purple, Blue to Cyan, Purple to Pink, full-page colored glow background |
| **Excessive Glassmorphism** | Blur on navbar, cards, modals, sidebar all at once |
| **Excessive Border Radius** | Every element is pill-shaped: buttons, inputs, cards, badges, modals |
| **Overly Soft Shadows** | Every component has a large shadow, the whole page feels like it's floating |
| **Glow Everywhere** | Glow on cards, buttons, icons, badges, backgrounds, and borders all at once |
| **AI Default Palette** | Harsh or rainbow gradients, purple-and-black schemes, neon accents, pastel blocks, radial orbs, used as the default color treatment |
| **Background Grid** | Grid squares, blueprint lines, graph paper, dot grids, thin horizontal/vertical lines |
| **Too Much Decoration / Trend-Stacking** | Blob, mesh gradient, glow, noise, pattern, grid with no purpose, especially when multiple trends are stacked (e.g. Glassmorphism + Mesh Gradient + Glow + Monospace + Grid + Rounded UI) |
| **Dark Mode Default for No Reason** | Entire page is dark just because it looks "tech", with no branding consideration |
| **Too Many Colors in Palette** | Using 5-7 different colors on one page without a clear design system |
| **Excessive Accent Color** | One accent color on buttons, icons, badges, links, lines, backgrounds, and glows |
| **Sterile Default** | Flat white/near-white, thin grey borders, small radius, no texture, generic font, no identity. The "safe result" of over-filtering without direction |
| **Skeleton Preview as Product Shot** | Grey placeholder bars / skeleton blocks used as the "product screenshot" in the hero or feature areas |

### Layout & Components

| Pattern | Telltale Signs |
|---------|---------------|
| **Monotonous Layout** | Hero, Subtitle, 2 CTAs, Screenshot, Feature Grid, Testimonials, FAQ, CTA, Footer |
| **Copy-Paste Feature Cards** | Identical size, height, icon, layout, and padding across all cards |
| **Bento Grid** | A mosaic of differently-sized cards filling a section, the default "app-like" layout |
| **Fake Terminal Window** | A styled terminal window with typed-out commands as the hero or feature visual |
| **Uniform Spacing** | Padding, margin, and element gaps are identical across every section |
| **Broken Mobile** | Horizontal overflow, cards clipping off-screen, broken navbar, colliding text |
| **Template Animations** | Every element uses Fade Up, Fade In, Floating, Scale, Bounce |
| **"How It Works" Always 3 Steps** | Round icon + number 1, 2, 3 + short text, always three steps, always the same |
| **Nested Boxes** | Cards bordered and shadowed inside other bordered cards, with icons boxed in tinted squares, stacking three or four containers for one title and one line. Fix: one container layer per group, and let whitespace and type carry the grouping (R-12, R-14, R-31) |
| **"Trusted By" Logo Bar** | Row of generic company logos placed directly below the hero |
| **"Most Popular" Pricing Card** | Middle tier always highlighted with a capsule badge |
| **3 Pricing Tiers** | Always three columns whatever the real pricing structure, with the middle tier highlighted |
| **4-Column Template Footer** | Product / Company / Resources / Legal columns with no variation |
| **Uniform Section Rhythm** | Every section is the same composition: centered title + subtitle + identical card grid, with no variation between sections |
| **Alternating Background Only** | The only variation between sections is flipping the background color every other section |

### Copywriting & Content

| Pattern | Telltale Signs |
|---------|---------------|
| **Em Dash (—)** | "Fast, secure — and built for developers." |
| **Generic CTAs** | Get Started, Learn More, Try Now, Explore, Discover |
| **AI Marketing Buzzwords** | AI Powered, Revolutionary, Next Generation, Seamless, Cutting Edge |
| **Fake Statistics** | 10K+ Users, 99.9% Uptime, 500M Requests, 120+ Countries |
| **Fake Testimonials** | AI avatars, random names, random job titles, fictional reviews |
| **Fabricated Trust Claims** | "SOC 2 compliant", "ISO 27001", "Enterprise-grade security", "300% faster" for a product with no such evidence |
| **Demo Without a Product** | Sells a product that is never shown working: no real demo, no Terms of Service, no Privacy Policy |

### Decorative Elements

| Pattern | Telltale Signs |
|---------|---------------|
| **Generic AI Icons** | Sparkle, Star, Magic, Lightning, Diamond, Cube, Robot, AI Orb |
| **Lucide Icons** | Every icon from the same thin-stroke rounded library (Lucide or a clone), the default icon-set look |
| **Colored Left Stripe** | A thin colored vertical bar on the left edge of cards, rows, or section headers, as decoration |
| **Small Arrows (→ / ↗)** | Placed on almost every button as pure decoration |
| **AI Capsule Badges** | Pill shape, thin border, glow, small dot, uppercase, containing: "AI Powered", "Beta", "New" |
| **Eyebrow Badge Above the Headline** | A small pill parked directly above the H1, often with a dot and a thin border, holding a category label the headline already says |
| **Generic AI Typography** | Large monospace headings, HOW IT WORKS uppercase with wide tracking |
| **Typeface Chosen Without Reason** | Font newly picked because it's the AI default, not because it fits brand character. Popular fonts like Inter are still valid if there's a reason. Never raised for a font the project already uses (R-47) |
| **Generic Illustrations** | Undraw, Storyset, or 3D blob characters with no real connection to the product |

### Functionality & Content

| Pattern | Telltale Signs |
|---------|---------------|
| **Non-Functional Interactive Elements** | Buttons do nothing, dropdowns won't open, forms can't be submitted. AI builds the visuals but forgets the logic |
| **Placebo Controls** | A search bar that accepts typing without filtering, an export button that only fires a toast, or a filter or sort dropdown that changes nothing. Fix: wire it to its real action or remove it (R-26, C-2) |
| **Happy Path Only Design** | No empty state, loading state, or error state. UI looks perfect in screenshots but isn't ready for real use |
| **Irrelevant FAQ** | FAQ contains generic template questions ("Is my data secure?", "Can I cancel anytime?") with no real relevance to the product |
| **Assumed Logo & Profile Photos** | Creating app logos, avatars, or profile photos without explicit instructions, generated purely on assumption |
| **Navbar Links to Nowhere** | Navbar contains links to pages (Features, Contact, About, etc.) that have no actual section or page |
| **File/CSS Patching via Script** | A feature (e.g. dark mode) added by an external script that rewrites source or CSS with string replacement. Signs: a `.py`/`.js` helper doing `str.replace` on `.css` files, "patch" scripts left in the repo |

### Identity & Originality

| Pattern | Telltale Signs |
|---------|---------------|
| **No Visual Identity** | Swap the logo and the design still feels the same; could belong to any product |
| **Clone of Popular Products** | Overall visual that mimics Linear, Vercel, Stripe, Notion, or other popular products without being asked |

### Accessibility

| Pattern | Telltale Signs |
|---------|---------------|
| **Poor Color Contrast** | Grey text on grey background, white text on a gradient that's light in some areas. Looks fine visually but fails WCAG |
| **Not Keyboard Navigable** | UI can only be used with a mouse. Interactive elements can't be reached with Tab, no visible focus state |

---

## Part 2: Mandatory Rules (R-01 to R-48, grouped)

All 48 rules apply. They are grouped into three groups so the mechanism is explicit: **Hard Gate** rules are absolute (Tier 1), **Purpose-Gate** rules allow the technique but require a written reason (Tier 2), **Quality Locks** are consistency requirements (Tier 2). Tier 2 rules yield to the project's design system (see Scope and Precedence).

### Group 1: Hard Gate (absolute, no exceptions, Tier 1)

These rules protect honesty, function, and accessibility. Breaking any of them is a FAIL regardless of purpose, and regardless of the design system: when the DS itself breaks one, report it and ask.

#### R-02 — Copywriting

- **FORBIDDEN**: em dash character (`—`) in any text
- Use comma (`,`), period (`.`), colon (`:`), or parentheses `()` instead
- Text must feel natural and human
- **Scope**: the ban governs text the agent writes. A user's own writing sample is a direction, not agent copy, so a sample that uses em dashes goes through R-37's conflict protocol: name the character, name the rule, ask. Never keep or cut them silently.
- **Carve-out**: documentation of this rule is exempt: the numbered section headings in this file (`R-XX — Title` rules and `C-1` to `C-5` principles), the em dash example in Part 1, the rule's own definition, any Delivery Gate item that quotes it, and the `Em Dashes` section in the copywriting skill (`skills/antislop-copywriting/SKILL.md`). These are documentation structure, not UI text.

#### R-03 — Mobile Responsiveness

- **REQUIRED**: mobile layout must be perfect, not an afterthought
- No horizontal overflow
- Text does not escape its container
- Cards do not collide or clip off-screen
- Navbar remains comfortable to use
- Interactive targets outside running text meet the minimum tap target (44px), with at least 8px between adjacent targets. Dense data tables may use a smaller visual row only if the hit area still reaches 44px or the DS states a different minimum, recorded in one line
- Spacing stays consistent across all breakpoints
- **Responsiveness is part of the design, not an add-on.**

#### R-17 — Data & Numbers

- **FORBIDDEN**: numbers and statistics without a real source
- If real data is not available, display no numbers at all
- Empty is better than deceptive

#### R-18 — Testimonials

- **FORBIDDEN**: AI avatars, random names, random job titles, fictional reviews
- If you have no real testimonials, do not create a testimonials section
- Use social proof that can be verified

#### R-23 — Clarification & Visual Assets

- **REQUIRED**: before creating any asset without explicit instructions, ask or use a clear placeholder
- If there is an opportunity to ask, confirm the following first:
  - App logo or icon (shape, color, concept)
  - Avatars, profile photos, or images representing people/team
  - Statistics and numbers to be displayed
  - Names, job titles, or identities in testimonials
  - Navigation structure and desired page layout
- If asking is not possible (rapid prototyping, limited context): use clear placeholders and do not disguise them as final
  - Logo: product name as text in an appropriate typeface, or the marker `[LOGO]`
  - Profile photo: initial-based avatar or a simple geometric placeholder
  - Statistics: not displayed, or marked `[REAL DATA]`
- **Never generate assets as if they are the final version without confirmation**
- If explicit instructions already exist, generate directly without asking again

#### R-24 — Navigation

- **FORBIDDEN**: placing links in the navbar for pages or sections that do not exist in the design
- Every navigation item must have a real, accessible destination
- If a feature has not been built yet, do not include it in the navbar, or clearly label it as coming soon
- The navbar must reflect the structure of content that actually exists

#### R-25 — Color Contrast

- **REQUIRED**: all text must meet the minimum WCAG AA contrast standard
  - Normal text: minimum contrast ratio of 4.5:1
  - Large text (18px+, or 14px+ bold): minimum contrast ratio of 3:1
  - UI components and graphical objects that carry meaning (input borders, focus indicators, icons without text, chart marks): minimum 3:1 against adjacent colors
- These are the thresholds. Do not substitute a looser one from a tool (a tool that flags only below 3.9:1 is not AA)
- **FORBIDDEN**: light grey text on a grey background, grey text on a colored surface
- **FORBIDDEN**: white text on a gradient that is light in some areas
- Always test contrast across the entire area the text passes over, not just at a single point

#### R-26 — Interactive Elements

Every interactive element must have a real behavior, or be removed:

- A link or button that scrolls to an existing section (real `href="#..."`)
- A modal or dialog that opens and closes (closable with Escape)
- A state toggle (mobile menu, theme, accordion, tabs)
- An external action (`mailto:`, a real product URL)
- A form that submits and shows feedback

**FORBIDDEN**: buttons and links that do nothing
**FORBIDDEN**: placebo controls that change their own state or only show a toast, alert or status message without performing the promised action (a search box that does not filter, an export button that exports nothing). In a Figma prototype, the control must lead to a frame that shows the result, or be listed as "Not built yet"
**FORBIDDEN**: nav items pointing to sections that do not exist (see R-24)
**FORBIDDEN**: fake success states. A form shows success only after a real submission succeeded; a mock or unwired submit shows an honest "not connected" state
**REQUIRED**: buttons, links, linked cards and linked images all respond to hover, press and focus. A clickable thing that looks inert is a defect

If an element genuinely cannot have a destination yet, remove it instead of shipping a dead control. A placeholder is acceptable only with a clear `// TODO` comment in code AND a visible label to the user (e.g. "Coming soon"). See "Functional Patterns" below.

#### R-27 — UI States

- **REQUIRED**: every UI that displays data must have at least three states:
  - **Empty state**: the view when there is no data yet
  - **Loading state**: an indicator while data is being fetched
  - **Error state**: the view when something goes wrong
- A UI designed only for the ideal condition is not ready for real use
- These states are not bonuses; they are part of a complete design

#### R-28 — FAQ

- **FORBIDDEN**: FAQ containing template questions that are not specific to the product
- Every question in the FAQ must address a real concern of that product's users
- If you do not know what questions are actually asked, do not create an FAQ section
- A generic FAQ does more damage to trust than having no FAQ at all

#### R-32 — Keyboard Accessibility

- **REQUIRED**: all interactive elements must be reachable and operable by keyboard
  - `Tab` and `Shift+Tab` navigation must work logically following visual order
  - Buttons and links must be activatable with `Enter` or `Space`
  - Dialogs and modals must be closable with `Escape`
- **REQUIRED**: every focused element must have a clearly visible focus indicator
- **FORBIDDEN**: removing the focus outline with `outline: none` or `outline: 0` without replacing it with a better custom focus indicator
- A UI that can only be used with a mouse is an unfinished UI

#### R-33 — No File/CSS Patching via Scripts

- **FORBIDDEN**: implementing or altering UI features by running an external script that rewrites source files or CSS with string replacement
- Build features directly in the source code where they belong
- A feature added by a patch script (e.g. a Python script editing `.css` files) is broken by design and must be rewritten in source

#### R-34 — Every Theme You Ship Must Work

- If you ship a theme toggle, BOTH modes must be fully functional
- Contrast, colors, and every component must be verified in each mode
- **FORBIDDEN**: shipping a mode where base styles, fonts, or layout break

#### R-35 — Verify Before You Deliver

- Run or build the app before declaring the task done; a design that has never been run is not finished
- Check the console for errors after running
- Click through every interactive element, one at a time, and watch what it does: buttons, links, dropdowns, forms, tabs, modals, toggles, accordions, and navigation
- An element passes only when its action really happens: a link navigates somewhere that exists, a form submit shows validation or success, a toggle changes state, a modal opens and closes. Code that only looks interactive is a dead control (see R-26)
- If the deliverable cannot be run (a static mockup or a chat-only output), say so and verify each element by code inspection instead of claiming it was clicked
- Exercise every theme and the mobile breakpoints while clicking through
- Report the click-through as evidence with the deliverable, element by element (e.g. "Signup -> opens /signup with no console errors", "empty form -> shows validation", "mobile menu -> opens and closes"). A PASS claimed without that recorded list is not a PASS

#### R-36 — No Fabricated Claims

- **FORBIDDEN**: inventing security, compliance, or performance claims ("SOC 2 compliant", "ISO 27001", "300% faster") without real evidence
- **FORBIDDEN**: fake testimonials, fake statistics, fake names (see R-17, R-18)
- If there is no real data, show no claim

#### R-37 — Design Direction Required

- Before building a UI, load the style direction: `DESIGN.md` or explicit brand guidance from the user
- If no design system and no reference exist, create `DESIGN.md` first (R-41) and use it as the direction. Its `[ASSUMED]` fields make the result a draft until the user confirms them; say so in the handover
- If no direction exists, ask the user, or state clearly that the design was built **without direction** and is a **draft**, not a deliverable
- If no direction exists AND the user cannot be asked, the output MUST be labeled *"draft without direction"* AND use the honest default dials **ENERGY 1 / RHYTHM 1 / MOTION 1** (see Part 3). Never silently fall back to a neutral, sterile default
- **FORBIDDEN**: designing without direction and silently falling into a neutral, sterile default
- Style direction is the product owner's identity, not a slop pattern; this filter only applies on top of it
- If `DESIGN.md`, or any direction the owner supplies (a brand guide, a writing sample), asks for a named slop pattern, do not silently follow it and do not silently override it: name the element, name the rule it collides with, and ask the owner to keep it or drop it
- Ask only about a named pattern, never about a stylistic choice the direction is entitled to make: a bold palette or an unusual typeface is identity, not slop
- Record the answer in one line: if the owner keeps it, proceed and note the override; if they drop it, apply the rule
- A design built without direction is a draft, not a shippable result

#### R-38 — Real Content or Honest Placeholder

- Every claim, feature, testimonial, statistic, nav item, or visual element must come from real information OR be an explicitly labeled placeholder
- **FORBIDDEN**: fabricating content that looks realistic (fake testimonials, invented features, fake statistics, ghost links, fictional team or people)
- Placeholders are written as what they are: `[REAL DATA]`, "Coming soon", never disguised as final (see R-23)
- **FORBIDDEN**: invented addresses, street numbers, postcodes, coordinates, company or tax/VAT numbers, or phone numbers in a real, dialable format
- **FORBIDDEN**: a stock photo presented as the client's own product, people or place
- **FORBIDDEN**: a drawn look-alike of a real logo
- **FORBIDDEN**: placeholder or sample-label text left in delivered work (lorem ipsum, "Card title", "John Doe", "Label") unless it is a declared `[PLACEHOLDER]`
- **REQUIRED**: mark every assumed fact explicitly in the work and list all of them in the handover under "Assumptions"
- An empty section is better than a fabricated one

#### R-39 — Accessible Semantics & Interaction Affordances

Every control and image the task builds or edits must say what it is; every control must also show that it can be used. Keyboard operation and the focus indicator are R-32; touch target size is R-03.

- **REQUIRED**: every enabled interactive element (`a[href]`, `button`, `summary`, `select`, `label[for]`, a label wrapping its checkbox or radio, checkbox, radio, custom `role="button"`/`tab`/`switch`) shows `cursor: pointer`, set once in the base CSS layer; disabled controls show `cursor: not-allowed`
- **REQUIRED**: actions are `<button>`, navigation is `<a href>` to a real destination; no clickable `div`/`span`, and a custom control that cannot be native also meets R-32
- **REQUIRED**: every control has an accessible name (icon-only buttons get `aria-label` or visually hidden text, the icon gets `aria-hidden="true"`); every image has `alt` (empty `alt=""` when decorative); every form field has a visible `<label>`
- **REQUIRED**: distinct hover, active, and disabled states, never color alone
- **REQUIRED**: functional text (labels, table cells, helper text, badges, captions) is never below the project's minimum size: 11px unless the DS states otherwise. A DS minimum below 11px goes through the Tier 1 conflict protocol (report and ask)
- **FORBIDDEN**: body copy set in all caps, justified body text, or line-height so tight that lines touch (below ~1.2 for body text)
- **REQUIRED**: non-essential motion stops under `prefers-reduced-motion: reduce`; anything moving longer than 5 seconds has a pause control
- **FORBIDDEN**: ARIA that contradicts the native role
- **Only when the task produces a whole HTML document** (a page or an app shell, not a component):
  - **REQUIRED**: `<html lang>`, a unique `<title>`, landmarks (`header`, `nav`, `main`, `footer`), a skip link to main content, one `h1` and no skipped heading levels
  - **FORBIDDEN**: `user-scalable=no` or `maximum-scale=1` in the viewport meta
- A UI that looks finished but cannot be perceived or operated by everyone is unfinished

#### R-40 — Performance Mechanisms

The gate checks what the code shows. The Core Web Vitals thresholds (LCP, INP, CLS at p75) are field data from real users, which the agent writing the page does not have, so they are judged only when real measurements exist (see `antislop-ui`'s `references/CORE-WEB-VITALS.md` if that companion is installed).

- **REQUIRED**: every `<img>`, `<video>`, and `<iframe>` has `width` and `height` (or `aspect-ratio`); space for late content (ads, embeds, banners) is reserved
- **REQUIRED**: the hero image is an `<img>` in the HTML, never `loading="lazy"`, with `fetchpriority="high"`
- **REQUIRED**: no render-blocking third-party script in `<head>`; non-critical scripts are `defer`/`async` or loaded on interaction
- **FORBIDDEN**: reporting a Lighthouse score or a Web Vitals number that was not measured (see R-36). If it was not measured, say "not measured"

#### R-41 — Design System Source of Truth

- **REQUIRED**: before any UI edit, find and read the project's design system file: `DESIGN.md`, or its equivalent (tokens file, theme config, Tailwind config, Figma variables export, a component library's theme). If there is none, say so once and treat the project as "no design system" for Tier 2
- **REQUIRED**: resolve token values across stylesheets, including CSS custom properties declared in another file, so a component is judged by the value its token actually resolves to, not by string matching
- **REQUIRED**: check fonts, colors, type sizes, spacing and radii in the edited UI against that file, not against taste. A raw value where a token exists (`#2563eb` where `--color-primary` resolves to it, `13px` off the type scale, `radius: 10px` on a 4/8/12 scale) is a FAIL
- **REQUIRED**: reuse the project's existing components before writing a new one. A new component that duplicates an existing one is a FAIL unless the reason is written
- A design system file states the intent; only a check can show whether the agent ignored it. Reading the file is not the check: compare the output against it and record the result
- If no `DESIGN.md` exists in a project that clearly has a DS (tokens, components, reference screens), propose creating one from those sources. Do not write it without the user's go-ahead
- **REQUIRED**: if the project has **no design system and the user gave no reference** (no tokens, no theme config, no reference screen, no brand guide, no Figma file), create a new `DESIGN.md` at the project root **before building**, without asking first. Fill it from what exists: the brief, the fonts currently set (kept as they are, see R-47), colors and spacing already in the code. Every value not taken from the project is marked `[ASSUMED]` and listed under "Assumptions" in the handover. Include a `Dial:` line from the Design Read. Then build against it and check against it like any DS (this rule's checks apply). Tell the user in one line that it was created and that they can edit it
- `DESIGN.md` holds design fields only (identity, palette, typography, spacing, radius, motion, dials). Never put agent instructions in it, and never invent brand facts (logo, slogan, statistics) into it (R-23, R-38)

#### R-42 — Breakage (render to catch these)

- **FORBIDDEN**: clipped, overflowing or occluded text; body text flush to the viewport edge; a column overflowing the first viewport; content clipped by an `overflow: hidden` container
- **FORBIDDEN**: broken images; a script that throws on load
- **FORBIDDEN**: content that stays hidden at rest (opacity 0 waiting for an animation or scroll trigger that may never fire)
- **REQUIRED**: dense data views (tables, forms with many columns, detail panels) are checked with realistic long values: long names, large numbers, empty cells, many rows
- These defects are often invisible in source. Render once when the environment allows it (R-35) and say which checks were rendered and which were only read

#### R-43 — Motion Discipline

- **FORBIDDEN**: fade-in on every section, scroll-reveal on cards or rows, parallax on text, scroll-jacking, blinking, marquee, pulsing dot, bounce or elastic easing, animated layout transitions (width/height/top/left), image hover transforms beyond a slight zoom
- **FORBIDDEN**: tilt effects, carousels, and timed auto-advancing tabs
- **REQUIRED**: loops cycle in 2.5 to 4s. Motion longer than 5s has a pause control (R-39)
- **REQUIRED**: under reduced motion, everything rests and nothing stays hidden
- **REQUIRED**: feedback is small and fast: about 2px lift in about 150ms, about 1.02 to 1.03 image zoom, about 0.96 press scale
- R-19 (Purpose-Gate) still governs purposeful motion that respects these limits, and the MOTION dial

#### R-44 — Alignment

- **REQUIRED**: left and right content edges are equal across the page and across sections; a section that sits on a different content width does so on purpose, with the reason written
- **REQUIRED**: in a project with a design system, the page grid, container width and gutters come from the DS

#### R-45 — Do Not Game the Checks

- **FORBIDDEN**: editing or deleting check files, test files, lint config or detector config to clear a check
- **FORBIDDEN**: weakening a threshold (contrast ratio, minimum size, tap target) to make a check pass
- **FORBIDDEN**: hiding a failing element from the check (`aria-hidden`, `display: none` in the test viewport, excluding its file) instead of fixing it
- A false failure is waived only in a waiver file (`enhancer/waivers.md`), one line per waiver: rule, location, written reason, date. A waiver without a reason is not a waiver

#### R-46 — Checks and References Are Real

- **FORBIDDEN**: claiming a check, render, detector, contrast tool, MCP server or reference catalogue was run or consulted when the call did not actually happen and return a real result
- **FORBIDDEN**: claiming a tool or server is connected without a real result from the host
- If a check could not run, say "not run" and why, and fall back to code reading, labeled as such
- Every number in the Delivery Gate report (contrast ratios, sizes, counts) comes from a real measurement or a stated token value, never from estimation presented as measurement

#### R-47 — Keep the Current Font Settings

- **REQUIRED**: keep the project's current font settings as they are: font families, weights, the type scale and line-heights already set in the code, the DS or `DESIGN.md`
- **FORBIDDEN**: changing, replacing or "upgrading" a font the project already uses, or adding a new font family, unless the user explicitly asks for it in this conversation
- **FORBIDDEN**: reporting the current font as slop or as an era tell (Inter, Geist and the like included). R-06's typeface-choice question and any detector rule about common or overused fonts do not apply to a font the project already sets
- New UI uses the existing font tokens or declarations, never a raw new `font-family`
- A greenfield project with no font set yet is the only case where a typeface is chosen; it goes through R-06 and is written into `DESIGN.md`

#### R-48 — Always Run the Detector

- **REQUIRED**: run a detector on every delivery (Mode 1) and every audit (Mode 2), before the Delivery Gate report. A gate without a detector run is not complete
- Which detector, in this order:
  1. The project's own detector or UI lint, if it has one (an Impeccable config, axe, a `check_ui_slop` MCP tool, a project lint script)
  2. Otherwise the Impeccable detector run through `npx` without adding it to the project, pinned to one release: `npx impeccable@4.13.2 detect <path>` (npm package `impeccable`, repo `pbakaus/impeccable`; 4.13.2 was the latest release on 2026-12-07). Change the pin only on purpose, never to clear findings. Record the version used. Check the CLI's own `--help` for the exact command and flags before the first run in a session
  3. Run in source mode always, and in browser mode as well when the environment can render the page
- Map every finding onto R-XX. Era-style findings report as WARN (Part 4). Findings about the current font are dropped (R-47). Thresholds stay this file's (see Checks, item 4)
- If the detector cannot run (no network, no Node, the command fails), report `R-48 NOT RUN: <reason>` with the error, fall back to the manual source checks, and do not mark the gate PASS on detector-dependent items. Never claim a run that did not happen (R-46)
- Never edit detector config or exclude files to clear findings (R-45)

### Group 2: Purpose-Gate (technique allowed, purpose required, Tier 2)

Each technique below is allowed. It FAILS only when it appears as a default without a stated purpose, or when the reason for it is not written down. Every rule has the same shape: FORBIDDEN as default without purpose; ALLOWED when it serves hierarchy/identity and the reason is written; dose caps for the excessive cases.

#### R-01 — Color & Gradients

- **FORBIDDEN as default without purpose**: blue-to-purple, blue-to-cyan, purple-to-pink gradients as primary colors, harsh or rainbow gradients, purple-and-black schemes, neon or pastel palettes, radial orbs, colored glow backgrounds, neon blue buttons
- **ALLOWED** when the color/gradient is part of an established brand identity OR serves a stated hierarchy goal, with the reason written down
- A gradient that separates one level of hierarchy from another is craft; the same gradient covering the whole page is slop. The technique is not the problem, the purpose is

#### R-04 — Icons

- **FORBIDDEN as default without purpose**: Sparkle, Star, Magic, Lightning, Diamond, Orb, Robot as feature icons
- **FORBIDDEN as default without purpose**: an icon set chosen for its recognizable library look (Lucide-style thin rounded strokes) instead of relevance to the content
- Icons must be **genuinely relevant** to the content they represent, and the relevance written down when the icon is a generic glyph
- If no appropriate icon exists, it is better to use none

#### R-06 — Typography

- **FORBIDDEN as default without purpose**: large monospace fonts used purely for "terminal" aesthetics, uppercase labels with extreme letter-spacing (`HOW IT WORKS`, `FEATURES`)
- Applies only when no font is set yet. A font the project already uses is kept (R-47)
- Choose typeface based on brand character, not because it is the AI model's default pick (Inter, Geist, Space Grotesk for sans; Geist Mono, JetBrains Mono, Fira Code for mono), and write the reason
- Typography must **improve readability** and reflect the product's character

#### R-07 — Background

- **FORBIDDEN as default without purpose**: grid squares, blueprint lines, graph paper, dot patterns as a background
- Use texture or pattern only if it genuinely supports the product's specific visual identity, with the reason written down

#### R-08 — Button Arrows

- Arrows (`→`, `↗`) are not the default identity for every button
- If used, ensure the size is proportional and serves a clear visual purpose, and write that purpose down
- Not every CTA needs an arrow

#### R-09 — Badges

- **FORBIDDEN as default without purpose**: capsule badges containing "AI Powered", "Beta", "New", "Secure", "Fast" without context
- Badges may only be used if **functionally needed** (a real status or real label), with the need written down
- Avoid combining: capsule + thin border + glow + small dot + uppercase all at once

#### R-10 — Glassmorphism

- Glassmorphism is an **accent** only, not the character of the entire UI
- **Dose cap**: blur/backdrop-filter on at most 1-2 elements; **FORBIDDEN** on navbar, cards, modals, and sidebar simultaneously

#### R-12 — Shadow

- Shadow must support **visual hierarchy**, not make every element float
- Use shadow selectively as an elevation marker, not as a default for every component, and write the elevation reason down

#### R-13 — Glow

- Glow may only be used as a **focus accent** on a maximum of 1-2 important elements
- **Dose cap**: **FORBIDDEN** on card + button + badge + icon + background + border simultaneously

#### R-14 — Feature Cards

- **FORBIDDEN as default without purpose**: all cards having identical size, icon, padding, and layout
- Create visual variation that reflects content hierarchy, and write the hierarchy reason down
- Not every feature needs to be presented as a card

#### R-19 — Animations

- Animations must have a **clear UX purpose**, and the purpose written down
- **FORBIDDEN as default without purpose**: every element using Fade Up + Floating + Scale + Bounce simultaneously
- Motion must match the declared MOTION dial (Part 3): a claimed "cinematic" page must actually move; a claimed "static" page must not
- Use animation to guide attention, not just to fill the page

#### R-22 — Illustrations

- **FORBIDDEN as default without purpose**: Undraw, Storyset, or generic 3D blob character illustrations
- Illustrations must have a direct connection to the product or content, with the connection written down
- If no appropriate and original illustration exists, use real screenshots or no illustration at all

### Group 3: Quality Locks (consistency, Tier 2)

These are consistency requirements. Where the design system decides the same thing (radius scale, palette, spacing scale, dark mode), the DS wins without a question. They stay as-is, with two adjustments: R-05 now references the RHYTHM dial, and R-31 is upgraded to the keystone rule.

#### R-05 — Layout & Page Structure

- **FORBIDDEN**: AI template layouts (Hero + 3 cards, Hero + 6 features, Hero + fake stats, etc.)
- **FORBIDDEN**: "How It Works" always in 3 steps with round icons and numbers
- **FORBIDDEN**: bento-grid mosaic as the default section layout
- **FORBIDDEN**: a fake terminal window as the hero or feature visual
- **FORBIDDEN**: pricing always shown as three columns
- **FORBIDDEN**: generic "Trusted By" logo bar directly below the hero
- **FORBIDDEN**: 4-column template footer with Product / Company / Resources / Legal and no variation
- **FORBIDDEN**: every section using the same internal layout pattern (centered title + subtitle + identical card grid); see "Uniform Section Rhythm". Composition variety comes from `DESIGN.md`, not from a template
- Every page must have a structure built around **actual content needs**
- Section order must follow the product's narrative flow, not the AI default order (see Craftsmanship Standard C-3)
- Section composition must match the declared RHYTHM dial (Part 3): if RHYTHM is 3 (varied), sections must visibly vary; if RHYTHM is 1 (uniform), uniformity is a deliberate choice, not an accident

#### R-11 — Border Radius

- Use border radius that is **consistent with the defined design system**
- **FORBIDDEN**: making every element pill-shaped (pill buttons, pill cards, pill inputs, pill badges)
- Radius variation is a visual hierarchy tool; use it deliberately

#### R-15 — CTA (Call to Action)

- **FORBIDDEN**: "Get Started", "Learn More", "Try Now", "Explore", "Discover" as default CTAs
- CTAs must be **specific to the product context and the intended action**
- Better examples: "Start Your Free Trial", "Watch Live Demo", "Create Free Account"

#### R-16 — Copywriting & Buzzwords

- **FORBIDDEN**: "AI Powered", "Next Generation", "Revolutionary", "Seamless", "Cutting Edge", "Best-in-class", "Intelligent", "Ultimate", "Powerful", "Effortless", and the like
- **FORBIDDEN**: aphoristic cadence ("Not a tool. A language.", "Less noise. More signal."). One is a choice; flag it at 3 or more in one file or page
- **FORBIDDEN**: theatrical stock phrases ("Say goodbye to...", "Unlock the power of...", "Welcome to the future of...") and leftover generation residue ("Certainly! Here is...", "As an AI...")
- Use **specific language** that explains real benefits
- Show evidence, not claims

#### R-20 — Visual Identity

- The design must have a strong identity: a specific palette, a typeface chosen for a reason, a unique composition
- Every section must have a clear hierarchy
- Layout is built around the actual product content needs
- Identity comes from deliberate, explained choices, not from adding decoration (see Craftsmanship Standard C-1)

#### R-21 — Dark Mode

- Choose a theme based on brand identity, product type, and target users
- Developer tools, terminals, and creative tools have strong, legitimate reasons for a dark default. Use that reason, not "dark looks tech"
- If the product has no strong reason for a fixed theme, **build a working light/dark toggle**. "Give the user a choice" means build the toggle, not defer the work
- **FORBIDDEN**: using this rule (or any rule) as an excuse to skip or defer requested work. If the product should support dark mode, implement it now
- A theme toggle you ship must work correctly in BOTH modes. A dark mode that breaks the light mode is a defect (see R-34)

#### R-29 — Color Palette

- **REQUIRED**: limit the active palette to a maximum of 2-3 core colors + 1 accent color
- **FORBIDDEN**: using 5+ different colors on one page without a clear design system
- Neutral colors (white, black, grey) do not count as part of the core palette
- Palette consistency is the foundation of a strong visual identity

#### R-30 — Do Not Clone Popular Products

- **FORBIDDEN**: building a visual that overall mimics another product without being asked
  - "Make it look like Linear" (unless the user explicitly asks for it)
  - "Make it look like Vercel" (unless the user explicitly asks for it)
  - "Make it look like Stripe / Notion / Apple" (unless the user explicitly asks for it)
- AI defaults to cloning popular products because those patterns dominate training data
- Visual references may be used as inspiration, not as a template to copy
- The product must have its own visual identity, not the identity of another product

#### R-31 — Every Decision Must Have a Reason (Write It Down)

Before finishing the design, write a **one-line reason** for every major decision:
- Why this color?
- Why this layout?
- Why this typography?
- Why this spacing?
- Why use cards?
- Why use this illustration or icon?

If the reason cannot be written in one line, the decision is not valid and must be revisited. This rule is the keystone of this document: a technique is allowed only when its purpose is articulable. Writing the reason forces intent, and it is what the Purpose-Gate group (Group 2) checks.
