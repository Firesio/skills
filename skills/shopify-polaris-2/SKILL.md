---
name: shopify-polaris-2
description: >-
  Practical engineering guide for building, refactoring, and reviewing Shopify
  Embedded Admin (App Home) pages with Polaris 2 web components (`s-*`) and
  App Bridge. Covers custom-elements manifest lookups, page templates,
  job-to-owner component mapping, Save Bar forms, mandatory Toast + loading
  feedback, Resource Picker, dashboard patterns, structural layout (`s-page`,
  `s-section`, `s-stack`, `s-grid`), and web-component event gotchas. Use
  whenever authoring or modifying Shopify embedded admin UI.
---

# Shopify Polaris 2 (App Home) — Embedded Admin Engineering Guide

Build embedded Shopify Admin pages from the mechanisms Shopify already owns.
Every job on an admin screen—page framing, back navigation, saving, resource
selection, spacing, transient feedback—has a designated owner. Anything hand-built
in its place looks almost right, behaves subtly differently from native Shopify
Admin, and loses built-in accessibility, theming, and responsive behavior.

---

## 1. Non-Negotiable Ground Rules

- **Polaris 2 web components + App Bridge only on embedded admin surfaces.**
  No Tailwind, no custom CSS imitating Polaris colors/borders/spacing, and no
  styled `<div>` chrome pretending to be cards or sections.
- **Isolate public stylesheets from the admin iframe.** Never import a global
  CSS reset into the root layout shared with embedded `/app/**` routes; a global
  reset silently breaks Polaris web components.
- **Keep `@shopify/polaris-types` aligned with `polaris-2.js` (`^2.0.0`).**
  Polaris 2 introduces `s-empty-state` and typographic attributes (`fontSize`,
  `fontWeight`, `fontVariantNumeric`) on `s-text` so formatted numbers and prices
  require zero custom CSS. Remove legacy custom CSS that mimics Polaris tokens
  rather than re-tuning it.
- **Never write Shopify markup or props from memory.** Always perform the three
  lookups below first.

---

## 2. Three Lookups Before Any Markup

### Lookup A — Installed Component Manifest (Offline Authority)
Elements, attributes, and slots evolve across releases. Check the installed
manifest in the project before using any `s-*` tag:

```bash
# Authoritative list of elements, attributes, accepted values, and named slots:
node_modules/@shopify/polaris-types/dist/custom-elements.json

# Quick tag inventory for this install:
node -e 'const d=require("./node_modules/@shopify/polaris-types/dist/custom-elements.json");
console.log([...new Set(d.modules.flatMap(m=>m.declarations||[]).map(x=>x.tagName||x.name).filter(n=>n?.startsWith("s-")))].sort().join(", "))'
```

If an element or attribute is not in `custom-elements.json`, it is not available
in the installed version.

### Lookup B — Page Template & Compositions First
Match the screen to one of Shopify's published App Home **templates** before
picking individual components:
- **`Homepage`** — merchant landing/overview screen (`inlineSize="large"`)
- **`Index`** — manageable collection with filters, bulk selection, and table
- **`Details`** — view/edit a single record with optional `aside` column
- **`Settings`** — focused configuration screens

Then pick published **compositions** (index table, metrics card, resource list,
setup guide, callout card). Choosing the template first settles columns, action
placement, and save flow—decisions that are costly to retrofit later.

### Lookup C — Exact Attributes, Slots & Allowed Children
For any element not yet verified in the current session, confirm:
1. Exact camelCase attribute names and accepted values.
2. Exact named `slot` values (unknown slot names are silently ignored).
3. Allowed children and expected parent element.

*Note:* Doc search snippets often strip markup examples; inspect
`custom-elements.json` and the component's full Shopify reference page when
verifying nesting or slots. If a validator targets Polaris v1 and rejects valid
Polaris 2 elements (such as `s-empty-state`), treat `custom-elements.json` and
the Polaris 2 reference page as authoritative.

---

## 3. Job-to-Owner Map

Identify the job and hand it to its canonical Shopify owner:

| Job | Canonical Owner |
| :--- | :--- |
| Page frame, heading, content width | `s-page` (`heading`, `inlineSize`) |
| Back link to parent screen | `<s-link slot="breadcrumb-actions">` on `s-page` |
| Main page action (when **not** a save) | `<s-button slot="primary-action">` |
| Secondary page actions (duplicate, export, delete) | `<s-button slot="secondary-actions">` |
| **Saving edits to a record or settings** | **Save Bar** — `<form data-save-bar>` or programmatic `ui-save-bar` |
| Grouping content & vertical page rhythm | `s-section` (direct child of `s-page`) |
| Secondary column beside main content | `<s-box slot="aside">` on `s-page` |
| Spacing self-sizing items (buttons, badges, text, chips) | `s-stack` (`gap`) |
| Aligning a form field beside another control or button | `s-grid` (`gridTemplateColumns`, e.g., `"1fr auto"`) |
| Choosing Shopify products, variants, or collections | Resource Picker (`shopify.resourcePicker(...)`) |
| Choosing records your app owns | App Bridge Picker API |
| Confirmation / focused dialog | `s-modal` or App Bridge Modal API |
| Record / item status | `s-badge` |
| Empty state | `s-empty-state` (Polaris 2) with one clear next action |
| Transient confirmation after create/update **(mandatory)** | Toast API (`shopify.toast.show(...)`) |
| In-flight submit indicator **(mandatory)** | `<s-button loading={busy}>` scoped to the submitting button |
| Analytics charts | `@shopify/polaris-viz` (or proven chart library; never hand-drawn bars) |

### High-Frequency Mistakes to Avoid
- **Never put a Save button in the page body** when editing a record or settings:
  unsaved edits belong in the top Save Bar (`Save` + `Discard` together).
- **Never ask merchants to type a product/collection handle or ID:** handles are
  internal identifiers; always use `shopify.resourcePicker(...)`.
- **Never place a form input inside an inline `s-stack` next to a button:**
  Polaris form controls fill their available inline size and push siblings onto
  the next line. Use `<s-grid gridTemplateColumns="1fr auto" gap="base" alignItems="end">`.
- **Never place unslotted `<s-button>` elements inside `<s-button-group>`:**
  `s-button-group` only renders buttons assigned to its named slots
  (`slot="primary-action"` / `slot="secondary-actions"`); bare children render
  invisibly.
- **Never detach table filters into a floating bar outside the Index Table:**
  mount search, filter, and tab controls inside the table/section's canonical
  `slot="filters"` region with secondary/tertiary tab styling, and make full
  table rows clickable for drill-downs rather than only a tiny title link.

---

## 4. Page Anatomy & Structural Spacing

### Details Page Pattern (`<form>` Wraps `s-page` From Outside)

```tsx
<form data-save-bar data-discard-confirmation>
  <s-page heading={record.name} inlineSize="base">
    <s-link slot="breadcrumb-actions" href="/app/items">
      {t("items.heading")}
    </s-link>

    <s-button slot="secondary-actions">{t("items.duplicate")}</s-button>
    <s-button slot="secondary-actions" tone="critical">
      {t("items.delete")}
    </s-button>

    <s-section heading={t("items.details.heading")}>
      <s-text-field label={t("items.form.name")} name="name" required />
    </s-section>

    <s-section heading={t("items.rules.heading")}>
      {/* additional fields */}
    </s-section>

    <s-box slot="aside">
      <s-section heading={t("items.summary.heading")}>
        <s-badge tone="success">{t("items.status.active")}</s-badge>
      </s-section>
    </s-box>
  </s-page>
</form>
```

**Why `<form>` wraps `s-page` from the outside:** `s-page` directly lays out
its children (`s-section` and slotted elements). Placing a `<form>` or `<div>`
*between* `s-page` and its `s-section` children breaks automatic slotting and
vertical section spacing.

### Choosing `inlineSize` on `s-page`
- **`small`** — narrow, single-column layout for short, focused forms or compact
  settings pages (intentionally excludes a second column).
- **`base`** *(default)* — standard width for record editors and multi-section
  pages that pair primary fields with supporting context in `<s-box slot="aside">`.
- **`large`** — data-dense views: dashboards, analytics, and wide index tables.

Spacing comes solely from container hierarchy (`s-page` → `s-section` →
`s-stack` / `s-grid` / `s-box`), never from hand-written CSS margins or static
inline `style` props.

---

## 5. Forms, Validation, Save Bar & Mandatory Feedback

### Forms & Saving
- Keep **one `<form>` per screen** wrapping `s-page`.
- Pick **one** save-bar mode per page—never mix both:
  1. **Automatic (`<form data-save-bar>`):** Default choice. Appears when any
     input differs from its initial value; hides on submit/reset. Add
     `data-discard-confirmation` when losing edits would be costly.
  2. **Programmatic (`shopify.saveBar.show(id)` / `<ui-save-bar id="...">`):**
     Use when custom client state (e.g., rich text editors, resource pickers)
     drives dirtiness or explicit button disabled state is required.
- **Two-layer validation:**
  1. Native HTML attributes (`required`, `min`, `max`, `type`, `minLength`) on
     every field for instant client-side gating before JS hydration.
  2. Authoritative server-side schema validation returning per-field reasons
     rendered via each field's `error` attribute.

### Mandatory Toast + Scoped Loading State
A mutation that persists without informing the merchant is incomplete. Ship
both on **every** create, update, or status-transition action:

```tsx
import { useEffect } from "react";
import { useActionData, useNavigation } from "react-router";
import { useAppBridge } from "@shopify/app-bridge-react";

export default function Example() {
  const actionData = useActionData<typeof action>();
  const navigation = useNavigation();
  const shopify = useAppBridge();
  const busy = navigation.state !== "idle";

  useEffect(() => {
    if (!actionData) return;
    if ("error" in actionData) {
      shopify.toast.show(actionData.error, { isError: true });
    } else if ("saved" in actionData) {
      shopify.toast.show(actionData.saved);
    }
  }, [actionData, shopify]);

  return (
    <s-button type="submit" variant="primary" loading={busy}>
      Save
    </s-button>
  );
}
```

- **Toast is additive, never the sole error surface:** render authoritative
  errors inline so the page stays truthful without JS and after the toast fades.
- **Use `loading`, not `disabled`, while submitting:** `loading` communicates
  in-flight progress. In lists or tables with multiple independent row actions,
  derive the pending row from `navigation.formData` (intent + record ID) so
  **only** the clicked row's button spins.

---

## 6. Selecting Shopify Resources

```tsx
const selected = await shopify.resourcePicker({
  type: "product", // "product" | "variant" | "collection"
  multiple: true,  // boolean | max count
  selectionIds: currentIds.map((id) => ({ id })),
  filter: { draft: false, archived: false },
});

if (!selected) return; // undefined means merchant cancelled
```

- Always handle the `undefined` cancel return.
- **Persist Shopify GIDs** (`gid://shopify/Product/...`), storing titles only as
  cached display labels (titles and handles change; GIDs stay stable).
- Always pass `selectionIds` so reopening the picker starts from existing
  selections rather than an empty state.

---

## 7. Dashboard & Performance Patterns

- Use `<s-page inlineSize="large">` with direct `<s-section>` children,
  `Metrics card` for top summary KPIs, and `Index table` for collections.
- Format money from integer minor units and numbers with `Intl.NumberFormat`
  using the shop's locale and currency; show comparison deltas only when
  meaningful.
- When a collection is empty, render Polaris 2's `<s-empty-state>` with one
  clear next action instead of an empty table frame.
- In interactive checklists, keep `s-checkbox` completion controls strictly
  separate from expand/collapse controls so checking a step never toggles its
  details panel.
- **Static-first loading:** render `s-page`, headings, labels, and chrome
  immediately. Stream slow secondary regions (`<Suspense>` + `<Await>`) behind
  same-shape placeholders so the page never suffers layout shift, and never
  block first paint on non-critical third-party API calls.

---

## 8. Web-Component Markup, Events & Verification Gotchas

- **No component imports:** `s-*` tags are global custom elements typed by
  `@shopify/polaris-types`. App Bridge React helpers come from
  `@shopify/app-bridge-react`.
- **Attribute syntax:**
  - Names are `camelCase` (`inlineSize`, `gridTemplateColumns`, `alignItems`,
    `borderRadius`).
  - Booleans (`disabled`, `required`, `loading`, `checked`, `dismissible`,
    `multiple`) accept bare shorthand or boolean expressions.
  - Keywords (`padding`, `gap`, `tone`, `variant`, `size`, `direction`,
    `inlineSize`, `background`) always take string literals (`padding="base"`).
- **Custom & non-bubbling events:** Standard bubbling events (`onClick`,
  `onInput`, `onChange`) work in JSX. Custom or non-bubbling events (`dismiss`,
  `droprejected`, `error`) must be attached directly to the element ref via
  `addEventListener` inside a `useEffect` with cleanup.
- **Embedded iframe navigation & pre-hydration reload defense:** Clicking an
  internal `<s-button href="/app/...">` or `<s-link href="/app/...">` inside
  Shopify Admin's embedded iframe can trigger a full document navigation—dropping
  `shop` and `host` query parameters and breaking App Bridge (`refused to connect`
  or blank error screen)—especially if clicked before React hydrates. Defend in
  two layers:
  1. **Client SPA interception:** Intercept internal `/app/*` link clicks with
     both `event.preventDefault()` and `event.stopPropagation()` and route via
     the SPA router.
  2. **Server pre-hydration recovery:** When an iframe document request
     (`Sec-Fetch-Dest: iframe`) arrives missing `shop` or `host`, recover those
     query params from the same-origin `Referer` header before auth redirects.
- **Bundle hygiene & server/client isolation:** Keep server loaders, actions,
  and SDK imports in dedicated `*-handlers.ts` / `*.server.ts` files so route UI
  modules never pull server code into the browser bundle. Route-split heavy UI
  dependencies (rich-text editors, charting libraries) so they load zero bytes
  on Home/list views, and register them in Vite's `optimizeDeps.include` to
  prevent dev-mode pre-bundling stalls.
- **Localization resilience:** Externalize all visible strings and ensure
  layouts tolerate translations ~30% longer than English.
- **Testing boundary:** Unit-test loaders, actions, validation, and payload
  builders on the server; verify Polaris web-component rendering visually in the
  live embedded Shopify Admin iframe (JSDOM cannot meaningfully verify custom
  element shadow DOM or App Bridge chrome).

---

## 9. Pre-Ship Checklist

- [ ] Page matched to a published template (`Homepage`, `Index`, `Details`, `Settings`)
- [ ] Every `s-*` element, attribute, and named slot verified against `custom-elements.json` / docs (`s-button-group` children slotted, table filters in `slot="filters"`)
- [ ] Every UI job delegated to its canonical owner (§3)
- [ ] Back link lives in `slot="breadcrumb-actions"` (never on top-level nav pages)
- [ ] `<form data-save-bar>` wraps `s-page` from outside (no competing body Save button)
- [ ] Every mutation emits a `shopify.toast.show(...)` result and scopes `loading` to the clicked control
- [ ] Resource selection uses `shopify.resourcePicker(...)` with GID persistence and `selectionIds`
- [ ] Internal embedded `/app/*` links use SPA interception + server iframe `Referer` recovery for pre-hydration clicks
- [ ] `inlineSize` fits content; spacing uses only `s-page` / `s-section` / `s-stack` / `s-grid`
- [ ] Zero custom CSS mimicking Polaris, zero global CSS reset leaking into admin routes, and zero `.server` imports in client bundles
- [ ] Server loaders/actions unit-tested and rendered UI visually verified in live Shopify Admin
