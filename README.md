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
| [`ux-audit`](./skills/ux-audit/SKILL.md) | Audits any web, desktop, or mobile application (single screen, feature flow, or full system) for UI/UX flaws, semantic contradictions, redundant/over-engineered architecture, unnecessary setup steps, and visual craft issues — proposing decisive `CUT`, `MERGE`, `SIMPLIFY`, and `REDESIGN` specs. |
| [`shopify-polaris-2`](./skills/shopify-polaris-2/SKILL.md) | Practical engineering guide for building and reviewing Shopify Embedded Admin (App Home) pages with Polaris 2 web components (`s-*`) and App Bridge — covering `custom-elements.json` lookups, templates, job-to-owner mapping, Save Bar forms, mandatory Toast + loading feedback, Resource Picker, embedded iframe pre-hydration navigation, dashboards, and event gotchas. |
| [`shopify-extensions-and-app-proxy`](./skills/shopify-extensions-and-app-proxy/SKILL.md) | Production gotchas for Shopify multi-extension apps — Admin UI/link extensions, Customer Account CORS & session tokens, POS preview blockers, Theme App Blocks, App Proxy (`write_app_proxy`, Liquid escaping, no nested `<main>`), and App Store readiness. |

## Usage Examples

Once installed, ask your agent naturally:

- *"Use `ux-audit` to audit this screen / screenshot and suggest the cleanest redesign."*
- *"Run a full-system `ux-audit` across admin, end-user (desktop & mobile), and transactional emails."*
- *"Build this Shopify admin page following `shopify-polaris-2`."*
- *"Review our Shopify extensions and App Proxy config with `shopify-extensions-and-app-proxy`."*

## License

[MIT](./LICENSE)
