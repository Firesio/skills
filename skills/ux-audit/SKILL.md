---
name: ux-audit
description: >-
  Audits any web, desktop, or mobile application (a single screen, a feature
  flow, or the whole system) for UI/UX flaws, semantic contradictions,
  over-engineered or redundant architecture, unnecessary setup steps, visual
  craft problems, accessibility gaps, and interaction bugs—proposing decisive
  cuts, simplifications, fixes, and best-practice redesigns, and automatically
  escalating architectural or platform-primitive root causes to
  `architecture-audit`. Use whenever the user asks to review UI/UX, audit a
  screen/feature or whole system, spot semantic or architectural flaws, remove
  bloat/redundancy, or redesign a product to be cleaner and easier to use.
---

# UI/UX, Information Architecture & Semantic Audit

Use this skill to critique **a single component/screen**, **a user flow**, or
**an entire application** with the rigor of a Founder-minded Principal Product
Architect and Staff Product Designer—identifying what to **cut**, **merge**,
**simplify**, **redesign**, **fix**, or **escalate to architectural root-cause
redesign**.

## Operating Modes

Choose the mode that matches the user's request:
- **Targeted Audit (single screen, component, or screenshot):** Inspect the
  rendered visual(s) and surrounding flow directly through the protocol below.
  Keep the report compact (omit multi-screen Blueprint and Roadmap sections when
  there are only a handful of local findings).
- **System / Feature Audit (multi-page or full product):** Run in two disciplined
  phases so code familiarity never excuses bad UX, and UX findings never stop at
  cosmetic band-aids:
  - **Phase 1 — Blind Critic:** Spawn **blind critic subagent(s)** explicitly
    forbidden from reading source code, data schemas, configs, or backend logic.
    They inspect the live running application via browser, simulator/device, or
    screenshots across **first-run/empty**, **populated/active**,
    **loading/error**, and **harsh conditions** (slow/offline network,
    mid-action reload/navigation, narrow mobile viewports, large dynamic text),
    interact with every control, and report raw observed friction. *(Fallback:
    if subagents or a live runtime are unavailable, inspect rendered visuals/DOM
    artifacts strictly before reading code and state that constraint in Audit
    Coverage.)*
  - **Mandatory Full-Surface Coverage & Honest Accounting:** A full-system audit
    is NEVER complete if it only inspects one view or admin panel. Audit **every
    reachable user-facing surface end-to-end**:
    1. **Internal / Admin / Operator surfaces** (dashboards, workspaces,
       lists/queues, detail views, creation flows, settings, account/admin
       controls, activity/audit logs)
    2. **External / End-User surfaces** (public web pages, native mobile/desktop
       screens, embedded views, modals/sheets, self-service portals,
       authenticated vs. anonymous states, across **desktop and mobile form
       factors**)
    3. **Async & Outbound touchpoints** (emails, push/in-app/lock-screen
       notifications, generated or printable documents, empty/offline/error
       states)
    4. **Host & OS / Platform integrations** (embedded modules, extensions,
       widgets, deep links, native OS/platform conventions, and design-system or
       theme inheritance)
    Never guess or hallucinate surfaces you could not inspect; record every
    unreachable surface in **Audit Coverage** with the exact blocker.
  - **Phase 2 — Domain Reconcile & Architectural Escalation (Coordinator):**
    Before finalizing recommendations, (a) reconcile bold cuts against genuine
    business, legal/compliance, or power-user constraints—distinguishing true
    bloat (`CUT`) from mandatory capabilities misplaced in the primary flow
    (`SIMPLIFY` / progressive disclosure)—and (b) run the **Architectural
    Escalation Gate** (Step 4) on every finding.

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
3. **User content before app chrome.** What the user opened the app to see or
   resolve (due items, live records, primary work) comes before what the app
   wants to promote (setup checklists, announcements, tips). Onboarding should
   be concise, auto-verified from real state, and disappear once completed—never
   a permanent detour page.
4. **Decisive single recommendation.** Never hedge with wishy-washy menus of
   options ("you could either keep X, rename Y, or remove Z"). Commit to **one
   opinionated, best-practice recommendation** (`CUT`, `MERGE`, `SIMPLIFY`,
   `REDESIGN`, `FIX`, or `ESCALATE → architecture-audit`) backed by clear UX and
   architectural reasoning. Mention a 1-line tradeoff only when a bold `CUT`
   removes a genuinely niche capability.
5. **Judge rendered reality, never code.** Always evaluate actual visual output
   across viewports and states—never infer UX quality from source code, markup,
   or successful network responses.
6. **Zero polite filler & category-leader craft bar.** Never pad with praise
   ("looks clean", "works well"). Actively hunt for friction, contradictions,
   bloat, dead ends, visual slop, and weak defaults—benchmarking against native
   host conventions and top-tier modern software (e.g., Linear, Stripe, Notion,
   Apple).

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
  the primary content, decision, or single primary action—or do secondary
  labels, onboarding banners, chrome, or alerts steal focus?
- **Layout & visual craft:** Are space, alignment, containment, typography,
  contrast, touch/pointer ergonomics (≥44px touch targets, dynamic text), and
  viewport/safe-area bounds disciplined—free of clipping, awkward overflow,
  unnecessary chrome, or visual clutter?
- **Visual honesty & native fit:** Do tones, weights, icons, and styling
  truthfully communicate meaning and harmonize seamlessly with the host
  platform's visual language?

### Step 3 — Interrogate Through 5 Universal Lenses

Evaluate every screen, flow, and cross-screen relationship across all five:

1. **Information Architecture, Consolidation & Subtraction**
   - Are navigation, screens, and sections organized around how the user thinks,
     with **one canonical source of truth** per concept?
   - Identify duplicated controls, competing filters, redundant summaries,
     middleman/wrapper screens (e.g., dedicated setup detour pages), dead-end
     detours, or over-engineered layers—recommend **CUTTING**, **MERGING**, or
     **SIMPLIFYING** them rather than patching around structural bloat.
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

3. **Interaction Design, Affordance, Recovery & Accessibility**
   - Does every control fit the nature and cardinality of the choice, match
     input/interaction ergonomics (pointer, keyboard, or touch/gestures), and
     match feedback weight to the action's significance?
   - **Reversible actions & always-open escape hatches:** Do edits/deletions give
     clear in-place confirmation with immediate **Undo** (without pushing users
     to another screen)? Do close/cancel controls (`✕`, Back) remain responsive
     even when hardware, network, or background jobs stall?
   - **Accessibility & canonical patterns:** Check keyboard navigation, focus
     management, screen-reader/VoiceOver labels on icon-only controls, contrast,
     and non-color meaning cues. Replace brittle homemade UI primitives with the
     host design system's canonical pattern (verified against its docs/manifest
     when available) or a proven standard library.

4. **Cognitive Load, Scannability & Progressive Disclosure**
   - Can lists, tables, feeds, and histories be scanned in seconds—showing only
     decision-critical signals up front (without truncating critical facts like
     times, amounts, or codes) and placing advanced controls in **one clearly
     named home**?
   - Does the interface stay cleanly scoped to the active mode/item—hiding
     irrelevant actions and inactive sub-configurations—and handle **loading**,
     **empty** (with one clear next step), **error** (plain cause + Retry), and
     **extreme data** (0, 1, 100+ items, long strings) gracefully?

5. **Semantic Integrity & Cross-Surface Consistency**
   - **Conceptual accuracy & plain language:** Do headings, labels, navigation
     items, and groupings use **one name per concept** in the user's voice
     (never internal/developer jargon) across all screens and locales?
   - **State honesty:** Do visual semantics (colors, tones, badges, banners,
     button hierarchy, icons) truthfully reflect actual system state, priority,
     and risk? Reserve destructive/danger tones strictly for loss or deletion,
     not reversible toggles.
   - **End-to-end coherence & privacy:** Do settings and promises on admin
     screens match actual behavior on external/end-user surfaces, async
     messages, widgets, and lock-screen notifications (including masking locked
     or sensitive data)?

### Step 4 — Architectural Escalation Gate (UX → Architecture Bridge)

**Never prescribe a UI band-aid for an architectural or platform-primitive root
cause** (no "add a prettier spinner", no "add a 'don't close this screen'
warning", no "polish the copy-paste wizard"). Before writing recommendations,
check every finding against these **6 Architectural Smell Triggers**:

1. **FOUC, flicker, blank flash, or slow spinner** on an embedded, storefront,
   or extension surface *(suspect runtime fetch or script injection instead of
   host-native rendering/metafield/SSR or unbatched critical path)*.
2. **Manual setup/copy-paste snippets, external redirect detours, or non-native
   chrome imitating the host** *(suspect missing host-platform native primitive:
   theme block, platform function, UI extension, flow trigger, OS intent/widget,
   or native dialog)*.
3. **Cross-surface state drift, stale views, or manual "Refresh/Sync" buttons**
   *(suspect split source of truth, dual writers, or missing invalidation)*.
4. **Lost progress, infinite spinner, duplicate submissions, or resurrected
   deleted items** under reload, screen exit, kill, offline, or rapid clicks
   *(suspect view-owned async tasks instead of durable queue/workflow,
   non-atomic writes, or missing idempotency)*.
5. **Client-side bypassable rules, missing permission checks, or sensitive data
   leaking onto secondary surfaces** *(suspect wrong enforcement layer or
   fragmented auth/privacy gates)*.
6. **Hostile-environment breakage** *(host theme CSS bleed, `rem` root scaling
   break, OS notification/background limits)*.

**Escalation rule:**
- **With codebase access:** Automatically load and run **`architecture-audit`**
  in *Symptom-Driven Escalation* mode, passing the tripped findings as the
  Symptom Brief *(if `architecture-audit` is not installed, run a white-box code
  trace + live host-platform docs lookup directly)*. Replace naive UI fixes with
  the structural/platform-native spec and merge into **one unified Fix
  Roadmap** (placing architectural unlocks in **Wave 1** before UI polish).
- **Without codebase access (screenshots/live UI only):** Keep the finding, tag
  it `[Suspected Architecture/Platform Root Cause]`, state the suspected
  mechanism, refuse UI band-aids, and instruct the user to run
  `architecture-audit` with repository access.

---

## Output Format

- **Targeted Audit (single screen/component):** Output **Scope & Job**,
  **3-Second Scan**, and **Itemized Findings** (ordered by severity).
- **System / Feature Audit (multi-screen or full product):** Organize into:
  1. **Audit Coverage** (`Surface` | `Audited / Blocked` | `States & Viewports Tested / Reason if Blocked`)
  2. **System Architecture & Simplification Blueprint**:
     - **Architecture / Platform Escalations:** UX symptoms upgraded to
       root-cause structural or native-platform moves (via `architecture-audit`).
     - **Cut / Remove:** Screens, sections, controls, or setup steps to delete.
     - **Merge / Consolidate:** Duplicate or fragmented concepts to collapse.
     - **Simplify:** Cumbersome flows or configurations to reduce.
     - **Target IA (Before → After):** Concise map showing the cleaner structure.
  3. **Cross-Screen / Systemic Issues**
  4. **Per-Screen Findings** (brief Job + 3-Second Scan, then itemized issues)
  5. **Unified Prioritized Fix Roadmap** (Wave 1: Structural / Platform-Native
     Unlocks → Wave 2: IA & Workflow Cuts/Simplifications → Wave 3: Visual
     Craft, Copy & Accessibility)

Every finding MUST follow this exact structure:
- **Severity:** `P0 Broken` | `P1 Architecture / UX Friction` | `P2 Craft / Copy`
- **Action:** `CUT` | `MERGE` | `SIMPLIFY` | `REDESIGN` | `FIX` *(broken
  runtime, layout, or a11y defects only—never use `FIX` to patch structural
  bloat)* | `ESCALATE → architecture-audit` *(upgraded in-place when codebase is
  accessible)*
- **Location / State / Viewport:** Exact screen/route/surface, state
  (empty/populated/loading/error/offline), and viewport/platform
- **Lens:** Which lens (or Escalation Trigger) caught it
- **What's wrong:** Exact UI element and concrete symptom observed
- **Why it hurts the user:** Measurable cognitive, trust, or workflow cost
- **Best-practice recommendation (one decisive spec):** Concrete,
  implementation-ready solution — never a hedged list of alternatives —
  specifying:
  (a) what to cut/merge/simplify/fix or the exact canonical UI pattern/library
      class (or upgraded architectural primitive when escalated),
  (b) the target layout, IA & visual hierarchy,
  (c) default values, edge-state, and Undo/recovery behavior (if applicable),
  (d) the interaction flow (what happens on click/change/save), plus a 1-line
      tradeoff only if a bold `CUT` removes a niche capability.
