# Marketing modal engine (`initCTAModal`)

A small wrapper that shows an existing Bootstrap modal based on targeting rules, a trigger, a date window and a "don't show again" rule. It mimics HubSpot's pop-up CTA targeting while leaving the markup and CSS under the theme's control.

> **Status:** the source comment above the function says "NEEDS VERIFICATION BEFORE USE", and nothing in the theme calls it yet. Test any new use on a staging page before relying on it.

## Where it lives

| Part | Location |
| --- | --- |
| Function | `hubspot/q-theme/js/custom-functions.js` (`initCTAModal`) |
| Bootstrap loading queue (`onBootstrapReady`) | `hubspot/q-theme/templates/layouts/core-base.html` |
| Bootstrap | `hubspot/q-theme/js/bootstrap.bundle.min.js`, v5.3.0-alpha1 |

The page must load `custom-functions.js` (for example with `require_js(get_asset_url("/q-theme/js/custom-functions.js"))`) and use a layout based on `core-base.html`, which provides the queue. The function waits for Bootstrap to finish loading before it runs.

## Features

- Uses Bootstrap's own modal component, events and focus handling.
- URL targeting with include and exclude rules (contains, equals, begins with).
- Triggers: immediate, delay, click, scroll depth, exit intent and inactivity.
- Remembers dismissals in `localStorage`, with a cookie fallback when `localStorage` isn't available.
- Optional campaign date window and a minimum screen width.

## Usage

The modal HTML must already be on the page, with an `id` that matches `modalId`. Call the function once the page has rendered:

```js
initCTAModal({
  modalId: 'newsletter-modal',
  targeting: { include: [{ contains: '/blog/' }], exclude: [{ equals: 'https://www.example.com/blog/' }] },
  trigger: { type: 'scroll', value: 60 },
  frequency: { type: 'days', value: 7 },
  responsive: { disableOnSmallScreens: true, breakpoint: 768 },
  dateRange: { start: '2026-11-20T00:00:00Z', end: '2026-11-30T23:59:59Z' }
});
```

If no element with that `id` exists, the function does nothing and does not throw.

## Configuration

| Key | Required | Purpose |
| --- | --- | --- |
| `modalId` | Yes | The `id` of the Bootstrap modal element |
| `responsive` | No | Minimum screen width |
| `dateRange` | No | Window in which the modal may show |
| `targeting` | No | Which pages it shows on |
| `trigger` | No | What makes it appear |
| `frequency` | No | How often it reappears after being closed |

### `responsive`

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `disableOnSmallScreens` | Boolean | `false` | Set to `true` to skip the modal on narrow screens |
| `breakpoint` | Number | `768` | Width in pixels below which the modal is skipped. Only used when `disableOnSmallScreens` is `true`. The width is checked once, at start. |

### `dateRange`

| Property | Type | Description |
| --- | --- | --- |
| `start` | String | Any value `new Date()` can parse, such as ISO 8601 (`'2026-11-20T00:00:00Z'`). Before this the modal won't show. |
| `end` | String | Same format. After this the modal won't show. |

Either property can be left out. Dates are checked once, at start.

### `targeting`

An object with two optional arrays, `include` and `exclude`. Each item is one rule matched against the full page URL (`window.location.href`):

| Rule | Matches when |
| --- | --- |
| `{ contains: 'value' }` | the URL contains the string anywhere |
| `{ equals: 'value' }` | the URL is exactly the string |
| `{ beginsWith: 'value' }` | the URL starts with the string |

- **`include`:** if the array has items, at least one rule must match or the modal doesn't show. An empty or missing `include` means every page.
- **`exclude`:** if any rule matches, the modal doesn't show. Exclude is checked after include.

Matching uses the whole URL including the domain and query string, so `equals` needs the exact address.

### `trigger`

| `type` | `value` | Default | Behaviour |
| --- | --- | --- | --- |
| *(omitted)* | none | | Shows as soon as the checks above pass |
| `'delay'` | Number (seconds) | `0` | Shows after the delay |
| `'click'` | String (CSS selector) | none | Shows when the matching element is clicked. The element must already be in the page when `initCTAModal()` runs, or nothing is bound. Only the first matching element is bound. |
| `'scroll'` | Number (0-100) | `50` | Shows once the visitor has scrolled that percentage of the page, then stops listening |
| `'exit'` | none | | Shows when the pointer leaves the top of the window (within 20px of the top). Desktop only in practice, since touch screens have no pointer. |
| `'inactivity'` | Number (seconds) | `30` | Shows after that many seconds with no mouse movement, key press, click or scroll. Any activity restarts the timer. |

### `frequency`

The modal records when it is closed, whatever the type below. The type only decides whether that record stops it showing again.

| `type` | `value` | Behaviour |
| --- | --- | --- |
| *(omitted)* | none | Shows every time the other checks pass |
| `'session'` | none | After it's closed, doesn't show again for the rest of that browser tab's session |
| `'never'` | none | After it's closed once, never shows again for that visitor |
| `'days'` | Number | After it's closed, doesn't show again until that many days have passed |

## How the checks run

In order, and the first failure stops everything:

1. The modal element exists.
2. Screen width (if `disableOnSmallScreens`).
3. Date range.
4. Frequency (has it been closed recently enough to suppress it).
5. URL targeting.
6. A listener is added to record the close, then the trigger is set up.

## Storage

- **Key:** `modal_dismissed_{modalId}`, for example `modal_dismissed_newsletter-modal`.
- **Value:** JSON with a `timestamp`.
- **Where:** `localStorage`. If that throws (private mode, blocked storage), a cookie with the same name is used instead. The cookie lasts the `frequency.value` days for type `days`, otherwise 365 days.
- **Session type:** also sets `sessionStorage` under the same key, which clears when the tab session ends.

## Troubleshooting

- **Reset for local testing:** in the browser DevTools console run `localStorage.clear();`, or remove one modal's record:
  ```js
  localStorage.removeItem('modal_dismissed_YOUR_MODAL_ID');
  ```
  Also clear `sessionStorage` and any cookie with that name if you've tested the session type or storage was blocked.
- **Nothing happens:** check that the `id` matches, that `custom-functions.js` loaded, that the page uses a `core-base.html` layout, and that the modal isn't suppressed by a leftover storage key.
- **Click trigger does nothing:** the trigger element wasn't in the page when the function ran. Call `initCTAModal()` after the element renders.
- **Test each condition separately:** date range, targeting and screen width are only checked once at start, so reload the page after changing them.

## Open questions for whoever picks this up

- The old documentation said Bootstrap 5.1.3. The theme now ships 5.3.0-alpha1, which is what this page assumes.
- Confirm the source's "NEEDS VERIFICATION" comment can be removed after testing each trigger and frequency type.
