# Design Tokens

`figma/tokens.json` is a Tokens Studio export (top-level keys `Qoria`, `$themes`, `$metadata`).

`Qoria` groups: spacers `0`-`8`, `lineHeights` (sm 130%, base 150%, lg 180%, single 100%), `fontFamilies` (primary is Quicksand; also Pea Just Gramma's Font), colours (`Primary`, `Secondary`, `Red`, `Orange`, `Neutrals`, `Text`), `Drop Shadow`, `fontWeights`, `fontSize`, `letterSpacing`, `paragraphSpacing`, `Heading`, `Display` and list styles.

In the theme, CSS lives in `hubspot/q-theme/css/` (`main.css` partials, `theme-overrides.css`); UK and NZ also have `templates/partials/tokens.html`. Bootstrap SCSS is in `src/bootstrap/scss`.
