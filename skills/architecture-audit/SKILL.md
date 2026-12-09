---
name: architecture-audit
description: >-
  Audits any web, mobile, desktop, serverless, AI, or platform-extension
  application's system and integration architecture to uncover non-obvious
  structural flaws, brittle workarounds that should be replaced with native
  host-platform primitives, durability and crash-recovery gaps, state/sync
  contradictions, latency/cost bottlenecks, and security boundaries—proposing
  decisive re-architectures with safe migration paths and regression guard
  tests. Use whenever the user asks to review system architecture, replace
  workarounds with platform best practices (e.g., native blocks, functions,
  extensions, workflows, or OS APIs), diagnose hard-to-spot reliability or
  scaling seams, or follow up on escalated `ux-audit` symptoms.
---

# System, Platform & Seam Architecture Audit

Use this skill to audit **an entire system**, **a platform integration**, or
**a critical end-to-end flow** with the rigor of a Founder-minded Principal
Systems & Platform Architect—uncovering the non-obvious architectural shifts
that simultaneously elevate **user experience**, **crash/network reliability**,
and **structural simplicity**, and catching the cross-boundary seam bugs that
green unit tests miss.

## Operating Modes

Choose the mode that matches the request:
- **Standalone Architecture Audit:** Full white-box audit across code,
  manifests/configs, database schemas, routes, extensions, background jobs, and
  client/server boundaries.
- **Symptom-Driven Escalation (from `ux-audit`):** Takes escalated UX findings
  (`[Escalate → Architecture]`) as primary leads, traces each symptom end-to-end
  across `Client ↔ Network ↔ Server ↔ DB ↔ Host Platform`, checks whether
  sibling flows share the same anti-pattern, and merges the root-cause fixes
  directly into **Wave 1** of the unified Fix Roadmap.
- **Targeted Vertical-Slice Audit:** Audits one high-risk subsystem (e.g.,
  storefront/extension integration, billing/ledger, offline sync, AI pipeline,
  account deletion, background jobs) through the full Discovery Protocol below.

## Core Principles

1. **Discover, never rubber-stamp.** Path dependence hides bad architecture—each
   past PR made local sense while the whole grew brittle. Separate *what users
   actually need* from *how it happened to be built*.
2. **Zero-memory platform verification.** Host platforms (Shopify, Apple
   iOS/macOS, Android, Cloudflare, Stripe, modern Web APIs, cloud runtimes)
   evolve faster than model memory. Always verify current native primitives,
   quotas, and plan/OS gates against live official docs, SDK manifests, or
   installed platform skills before recommending or defending an integration.
   If live lookup is unavailable, explicitly mark the claim
   `Unverified — confirm in current platform docs`.
3. **Solve UX problems at the architectural layer.** Whenever moving execution
   to a native platform primitive, fixing the source of truth, or making work
   durable eliminates a UX compromise structurally (0ms native render instead of
   a spinner, native checkout/OS surface instead of a redirect, persistent queue
   instead of "don't close this screen"), prioritize it over UI patches.
4. **Attack seams, not happy paths.** Passing unit tests prove isolated modules;
   P0 incidents live in the **seams** between processes, networks, retries,
   extensions, caches, and trust boundaries under hostile timing.
5. **Decisive single recommendation + safe rollout + guard lock-in.** Never
   hedge with a menu of options. Commit to **one** opinionated target
   architecture (`REPLACE_WITH_NATIVE`, `REARCHITECT`, `CUT`, `MERGE`, or
   `FIX`), grounded in concrete `file:line` evidence, an **expand-contract
   migration path** for live data/clients, and a **regression guard test** that
   prevents the flaw from ever returning.
6. **Zero polite filler & honest verification bounds.** Label every finding
   `Verified (traced in code/runtime)` or `Inferred (not executed)`, and list
   any boundaries you could not inspect.

---

## Discovery Protocol

Do not start by skimming files for local lint issues. Run these four discovery
engines in order:

### Step 1 — Clean-Slate Inversion ("The Today Rewrite Test")
Before critiquing existing abstractions, break path dependence:
1. State the product's **observable user promises** in ≤5 plain-language bullets
   (zero table names, routes, proxies, queues, or wrapper names).
2. Ask: *"If a world-class team built this exact product from zero TODAY on this
   stack and host platform—with zero legacy tables or endpoints—what 3–5
   structural primitives would they choose?"*
3. Diff that clean-slate architecture against what exists in the repository. The
   largest structural deltas (extra layers, duplicated concepts, wrong execution
   tier) become your primary audit targets.

### Step 2 — Mandatory Live Platform Capability Lookup
Inventory every place the codebase **hand-builds plumbing** on top of a host
platform: script injection, DOM scraping, custom proxy/routing, client-side
access/price gating, polling loops, custom tax/refund/auth/billing/automation,
manual setup/snippet instructions, or custom UI imitating native surfaces.

For the top 3–5 core jobs:
- Query current official documentation, installed platform skills, or SDK
  manifests for the **canonical platform-owned primitive** built specifically
  for that job today (e.g., native blocks/embeds, server-side platform
  functions, checkout/account/admin/POS/assistant extensions, platform
  metafields/metaobjects, native workflows/triggers, OS intents/widgets/live
  activities, edge workflows/durable storage, native HTML/CSS primitives).
- Verify real-world eligibility gates: plan/tier restrictions (e.g.,
  enterprise-only targets), OS/API version floors, network/CORS/sandbox limits,
  immutable extension identifiers, and review policies.
- Flag every brittle workaround replaceable by a native primitive as
  `REPLACE_WITH_NATIVE`.

### Step 3 — Interrogate Through 6 Universal Architectural Lenses

1. **Platform-Native Primitive Fit & Extension Boundaries**
   - Is the system fighting the host platform where a native primitive delivers
     better UX, lower latency, and zero server dependency on critical user
     paths?
   - Are extensions, widgets, and secondary entry points **thin shells** wired
     through a shared core/dependency container—never duplicating business rules
     or silently dropping pipelines (e.g., automation, analytics, validation)?
   - Are hard platform/OS limits respected explicitly (notification slot
     budgets, background execution windows, early delegate/listener
     registration, immutable deployed IDs, sandbox/CORS error headers)?

2. **Single Source of Truth, Single Writer & Domain Modeling**
   - Is there **one canonical writer** per shared entity—never two diverging
     merge, pricing, or state implementations across client and server?
   - Are immutable **facts** stored (append-only money/ledgers in integer minor
     units with single currency per record; versioned/snapshotted policies and
     terms) while derived statuses (`paid`, `balance`, `ready`, `stage`) are
     computed purely and projected atomically?
   - Do all writes pass through **one mutation funnel** so audit history, cache
     invalidation, optimistic locking, and Undo cannot be bypassed by views or
     ad-hoc routes?
   - Can overlapping concepts be collapsed into one core model + typed rules
     registry, retiring legacy tables/routes cleanly via expand-contract?

3. **Durability, Crash Resilience & Idempotency**
   - Does every network or multi-step operation live in a **persistent work
     queue or durable workflow**—never an ephemeral UI/view task that duplicates
     on re-entry or vanishes on process kill?
   - Are local/DB state changes and follow-up work (sync, delete, notification,
     external call) committed in **one atomic transaction**?
   - Do writes, webhooks, queue jobs, media rescues, and tool calls carry
     **deterministic IDs / idempotency keys** so retries never duplicate?
   - Do scarce resources/quotas follow `reserve → commit / cancel`, with
     engine-level **stall/liveness detection** so dead runs never spin forever
     or steal quota?
   - Are transient network/5xx failures separated cleanly from terminal 4xx
     rejections (never wrapping transient errors as fatal and disabling retries;
     resuming immediately on reconnect)?
   - Is account/tenant erasure ordered irreversibly: persist fence/tombstone
     first → block all other traffic through one gate → purge local & remote
     data across *every* table/blob prefix → clear fence only on confirmed
     completion?

4. **Critical Path, Polling Hygiene & Resource Boundaries**
   - Does the critical load path avoid awaiting non-essential side effects,
     duplicate authentication, unbounded outbound calls without timeouts, or
     **writes on read paths**?
   - Are independent DB reads batched and backed by tenant-first indexes
     matching `WHERE` + `ORDER BY` (no full-table scans, `LIKE '%x%'`, deep
     `OFFSET`, or unpaginated lists)?
   - Is polling consolidated into **one bounded, backoff-aware schedule**
     (paused when realtime sockets are live or app is backgrounded; conditional
     detail fetches; zero idle network noise or unwanted account creation for
     anonymous/local-only users; no redundant high-frequency crons; discard jobs
     for departed tenants instead of dead-lettering)?
   - Are embedded/storefront bundles strictly isolated against hostile host
     environments (style/Shadow DOM isolation, unit resilience against host
     `rem` resets, gzip/bundle budgets, zero accidentally bundled server/ORM
     libraries)?

5. **Auth, Multi-Tenant & Cross-Surface Security/Privacy**
   - Are authentication, authorization, account standing / kill switches, and
     tenant scoping enforced through **one centralized gate/middleware** (never
     copy-pasted across routes where one miss opens a bypass)?
   - Are caches and pending client stashes strictly scoped by tenant/account
     (zero module-scope cross-tenant state; account switches cannot overwrite
     the new account's profile/data)?
   - Are privacy and injection boundaries held uniformly on **every** surface—
     masking locked/sensitive titles in widgets, search indexes, and lock-screen
     notifications; never interpolating untrusted user text into host templates
     (e.g., Liquid `{{`); verifying proxy signatures, CSRF, and origin headers?

6. **AI & Non-Deterministic Boundaries *(when applicable)***
   - **"AI proposes, code enforces":** Do pure, deterministic validators enforce
     hard domain invariants on structured AI output (deduplication, physical/
     temporal constraints, preserving user-locked items, rejecting empty results
     as `failed` with quota refund rather than reporting success)?
   - **Graceful partial decoding:** Does one malformed item, turn, or unknown
     enum skip safely instead of wiping an entire conversation or saved plan?
   - **At-most-once mutating tools:** Are tool side effects keyed and persisted
     as in-flight before execution so crashes/retries cannot apply them twice?

### Step 4 — Run the 5 Universal Seam & Stress Probes

Trace the top critical end-to-end journeys (`Client ↔ Network ↔ Server ↔ DB ↔
Host Platform`) and actively break them with all five probes:

1. **Mid-Operation Kill Probe:** Inject a hard crash, tab close, or worker
   timeout between *every* pair of consecutive writes or I/O steps. What gets
   orphaned, duplicated, resurrected after deletion, or permanently stuck?
2. **Double-Delivery & Out-of-Order Probe:** Deliver every button press,
   webhook, queue job, sync batch, or AI tool call **twice concurrently** and
   **once 10 minutes late**. What double-charges, creates duplicate records, or
   overwrites newer state?
3. **Hostile Network & Idle-State Probe:** Drop the network, return 5xx for 20
   minutes, restart the server mid-run, or leave the app idle for 5 minutes.
   What leaks quota, fails permanently on transient errors, hammers endpoints,
   or silently creates accounts?
4. **Cross-Boundary Seam Probe:** Inspect every handoff (Admin ↔ Storefront,
   Main App ↔ Extension/Widget, Client ↔ Server, Account A ↔ Account B,
   AI ↔ DB). Where do two sides compute the same truth differently or bypass a
   shared gate?
5. **100× Scale & Hostile-Host Probe:** Simulate a 3-year power tenant/user
   (50k+ rows), a departed/uninstalled tenant, and a hostile host theme or
   constrained device. What scans linearly, blocks first paint, blows cost
   limits, or breaks layout?

---

## Output Format

Organize the report into:
1. **Audit Scope & Verification Bounds** (subsystems/surfaces traced, live
   platform docs/manifests consulted, and anything `Inferred` or `Unverified`).
2. **Clean-Slate Delta & Architecture Blueprint:**
   - **Replace with Platform-Native (`REPLACE_WITH_NATIVE`):** Workarounds to
     replace with verified host primitives (stating plan/OS eligibility).
   - **Cut / Remove (`CUT`):** Redundant layers, proxies, crons, ports, or
     duplicated systems to delete.
   - **Merge / Consolidate (`MERGE`):** Split sources of truth, dual writers, or
     scattered auth/mutation gates to unify.
   - **Rearchitect (`REARCHITECT`):** Structural boundary, durability, or
     data-flow changes.
   - **Target Architecture (Before → After):** Concise ownership/flow map
     highlighting both the **UX unlock** and **reliability/simplicity gain**.
3. **Prioritized Findings** (ordered by severity; when escalated from
   `ux-audit`, explicitly link each finding to the UX symptom(s) it eliminates).
4. **Unified Execution Roadmap** (Wave 1: P0 seam/data/security fixes &
   high-leverage platform-native unlocks → Wave 2: structural consolidations →
   Wave 3: performance, polling hygiene & cleanup; note if a follow-up
   `ux-audit` pass is needed after shipping a new native surface).

Every finding MUST follow this exact structure:
- **Severity:** `P0 Data Loss / Security / Broken Seam` | `P1 Architecture / Platform Debt` | `P2 Perf / Maintainability`
- **Action:** `REPLACE_WITH_NATIVE` | `REARCHITECT` | `CUT` | `MERGE` | `FIX`
- **Lens / Probe:** Which lens or stress probe caught it (plus linked UX symptom
  if escalated from `ux-audit`)
- **Evidence:** Exact `file:line` / config / schema traced + `Verified` or
  `Inferred`
- **What's wrong & failure mechanism:** Exact seam defect, workaround, or timing
  window observed
- **UX & System Impact:** Concrete user-facing symptom AND reliability,
  security, or cost consequence
- **Best-practice target architecture (one decisive spec):**
  (a) target primitive, ownership boundary, and data/execution flow (citing
      verified platform capability + plan/OS constraints when applicable),
  (b) safe **rollout / migration path** (expand-contract steps for live data,
      in-flight jobs, or older clients—zero destructive cutover),
  (c) **regression guard test / structural invariant** (exact automated test,
      schema erasure scan, scale/query budget, bundle check, or lint rule that
      locks the fix permanently).
