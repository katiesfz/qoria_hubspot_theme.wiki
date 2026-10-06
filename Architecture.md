# Architecture

One **parent theme** holds everything shared; each site has a thin **child theme** for its own templates and modules.

## Themes

| Folder | Role | Portal where the site's pages live |
| --- | --- | --- |
| `hubspot/q-theme/` | Parent: shared modules, sections, layout (`core-base.html`), partials, CSS, JS, images. No page templates. | all |
| `hubspot/qoria-theme-au/` | Child, Linewize AU | ANZ |
| `hubspot/qoria-theme-nz/` | Child, Linewize NZ | ANZ |
| `hubspot/qoria-theme-corp/` | Child, Qoria corporate | ANZ |
| `hubspot/qoria-theme-uk/` | Child, Smoothwall UK (reference child) | UK |
| `hubspot/qoria-theme-es/` | Child, Qoria Spain | UK |
| `hubspot/qoria-theme-eu/` | Child, Qoria EU | UK |
| `hubspot/qoria-theme-us/` | Child, Linewize US | US |

Each child's `theme.json` has `"extends": "q-theme"`. A deploy uploads the whole `hubspot/` folder, so every portal receives every theme.

## Inside a theme

| Folder | Content |
| --- | --- |
| `modules/` | `*.module` folders (see [Modules](Modules)) |
| `sections/` | Reusable HubL section includes |
| `templates/` | Page templates, with `layouts/`, `partials/` and `system/` sub-folders |
| `css/`, `js/`, `images/` | Assets. Parent CSS is `css/main.css` (includes partials from `generic/`, `elements/`, `components/`, `objects/`, `utilities/`, `templates/`) plus the Vite-built `qoria-theme.css` |
| `child.css`, `child.js` | Per-child assets, required from each child's `layouts/base.html` |

Child layouts extend the parent's `core-base.html`.

## Path rules

- `/q-theme/modules/heading` is an absolute path from the portal's design-manager root.
- Relative paths resolve from the file's own folder; in a child, a path not found there falls back to the same theme-relative path in the parent.
- Pages store their full template path, so renaming or deleting a template used by pages breaks them.
- Blog templates are assigned per blog in HubSpot settings, not per page.
- Parent files use CRLF line endings; portal exports use LF. Ignore line endings when diffing.

See [Sections-and-Templates](Sections-and-Templates) and [Conventions](Conventions).
