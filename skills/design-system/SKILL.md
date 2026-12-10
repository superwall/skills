---
name: design-system
description: "Make and review the design system behind a set of app screens — paywalls, onboardings, offers, web funnels: the DESIGN.md that says the brand in words and the design/tokens.css that holds its values. Derive both from a brand source (a website, a Figma file, a screenshot, an App Store page) with a fixed procedure, or start from opinionated defaults when there is no brand: one accent, a text ladder by role, a 4px spacing scale, a six-step type scale, one corner, contrast minimums, dark mode from the same roles. Write components as contracts (variants, states, sizes), decide when a part becomes a shared component, make the paywall choices (plan picker, price hierarchy, trial copy, one primary action), and run the review checklist before showing a screen. Use when setting up a new project's brand, restyling one, matching an app's look, or reviewing a screen against its design system. For where the files live in a Superwall framework project and how a change ships, read superwall-framework."
---

# Design system

A design system is a small set of decisions written down once so every
screen makes them the same way: which colour means "act", which grey a
caption is, how far apart two related things sit, how round a control is.
It lives in two files that always change together:

- **`DESIGN.md`**: the brand in words, under fixed headings: Brand, Colour,
  Type, Spacing and corners, Components, Voice, Rules. It says what each
  value is *for*.
- **`design/tokens.css`**: the values, as custom properties in `:root`, with
  dark mode under `:root.dark`. It says what each value *is*.

A screen that uses only tokens changes with the brand. A screen that types
its own `#2f5bea` or `14px` stays behind when the brand moves, and drifts
from its siblings the first time someone eyeballs a value.

In a Superwall framework project the files sit at `superwall/DESIGN.md`
and `superwall/design/`, every surface's `app/theme.css` imports them, and
`superwall build` warns on any literal a token already holds. The
**`superwall-framework`** skill's `references/design-system.md` has those
mechanics: the token prefixes, `design/base.css`, the token lint and
`superwall publish --existing --source`. This skill is how to make the
decisions well.

## The procedure

Every time, in this order:

1. **Find the source.** A brand source the user gave (a site, a Figma file,
   a screenshot, an App Store page), then the app itself, then nothing.
   Ask once for a source when there is none; if there still is none, use
   the defaults below and say so. A fresh project's `DESIGN.md` is the
   scaffold's starter (its Brand section opens "Superwall's application
   register", cream and teal): that is a placeholder, not the user's
   brand, and its teal fails the 3:1 edge minimum on cream. Replace it
   with this procedure before the first screen; never review against it.
2. **Extract, don't invent.** Read the values off the source with the
   fixed list in [references/from-a-brand.md](references/from-a-brand.md):
   background, foreground, the one accent, the greys the source uses for
   text, the font, the sizes, the gaps, the corner. Measure; never guess
   from memory of the brand.
3. **Map onto roles.** Every value gets a role from the tables below
   (`--color-fg-secondary`, `--text-lg`, `--space-4`), not a name for what
   it looks like (`--blue`, `--big`). A source value with no role is left
   out. A role the source doesn't show takes the default.
4. **Fill the gaps from the defaults.** Dark mode, the contrast fixes, the
   missing type steps, the spacing scale: the defaults below, adjusted to
   the source's hue.
5. **Check contrast.** Every pair in the minimums table, in both modes.
   Fix a failing pair by moving the grey or the accent's lightness, never
   by adding a second colour.
6. **Write both files in one edit.** `design/tokens.css` with every value,
   `DESIGN.md` saying what each is for, including the Components section
   as contracts ([references/components.md](references/components.md)).
7. **Build one screen from it**, then run the review checklist at the end
   of this file. A rule that fails is a fix to the screen or to the
   system, decided on purpose and written down in `DESIGN.md`.

## The defaults

Use these when there is no brand, and for every role a brand source
doesn't show. They are opinions, chosen because they are hard to get
wrong; a brand source overrides any of them. The complete files, light and
dark, are in [references/defaults.md](references/defaults.md).

**One accent.** One saturated colour, `--color-accent`, with
`--color-accent-ink` for text on it. It marks what acts and what is
chosen: the primary button, the selected plan's edge, the focus ring, a
link in body copy. Nothing decorative is accent-coloured. Everything else
is a neutral: a background, a foreground and greys between them. Success
and error colours exist only for outcomes and never sit beside the accent
as a second brand colour. Default: `#2f5bea` on white, `#6b8cff` on the
dark background, ink white in light and the dark background in dark.

**A text ladder by role.** Four steps of foreground, named for what they
carry, never for how grey they are:

| Token | Carries | Light | Dark |
| --- | --- | --- | --- |
| `--color-fg` | headings, prices, the selected plan | `#111113` | `#f4f4f5` |
| `--color-fg-secondary` | body copy, feature lines | `#4a4a52` | `#bcbcc4` |
| `--color-fg-tertiary` | captions, per-period prices, secondary actions, legal | `#6b6b74` | `#9a9aa3` |
| `--color-fg-muted` | disabled only | `#9a9aa3` | `#6b6b74` |

Placeholders are tertiary, not muted: a placeholder is read.

**Surfaces and edges.** `--color-bg` (`#ffffff` / `#0f1012`) and one
`--color-surface` step for a panel or an unselected card (`#f5f5f6` /
`#1a1b1e`). `--color-border` is the decorative hairline
(`#e4e4e7` / `#2a2b2f`); `--color-border-strong` (`#85858d` / `#75757d`) is
the edge that is the only sign of a control, such as an unselected plan
card or an input.

**A 4px spacing scale.** `--space-N` is N × 4px: `--space-1` (4),
`-2` (8), `-3` (12), `-4` (16), `-5` (20), `-6` (24), `-8` (32), `-10`
(40), `-12` (48). Related things sit closer than unrelated things: inside
a group one step, between groups at least two steps more. The gap belongs
to the parent (`gap`), never to a child's margin. The screen's side
padding is `--space-5`.

**A six-step type scale.** One family, `--font-sans` (the system stack
when there is no brand font), six sizes, each with one job:

| Token | Size | Job | Weight |
| --- | --- | --- | --- |
| `--text-xs` | 13px | legal, captions, per-period prices | 400 |
| `--text-sm` | 15px | body copy, feature lines | 400 |
| `--text-base` | 17px | buttons, plan names, inputs (16px minimum on inputs) | 600 |
| `--text-lg` | 20px | the selected plan's price, section titles | 600 |
| `--text-xl` | 24px | a second-level heading | 700 |
| `--text-2xl` | 32px | the one headline | 700 |

Two weights carry the hierarchy (`--weight-regular` 400, `--weight-strong`
600), and headings take `--weight-bold` 700. Line height is
`--leading-tight` (1.15) for headings and `--leading-normal` (1.45) for
everything else. Size and weight make the hierarchy; colour only refines it.

**One corner.** `--radius-md` (12px) on every button, card, input and
panel. `--radius-full` only for circles and pills that are meant to read
as pills. A nested element's corner is the parent's minus the padding
between them, so a card with 12px corners and 4px padding holds an 8px
inner corner; write that as `calc(var(--radius-md) - var(--space-1))`, not
as a new token.

**Contrast minimums.** Check every pair, in both modes:

| Pair | Minimum |
| --- | --- |
| Body, captions, prices, legal, outcome text (`fg`, `fg-secondary`, `fg-tertiary`, `success`, `error`) on `bg` and on `surface` | 4.5:1 |
| Text 24px and up, or 19px and up at 700 | 3:1 |
| `--color-accent-ink` on `--color-accent` (the button label) | 4.5:1 |
| `--color-accent` and `--color-border-strong` on `bg` and `surface` (an edge, a focus ring, an icon that acts) | 3:1 |
| `--color-fg-muted` (disabled), `--color-border` (decorative hairline) | none |

The default palette clears every row; [references/defaults.md](references/defaults.md)
has the measured ratios.

**Dark mode from the same roles.** Dark overrides colours only, and only
by role: the same token names with new values, never new tokens. The
background is a near-black with the accent's hue in it (never `#000`), the
foreground a near-white (never `#fff`), the ladder re-measured against the
dark background, and the accent lightened until it clears 3:1 against it.
Elevation in dark is a lighter surface, not a shadow.

## Paywalls

A paywall is the one screen whose design decides revenue. The defaults it
adds, in full in [references/paywalls.md](references/paywalls.md):

- **One primary action.** One accent-filled, full-width button per page,
  52px tall, pinned to the bottom, its label a verb with the price or the
  trial in it. Restore and terms are quiet text actions under it.
- **The plan picker** holds two or three plans, a real radio group, one
  pre-selected (usually the longest period). The selected plan carries the
  accent edge and the strongest text; the others are `fg-secondary` with a
  `border-strong` edge.
- **Price hierarchy:** the billed price is the largest number
  (`--text-lg`, `fg`), the per-period equivalent is smaller and quieter
  (`--text-xs`, `fg-tertiary`), and a saving badge is computed from raw
  prices and never shown when the data is missing.
- **Trial copy** says what happens and when: "7 days free, then $59.99 a
  year". It forks on eligibility, and both sides read as written.
- **Every price, period and trial comes from the product** (`useProducts()`
  in the framework), never typed into copy; the screen designs the state
  where it hasn't arrived.

## Components

`DESIGN.md`'s Components section writes each shared part as a contract:
what it is for, its variants, its states, its sizes and the tokens each
uses. A part moves to the shared `components/` folder the second time a
different screen needs it, not the first. How to write a contract, with a
worked `Button` and `PlanPicker`, is in
[references/components.md](references/components.md).

## The review checklist

Run it against `DESIGN.md` and `design/tokens.css` before showing any
screen, at the screen's narrowest width, in light and in dark. Every line
is pass or fail; a fail is fixed before the screen is shown.

1. **Tokens only.** No colour, font, size, space or corner is typed where a
   token covers it (in a framework project: no token-lint warning from
   `superwall build`). A value with no token became a token.
2. **One accent.** The accent appears only on what acts or what is chosen.
   No second saturated colour.
3. **One primary action** per page, and it is the heaviest thing on the
   screen.
4. **The ladder holds.** Headings and prices `fg`; body `fg-secondary`;
   captions, per-period prices and legal `fg-tertiary`; `fg-muted` only on
   something disabled.
5. **Contrast.** Every text and edge pair on screen meets its minimum, in
   both modes.
6. **Type.** Only the six steps. One headline. Nothing under 13px; inputs
   at 16px or more.
7. **Spacing.** Only the scale. Groups visibly separate; nothing inside a
   group is farther apart than the groups are.
8. **One corner.** Every control and card uses `--radius-md`; nested
   corners are the parent's minus the padding.
9. **Dark mode** is the same screen with the role values swapped: nothing
   invisible, nothing pure black or pure white, no shadow doing a
   surface's job.
10. **Components match their contracts.** Every shared part used is one
    of its listed variants, in one of its listed states and sizes; no
    one-off restyle.
11. **Paywall:** prices, periods and trials come from the product; the
    unpriced state reads as designed; trial copy forks on eligibility;
    the selected plan is obvious at a glance; a legal line names the
    renewal.
12. **Voice.** Copy follows `DESIGN.md`'s Voice section: its case, its
    tone, no exclamation marks it forbids.

When a fail is a rule that should change rather than a screen that should,
change `DESIGN.md` and `design/tokens.css` first, then the screen.

## References

| Task | Reference |
| --- | --- |
| Deriving `DESIGN.md` and `tokens.css` from a site, a Figma file, a screenshot or an App Store page: the fixed procedure and what to read off each | [references/from-a-brand.md](references/from-a-brand.md) |
| The defaults as complete files: a worked `DESIGN.md` and `design/tokens.css`, light and dark, with measured contrast | [references/defaults.md](references/defaults.md) |
| Writing the Components section as contracts, and when a part becomes a shared component | [references/components.md](references/components.md) |
| Paywall choices: plan picker, price hierarchy, trial copy, one primary action, the legal line | [references/paywalls.md](references/paywalls.md) |
| Where the files live in a Superwall framework project, the token prefixes, the token lint, shipping a change | `references/design-system.md` in the **`superwall-framework`** skill |
| Press feedback, motion, dark mode from the host, platform conventions | the **`mobile-design`** skill |
