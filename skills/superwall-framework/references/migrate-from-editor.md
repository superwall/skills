# Migrating a dashboard (editor) paywall to code

A paywall built in Superwall's visual editor becomes a framework paywall by
being **rebuilt**, not transplanted: same design, same products, same
pages and actions, expressed as routes, hooks and your own CSS. The CLI
does the deterministic half; you do the pages; the user reviews in the
studio against the original; nothing goes live until they say so.

```bash
superwall create --from <paywall-id>      # in the app's root, or an empty directory
```

That reads the dashboard paywall and its served document and scaffolds a
project whose `paywalls/<slug>/config.ts` already carries the name,
platform, product slots, presentation style and geometry, feature gating,
scroll and cache settings, background, and the locales to provide. It
writes `paywalls/<slug>/MIGRATION.md`, the brief with the source URL,
screenshot, product table and an inventory, records the source in
`superwall.lock` under `origins`, and connects the project to the same
app. Read the brief first; every step below refers to it.

To preview first, run `superwall migrate <paywall-id> --dry-run`: it
needs a login, reads the paywall and its served document, prints the
`paywalls/<slug>` and `superwall.lock` entries it would write, and ends
with "Dry run - no changes made." without writing a file.

## What you are migrating from

The served document (the brief's "Served document" URL) is a rendered
HTML page **plus the editor's entire store as JSON** in
`<script id="vike_pageContext" type="application/json">`. Fetch it once
and read the store rather than scraping the DOM; it is the design's
source of truth:

```bash
curl -sL -A "Mozilla/5.0" "<served document url>" -o source.html
```

Inside the store (`typeName` on every record):

| Record | What it is | Becomes |
| --- | --- | --- |
| `paywall` | settings: `presentationStyleV3`, `featureGating`, `isScrollEnabled`, `onDeviceCache`, `gameControllerSupport`, `webCheckoutDestination`, `prepaidCards` | already in `config.ts` |
| `paywall` setting `reRouteBackButton: ENABLED` | Android system back steps the editor's pages back | nothing: the router pops one route on Android back and closes at the first (SDK 2.8.8+, superwall newer than 2.7.0). There is no key for it in `definePaywall`, so don't look for one |
| `paywall_product:<ref>` | a product slot, with `productVariables` (the example prices the editor rendered with) | `products.<ref>` in `config.ts`; the identifier is `"missing"` on templates and must be fixed |
| `paywall_language:<locale>` | a translated locale | `messages/<locale>.ts` |
| `node` (`type: stack \| text \| img \| video \| lottie \| icon \| navigation \| drawer`) | the element tree via `parentId`; `props` hold text, media, layout; inline `style`/classes on the rendered HTML hold the design tokens | components and CSS |
| `node` with `type: navigation` | **the pages**: each child stack is one page, in `index` order | one route per child under `app/`; the navigation's `currentIndex` state is the router |
| `node` with `type: drawer` | a bottom sheet with an `isOpen` state | a route pushed with a custom `sheet` transition (define it as the docs' Transitions › Bottom sheets shows, or copy the abandonment-offer example's), or local state for a small one |
| `property-click-behavior` on a node | the action a tap performs (below) | a hook call |
| `state:state.<name>` | custom state (a toggle, a selected choice) | React state, or `useQueryState` on a web funnel |
| `state:products.selectedIndex` | which product is selected | plain React state, as in the `product-selection` example |
| `state:products.hasIntroductoryOffer` | trial eligibility | `useIntroductoryOffer()` |
| `style_variable_group` | design tokens per interface style and breakpoint | `:root` / `:root.dark` custom properties |

Text nodes render **Liquid**: `{{ products.primary.price }}`,
`{{ products.selected.period }}`, `{{ products.yearly.rawPrice | divided_by: 12 | round }}`.
Every `{{ … }}` becomes a read of `useProducts()` variables (the brief
lists them all); filters become JavaScript, and arithmetic on `rawPrice`
becomes `Number()` arithmetic guarded on the value existing. `products.selected`
is whichever slot the selection state points at.

### Action mapping

| Editor action (`"type"` in the store) | Framework |
| --- | --- |
| `purchase` (`by-index` / `by-selected`) | `usePurchase().purchase(reference, { origin })`, one snake_case origin per element that carries the action, named after where it sits (`hero_cta`, `sticky_footer`); two buttons on one page never share an origin. `by-selected` reads your selection state. `onPurchase` follow-ups become code after `await purchase()` resolves `completed`. A Purchase action set to replace the user's Google Play subscription becomes `purchase(reference, { replacement: { mode } })` with the same mode (`"default"`, `"charge_prorated"` or `"charge_full_price"`) |
| `restore` | `useActions().restore()` |
| `close` | `useActions().close()` |
| `open-url` | `useActions().openUrl(url)` |
| `navigate-page` (`next` / `back`) | `useRouter().push("<next route>")` / `router.back()` |
| `set-product-index` | set your selection state |
| `set-state` | set the matching React state |
| `set-attribute` | the setter of `useUserAttribute(key, parser)`, one hook per attribute (`useActions().setUserAttributes` is deprecated) |
| `custom-placement` | `useActions().customPlacement(name, params)`. Keep the editor's name, unless it starts with `sw_`: that prefix is superwall's own (`sw_purchase_*`), so rename it and the campaign trigger that listens for it |
| `custom-in-app` (Custom Action) | `useActions().customAction(data)`: the app's existing `handleCustomPaywallAction(withName:)` handler receives `data` as the name. Fire-and-forget, nothing comes back: when the paywall needs the app's answer (the handler's result decides what the paywall does next), use `useActions().requestCallback(name)` instead and register that callback in the app. A Liquid-rendered `data` becomes a string you build in code |
| `request-callback` (Custom Callback) | `useActions().requestCallback(name, { behavior, variables })`; `onSuccess`/`onFailure` become code on the resolved `status` (docs: `actions`) |
| `request-permission` | `useActions().requestPermission(type)`; `onGranted`/`onDenied` become the resolved status |
| `request-store-review` | `useActions().requestStoreReview()` |
| `redeem-discount` | `useDiscount().redeem(code)` |
| `redeem-purchase` | `useCheckoutRedemption()` (web) |
| `select-choice` / `select-indicator` | React state on the choice group |
| `focus-input` / `scroll-to-element` | a `ref` and `focus()` / `scrollIntoView()` |
| `teleport-to-web` | nothing: a deprecated no-op in the editor itself |

Fetch `curl -sL superwall.com/docs/framework/actions.md` for the exact hook
signatures before writing them.

## The workflow

1. **Inventory, and get a yes.** From the brief and the store, write down
   every page (navigation children, in order), every drawer, every action
   and where it sits, every `{{ }}` variable, every locale, every asset
   URL (images, video, Lottie, fonts), and every custom state. Show that
   list to the user with the screenshot, and ask whether anything should
   change in the rebuild (usually: nothing, it is a migration). Don't
   write code before that yes.
2. **Fix the products.** A `"missing"` identifier in `config.ts` blocks
   push. The dashboard paywall's product slots name the real products
   on a published paywall; on a template they don't exist, and the user
   has to choose (or you create them, see [cli.md](cli.md)). A slot the
   dashboard set to an Apple billing plan comes over as
   `{ productId: "pro_annual", billingPlan: "upFront" }` (or `"monthly"`);
   keep it, since dropping it sells the monthly plan wherever the product
   offers one. Slots without a plan stay plain strings.
3. **Rebuild page by page, in the store's order.** Each navigation child
   is a route; shared chrome (close, back, step indicator) that the editor
   drew outside the navigation goes in `layout.tsx`. Use the framework's
   layout system as written in [layout.md](layout.md): the paywall is
   inset for you, chrome is absolute in the layout, the CTA is sticky in
   the page, no `env()`, no `position: fixed`. Take spacing, type, colors
   and radii from the rendered HTML's inline styles and the
   `style_variable_group` tokens; take nothing from habit. The design
   conventions in [mobile-design.md](mobile-design.md) apply, with the
   reference winning every time.
4. **Rebuild every state, not the one the screenshot shows.** Both
   trial-eligibility variants, every selected product, every toggle, the
   drawer open and closed. **Every string goes through messages**, even
   when the source has one language: the default locale's copy in
   `messages/en.ts` (or the paywall's `defaultLocale`), every
   `paywall_language` as its own `messages/<locale>.ts`, and `t()` in the
   pages, `aria-label`s included; Liquid product variables become `t()`
   interpolations guarded on the value. Assets are downloaded into
   `assets/` and referenced relatively; fonts are subset.
5. **Compare in the studio.** Start `superwall dev`, keep it running, and
   open `http://localhost:6100/paywall/<name>?compare=origin` (the port it
   printed, `<name>` the folder in `paywalls/`) — the paywall with
   **Compare › Original** already picked; give the user that URL too. The right pane is the dashboard paywall served
   as it is today, view-only: it does not follow the studio's theme,
   locale or device variables, so it shows the editor's example prices in
   light mode. Walk every page on an island phone, iPhone SE, a Pixel and
   an iPad, both schemes on your side, and fix what differs; each save
   reloads in place and keeps the page. Then ask the user to review it the
   same way at that URL; that review is the gate. When `MIGRATION.md`
   names an iPhone Duo safe area, also open each Duo page it lists, as
   [iPhone Duo safe area](#iphone-duo-safe-area) says.
6. **Push, never promote.** `superwall push` creates a **new** dashboard
   paywall bound in `superwall.lock`; the original keeps serving. Tell the
   user how to switch: point the campaign's variant at the new paywall,
   and back at the old one to roll back. Do not promote or touch campaigns
   unless asked.
7. **Delete `MIGRATION.md`** when the user is satisfied. The `origins`
   entry in the lock stays, so Compare › Original keeps working.

## The checkout page becomes teleport

An editor paywall with a **checkout page** (a page marked as one, on a
paywall with a Stripe product) maps to `teleport` in `config.ts`: the page
becomes the route, `checkoutPage.fallbacks` becomes `teleport.fallbacks`
(Stripe reference → store reference), `returnStyle: "screen"` becomes
`completion: "confirmation"` and `"alert"`/`"universal"` become
`"direct"`, `trialEligibility: "ALWAYS"` becomes
`introductoryOfferEligibility: "eligible"`, and `waitingScreen: false`
becomes `overlay: false`. `appLink` has no equivalent: the framework always
tries the universal link, then the URL scheme. Fetch
`curl -sL superwall.com/docs/framework/teleport.md`.

## iPhone Duo safe area

The editor's Settings › "iPhone Duo safe area" decides how a paywall meets
the iPhone Duo's camera strip (on the right when closed or in landscape,
on top when open in portrait). `config.ts` has no equivalent, so it is not
carried over: `MIGRATION.md` names the mode (Fill with background, Black
or Manual), the background colours it read, and the studio pages to check
it on. Compare › Original draws the original exactly as the editor's Device
preview does on the Duo presets, so port the mode until both panes match.

**Fill with background and Black.** The paywall stops at the strip and the
strip shows the background (Fill) or black (Black). Only the Duo gets
`data-sw-cutout="strip"`, so these rules leave every other device alone.
Put them in the surface's `app/theme.css`:

```css
:root[data-sw-cutout="strip"] {
  --sw-inset-top: 0px;
  --sw-inset-right: 0px;
  --sw-inset-left: 0px;
}
:root[data-sw-cutout="strip"] body {
  position: fixed;
  inset: var(--sw-safe-area-inset-top) var(--sw-safe-area-inset-right) 0 var(--sw-safe-area-inset-left);
  margin: 0;
  overflow: hidden;
}
:root[data-sw-cutout="strip"] [data-sw-root] {
  min-height: calc(100dvh - var(--sw-safe-area-inset-top));
}
```

Black adds these rules on top, with the colours from `MIGRATION.md`'s
Background line (the dark rule only when it gives a dark one):

```css
:root[data-sw-cutout="strip"] {
  background-color: #000 !important;
}
:root[data-sw-cutout="strip"] body {
  background-color: <light background>;
  border-top-left-radius: min(20px, (var(--sw-safe-area-inset-top) + var(--sw-safe-area-inset-left)) * 100);
  border-top-right-radius: min(20px, (var(--sw-safe-area-inset-top) + var(--sw-safe-area-inset-right)) * 100);
  border-bottom-right-radius: min(20px, var(--sw-safe-area-inset-right) * 100);
  border-bottom-left-radius: min(20px, var(--sw-safe-area-inset-left) * 100);
}
:root.dark[data-sw-cutout="strip"] body {
  background-color: <dark background>;
}
```

- Fill needs no strip colour: `background` in `config.ts` already paints
  `<html>`, which shows through the strip. Use the first block alone: the
  corners stay square, as in the editor.
- Black paints `<html>` black over that background (hence `!important`:
  the provider writes the background inline), gives `body` the paywall's
  background back, and rounds the corners that meet the strip at 20px.
- Reset `--sw-inset-*` on `:root`, not on `body`, so `--sw-page-inset-*`
  drop the strip too; the box already clears it. The bottom stays
  full-bleed and keeps its inset.
- Sizes in `vw`, `vh` or `dvh` still measure the whole screen. On the Duo,
  compute them from the box: `calc((100dvh - var(--sw-safe-area-inset-top)) * N / 100)`
  for N`dvh`, and `calc((100vw - var(--sw-safe-area-inset-left) - var(--sw-safe-area-inset-right)) * N / 100)`
  for N`vw`, under the same `:root[data-sw-cutout="strip"]` selector.

**Manual.** The paywall draws under the strip and pads by `env()` itself.
The framework's default `insets: "safe-area"` already pads `[data-sw-root]`
by the strip, so there is nothing to port; check it all the same.

**Check every mode.** Open each studio page `MIGRATION.md` lists (one per
Duo preset, Closed and Open, with Compare › Original picked), compare the
two panes, then press **Rotate device** and compare landscape too.

## What does not migrate, and must be said

- **The original cannot be converted in place.** A framework paywall is a
  new dashboard paywall; the switch is a campaign change the user makes.
- **Editor-only behavior with no framework equivalent**: surveys attached
  to the paywall, and anything the editor computes
  from states the store carries but the pages never render. Name each one
  in the hand-off as "not carried over" rather than approximating it.
- **The iPhone Duo safe area.** Fill with background and Black need the
  CSS in [iPhone Duo safe area](#iphone-duo-safe-area); say in the
  hand-off that it was ported by hand.
- **Example prices.** The editor stores example `productVariables` per
  slot; the framework never invents prices. Guard every variable and
  design the unpriced state as the framework skill says.
- **Pixel identity is not the goal; the design is.** The editor's
  generated CSS (absolute `vw` widths, deep stack nesting) is not what to
  reproduce. Reproduce what it looks like with clean CSS, and let the
  Compare pane, not a diff of DOM, decide when it matches.

## Playbook: rebuilding the pages

You are inside a `superwall/` project. One surface, `paywalls/<slug>/`, was
scaffolded from a dashboard paywall: its `config.ts` is final, its
`MIGRATION.md` is your brief, and everything under `app/` is a starter to
replace. Rebuild the paywall so it looks and behaves like the source,
written the way the framework is meant to be used.

Read `layout.md` (insets, positioning, scrolling) and `mobile-design.md`
before writing a line; the mapping above is the source of truth for every
element, action and state. This section fixes the order of work and the
boundaries.

### Docs access

```bash
curl -sL https://superwall.com/docs/framework/llms.txt      # page index
curl -sL https://superwall.com/docs/framework/{page}.md      # one page
```

### Order of work

- [ ] Read `MIGRATION.md`; fetch the served document from its URL
      (`curl -sL -A "Mozilla/5.0" <url> -o source.html`, in a temp dir, never
      inside the project) and parse the editor store from
      `<script id="vike_pageContext">`. Confirm the brief's inventory against
      it: pages (children of the `navigation` node, in `index` order),
      drawers, every tap action, every `{{ }}` product variable, every
      `paywall_language`, every asset URL, every custom `state:state.*`.
- [ ] Design tokens: take colors, type, spacing and radii from the rendered
      HTML's inline styles and the `style_variable_group` records into
      `:root` / `:root.dark` variables in `app/theme.css`. Keep
      `--sw-background: var(--bg)`.
- [ ] One route per page under `app/`, `index.tsx` first; shared chrome the
      editor drew outside the navigation goes in `layout.tsx`. Every action
      becomes the hook call the mapping table names; `navigate-page` becomes
      `useRouter().push/back`; a drawer becomes a route pushed with the
      `sheet` transition or local state. Product text comes from
      `useProducts()` variables, guarded, with the unpriced state designed.
- [ ] Every state: both trial-eligibility variants, every selected product,
      every toggle, the drawer open and closed. Every string through
      messages, even for one language: the default copy in
      `messages/en.ts`, each source locale as `messages/<locale>.ts`, and
      `t()` in the pages (`aria-label`s included); product variables as
      guarded `t()` interpolations, never a price in a catalog. Assets
      downloaded into `assets/` and referenced relatively; fonts subset.
- [ ] Layout rules from `layout.md`: the framework insets the paywall; no
      `env()`, no `position: fixed`, chrome absolute in the layout, a pinned
      CTA sticky in the page, shell `flex: 1 1 auto`, nothing `100dvh`.
- [ ] `bun run typecheck` in the project passes. Fix every diagnostic
      `superwall dev` would print (a stray file in `app/`, a duplicate
      route).
- [ ] Leave `MIGRATION.md` in place; the user deletes it after review.

### Boundaries

- Never run `superwall push`, `promote` or `publish`, and never touch
  campaigns. The user reviews in the studio (Compare › Original) and ships.
- Never change `config.ts` except to replace a `"missing"` product
  identifier the user has named. Never invent a product or a price.
- Never paste the editor's generated HTML or CSS. Rebuild the design with
  clean components; the Compare pane decides when it matches.
- Anything with no framework equivalent (surveys) is
  listed in your final note as not carried over, never approximated.
