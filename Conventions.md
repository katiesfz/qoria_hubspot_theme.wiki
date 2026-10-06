# Conventions

## Naming

- **Template file:** drop the site code (prefix or suffix): `uk-landing-page.html` → `landing-page.html`.
- **Template label:** drop brand and site code and expand abbreviations ("Smoothwall LP with CTA" → "Landing Page with CTA"). The child theme label ("Qoria Child Theme - UK") distinguishes sites in the picker.
- Non-brand product names (eSafe, EducatorImpact) stay.
- Site-specific modules keep a site suffix (e.g. `trending-topics-uk.module`).

## Adding a module

1. Shared across sites → `hubspot/q-theme/modules/`; one site only → that child's `modules/`.
2. Create `<name>.module/` with `meta.json`, `fields.json`, `module.html` (plus `module.css` / `module.js` if needed).
3. Reference it by absolute path, e.g. `/q-theme/modules/<name>`.
4. [Modules](Modules) is generated from `fields.json`, so regenerate it.

## Adding a section or template

Sections go in `sections/` of the parent (shared) or a child. Page templates go in a child's `templates/`; the parent has none. Mind the `../` depth when including sections and images from a template.

## Working rules (`CLAUDE.md`)

State assumptions and ask when unclear; keep changes minimal and surgical; define verifiable success criteria.

## Safety

Never commit `hubspot.config.yml` or tokens. Don't edit or deploy `src/old_themes/`.
