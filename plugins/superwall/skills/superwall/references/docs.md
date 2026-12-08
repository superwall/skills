## Documentation

All Superwall documentation is available in machine-readable formats. **Do not hardcode doc content** - always fetch live.

| Resource    | URL                                             | Use when                                      |
| ----------- | ----------------------------------------------- | --------------------------------------------- |
| Doc index   | `https://superwall.com/docs/llms.txt`           | Finding the right doc page for a topic        |
| Full docs   | `https://superwall.com/docs/llms-full.txt`      | Need comprehensive context across many topics |
| Single page | `curl -sL https://superwall.com/docs/{path}.md` | Reading a specific doc page                   |

### Platform doc prefixes

- iOS: `/docs/ios/`
- Android: `/docs/android/`
- Flutter: `/docs/flutter/`
- Expo: `/docs/expo/`
- React Native: `/docs/react-native/`
- Dashboard: `/docs/dashboard/`
- Web Checkout: `/docs/web-checkout/`
- Integrations: `/docs/integrations/`

### Web Checkout: Stripe keys must come from the Superwall Stripe app

The Stripe payment sheet (a paywall's Payment Sheet checkout, the Teleport card sheet, Framework `checkout: "sheet"` and the `applePay` fallback) only opens when the app's Stripe keys come from the [Superwall Stripe app](https://marketplace.stripe.com/apps/superwall). Keys created by hand under **Developers → API keys** in Stripe save fine, but the sheet spins for about 10 seconds, then the purchase fails (`purchase()` resolves `failed`) and Stripe logs `IntegrationError: This function may only be called from trusted domains` in the console. A separate Apple Pay button keeps working; a paywall whose only checkout is the sheet fails every purchase.

When setting up web checkout, or when a web purchase never opens the sheet, ask whether the Superwall Stripe app is installed. Fix: install it, then replace both the live and sandbox keys in **Integrations → Stripe** with the keys it gives. Docs: `curl -sL https://superwall.com/docs/web-checkout/web-checkout-configuring-stripe-keys-and-settings.md` (section "Superwall Stripe app required") and `curl -sL https://superwall.com/docs/framework/troubleshooting.md` (section "The payment sheet never opens on the live paywall").

**Tip**: Fetch `llms.txt` first to find the exact path, then fetch that page with `curl -sL`.

---

## Dashboard Links

URL patterns for linking users to Superwall dashboard pages. See [dashboard-links.md](dashboard-links.md).

---

## SDK Source (for debugging)

Clone SDK repos locally to trace internal behavior. See [sdk-source.md](sdk-source.md).

---

## Webhooks & Integrations

**Live integration catalog** (same source the Superwall dashboard pulls from):

```bash
curl -s https://webhooks.superwall.me/integrations
```

Always fetch live - do not cache.

For general webhook and event documentation, fetch from the docs:

- **Webhook setup**: `curl -sL https://superwall.com/docs/integrations/webhooks.md`
- **Event catalog**: Fetch `https://superwall.com/docs/llms.txt` and search for "events" or "analytics" to find the full event type reference
