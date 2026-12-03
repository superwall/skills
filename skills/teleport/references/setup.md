# Set up app to web

The playbook for "set up an app-to-web flow" or "an app-to-web experiment".
Do every step; each ends with how to tell it worked. The recommendations are
today's (November 2026) and may change. The `superwall-framework` skill
covers everything about writing the paywall; this file only adds what
teleport needs.

## Checklist

- [ ] 1. Prerequisites hold (SDK, web paywall domain, Stripe, app links)
- [ ] 2. Apple Pay domain registered in Stripe, test and live, confirmed by the human
- [ ] 3. Products: Stripe products for the web, a store product for each fallback
- [ ] 4. `config.ts`: `teleport.route`, `fallbacks`, direct Apple Pay with prepaid cards blocked
- [ ] 5. The Apple Pay gate on the push that reaches `teleport.route`
- [ ] 6. The teleport route sells Stripe on the web and the store in the app
- [ ] 7. Prepaid cards blocked in Stripe Radar too
- [ ] 8. Pushed, verified on an iPhone, attached to a campaign

## 1. Prerequisites

- **SuperwallKit 4.18.0 or later** in the iOS app. On an older SDK, and on
  Android, teleport doesn't run: the route opens in the app and a Stripe
  purchase goes to Superwall's hosted checkout. Read the version from the
  app's package manager, never assume it.
- **A web paywall domain and Stripe connected** on the Superwall app the
  paywall is pushed to: the teleport page opens on that domain, and Stripe
  takes the payment. Both are dashboard settings; when either is missing,
  say so and stop, the user sets them up.
- **A way back to the app:** its universal link (associated domains), its
  URL scheme, or both. The framework picks the link; `no_app` from
  `returnToApp()` means neither is set.

## 2. Apple Pay domain in Stripe

Apple Pay only appears on a domain registered on the user's Stripe account.
The teleport page opens on the web paywall domain, `<subdomain>.superwall.app`
(the web paywall domain set on the app in the Superwall dashboard).
Superwall registers it when Stripe keys are saved, but older connections and
domains added later can be missing, and Superwall can't report the status
reliably. Never assume it is there.

Ask the user to open the Stripe dashboard → Settings → Payment method
domains, once in test mode and once in live mode, and confirm
`<subdomain>.superwall.app` is listed and enabled (Apple Pay on). When it
isn't, they add it there. That is a person's step: wait for their answer,
and list it in the hand-over even when they confirmed it.

An unregistered domain fails silently: no error in Superwall, the app or
the console, and Apple Pay simply never shows. With direct Apple Pay the
tap opens the card sheet instead of Apple's; on the card sheet the Apple
Pay button is missing. This holds with Managed Payments too.

Verify: on the iPhone in step 8, `useApplePay("monthly").product` on the
teleport page reads `ready`. `unavailable` with `stripe_declined` while
`useApplePay().available` is `true` (a card is in Wallet) means the domain
is not registered for that mode; the only other cause then is Safari's
Apple Pay check turned off in the iPhone's Settings.

## 3. Products

Stripe products (`{environment}:{priceId}:{offer}`, such as
`live:price_123:7days-free`) are what the web page sells. Give each one a
store product to fall back to in the app. Never hardcode a price: the stores
price them at runtime. Create what's missing with `superwall products
create` (the `superwall-framework` skill's `references/cli.md`); list first.

## 4. `config.ts`

```ts
import { definePaywall } from "superwall/config";

export default definePaywall({
  name: "Web checkout",
  teleport: {
    route: "plan", // the web half opens here; prepared, warmed and pre-rendered
    fallbacks: { monthly: "annual" }, // "Continue In-App Instead" on the teleport screen
  },
  checkout: { mode: "applePay", prepaidCards: "block" },
  products: { monthly: "live:price_MONTHLY:7days-free", annual: "pro_5999_year" },
});
```

- `route` is required by this playbook even though the type makes it
  optional: it is what makes the browser open at once.
- `checkout` only applies to the web half here: inside the iOS app a
  purchase never uses it. `"applePay"` is direct Apple Pay: Apple's sheet
  opens on the tap, and Stripe's card sheet is only the fallback where
  Apple Pay can't open. Always use it on a teleport paywall; `"sheet"`
  (Stripe's embedded checkout) makes every shopper start from a card form.
  A teleport page left without `checkout` uses `"applePay"` too, but write
  it so `prepaidCards` has a place.
- **Stripe Managed Payments:** it rules out *direct* Apple Pay, not Apple
  Pay. A Managed Payments checkout session comes back as Stripe's embedded
  checkout, so `useApplePay(product).product` reads `session_unsupported`
  and the tap opens Stripe's card sheet, which still has an Apple Pay
  button (given the domain in step 2). The shopper pays with Apple Pay
  after one more tap. Never tell the user Managed Payments means no Apple
  Pay. Ask whether their Stripe account uses Managed Payments; when it
  does, recommend direct Apple Pay and let them choose `checkout: { mode:
  "applePay", managedPayments: false, prepaidCards: "block" }` for this
  paywall (Stripe stops acting as merchant of record on it). Their call,
  not yours.
- Leave `completion` (`"confirmation"`) and `introductoryOfferEligibility`
  (`"automatic"`) at their defaults unless the user is testing them
  ([experiments.md](experiments.md)).

## 5. The Apple Pay gate

The push that reaches `teleport.route` decides whether the shopper goes to
the web:

```tsx
const applePay = useApplePay();
router.push("plan", { teleport: applePay.available });
```

`available` is Apple's own card check
(`ApplePaySession.canMakePaymentsWithActiveCard`), the same in the iOS
app's web view as in a browser; on Android it is `false`
(`unsupported_browser`), where teleport doesn't run anyway. The answer is
asked when the paywall opens and cached for the page; an error or a timeout
is asked again. A tap that must wait for the answer uses
`const { available } = await checkApplePay()` instead.

Verify: in the studio (Chrome) `useApplePay()` reads `false,
unsupported_browser`, so the push stays in the app. That is expected; the
teleport itself only runs on an iPhone (step 8).

## 6. The teleport route

The route runs in two places: on the web page after a teleport, and in the
app for shoppers without Apple Pay. Branch on `useDevice().host`:

- `"ios-sdk"` or `"android-sdk"`: sell the store product. A Stripe
  `purchase()` in the iOS app would teleport again, and the Android app
  can't teleport, so it would open hosted checkout instead.
- anything else (`"web-teleport"` on the teleport page): sell the Stripe
  product, preselecting `useTeleport().productReference` when the app
  passed one.

Keep the first render of the route to what the pre-render knows (locale,
products and prices, trial, `productReference`); the `superwall-framework`
skill's teleport rule lists the details.

## 7. Prepaid cards in Stripe

`prepaidCards: "block"` refuses prepaid cards on Stripe's card sheet and
hosted checkout. An Apple Pay payment can't be filtered by card type from
the paywall, so also ask the user to add a rule in the Stripe dashboard
(Radar → Rules): `Block if :card_funding: = 'prepaid'`, and to check it
in test mode. That is a person's step; list it in the hand-over.

## 8. Push, verify, attach

1. `superwall push`, then fix every pre-render warning it prints for the
   teleport route (the page would render in the browser instead).
2. On an iPhone with a card in Wallet, open the paywall from the app (the
   SDK's debugger, or its placement), tap through to `plan`: the browser
   opens on the plan, Apple Pay pays, "You're all set", Return to App, and
   the app is unlocked.
3. On an iPhone or simulator with an empty Wallet, the same tap opens
   `plan` in the app with the store product.
4. On the web page, the pay button opens Apple's sheet straight away, not
   a card form. A card form means `"sheet"` mode, Managed Payments
   (step 4) or an unregistered domain (step 2); a card form with no Apple
   Pay button in it is always the domain.
5. In the browser, cancel the payment and use Continue In-App Instead on
   the teleport screen: the store sheet opens for the fallback.
6. `superwall promote` (or `publish`), then attach the paywall to its
   campaign (the `superwall` skill's dashboard workflow). For an
   experiment, each variant is its own paywall: see
   [experiments.md](experiments.md#ab-tests-one-paywall-per-variant).

## Pitfalls

- Apple Pay silently missing on the web page: the web paywall domain is not
  registered under Stripe's Payment method domains for that mode (step 2).
  Check it with the user before changing any code.
- Reading "not available with Managed Payments" as "no Apple Pay": only
  Apple's direct sheet is unavailable; Stripe's sheet still offers Apple
  Pay.
- Teleporting a route other than `teleport.route` with
  `router.push(route, { teleport: true })`: it opens cold. Make it the
  route, or call `useTeleport().prefetch(route)` when it must stay
  another one.
- Reading `useApplePay()?.available`: it is always defined; read it
  without `?.`. `useVariables().device.isApplePayAvailable` is deprecated
  and always `true` in the app.
- Answers kept in component state are lost on the web: keep what the web
  half needs in `useQueryState`, which the teleport carries along.
- Returning to the app with `openDeepLink` or a hand-built link: use
  `useTeleport().returnToApp()`, or `close()` / `router.back()` on the
  first web route.
