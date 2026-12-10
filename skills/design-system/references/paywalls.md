# Paywall choices

A paywall asks for one decision: which plan, and whether to start. Every
design choice either makes that decision easier or gets in its way. These
are the defaults; a brand's own paywall that converts overrides them, and
`DESIGN.md` says so when it does.

## One primary action

- **One accent-filled button per page**, full width, 52px tall, pinned to
  the bottom of the screen so it never scrolls away. It is the heaviest
  thing on the screen: nothing else is filled with the accent, nothing else
  is that size and weight.
- **Its label is the action and its cost**: "Start 7-day free trial",
  "Subscribe for $59.99/year", "Continue". Never "Submit", never "Buy now!",
  never a label that hides what tapping costs.
- **The label follows the selected plan and the eligibility**: changing
  plan changes the label; an ineligible user never sees "free trial".
- **Secondary actions are quiet**: restore and terms are text actions
  under the button (`--text-xs`, `fg-tertiary`, 44px tall); close is a
  small icon at the top. None is a second button.
- **No loading state** on the button for a native purchase: the store's
  sheet is the feedback. A failed purchase is one line of copy above the
  button; the button stays enabled.

## The plan picker

- **Two or three plans.** More is a comparison table, and it halves
  decisions. When the product has more, show the two or three this
  audience buys.
- **One is pre-selected**, usually the longest period, which is often the
  best value. Say why in `DESIGN.md` if it's a different one.
- **A real radio group**: `role="radiogroup"` with `role="radio"` rows and
  `aria-checked`, or native radio inputs; the whole row is the target,
  at least 64px tall.
- **Selection is obvious at a glance**, by two signals, not colour alone:
  the selected row takes the accent edge (2px) and `fg` text; the others
  keep a `border-strong` edge and `fg-secondary` text.
- **Selecting gives feedback**: a selection haptic and a press scale, no
  layout shift. Row heights don't change with selection.
- **The unpriced state is designed**: before products arrive, a row shows
  its plan name and no price line; it doesn't show a dash, `$0` or
  "undefined".

## Price hierarchy

Within a plan row, three levels, never more:

| Level | What | Type | Colour |
| --- | --- | --- | --- |
| 1 | The billed price and period: "$59.99/year" | `--text-lg`, 600 | `fg` |
| 2 | The plan name: "Annual" | `--text-base`, 600 | `fg` selected, `fg-secondary` not |
| 3 | The per-period equivalent: "$4.99/month" | `--text-xs`, 400 | `fg-tertiary` |

- **The billed price is the largest number**, always. Showing "$4.99/mo"
  big and "$59.99 billed yearly" small misleads, and store reviews reject
  it.
- **A saving badge** ("Save 58%") is computed from the products' raw
  prices, rounded down, and shown only when both prices are present. It
  sits on the plan it describes as `fg` text in a `border-strong` pill,
  never filled with the accent (the accent marks what acts or is chosen,
  and an unselected plan is neither) and never a second colour.
- **Every price, period and trial comes from the product**, formatted by
  the store for the user's region. Never type a price into copy or into a
  translation; never compute a displayed price the store already gives
  (the per-month equivalent included).

## Trial copy

- **Say what happens and when**: "7 days free, then $59.99/year". The
  user reads the cost of not cancelling before they tap.
- **Fork every string on eligibility**: the headline, the plan row and the
  button. An eligible user sees the trial; an ineligible user sees the
  price, in copy written for them ("Subscribe to keep going"), not the
  trial copy with the trial removed.
- **Unknown is not eligible**: until eligibility is known, show the
  ineligible copy or the neutral one, never the trial.
- **Trial length comes from the product** (`trialPeriodText` "7-day",
  `trialPeriodDays`), and its absence has its own sentence: never "undefined
  days free".
- **A reminder promise** ("We'll remind you before your trial ends") only
  when the paywall actually schedules one.

## The legal line

Under the actions, `--text-xs` in `fg-tertiary`, one or two lines: what
renews, at what price and period, and that it can be cancelled any time in
the store's settings. Terms and privacy are links beside restore. It is
quiet, never hidden: never under 13px, never below the contrast minimum.

## Content limits

- One headline, at most two lines at the narrowest width.
- Three to five feature lines, each a benefit in the user's words, one line
  each. Seven is the ceiling, and it needs a reason.
- One proof element at most (a rating, a quote, a count), and only a true
  one.

## In the framework

In a Superwall framework project the product data comes from
`useProducts()` and eligibility from `useIntroductoryOffer()`. A plan
picker that keeps every rule above:

```tsx
import * as React from "react";
import { type ProductReference, useHaptics, useIntroductoryOffer, useProducts, useTranslation } from "superwall/hooks";

const PLANS = ["annual", "monthly"] as const satisfies readonly ProductReference[];

export function PlanPicker({ selected, onSelect }: { selected: ProductReference; onSelect: (plan: ProductReference) => void }) {
  const { getProduct } = useProducts();
  const { eligible } = useIntroductoryOffer();
  const { t } = useTranslation();
  const haptics = useHaptics();

  const annual = Number(getProduct("annual")?.variables.rawPrice);
  const monthly = Number(getProduct("monthly")?.variables.rawPrice);
  const saving = annual > 0 && monthly > 0 ? Math.floor((1 - annual / (monthly * 12)) * 100) : 0;

  return (
    <div className="plans" role="radiogroup" aria-label={t("plans.label")}>
      {PLANS.map((plan) => {
        const v = getProduct(plan)?.variables;
        const trial = eligible === true && v?.trialPeriodText ? v.trialPeriodText : undefined;
        return (
          <button
            key={plan}
            type="button"
            role="radio"
            aria-checked={selected === plan}
            className="plan"
            onClick={() => {
              haptics.selection();
              onSelect(plan);
            }}
          >
            <span className="plan-name">{t(`plans.${plan}`)}</span>
            {v?.price && v.period ? (
              <>
                <span className="plan-price">{t("plans.price", { price: v.price, period: v.period })}</span>
                {plan === "annual" && v.monthlyPrice ? (
                  <span className="plan-per">{t("plans.perMonth", { price: v.monthlyPrice })}</span>
                ) : null}
                {trial ? <span className="plan-per">{t("plans.trial", { trial })}</span> : null}
              </>
            ) : null}
            {plan === "annual" && saving > 0 ? <span className="plan-badge">{t("plans.save", { saving })}</span> : null}
          </button>
        );
      })}
    </div>
  );
}
```

```css
.plans {
  display: flex;
  flex-direction: column;
  gap: var(--space-3);
}

.plan {
  position: relative;
  display: grid;
  min-height: 64px;
  gap: var(--space-1);
  border: 1px solid var(--color-border-strong);
  border-radius: var(--radius-md);
  background: var(--color-surface);
  padding: var(--space-4);
  color: var(--color-fg-secondary);
  font: inherit;
  text-align: start;
  transition: transform 200ms var(--ease-out);
}

.plan:active {
  transform: scale(0.98);
  transition-duration: var(--duration-press);
}

.plan:focus-visible {
  outline: 2px solid var(--color-accent);
  outline-offset: 2px;
}

.plan[aria-checked="true"] {
  border-color: var(--color-accent);
  box-shadow: inset 0 0 0 1px var(--color-accent);
  background: var(--color-bg);
  color: var(--color-fg);
}

.plan-name {
  font-size: var(--text-base);
  font-weight: var(--weight-strong);
}

.plan-price {
  color: var(--color-fg);
  font-size: var(--text-lg);
  font-weight: var(--weight-strong);
}

.plan-per {
  color: var(--color-fg-tertiary);
  font-size: var(--text-xs);
}

.plan-badge {
  position: absolute;
  top: var(--space-4);
  inset-inline-end: var(--space-4);
  border: 1px solid var(--color-border-strong);
  border-radius: var(--radius-full);
  padding: 0 var(--space-2);
  color: var(--color-fg);
  font-size: var(--text-xs);
  font-weight: var(--weight-strong);
}
```

What it shows:

- The billed price is `--text-lg` in `fg`; the per-month equivalent is the
  store's own `monthlyPrice`, `--text-xs` in `fg-tertiary`.
- `rawPrice` is read through `Number()`, because it arrives as a string on
  a device, and the badge only renders when both prices are real.
- The trial line shows only when `eligible === true` and the product has a
  trial; the price line only when the product has arrived.
- The badge is `fg` text in a `border-strong` pill, so an unselected row
  carries no accent and the button stays the only accent fill on the page.
- Keyboard focus is a 2px accent ring outside the row (`:focus-visible`),
  so it never collides with the selected edge.
- The selected row's 2px accent edge is a 1px border plus a 1px inset ring,
  so selecting changes no row's size.
- Every string is a message (`t()`), every value a token.

The button under it takes its label from the selected plan in the same
way: `t("cta.trial", { trial })` when the selected product has a trial and
the user is eligible, `t("cta.subscribe", { price, period })` when it has a
price, and a bare `t("cta.continue")` before products arrive. The
`product-selection` and `trial-eligibility` examples
(`superwall create --example <name>`) are the full pattern.
