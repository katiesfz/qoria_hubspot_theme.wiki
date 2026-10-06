# GTM Consent Mode template and how it works with the cookie banner

Template file: `gtm/Consent Mode - Qoria Template.tpl` (a GTM custom tag template, "Consent Mode - Qoria Template"). It sets Google Consent Mode defaults, applies the visitor's saved choice, and passes the same choice to HubSpot. The banner side is described in [cookie-consent-banner.md](Cookie-Consent-Banner).

The site uses **Basic Consent Mode** (hard blocking): analytics and marketing tags must not load or send anything, including cookieless pings, until the visitor has chosen and the choice has been processed. A visitor who ignores or rejects the banner leaves those tags dormant.

> The tags, triggers and variables below live in the GTM container, not the repo. This doc describes the intended setup.

## The two halves

| | Cookie banner (`module.js`) | GTM template |
| --- | --- | --- |
| Job | Show the UI, store the choice in `qoria_cookie_preferences`, announce changes | Translate the stored choice into Consent Mode and HubSpot consent |
| Runs | After `window` `load` | `Default`: at Consent Initialization. `Update`: on the custom event `cookie_consent_updated` |
| Talks to GTM by | `dataLayer.push({event: 'cookie_consent_updated'})` | Reads the cookie directly with `getCookieValues` |

The banner never sends the consent values through the data layer. The event is only a signal. The template re-reads the cookie each time.

## Sequence

1. **Page starts.** GTM fires the **Default** tag on Consent Initialization, before any other tag. It calls `setDefaultConsentState` (normally everything denied), pushes `{limit_spi: <checkbox>}` to `dataLayer`, and tells HubSpot via `_hsp.push(['setHubSpotConsent', {...}])`.
2. **Page loads.** The banner script runs and calls `init()`.
   - Returning visitor with a cookie: pushes `cookie_consent_updated`.
   - New visitor: shows the banner and pushes nothing. Defaults stay in force.
   - New visitor with GPC: calls `rejectAll()`, which writes the cookie and pushes `cookie_consent_updated`, and shows the GPC notice.
3. **Visitor chooses.** `pushConsents` writes the cookie, then pushes `cookie_consent_updated`.
4. **GTM fires the Update tag.** It reads the cookie, calls `updateConsentState`, updates HubSpot with `setHubSpotConsent`, and pushes `{event: 'consent_processed', consent_settings: {...}, limit_spi: <bool>}`.
5. **Other tags fire.** Analytics and marketing tags use `consent_processed` as their trigger (see below). Because a new visitor who hasn't chosen never produces `consent_processed`, those tags stay blocked.

## Cookie to Consent Mode mapping (`Update` command)

| Cookie key | Consent Mode signals | HubSpot (`setHubSpotConsent`) |
| --- | --- | --- |
| `analytics` | `analytics_storage` | `analytics` |
| `advertisement` | `ad_storage`, `ad_user_data`, `ad_personalization` | `advertisement` (from `ad_storage`) |
| `functional` | `functionality_storage`, `personalization_storage` | `functionality` (from `functionality_storage`) |
| (none) | `security_storage` is always `granted` | n/a |
| `limitSensitiveInfo` | not a Consent Mode signal; pushed as `limit_spi` | n/a |

Rules in `parseCookie`:

- Missing or unparseable cookie: everything `denied`, `limit_spi` true. (`security_storage` stays `granted`.)
- Missing keys fall back to `false`, and `limitSensitiveInfo` to `true`.
- Any category value that isn't exactly `true` is treated as denied. `limitSensitiveInfo` is only `false` when it is exactly `false`.

## Template fields

**Consent Command** (`command`): `Default Command` or `Update Command`. Create one tag instance of each.

**Default settings** (a table that needs at least one row):

| Field | Notes |
| --- | --- |
| Region | Comma-separated region codes. Blank applies to all regions. Region codes are ISO 3166-2 style. Add one row per region to give regions different defaults. |
| `ad_storage`, `analytics_storage`, `functionality_storage`, `personalization_storage`, `security_storage`, `ad_user_data`, `ad_personalization` | Granted, Denied or (not set). Each defaults to Denied. "(not set)" and invalid values are left out of the command. |
| `limit_spi` | Checkbox, defaults to checked. Pushed to `dataLayer` once per row. |

**Additional settings** (Default only): `Redact Ads Data` sets `ads_data_redaction`. `Wait For Update` (ms, default 500) adds `wait_for_update` so consent-aware tags wait for the Update command.

The Update command has no fields. All values come from the cookie.

## Container setup

### Template tags

1. Import the `.tpl` (Templates, then Tag Templates).
2. **Default** tag: command `Default`, trigger *Consent Initialization – All Pages*. All consent types `denied` and `limit_spi` checked, so nothing is allowed until the visitor chooses.
3. **Update** tag: command `Update`, trigger Custom Event `cookie_consent_updated`.
4. No other tag should set Consent Mode signals directly.

### Variables

Data Layer Variables, because the Update tag nests the signals in `consent_settings`:

| Variable | Data layer variable name | Default |
| --- | --- | --- |
| `analytics_storage` | `consent_settings.analytics_storage` | `denied` |
| `ad_storage` | `consent_settings.ad_storage` | `denied` |
| `limit_spi` | `limit_spi` | `true` |

### Triggers for other tags

| Tag type | Trigger | Additional Consent Checks |
| --- | --- | --- |
| Analytics page view | Custom Event `consent_processed`, filter `{{analytics_storage}}` equals `granted` | `analytics_storage` |
| Marketing page view | Custom Event `consent_processed`, filter `{{ad_storage}}` equals `granted` | `ad_storage`, `ad_personalization`, `ad_user_data` |
| Both | Trigger Group of the two triggers above | all of the above |
| Later events (for example form submission) | The normal trigger | the same checks as above |

Set page-view tags to fire **once per page**, so a visitor changing their choice doesn't duplicate events.

### Sensitive personal information

`limit_spi` is `true` when the visitor wants sensitive information limited, which is the default. Tags that may process sensitive personal information get a Custom Event exception trigger (event name `.*` with regex matching, firing when `{{limit_spi}}` equals `true`), added under Firing Triggers, then Add Exception. The tag is blocked while `limit_spi` is `true`.

### Checking

Test in GTM Preview before publishing. No analytics or marketing tag may fire before `consent_processed`. After choosing "Reject non-essential", `consent_processed` should appear and the tracking tags should show as blocked.

Also check the banner is on the page (see the banner doc). The module hides HubSpot's own cookie banner.

Google Analytics admin settings (data sharing off, Google signals off, 2-month retention, device-based reporting, no advertising links, and so on) are covered in the separate GA4 compliance document.

## Permissions the template needs

Consent: read and write on all seven signals plus `wait_for_update`. Data layer: write `ads_data_redaction` and `limit_spi`. Globals: `dataLayer` and `_hsp`. Cookies: read `qoria_cookie_preferences` only. Renaming the cookie means editing this permission as well as the code.

## Things to know

- **Timing.** The banner script waits for `window` `load`, so a returning visitor's `cookie_consent_updated` can arrive after the 500 ms default `wait_for_update`. This is safe under Basic Consent Mode, because tags are gated on `consent_processed` and not on the wait. It would matter if a tag were ever triggered on page view with only Additional Consent Checks.
- **`limit_spi` is pushed twice.** The Default tag pushes it from its checkbox, and the Update tag pushes it from the cookie. The latest value wins.
- **Cookie scope.** The cookie has no `domain`, so each host has its own consent. A visitor who moves between subdomains is asked again.
- **HubSpot is told twice**: by the Default tag (from the defaults) and by the Update tag (from the cookie). The manage-cookies button listens to HubSpot's `addPrivacyConsentListener`.
- **GPC** is handled entirely in the banner script. The template has no GPC logic, so GPC visitors reach GTM as a reject-all cookie.
- **Unit tests** are in the template's Tests tab: defaults granted/denied, bad values, update denied to granted and back, a bad cookie, wait for update, and `ads_data_redaction`. Run them in the GTM template editor after any change.
