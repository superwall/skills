# The project's design system: where it lives

Every `superwall/` project carries one design system that all of its
surfaces share: the brand in words, its values as CSS custom properties,
the element defaults built from them, and the shared components. A surface
that uses them changes with the brand; a surface that types its own colours
and sizes stays behind when the brand moves.

This file is the mechanics: where the files go, what the build does with
them and how a change ships. How to make a good design system (deriving it
from a brand, the defaults when there is none, writing components as
contracts, the paywall choices and the review checklist) is the
**`design-system`** skill.

```
superwall/
├── DESIGN.md                    the brand in words — read it before building any surface
├── design/
│   ├── tokens.css               the values, as custom properties in :root / :root.dark
│   └── base.css                 element defaults and shared classes, built only from tokens
├── components/
│   └── Button.tsx               shared components, imported as @/components/<Name>
└── paywalls/<id>/app/theme.css  imports both, then holds only this surface's layout
```

`superwall create` writes `DESIGN.md`, `design/tokens.css`,
`design/base.css` and `components/Button.tsx` with every surface it
scaffolds, and only when they are absent: an older project gains them the
next time a surface is added, and a user's own files are never replaced.
Funnels (`funnels/<id>/`) share the same files the same way.

## The files

**`DESIGN.md`** is the brand in words under fixed headings: Brand, Colour,
Type, Spacing and corners, Components, Voice, Rules. Read it before building
any surface. It and `design/tokens.css` stay in sync: a change to the brand
changes both, in the same edit.

**`design/tokens.css`** holds the values as custom properties in `:root`,
with dark mode under `:root.dark` (the SDK stamps `dark` on `<html>`). Dark
overrides colours only. A font `@import url(...)` line goes at the top of
this file. Use these prefixes: the token lint matches a size, weight,
spacing or corner only against tokens of its own prefix, so a value under
another name is never suggested.

| Prefix | For |
| --- | --- |
| `--color-*` | every colour: `--color-bg`, `--color-fg`, the text ladder (`--color-fg-secondary`, `-tertiary`, `-muted`), `--color-border`, `--color-accent` and `--color-accent-ink` |
| `--font-*` | families: `--font-sans`, `--font-mono` |
| `--text-*` | font sizes: `--text-xs` … `--text-2xl` |
| `--leading-*`, `--weight-*`, `--tracking-*` | line height, weight, letter spacing |
| `--space-*` | spacing steps, `--space-1` … `--space-8` (4px base) |
| `--radius-*` | corners: `--radius-md`, `--radius-full` |

Motion values (`--ease-*`, `--duration-*`) live in the same file; the lint
doesn't read them.

**`design/base.css`** holds element defaults (`body`, headings, `p`, every
control's corner and tap behaviour) and the shared classes (the starter's
`.button`, `.button--primary`, `.link`, `.close`, `.notice`), written only
with tokens.

**`components/`** holds shared React components, imported as
`@/components/<Name>`. The starter ships `Button`:

```tsx
import { Button } from "@/components/Button";

<Button variant="primary" onClick={buy}>{t("paywall.cta", { price })}</Button>
```

`variant="primary"` is the accent fill, used once per page; the default is
the bordered secondary. A component used by one surface only stays in that
surface's own `components/` (the starter's `Wordmark` does).

**Each surface's `app/theme.css`** starts with the two imports and then
holds only that surface's own layout, written with the tokens:

```css
@import "@/design/tokens.css";
@import "@/design/base.css";

:root {
  --sw-background: var(--color-bg);
}

.page {
  display: flex;
  flex-direction: column;
  gap: var(--space-6);
  padding: var(--space-4) var(--space-5) 0;
}
```

The build's `@` alias resolves CSS imports as well as TypeScript ones.

## Where a change goes

- A value (a colour, a size, a space, a corner): `design/tokens.css`, and
  `DESIGN.md` when it changes what the brand says.
- How an element or a shared class looks: `design/base.css`.
- UI more than one surface uses: a component in `components/`, with its
  contract in `DESIGN.md`'s Components section.
- This surface's layout only: its `app/theme.css`.

Never hard-code a colour, font, size, space or corner a token covers. When
the value you need has no token, add the token and use it. The one place a
literal colour stays is `background` in `config.ts`: the host paints it and
it can't name a CSS variable, so keep it equal to the `--color-bg` values by
hand.

A token change reaches every surface on its next build, so check each one
in `superwall dev` after changing a token.

## The token lint

`superwall build` and `superwall push` (and so `publish`) warn when a
surface hard-codes a value `design/tokens.css` already holds, and name the
token to use:

```
paywalls/pro/app/theme.css:14 hard-codes #46d7d4, which the design system holds as var(--color-accent). Use the token so a design-system change reaches it.
```

What it reads:

- The `.css`, `.ts`, `.tsx`, `.js` and `.jsx` files of every surface and of
  the shared `components/`, CSS and style objects alike. Each surface's
  `config.ts` is skipped, and so are `node_modules`, `.superwall`, `dist`,
  `public` and `assets`.
- Colours (hex, `rgb()`, `hsl()`) in painted properties: `color`,
  `background`, `border`, `outline`, `fill`, `stroke`, `box-shadow`,
  `caret-color`, `accent-color`, `text-decoration`, `column-rule`.
- Values in `font-size` (against `--text-*`), `line-height` (`--leading-*`),
  `letter-spacing` (`--tracking-*`), `font-weight` (`--weight-*`),
  any `*-radius` (`--radius*`) and `padding`, `margin`, `gap`, `row-gap`,
  `column-gap` and their sides (`--space-*`). `rem` counts as 16px.
- Never zero, never the inside of `url(...)`. Only literal token values
  are matched: a token defined as `color-mix()` or `var()` flags nothing.
- A project without `design/tokens.css` isn't linted at all.

It is a warning, never a stop, so a project from before the design system
still ships. Treat every warning as a fix: replace the literal with the
token it names.

## Shipping a design-system change

A change to `DESIGN.md`, `design/` or `components/` reaches every surface
that imports it, but only once each is rebuilt and pushed. Ship it with:

```bash
superwall publish --existing --source -m "New accent colour"
```

- `--existing` rebuilds only the surfaces already on Superwall (the ones
  `superwall.lock` binds) and skips any it would otherwise create.
- `--source` pushes the project source to every app, also those whose
  surfaces built the same, so no app's source falls behind.

The source push takes only the shared files from you; every paywall and
funnel directory stays as the source repo has it, so a design push never
overwrites a teammate's paywall. `superwall push --existing --source` does
the same without promoting. See [cli.md](cli.md) for both flags.
