# Build and Deploy

## npm scripts (`package.json`)

| Script | What it does |
| --- | --- |
| `build:js` | `vite build` |
| `build:css` | Vite build, unminified CSS |
| `build:css-min` | Same with `MINIFY_CSS=true` (outputs `.min.css`) |
| `build` | All three |
| `hs:sandbox` | `hs upload qoria-theme q-theme --account=LW-ANZ-SB` |
| `hs:deploy` | Uploads to `LW-ANZ`, `LW-US` and `SMW-UK` |
| `hs:verify` | `hs fetch` from the sandbox account |

## Vite (`vite.config.js`)

- Output directory: `hubspot/q-theme` (`emptyOutDir: false`).
- Inputs: `src/js/custom-bootstrap.js` → `js/custom-bootstrap.js`; `src/sass/qoria-theme.scss` → `css/qoria-theme.css` (or `.min.css` when `MINIFY_CSS=true`).
- JS is minified with Terser; `console` and `debugger` statements are dropped.

## GitHub Actions (`.github/workflows/`)

| Workflow | State | Behaviour |
| --- | --- | --- |
| `sandbox.yaml` | Active | On push to `sandbox`, uploads `hubspot/` to the sandbox account (`vars.HS_ACCT_ID_ANZ`, `secrets.HS_PAK_KS`, environment `staging`). |
| `main.yaml`, `deploy.yaml` | Commented out | Intended production deploys to ANZ/UK/US. |

Files ending `.old`/`.bak` are ignored.

## Template repointing (`scripts/repoint-templates.js`)

Uses the CMS Pages API (site and landing pages) with `HUBSPOT_TOKEN` from the environment.

- `--list` prints every `templatePath` in use with page counts.
- `--mapping <file.json> [--apply]` repoints pages from old to new template paths. Dry run unless `--apply`.

Blog templates are not changed by this script.
