# Cookie consent banner (`cookie-banner.module`)

The cookie banner shows a consent banner, a preferences modal and a Global Privacy Control (GPC) notice, and stores the visitor's choice in a first-party cookie. It does **not** set any tracking state itself. It writes the cookie and tells Google Tag Manager (GTM) that the choice changed. See [gtm-consent-mode-template.md](GTM-Consent-Mode-Template) for the GTM side.

## Where it lives

| Part | Location |
| --- | --- |
| Banner module | `hubspot/q-theme/modules/cookie-banner.module/` |
| Logic, markup and translations | `module.js` (all of it, including the HTML) |
| Editor and HubSpot banner suppression | `module.html` |
| "Your Privacy Choices" re-open button | `hubspot/q-theme/modules/manage-cookies.module/` (used in `qoria-theme-us/templates/partials/footer.html`) |
| GTM tag template | `gtm/Consent Mode - Qoria Template.tpl` |

`meta.json` marks the module `global` and not available for new content, and `fields.json` is empty, so editors have nothing to configure. [Confirm in HubSpot: where the module is placed on each site, because no template in the repo references it.]

## How `module.js` works

The file has two functions and a bootstrap check at the bottom.

1. **Bootstrap check.** If `window.qoriaIsInEditor` is true the script does nothing. `module.html` sets that flag from HubL's `is_in_editor`. Otherwise `initCookieConsent` runs on `window` `load`, or straight away if the page has already loaded.
2. **`initCookieConsent()`**
   - Picks a translation from `document.documentElement.lang`. Lookup order: exact key, case-insensitive key, language prefix (for example `es-MX` finds `es`), then `en`. Keys today: `en`, `en-US`, `es`.
   - Builds the HTML with `getBannerHTML(t)` and appends it to `<body>`. It creates three elements: `#cookieConsentBanner` (bottom offcanvas), `#gpcNotification` (bottom offcanvas) and `#cookiePreferences` (modal with a Privacy Centre tab and a "Your US privacy choices" tab).
   - Creates the manager with `cookieConsentManager()` and exposes it as `window.qoriaCookieConsentManager`.
3. **`cookieConsentManager()`** returns the manager object and calls `init()`.

The module relies on the global `bootstrap` object (Offcanvas and Modal) and on Font Awesome for the chevrons. It does not wait for Bootstrap; it depends on the `load` event.

### Manager settings

| Property | Value |
| --- | --- |
| `cookieName` | `qoria_cookie_preferences` |
| `gpcCookieName` | `qoria_gpc_dismissed` |
| `cookieExpiry` | 180 days |
| `gpcEnabled` | `navigator.globalPrivacyControl === true` |

Cookies are written with `path=/` only. There is no `domain`, `Secure` or `SameSite` attribute, so the cookie belongs to the exact host that set it.

### `init()` flow

1. Ensure `window.dataLayer` exists and create the Bootstrap instances (`scroll: true`, `backdrop: false` for the offcanvases, `backdrop: "static"` for the modal).
2. Attach event listeners.
3. **GPC branch.** If the browser sends GPC and `qoria_gpc_dismissed` is not set: call `rejectAll()`, show `#gpcNotification` and stop. Closing the notification (`hidden.bs.offcanvas`) sets `qoria_gpc_dismissed=true`.
4. If a consent cookie exists, push `{ event: 'cookie_consent_updated' }` so GTM applies it.
5. If no consent cookie exists, show the banner. Nothing is pushed. GTM's default command already denies everything.

A visitor with GPC who has dismissed the notice goes through steps 4 and 5 like anyone else. If they later choose "Accept all", their choice is respected.

### Actions

| Method | Effect |
| --- | --- |
| `acceptAll()` | `pushConsents(true, true, true, false)` |
| `rejectAll()` | `pushConsents(false, false, false, true)` |
| `savePreferences()` | Reads `#functionalSwitch`, `#analyticsSwitch`, `#marketingSwitch` and `#limitSensitiveInfo`, then calls `pushConsents` |
| `pushConsents(functional, analytics, advertisement, limitSensitiveInfo)` | Writes the cookie and pushes `cookie_consent_updated` to `dataLayer` |
| `close()` | Hides the banner and the modal |
| `openBanner()` | Shows the banner (not currently called; `manage-cookies` calls `cookieConsentBanner.show()` directly) |
| `syncSwitches()` | Runs on `show.bs.modal`. Keeps the US "Opt out of Targeted Advertising" switch (`#optOutTA`) as the inverse of the marketing switch |

`syncSwitches()` only keeps the two switches in step in the UI. Only `#marketingSwitch` is read when saving. It also adds new `change` listeners each time the modal opens, which is harmless but accumulates.

### Cookie format

`qoria_cookie_preferences` holds JSON (not URL-encoded):

```json
{"analytics":true,"advertisement":false,"functional":true,"limitSensitiveInfo":true}
```

"Strictly necessary" is always on and is not stored. `limitSensitiveInfo` defaults to `true` when absent or invalid. The GTM template and `digital-safeguarding-checklist.module/module.js` in the UK theme also read this cookie, so changing its name or shape affects them.

### Re-opening the banner

`manage-cookies.module` renders a "Your Privacy Choices" button that is hidden (`d-none`) until HubSpot's `addPrivacyConsentListener` reports `consent.categories`. Clicking it calls `qoriaCookieConsentManager.cookieConsentBanner.show()`. The module is used in the US footer only. The AU footer has an equivalent hard-coded button (`#showCookies`) whose reveal logic is not in the repo.

### `module.html`

- Hides HubSpot's own banner with `#hs-eu-cookie-confirmation { display: none !important; }`.
- In the editor, hides `#cookieConsentBanner`.
- Sets `window.qoriaIsInEditor`.

`module.css` is empty. Styling comes from Bootstrap and the theme.

## Changing things

- **Copy or language.** Edit the `translations` object in `module.js`. Every key must exist in each language, because there is no per-key fallback. `en` and `en-US` currently differ only in "Privacy Centre" and "Privacy Center".
- **A new consent category.** Add the switch in `getBannerHTML`, read it in `savePreferences`, add it to `pushConsents` and the cookie JSON, then update the GTM template's `parseCookie` and the `update` mapping. Both sides must change together.
- **Cookie name or lifetime.** Change `cookieName` or `cookieExpiry` here, and the `get_cookies` permission and `getCookieValues` call in the GTM template.
- **Provider lists** ("Providers: Cloudflare, HubSpot" and so on) are hard-coded in English in the markup and are not translated.

## Testing

1. Load a page with a clean profile. The banner should show, and `dataLayer` should have no `cookie_consent_updated` event.
2. Click "Accept all". The cookie should read `{"analytics":true,"advertisement":true,"functional":true,"limitSensitiveInfo":false}`, and `dataLayer` should have `cookie_consent_updated`.
3. Reload. The banner should stay hidden and the event should be pushed again.
4. Enable GPC (for example in Firefox or the DuckDuckGo browser) with a clean profile. The GPC notice should show and everything non-essential should be rejected.
5. In the editor, the banner must not appear.

See [gtm-consent-mode-template.md](GTM-Consent-Mode-Template) for how GTM reacts to the event, and for verifying tags in GTM Preview.
