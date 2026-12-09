# Firesio Agent Skills

Reusable skills for AI coding agents — compatible with **Claude Code**, **Antigravity**, **Cursor**, **Codex**, and any agent supporting the open [Agent Skills](https://skills.sh/) standard.

## Installation

Install globally across all projects on your machine:

```bash
npx skills add Firesio/skills -g
```

Install a single skill globally:

```bash
npx skills add Firesio/skills@ux-audit -g
npx skills add Firesio/skills@architecture-audit -g
```

Install into a single project repository:

```bash
npx skills add Firesio/skills
```

Update installed skills:

```bash
npx skills update
```

## Available Skills

| Skill | Description |
| :--- | :--- |
| [`ux-audit`](./skills/ux-audit/SKILL.md) | Audits any web, desktop, or mobile application (single screen, feature flow, or full system) via blind rendered-reality critique for UI/UX flaws, semantic contradictions, redundant IA, unnecessary setup steps, accessibility gaps, and visual craft issues — proposing decisive `CUT`, `MERGE`, `SIMPLIFY`, `REDESIGN`, and `FIX` specs, and automatically escalating platform/architectural root causes to `architecture-audit`. |
| [`architecture-audit`](./skills/architecture-audit/SKILL.md) | Audits any web, mobile, desktop, serverless, AI, or platform-extension codebase via clean-slate inversion, mandatory live platform capability lookup, and 5 universal seam/stress probes — uncovering brittle workarounds to replace with native platform primitives (`REPLACE_WITH_NATIVE`), durability/crash gaps, single-writer violations, polling/perf bottlenecks, and security boundaries with expand-contract migration paths and regression guard tests. |
| [`shopify-polaris-2`](./skills/shopify-polaris-2/SKILL.md) | Practical engineering guide for building and reviewing Shopify Embedded Admin (App Home) pages with Polaris 2 web components (`s-*`) and App Bridge — covering `custom-elements.json` lookups, templates, job-to-owner mapping, Save Bar forms, mandatory Toast + loading feedback, Resource Picker, embedded iframe pre-hydration navigation, dashboards, and event gotchas. |
| [`shopify-extensions-and-app-proxy`](./skills/shopify-extensions-and-app-proxy/SKILL.md) | Production gotchas for Shopify multi-extension apps — Admin UI/link extensions, Customer Account CORS & session tokens, POS preview blockers, Theme App Blocks, App Proxy (`write_app_proxy`, Liquid escaping, no nested `<main>`), and App Store readiness. |

## Usage Examples

Once installed, ask your agent naturally:

- *"Use `ux-audit` to audit this screen / screenshot and suggest the cleanest redesign."*
- *"Run a full-system `ux-audit` across admin, end-user (desktop & mobile), and transactional emails — escalate any architectural/platform root causes to `architecture-audit`."*
- *"Run `architecture-audit` on this app to check whether our storefront/extension setup, durability, and data flow can be replaced with cleaner native platform primitives."*
- *"Build this Shopify admin page following `shopify-polaris-2`."*
- *"Review our Shopify extensions and App Proxy config with `shopify-extensions-and-app-proxy`."*

## License

[MIT](./LICENSE)
