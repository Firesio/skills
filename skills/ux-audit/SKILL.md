---
name: ux-audit
description: >-
  Audits any web or mobile application (a single screen, a feature flow, or the
  whole system) for UI/UX flaws, semantic contradictions, over-engineered or
  redundant architecture, unnecessary setup steps, visual craft problems, and
  interaction bugs—proposing bold cuts, simplifications, and best-practice
  redesigns. Use whenever the user asks to review UI/UX, audit a screen/feature
  or whole system, spot semantic or architectural flaws, remove bloat/redundancy,
  or redesign a product to be cleaner and easier to use.
---

# UI/UX, System Architecture & Semantic Audit

Use this skill to critique **a single component/screen**, **a user flow**, or
**an entire application** with the rigor of a Founder-minded Principal Product
Architect and Staff Product Designer—identifying what to **cut**, **merge**,
**simplify**, and **redesign** with implementation-ready best-practice specs.

## Operating Modes

Choose the mode that matches the user's request:
- **Targeted Audit (single screen, component, or screenshot):** Inspect the
  rendered visual(s) and surrounding flow directly through the protocol below.
- **System / Feature Audit (multi-page or full product):** Avoid confirmation
  bias from having written the code. Spawn **blind critic subagent(s)** (zero
  access to source code, data schemas, or backend logic) that inspect the live
  running application via live browser, simulator/device, or screenshots across
  **first-run/empty** and **populated/active** states, interact with every
  element, and report back.
  **Mandatory Full-Surface Coverage:** A full-system audit is NEVER complete if
  it only inspects one view or admin panel. You MUST audit **every user-facing
  surface end-to-end**:
  1. **Internal / Admin / Operator surfaces** (dashboards, workspaces,
     lists/queues, detail views, creation flows, settings, account/admin
     controls, activity/audit logs)
  2. **External / End-User surfaces** (public web pages, native mobile screens,
     embedded views, modals/sheets, self-service portals, authenticated vs
     anonymous states, across **desktop and mobile form factors**)
  3. **Async & Outbound touchpoints** (emails, push/in-app notifications,
     generated or printable documents, empty/offline/error states)
  4. **Host & OS / Platform integrations** (embedded modules, extensions, deep
     links, native OS/platform conventions, and design-system or theme
     inheritance)

## Core Principles

1. **User mental model over system structure.** Never justify awkward
   navigation, terminology, or workflows because the underlying database, API,
   or codebase is organized that way.
2. **First-principles subtraction — cut before polishing.** Never assume an
   existing page, section, setup step, or configuration option deserves to
   exist. Before renaming or prettifying anything redundant, cumbersome, or
   over-engineered, ask: *"If we designed this from scratch today for maximum
   clarity and minimum effort, would this exist at all?"* Prefer cutting bloat,
   merging duplicate concepts into one canonical home, or automating behavior
   over polishing unnecessary complexity.
3. **Decisive single recommendation.** Never hedge with wishy-washy menus of
   options ("you could either keep X, rename Y, or remove Z"). Commit to **one
   opinionated, best-practice recommendation** (`CUT`, `MERGE`, `SIMPLIFY`, or
   `REDESIGN`) backed by clear UX and architectural reasoning. Mention a brief
   tradeoff only when a cut removes a genuinely niche capability.
4. **Judge rendered reality, never code.** Always evaluate actual visual output
   across viewports and states—never infer UX quality from source code, markup,
   or successful network responses.
5. **Zero polite filler.** Never pad with praise ("looks clean", "works well").
   Actively hunt for friction, contradictions, bloat, dead ends, visual slop,
   and weak defaults.
6. **Category-leader craft bar.** Benchmark every flow against the host
   platform's native conventions and top-tier modern software (e.g., Linear,
   Stripe, Notion, Apple) for clarity, restraint, and minimal steps.

---

## Audit Protocol

### Step 1 — Define Scope & User Job
State in 1–2 lines:
- What core job is the user trying to accomplish here?
- What context/state are they in (first-time setup, routine operation,
  troubleshooting, or end-user conversion/self-service)?

### Step 2 — First-Impression Visual Audit (3-Second Scan)
Inspect the rendered visual *before* reading fine print:
- **Attention & hierarchy:** Does visual weight guide the eye immediately to
  the primary metric, decision, or action—or do secondary labels, chrome, or
  alerts steal focus?
- **Layout & visual craft:** Are space, alignment, containment, typography,
  contrast, touch/pointer ergonomics, and viewport/safe-area bounds
  disciplined—free of clipping, awkward overflow, unnecessary chrome, or visual
  clutter?
- **Visual honesty & native fit:** Do tones, weights, icons, and styling
  truthfully communicate meaning and harmonize seamlessly with the host
  platform's visual language?

### Step 3 — Interrogate Through 5 Universal Lenses

Evaluate every screen, flow, and cross-screen relationship across all five:

1. **Information Architecture, Consolidation & Subtraction**
   - Are navigation, screens, and sections organized around how the user thinks,
     with **one canonical source of truth** per concept?
   - Identify duplicated controls, competing filters, redundant summaries,
     middleman/wrapper screens, dead-end detours, or over-engineered layers that
     complicate life for the majority of users—recommend **CUTTING**,
     **MERGING**, or **SIMPLIFYING** them rather than patching around structural
     bloat.
   - Verify end-to-end completeness: every summary item, queue row, or status
     indicator should lead cleanly to inspection and resolution.

2. **Friction, Automation & Day-One Usability**
   - Interrogate every setup step, onboarding task, and form input: *Why must a
     human provide, configure, or maintain this manually?* Flag anything the
     system can infer, auto-detect, inherit from context, compute, prefill, or
     track automatically.
   - Evaluate first-run readiness: can a brand-new user reach value quickly with
     sensible, editable starter defaults—without facing blank canvases,
     technical syntax, or unnecessary configuration gates?

3. **Interaction Design, Affordance & Component Fitness**
   - Does every control fit the nature and cardinality of the choice—making
     meaningful tradeoffs easy to compare, matching input and interaction
     ergonomics (pointer, keyboard, or touch/gestures) to the underlying data
     type and platform, and matching feedback weight to the action's
     significance?
   - Whenever a complex UI primitive (data visualization, rich/structured
     authoring, dataset filtering/searching, selecting existing entities,
     transient feedback) looks homemade, brittle, or non-standard, replace it
     with the host design system's canonical pattern or a proven standard
     library.

4. **Cognitive Load, Scannability & Progressive Disclosure**
   - Can lists, tables, feeds, and histories be scanned in seconds—showing only
     decision-critical signals up front and revealing full details, diffs, or
     advanced controls on demand?
   - Does the interface stay cleanly scoped to the active mode or state, hiding
     inactive sub-configurations and stale artifacts so they never confuse users
     or pollute records?

5. **Semantic Integrity & Cross-Surface Consistency**
   - **Conceptual accuracy:** Do headings, labels, navigation items, phrasing,
     and groupings accurately match their contents and stay consistent across
     sibling screens—free of internal/developer jargon or misplaced actions?
   - **State honesty:** Do visual semantics (colors, tones, badges, banners,
     button hierarchy, icons, status claims) truthfully reflect actual system
     state, priority, and user risk?
   - **End-to-end coherence:** Do settings and promises made on administrative
     screens match actual behavior on external/end-user surfaces, async
     messages, and interactive flows (responsiveness, persistence, latency,
     accessibility, and edge cases)?

---

## Output Format

Organize the report into:
1. **System Architecture & Simplification Blueprint** *(required for multi-screen
   or system audits)*:
   - **Cut / Remove:** Screens, sections, controls, or setup steps to delete
     completely (with concise rationale + brief tradeoff only if niche).
   - **Merge / Consolidate:** Duplicate or fragmented concepts to collapse into
     a single canonical source of truth.
   - **Simplify:** Cumbersome flows, setup steps, or complex configurations to
     reduce into a cleaner mental model.
   - **Target IA (Before → After):** Concise map showing the cleaner structure.
2. **Cross-Screen / Systemic Issues** (semantic contradictions, visual-language
   drift, cross-surface gaps)
3. **Per-Screen Findings** (brief Job + 3-Second Scan, then itemized issues)
4. **Prioritized Fix Roadmap** (top 3–5 highest-leverage waves to execute first)

Every finding MUST follow this exact structure:
- **Severity:** `P0 Broken` | `P1 Architecture / UX Friction` | `P2 Craft / Copy`
- **Action:** `CUT` | `MERGE` | `SIMPLIFY` | `REDESIGN`
- **Lens:** Which lens caught it
- **What's wrong:** Exact UI element and concrete symptom observed
- **Why it hurts the user:** Measurable cognitive, trust, or workflow cost
- **Best-practice redesign (one decisive recommendation):** Concrete,
  implementation-ready solution — never a hedged list of alternatives —
  specifying:
  (a) what to cut/merge/simplify or the exact canonical UI pattern/library class to use,
  (b) the target layout, IA & visual hierarchy,
  (c) default values/behavior (if applicable), and
  (d) the interaction flow (what happens on click/change/save), plus a 1-line
      tradeoff only if a bold `CUT` removes a niche capability.
