# Getting Started

Developer setup for the Qoria HubSpot theme repo (`katiesfz/qoria_hubspot_theme`).

## Prerequisites

- Node.js and npm
- HubSpot CLI (`@hubspot/cli`, installed as a dependency) with accounts configured in a local `hubspot.config.yml` (git-ignored; never commit it). Account names used by the scripts: `LW-ANZ-SB`, `LW-ANZ`, `LW-US`, `SMW-UK`.

## Setup

```
npm install
npm run build
```

## Repo layout

| Path | Purpose |
| --- | --- |
| `hubspot/` | Everything uploaded to HubSpot (parent theme + child themes). See [Architecture](Architecture). |
| `src/bootstrap/` | Bootstrap SCSS/JS source. |
| `scripts/` | Utility scripts, e.g. `repoint-templates.js`. |
| `migration/` | Consolidation reports and `STATUS.md`. Outside `hubspot/` so it is never deployed. See [Migration](Migration). |
| `figma/tokens.json` | Design tokens export. See [Design-Tokens](Design-Tokens). |
| `gtm/` | Google Tag Manager assets. |
| `src/old_themes/` | Read-only copies of the old portal themes (git-ignored). |

## Editor

`.vscode/settings.json` associates `*.html` with HubL and `*.css` with HubL CSS, and uses Prettier (tab width 4). Live Sass Compile is configured for `src/bootstrap/scss`.

## Next

- [Build-and-Deploy](Build-and-Deploy)
- [Conventions](Conventions)
