# The defaults, as complete files

Use these two files as they are when a project has no brand, and as the
fallback for every role a brand source doesn't show. Each obeys every rule
in `SKILL.md`: one accent, the ladder by role, the 4px scale, six type
steps, one corner, every contrast minimum in both modes, dark mode by role.
When you adapt them, keep that true: change a value, re-measure its pairs,
and change `DESIGN.md` in the same edit.

## `design/tokens.css`

```css
:root {
  --color-bg: #ffffff;
  --color-surface: #f5f5f6;
  --color-fg: #111113;
  --color-fg-secondary: #4a4a52;
  --color-fg-tertiary: #6b6b74;
  --color-fg-muted: #9a9aa3;
  --color-border: #e4e4e7;
  --color-border-strong: #85858d;
  --color-accent: #2f5bea;
  --color-accent-ink: #ffffff;
  --color-success: #1f7a4a;
  --color-error: #c4321f;

  --font-sans: ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;

  --text-xs: 0.8125rem;
  --text-sm: 0.9375rem;
  --text-base: 1.0625rem;
  --text-lg: 1.25rem;
  --text-xl: 1.5rem;
  --text-2xl: 2rem;

  --leading-tight: 1.15;
  --leading-normal: 1.45;

  --weight-regular: 400;
  --weight-strong: 600;
  --weight-bold: 700;

  --tracking-tight: -0.02em;
  --tracking-normal: 0;

  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-5: 20px;
  --space-6: 24px;
  --space-8: 32px;
  --space-10: 40px;
  --space-12: 48px;

  --radius-md: 12px;
  --radius-full: 999px;

  --ease-out: cubic-bezier(0.23, 1, 0.32, 1);
  --duration-hover: 150ms;
  --duration-press: 80ms;

  color-scheme: light;
}

:root.dark {
  --color-bg: #0f1012;
  --color-surface: #1a1b1e;
  --color-fg: #f4f4f5;
  --color-fg-secondary: #bcbcc4;
  --color-fg-tertiary: #9a9aa3;
  --color-fg-muted: #6b6b74;
  --color-border: #2a2b2f;
  --color-border-strong: #75757d;
  --color-accent: #6b8cff;
  --color-accent-ink: #0f1012;
  --color-success: #4cc485;
  --color-error: #ff7a66;

  color-scheme: dark;
}
```

Every colour is a literal hex, not a `color-mix()`: contrast can be
measured from the file, and the framework's token lint can match a
hard-coded colour back to its token (it matches literal values only).

## Measured contrast

| Pair | Light | Dark | Minimum |
| --- | --- | --- | --- |
| `fg` on `bg` / `surface` | 18.86 / 17.31 | 17.32 / 15.67 | 4.5 |
| `fg-secondary` on `bg` / `surface` | 8.78 / 8.06 | 10.09 / 9.13 | 4.5 |
| `fg-tertiary` on `bg` / `surface` | 5.28 / 4.84 | 6.82 / 6.17 | 4.5 |
| `success` on `bg` / `surface` | 5.33 / 4.89 | 8.65 / 7.82 | 4.5 |
| `error` on `bg` / `surface` | 5.49 / 5.04 | 7.46 / 6.75 | 4.5 |
| `accent-ink` on `accent` | 5.52 | 6.18 | 4.5 |
| `accent` on `bg` / `surface` | 5.52 / 5.06 | 6.18 / 5.59 | 3 |
| `border-strong` on `bg` / `surface` | 3.66 / 3.36 | 4.17 / 3.77 | 3 |
| `fg-muted` on `bg` (disabled) | 2.79 | 3.61 | none |
| `border` on `bg` (decorative) | 1.27 | 1.35 | none |

Ratios are WCAG 2 relative luminance. Re-measure a pair whenever either
side changes; `accent` on `surface` is the pair that fails first when an
accent is lightened.

## `DESIGN.md`

```markdown
# Design system

Read this before building any screen. It and `design/tokens.css` change
together: a change to the brand changes both, in the same edit.

## Brand

Plain and confident. White in light, a near-black with a blue cast in dark,
one blue accent for what acts, everything else neutral. Flat surfaces, no
decorative gradients, no shadows. The screen reads like a well-set page,
not an ad.

## Colour

- `--color-bg` and `--color-surface`: the page and the one step above it,
  for a panel or an unselected card.
- Text ladder: `--color-fg` for headings, prices and the selected plan;
  `--color-fg-secondary` for body copy and feature lines;
  `--color-fg-tertiary` for captions, per-period prices, secondary actions,
  legal and placeholders; `--color-fg-muted` only for something disabled.
- `--color-border` is the decorative hairline; `--color-border-strong` is
  the edge that is the only sign of a control (an unselected plan card, an
  input).
- `--color-accent` (`#2f5bea` light, `#6b8cff` dark) with
  `--color-accent-ink` on top: the primary button, the selected plan's
  edge, the focus ring, a link in body copy. Nothing else is blue.
- `--color-success` and `--color-error` only for an outcome, as text or an
  icon, never as a fill beside the accent.

## Type

- The system sans (`--font-sans`) for everything.
- Six sizes, one job each: `--text-xs` (13px) legal, captions, per-period
  prices; `--text-sm` (15px) body; `--text-base` (17px) buttons, plan
  names, inputs; `--text-lg` (20px) the selected price, section titles;
  `--text-xl` (24px) a second-level heading; `--text-2xl` (32px) the one
  headline.
- Weights: 400 for text, 600 for buttons, plan names and prices, 700 for
  headings only. `--leading-tight` and `--tracking-tight` on headings.

## Spacing and corners

- Spacing is `--space-N` = N × 4px. One step inside a group, at least two
  more between groups. The parent's `gap` owns the space, never a child's
  margin. Side padding is `--space-5`.
- One corner, `--radius-md` (12px), on every button, card, input and
  panel; a nested corner is the parent's minus the padding between them.
  `--radius-full` only for circles and pills (the saving badge).
- Every touch target is at least 44px; the primary button is 52px tall and
  full width.

## Components

- `Button` (`components/Button.tsx`). For: every tappable action that is
  not a link. Variants: `primary` (accent fill, accent-ink label, once per
  page), `secondary` (transparent, `border-strong` edge, `fg` label).
  States: rest, pressed (scale 0.97, `--duration-press`), hover (pointer
  devices only), focused (2px `accent` ring outside, keyboard only),
  disabled (`fg-muted` label, no press). Size: one, 52px
  tall, full width, `--text-base` at 600, `--radius-md`. Never a loading
  state: the store sheet is the feedback.
- `PlanPicker` (`components/PlanPicker.tsx`). For: choosing one of two or
  three plans. A `radiogroup` of plan rows. Row states: unselected
  (`surface` fill, `border-strong` edge, name `fg-secondary`), selected
  (`bg` fill, 2px `accent` edge, name and price `fg`), pressed (scale
  0.98), focused (2px `accent` ring outside the row, keyboard only). A row shows the name at `--text-base`, the billed price at
  `--text-lg`, the per-period price at `--text-xs` in `fg-tertiary`, and
  an optional saving badge (`fg` text in a `border-strong` pill, never
  accent-filled). Size: one, at least 64px tall, `--space-4`
  padding, `--space-3` between rows. Unpriced: name only, no price line, no
  badge.
- `.link`: a quiet text action under the primary button (restore, terms),
  `--text-xs` in `fg-tertiary`, 44px tall.

## Voice

- Short, plain and specific: say what the user gets.
- Sentence case everywhere. No exclamation marks, no emoji.
- Prices, periods and trial lengths come from the product, never typed.
- The button says the action and its cost: "Start 7-day free trial",
  "Subscribe for $59.99/year".
- Failure copy says what happened and what to do, in one line.

## Rules

- Never hard-code a colour, font, size, space or corner a token covers; add
  a token instead.
- One accent, one primary action per page, one corner.
- Dark mode overrides colours only, by role, under `:root.dark`.
- Run the review checklist in the design-system skill before showing a
  screen.
- Don't: shadows, decorative gradients, a second saturated colour, text
  under 13px, a price typed into copy.
```

## Adapting the defaults to a hue

When the user names only a colour ("make it green"), keep every neutral
and change the accent alone:

1. Set `--color-accent` in light to the colour, then darken it in
   `oklch` lightness until `accent-ink` white on it is 4.5:1 and it is 3:1
   on `surface`.
2. Set dark `--color-accent` to the same hue and chroma, lightened until it
   is 3:1 on the dark `surface`, and its `accent-ink` to `--color-bg`'s
   dark value; check 4.5:1.
3. Tint the dark `--color-bg` and `--color-surface` toward the hue by a
   hair (chroma 0.005 to 0.01 in `oklch`), so dark reads as the brand's,
   not as generic grey.
4. Change the colour named in `DESIGN.md`'s Brand and Colour sections.
