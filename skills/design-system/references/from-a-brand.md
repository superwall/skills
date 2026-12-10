# Deriving the design system from a brand

A brand source tells you values; it rarely tells you roles. The work is
to read the values off it exactly, then decide which role each one plays,
and to leave out what plays none. Follow the same order for every source,
so two agents given the same site write the same tokens.

## The fixed order

1. **Collect.** Get the source in a form you can measure: the site's
   computed styles, the Figma file's variables and styles, the screenshot
   at a known width, the App Store page's screenshots and icon. Note the
   source and the date at the top of `DESIGN.md`'s Brand section.
2. **Read off the extraction list** below, in its order, writing each value
   down with where you found it.
3. **Assign roles.** Map each value onto the tokens in `SKILL.md`. A value
   the source uses for one off thing (a campaign banner, a chart colour)
   gets no role and is left out.
4. **Reduce.** Collapse near-duplicates to one value: three greys within a
   few percent lightness are one ladder step; 14, 15 and 16px body sizes
   are one `--text-sm`; 10, 12 and 14px corners are one `--radius-md`.
   Pick the value the source uses most, not the average.
5. **Fill and fix.** Take the defaults for every role the source doesn't
   show (usually dark mode, the full ladder and the spacing scale), then
   check every contrast pair and fix the failures by moving lightness.
6. **Write `design/tokens.css` and `DESIGN.md` in one edit**, and say in the
   Brand section which values came from the source and which are defaults.

## The extraction list

Read these, in this order, from any source:

| # | Read | Becomes |
| --- | --- | --- |
| 1 | The page background behind most content | `--color-bg` |
| 2 | The colour of headings and body text | `--color-fg`, then the ladder |
| 3 | The colour of the primary button's fill | `--color-accent` |
| 4 | The colour of the text on that button | `--color-accent-ink` |
| 5 | Every other grey used for text, by where it appears (body, captions, legal) | `--color-fg-secondary`, `-tertiary` |
| 6 | Card and panel fills | `--color-surface` |
| 7 | Divider and input edge colours | `--color-border`, `--color-border-strong` |
| 8 | The font family of headings and of body, and where it is served from | `--font-sans` (a second family only when headings use one) |
| 9 | The headline size and weight, the body size, the caption size, the button label size | four of the six `--text-*` steps; derive the other two |
| 10 | Line height of the headline and of body | `--leading-tight`, `--leading-normal` |
| 11 | The corner of the primary button and of a card | `--radius-md` (one value; see below) |
| 12 | The gap between related items and between sections, the side padding | which `--space-*` steps the layout uses |
| 13 | Shadows, gradients, blur, borders on cards | a rule in `DESIGN.md` (flat or not), rarely a token |
| 14 | The tone of the headline and the button label | the Voice section |

When the source has two accents (a brand blue and a marketing orange),
the accent is the one on the button that buys or continues. The other is
left out. Write that down in `DESIGN.md` so the next agent doesn't add it
back.

When the source has two corners (8px buttons, 16px cards), pick the one
on the primary button for `--radius-md` and state the other in `DESIGN.md`
only if it is needed; one corner reads as one brand, two read as two
libraries.

## Per source

### A website

The most exact source: read computed styles, not screenshots.

- Open the page where the brand is most itself: the pricing page or the
  home page's hero, not a blog post or the docs.
- Read the CSS custom properties on `:root` first (`getComputedStyle(document.documentElement)`):
  many sites already have tokens, and their names reveal roles
  (`--primary`, `--muted-foreground`).
- Then read the computed `color`, `background-color`, `font-family`,
  `font-size`, `font-weight`, `line-height`, `border-radius` and `padding`
  of the elements in the extraction list: `body`, `h1`, the primary
  button, a card, a caption, the footer's legal line.
- Check the site in dark mode (`prefers-color-scheme: dark`) if it has one:
  those values are the dark roles, already chosen by the brand.
- Fonts: note the family and whether it is a web font. A licensed font
  can't be copied; use it only if the user confirms they own it for the
  app, otherwise use the closest free family and say so.

### A Figma file

- Read variables (the file's local variables or a published library)
  before styles, and styles before layers. Variables often come in modes
  (light, dark): those are the two `:root` blocks.
- Variable names are often roles already (`text/secondary`,
  `surface/raised`); map them onto the token names here, don't copy
  Figma's names.
- Read text styles for the type scale; if there are more than six sizes,
  keep the six the paywall or the app's key screens use.
- Read the components page for the button and the card: their corner,
  padding, height and states feed the Components section's contracts.
- Measure gaps with auto-layout spacing values, not by eye.

### A screenshot

The least exact source; measure everything.

- Know the width it was taken at. An iPhone screenshot at 1179px is 393pt
  at 3×: divide every measurement by the scale.
- Sample colours from flat areas, away from edges and anti-aliasing; JPEG
  screenshots shift colours, so sample several pixels and take the most
  common.
- Measure the headline's cap height and the body's x-height to estimate
  sizes, then round to the scale.
- The font can rarely be identified from a screenshot with certainty: name
  the closest match and say so in `DESIGN.md`.
- A screenshot shows one mode. Derive the other from the defaults.

### An App Store page

The app's brand as it presents itself to buyers.

- The icon's dominant saturated colour is the accent candidate; check it
  against the screenshots' buttons, which win if they differ.
- The screenshots show the app's real screens: read the background, text
  and button colours off them as for a screenshot. Skip the marketing
  frames (device mockups, captions over gradients); they are ads, not the
  app.
- The app's name, subtitle and promotional text are the Voice source: their
  case, length and tone.
- When the page is reachable as a URL, read its screenshots at full
  resolution, not the thumbnails.

## What not to carry over

- A colour used only once on the source.
- Decorative gradients, glows and illustrations' palettes: they belong to
  assets, not tokens.
- More than six type sizes, or sizes under 13px.
- Text that fails contrast on the source: brands ship low-contrast greys;
  the design system fixes them and says so.
- Shadows on everything, when the brand's app screens are flat: follow the
  app's screens over its marketing site.
