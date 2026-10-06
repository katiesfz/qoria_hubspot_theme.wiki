# Sections and Templates

## Sections

`hubspot/q-theme/sections/` has 48 shared section includes (hero-banner, cards, accordions, testimonials, pricing, timeline, trials-promotion, etc.). Children add their own: `lets-connect-uk.html`, `lets-connect-eu.html`, `lets-connect-es.html`, `lets-connect.html` (AU, NZ, US), and UK `student-safety-audit.html` / `student-wellbeing-analysis.html`.

## Parent templates (`hubspot/q-theme/templates/`)

| Path | Content |
| --- | --- |
| `layouts/core-base.html` | Base layout all child layouts extend |
| `partials/` | `header`, `header-no-navigation`, `footer`, `region-select-popup` |
| `global/partials/` | `connect-downloads`, `global-variables` |
| `system/geo-lookup.html` | Geo lookup |

## Child templates

Every child has `layouts/` (`base`, `blank`, `system-base`), `partials/` and `system/` (404, 500, search results, etc.). Page templates:

| Child | Page templates (`templates/`) |
| --- | --- |
| UK | `uk-landing-page*`, `uk-webpage*`, `uk-blank-page`, `esafe-landing-page`, `resource-index`, `resource-post`, `resource-post-update`; `initial-upload/` |
| AU | `au-*` (landing, webpage, resource, bite-sized-learning, ai-safety-bundle), `blog-*`, `home`, `contact`, `hubdb`, `qa-test`; `initial-upload/` |
| NZ | `nz-*`, `landing-page`, `resource-*`, `case-study-post`, `blog-*`, `home`, `contact`, `hubdb`; `initial-upload/` |
| US | `us-*`, `landing-page*`, `webpage`, `resource-*`, `case-study-post`, `blog-*`, `home`, `contact`, `hubdb`; `initial-upload/` |
| Corp | `webpage`, `landing-page`, `legal`, `privacy`, `podcast-*`, `resource-listing`, `blog-*`, `hubdb` |
| ES | `es-landing-page`, `es-webpage*`, `resource-*` |
| EU | `eu-*`, `resource-index`, `resource-post` |

Many templates still carry the old site prefix (`uk-`, `au-`, ...). The agreed target names drop the site code; see [Conventions](Conventions) and [Migration](Migration).
