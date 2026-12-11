# Examples — the map

Every example is a complete, standalone superwall project teaching exactly
**one idea**. They teach functionality, not design: styling is
deliberately plain so the mechanism is the thing you read. When a task
matches one, read that example before writing code.

## Use an example

```bash
superwall create --example multi-page   # scaffold it as a new project
superwall dev                            # open it in the studio
```

All examples are public at
**https://github.com/superwall/superwall/tree/main/examples** — browse
them there, or fetch specific files raw:

```bash
curl -sL https://raw.githubusercontent.com/superwall/superwall/main/examples/multi-page/paywalls/multi-page/app/layout.tsx
```

Each example's `README.md` explains the idea, and every one is a
copyable project (`package.json`, `config.ts`, `app/` routes) — copying a
directory anywhere gives a working `superwall dev`.

## Fundamentals

| Example | The one idea | Reach for it when |
| --- | --- | --- |
| `minimal` | One route, one product, purchase — a paywall is a React component, not a template | Starting anything |
| `product-selection` | Selection state is ordinary React — the framework has no "selected plan" concept | Multiple plans, price rows |

`minimal` shows the canonical price guard
(``price ? `Subscribe · ${price}` : "Subscribe"``). `product-selection` shows
a typed plan union, `haptics.selection()` on choice vs `haptics.light()` on
CTA, a real `role="radiogroup"`/`role="radio"` with `aria-checked`, one
product rendering both `price` and `monthlyPrice` (both store-formatted,
never arithmetic), and a designed unpriced state.

## Navigation

| Example | The one idea |
| --- | --- |
| `multi-page` | `router.push/back`, the route stack, chrome in `layout.tsx` that reads router state (`canGoBack()`, `depth + 1`) |
| `transitions` | All four built-ins plus a custom `zoom` — proof a transition is just CSS on two attributes |
| `onboarding-quiz` | Every answer a typed user attribute (`useUserAttribute`), one `next` for the buttons and `entry`, so a branching quiz closed halfway resumes on its branch at the first unanswered question (`replayStack`, [onboarding-state.md](onboarding-state.md)) |

`onboarding-quiz`'s terminal route defends every read — a replayed route
never crashes on a missing answer. Its step labels come from walking `next`
over the user's branch, because a branching flow's depth is not its step
number.

## Purchases

| Example | The one idea |
| --- | --- |
| `purchase-states` | The two channels: what your `purchase()` call resolves vs what the SDK reports on its own (restore arrives as `transaction_complete` with no purchase in sight); a failed purchase shows one string per `result.failure.reason` and `usePurchase({ onFailure })` logs each failure. Its `annual` is a store product, so in the studio it opens the App Store or Google Play sheet; `apple-pay` sells Stripe test prices and logs `onFailure`, `onComplete` and `usePurchase().failure` for a real reason |
| `elements-checkout` | A checkout form of the paywall's own in `checkout: "elements"` mode: `<StripeCheckout>` around Stripe's elements, the CTA on `useCheckout()` and `<PurchaseButton>`, an email always collected, fields styled from the design tokens (`components/appearance.ts`), ten layouts on chips (superwall's Apple Pay + Link + card is the default) and an event log showing which callbacks fire for each path ([elements-checkout.md](elements-checkout.md)) |
| `trial-eligibility` | Two paywalls in one, chosen by the store — every string forks and both states read as intentional |
| `abandonment-offer` | `purchase()` resolving `abandoned` is a signal only this paywall can act on — push a last-chance offer (a second product, not a second design) with a custom `sheet` transition |
| `trial-reminders` | A local notification declared in config, scheduled by the SDK when the trial starts — the paywall needn't be open when it fires |
| `web-funnel` | Selling on the web: steps as routes on `shift`, the answer kept in the URL with `useQueryState` (the rule for every web-funnel answer), then `checkout: "sheet"` — `purchase()` unchanged; `prefetch(reference)` on selection so the sheet opens instantly |
| `teleport` | Finishing an app flow on the web: `teleport: { route: "plan" }` makes `router.push("plan")` open the plan in the browser with the app's `useQueryState` answer carried along; `fallbacks: { monthly: "annual" }` offers the App Store plan on the teleport screen; the plan page reads `useTeleport().status === "arrived"`; its `onFailure` calls `returnToApp({ data: { offer, plan } })`, and back in the app the goal route reads `useTeleport().failure` and `.data` (with `onReturnData`) to offer the App Store plan to a shopper short on funds |

`purchase-states` is the only example showing the full haptic vocabulary
(`success()` / `error()` keyed to outcomes). `abandonment-offer` contains
the deepest CSS lesson in the corpus: the scrim behind its sheet reuses
`--sw-transition`/`--sw-ease` and drives page-dim and backdrop from one
`--dim` number (docs: `transitions`).

## The host

| Example | The one idea |
| --- | --- |
| `personalization` | `useVariables()` — device, user, placement params, and **guarding every read** (`?? "—"` for SDK-guaranteed device fields; `typeof x === "string"` for host-controlled user/params) |
| `permissions` | `requestPermission` (asks the OS) vs `requestCallback` (asks *your app* — run code, hand something back); both resolve from code the paywall doesn't control, and a denial is an outcome, not an error |

## Look and feel

| Example | The one idea |
| --- | --- |
| `custom-fonts` | A typeface from a file in your project — relative-path `@font-face`, hosted by content hash; subset to latin (~24 kB vs ~90 kB) |
| `with-tailwind` | Tailwind v4 with zero framework config — one postcss.config line, `@theme` tokens, and crucially `@custom-variant dark (&:where(.dark, .dark *))` so `dark:` follows the SDK's class, not the media query |
| `with-motion` | In-page animation gated on `paywall_open` via the snapshot — the preload rule (docs: `lifecycle`) — plus a price count-up bound to `rawPrice`, gated on both `opened` and the value existing |
| `with-rive` | Interactive vector animation — `.riv` as a hosted asset, the WASM engine bundled and CDN fallback nulled (CSP), real state-machine names, controls as real buttons with aria-labels |
| `orientation` | `useDevice().orientation` — measured in the page, live on rotation; on an iPhone it reads landscape only at `(orientation: landscape) and (min-width: 500px)`, so a short drawer or modal stays portrait, while other devices follow the viewport; landscape is a two-column grid reflow, not a shrunken portrait |

## Localization

| Example | The one idea |
| --- | --- |
| `localization` | Four locales by filename, shared + surface-local catalogs, `{price}` interpolation guarded on the value, no language picker on device |

## Habits every example carries

These are the "treat it like a real paywall" conventions — carry them into
any paywall you author:

- **Haptics on every meaningful tap** — `light()` for navigation/CTAs,
  `selection()` for changing a choice, `success()` when a purchase lands.
  iOS fires nothing of its own inside a paywall.
- **Never a loading state on the buy button** — the store sheet is the
  feedback and the SDK owns it.
- **Prices from `useProducts()`**, never from the file; product identifiers
  are placeholders to repoint.
- **Every control reachable** — icon-only buttons carry `aria-label`; tap
  targets ≥ 44px; primary actions full-width at the bottom of the screen.
- **Links through `useActions().openUrl`**, never `<a href>` — in a webview
  an anchor does nothing or navigates the paywall away from itself.
- **Light and dark via the `:root.dark` class**, both always checked;
  responsive from 320px to tablet.
- **No safe-area math and no `position: fixed` anywhere.** The framework
  insets the paywall; the shell is `flex: 1 1 auto`, the close button is
  `position: absolute; top: 4px`, pages use plain padding, the "Built
  with" footer is a flex child of the layout — the skeleton in
  [mobile-design.md](mobile-design.md) and the mechanics in
  [layout.md](layout.md), which every example's `theme.css` (and
  `with-tailwind`'s classes) follows. None sets `insets` in config,
  because none bleeds.
- **`--sw-background: var(--bg)`** in `:root` on every paywall.
- **Strings through `messages/` and `t()` from day one.** The
  `localization` example is the reference for the catalog shape and
  guarded interpolation; the older examples still inline their copy
  because each teaches one other idea. A paywall you author starts with
  `messages/en.ts` even in a single language, as the scaffold does.
