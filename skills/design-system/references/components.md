# Components as contracts

The Components section of `DESIGN.md` is not a list of what exists. It is
the contract each shared part keeps: what it is for, which variants exist,
which states it shows, which sizes it comes in, and which tokens each uses.
An agent building a screen reads the contract and picks from it; an agent
that needs something the contract doesn't list changes the contract first.
Without contracts, every screen restyles the button a little, and after
ten screens there are ten buttons.

## What a contract says

Write each shared part as one entry with these fields, in this order:

- **Name and file.** `Button` (`components/Button.tsx`), or a class
  (`.link` in `design/base.css`) when it needs no React.
- **For.** One sentence: the job it does and, when it matters, what it is
  not for. "Every tappable action that is not a link."
- **Variants.** Each named, with what changes and when to use it. Two or
  three at most; a fourth variant is usually a different component. Say
  any limit ("`primary` once per page").
- **States.** Every state it can be in, with what changes: rest, pressed,
  hover (pointer devices only), focused, selected, disabled, and the
  content states that matter (unpriced, empty, error). A state the
  contract doesn't list doesn't exist; there is no "loading" unless it is
  written.
- **Sizes.** Usually one. A second size needs a reason ("compact, in a
  plan row"). Give the height, padding, type step and corner by token.
- **Content.** What goes inside and its limits: the label's length, an
  icon's position, what wraps and what truncates.
- **Never.** The misuse you've seen: "never a second primary on a page",
  "never a loading spinner".

Every value is a token name, never a literal. A contract that needs a value
with no token adds the token to `design/tokens.css` in the same edit.

## A worked contract

These two are the ones in [defaults.md](defaults.md)'s `DESIGN.md`, here
with the reasoning beside them.

```markdown
- `Button` (`components/Button.tsx`). For: every tappable action that is
  not a link. Variants: `primary` (accent fill, accent-ink label, once per
  page), `secondary` (transparent, `border-strong` edge, `fg` label).
  States: rest, pressed (scale 0.97, `--duration-press`), hover (pointer
  devices only), focused (2px `accent` ring outside, keyboard only),
  disabled (`fg-muted` label, no press). Size: one, 52px
  tall, full width, `--text-base` at 600, `--radius-md`. Never a loading
  state: the store sheet is the feedback.
```

- Two variants, not five: a screen has one thing to do and a few
  alternatives. A "ghost", "outline" and "tertiary" button are the same
  quiet action three ways; the quiet action is `.link`.
- "Once per page" is in the contract because it is the rule agents break.
- The disabled state is written so nobody invents a grey fill for it.
- "Never a loading state" closes the most common addition: on a native
  purchase, the store's sheet is the feedback.

```markdown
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
```

- The unselected row's edge is `border-strong`, not `border`: it is the
  only sign the row is tappable, so it needs 3:1.
- Selection changes two things (the edge and the text colour), so it reads
  at a glance and doesn't rely on colour alone.
- The unpriced state is part of the contract because the products arrive
  after the first render.

## When a part becomes a shared component

A part starts inside the one screen that needs it. It moves to the shared
`components/` folder (and gets a contract) when **any** of these is true:

1. **A second screen needs it.** The second use, not the first: a part
   with one user has no contract to keep, and guessing its variants early
   produces the wrong ones.
2. **It carries a brand rule.** The primary button, the plan picker, the
   close button: parts whose look is a decision `DESIGN.md` states. These
   are shared from the first screen, because a second screen will need
   them and must not restyle them.
3. **It holds logic that must stay the same everywhere.** Price formatting
   with its unpriced state, a radio group's keyboard and screen-reader
   semantics.

It stays in the screen when it is layout (this screen's hero, this
screen's grid), when it is content (this screen's feature list), or when
its only "reuse" is a copy that would immediately diverge.

When you promote a part:

1. Move it to `components/<Name>.tsx` and its styles to the shared
   stylesheet (`design/base.css` in a framework project), written only
   with tokens.
2. Write its contract in `DESIGN.md`, listing only the variants and states
   the two uses actually need.
3. Replace both screens' copies with the shared one, and check each.

## Changing a contract

When a screen needs a variant or a state the contract doesn't list, don't
add it in the screen. Decide whether it is a real new variant (it will be
used again, it follows the brand) or a one-off that the design should
avoid. If it is real, add it to the contract and the component together,
then use it. If it is a one-off, change the screen's design instead.
