# The layout system — exactly how a paywall is laid out

Read this before positioning anything, and again when something sits
under a status bar, scrolls when it shouldn't, or jumps during a page
transition. Everything here is what the framework actually renders, so
it is what to check against, not a convention.

## The DOM the framework renders

```
html  .dark|.light  data-sw-platform  data-sw-idiom  data-sw-cutout  data-sw-presentation
│     style="--sw-inset-top: …"        ← only the edges `insets` in config sets
│     style="background-color: …"      ← `background` in config, per scheme. THE ONLY
│                                         thing behind a rubber-banding scroll; white
│                                         without it, whatever --sw-background says
└ body
  └ #root
    └ [data-sw-root]                   ← THE INSET BOX. flex column, min-height: 100dvh,
      │                                   padding: --sw-inset-top/right/bottom/left,
      │                                   background: --sw-background
      └ [data-sw-content]              ← position: relative; flex column; flex: 1 1 auto.
        │                                 The containing block for absolute chrome.
        └ <Layout>                     ← your app/layout.tsx, if any. A flex child.
          └ [data-sw-routes]           ← the page stack: position: relative; overflow: hidden;
            │                             flex: 1 1 auto; min-height: --sw-routes-height (auto);
            │                             margin: the NEGATIVE --sw-page-inset-* — it reaches
            │                             back out under the insets, to the screen edges
            └ [data-sw-route]          ← ONE PER PAGE. position: absolute; inset: 0;
              │                           padding: --sw-page-inset-* (= the insets);
              │                           overflow: auto. THE SCROLL CONTAINER — edge to
              │                           edge, with the inset as its scroll padding
              └ <Page />               ← your app/<name>.tsx
```

Six consequences, each the answer to a common bug:

1. **The viewport is never yours.** `[data-sw-root]` is the one element
   sized to the viewport. Anything of yours with `min-height: 100dvh`
   (or `100vh`, `100svh`) is taller than the space inside the insets and
   makes the whole paywall scroll by the inset amount. A layout's shell
   is `flex: 1 1 auto`; a page fills its route with `min-height: 100%`
   (the route is absolutely positioned, so its height is definite).
2. **Pages scroll, the document does not.** The scroll container is
   `[data-sw-route]`, not `window`/`body`. `window.scrollTo` and
   `document.documentElement.scrollTop` do nothing; scroll the route
   (`el.closest("[data-sw-route]")`) or use `scrollIntoView`. Each page
   keeps its own scroll position when covered. `scrollEnabled: false` in
   config is applied by the platform stylesheet; do not fake it with
   `overflow: hidden` on `html`/`body`. On Android it also blocks scroll
   areas inside the page, so a paywall on iOS and Android sets
   `scrollEnabled: { ios: false, android: true }`.
3. **Insets are applied once, and pages scroll under them.** The root is
   padded by the insets and the page stack reaches back out under them,
   so each page's scroll container runs edge to edge and carries the
   inset as its own padding — the way a native scroll view runs under
   the bars with a content inset. Content scrolls beneath the status bar
   and the home indicator and rests clear of them; nothing you render
   sits under a bar at rest unless you put it there. The moment you add
   `env()` or `--sw-inset-*` to a page or a layout, that edge is padded
   twice. The insets are padding, never a black bar: `--sw-background`
   still paints every edge of the screen, under the status bar and around
   the camera, and only content is inset.
4. **Sticky honours the scroll container's padding.** `position: sticky;
   bottom: 0` in a page sticks at the inset, above the home indicator,
   while the content scrolls under it to the screen edge. `top: 0` sticks
   below the status bar. No inset arithmetic on the sticky element.
5. **`[data-sw-content]` is what absolute chrome positions against.**
   Absolute positioning resolves against the nearest positioned ancestor's
   *padding* edge; the framework makes that ancestor the box that starts
   *after* the insets, so `position: absolute; top: 4px` in a layout is
   4px below the bar with no positioned ancestor of your own.
6. **A page is its own positioning world during a transition.** The
   router animates `[data-sw-route]` with `transform` and `filter`, and a
   transformed element becomes the containing block for *fixed*
   descendants too. Fixed chrome inside a page therefore rides along with
   the page while it moves and snaps to the viewport when the animation
   ends. That is why fixed positioning has no place inside a page.

## Positioning: what each value resolves against

| You write | It resolves against | Use it for | Never for |
| --- | --- | --- | --- |
| `position: absolute` in `layout.tsx` | `[data-sw-content]` — the inset area | close/back buttons, step counters, a pinned footer shared by every page | — |
| `position: absolute` in a page | the page's own positioned wrapper, or the route's padding box (which **scrolls with the content**) | overlays on a card, badges | pinning anything to the screen |
| `position: sticky` in a page | the route's scrollport minus the route's padding — the inset area, while the content scrolls under the bars | a pinned CTA that content scrolls under, a header that content scrolls under | — |
| `position: fixed` anywhere | the viewport, **ignoring the insets** (and the moving page, during a transition) | nothing in a paywall. Chrome portaled to `body` (the checkout sheet does this) is the only case | close buttons, footers, anything inside a page |
| a flex child of the layout below `[data-sw-routes]` | the layout's column | a footer that pages must not overlap (legal links, "Built with"), with `--sw-page-inset-bottom: 0px` on `:root` so the pages stop at it | — |

Two things follow from the fixed row. First, if something is under the
status bar or the home indicator, it is either `position: fixed`, on an
edge `insets` turned off, or pulled there with a negative margin: those
are the only three ways. Second, when a design *does* bleed under the
bar (`insets: { top: "none" }`), the chrome over the bleed stays
`position: absolute` in the layout and reads the safe area itself:
`top: calc(var(--sw-safe-area-inset-top) + 8px)`. Not `env()`, which is
0 in previews and on Android. Not `--sw-inset-top`, which is the padding
you just turned off.

## Insets — the three settings and their precedence

| Layer | Set by | What it is |
| --- | --- | --- |
| `--sw-inset-*` | `insets` in `config.ts` (written inline on `<html>`), else your `:root` CSS, else the framework default | **The padding on the root.** Default: the safe area. |
| `--sw-page-inset-*` | the framework (= `--sw-inset-*`); override on `:root` per edge | **How far each page's scroll container reaches back under the insets, and its scroll padding.** Set an edge to `0px` when the layout puts something of its own between the pages and that edge (a footer below them): the pages then stop at it. |
| `--sw-bleed` / `--sw-page-bleed` | the framework | The four negative insets in `inset:` order. An overlay that must cover the bars writes `position: absolute; inset: var(--sw-bleed)` in a layout, or `var(--sw-page-bleed)` inside a page's positioned wrapper. |
| `--sw-safe-area-inset-*` | the framework; override on `:root` only to correct it | **The safe area**: the host's `env(safe-area-inset-*)` wherever it reports one, else the floor. What chrome over a bleed reads. |
| `--sw-safe-area-floor-*` | the framework from `data-sw-*`; override on `:root` to teach it a device | The fallback for the host's platform, screen, presentation and orientation, used only where `env()` reads 0 (the studio, Android WebView). Never raises or lowers a real `env()`. On an iPhone, landscape means `(orientation: landscape) and (min-width: 500px)`, so a short drawer or modal that is wider than tall keeps its portrait floors. |

Precedence per edge, highest first: config (inline style) → your
unlayered `:root` rule → the framework's own `:root` defaults (declared before
your stylesheet, so yours win by order; the floors use `:root:where(…)`). An edge
config leaves at `"safe-area"` is untouched inline, so CSS can still set
it; an edge config sets cannot be changed from CSS without `!important`.
Pick one per edge.

```ts
insets: "safe-area"                          // default
insets: "none"                               // flush everywhere — the paywall draws the whole screen
insets: 24                                   // 24px everywhere (a web-only paywall with a fixed gutter)
insets: { top: "none" }                      // a hero under the status bar; other edges stay safe
insets: { left: "1.25rem", right: "1.25rem" } // any CSS length, per edge
```

```css
:root[data-sw-platform="android"] { --sw-inset-top: 32px; }   /* one platform's padding (edge not set in config) */
:root { --sw-safe-area-inset-top: 62px; }                      /* correct the safe area itself, on device too */
:root { --sw-safe-area-floor-top: 62px; }                      /* only where env() reads 0: previews, Android */
:root { --sw-page-inset-bottom: 0px; }                         /* the layout owns the bottom: pages stop above its footer */
```

### When to turn an edge off — and when not to

The default is right for almost every screen: content scrolls under the
bars and rests clear of them, chrome sits inside them, a sticky CTA sits
above the home indicator. Turn an edge off (`"none"`) only when something
must **rest** under the bar, not merely scroll under it:

- A hero image or video whose top edge is the screen edge
  (`insets: { top: "none" }`), with a scrim so the clock stays legible
  and the close button reading `--sw-safe-area-inset-top`.
- Full-screen art or an onboarding animation that fills the display
  (`insets: "none"`).
- A bottom CTA block with its own edge-to-edge background that should
  reach the screen edge (`insets: { bottom: "none" }`, and the block pads
  itself with `calc(var(--sw-safe-area-inset-bottom) + 12px)`).

Never turn an edge off to fix scrolling, a cut-off footer, or a white
band under the content — those were symptoms of insets that shrank the
scroll area, and the pages now reach under the insets on their own.
`modal`, `drawer` and `popup` presentations and web funnels already have
the edges the platform gives them; do not touch them. Prefer `insets` in
config to a `:root` override for the same edge, so the setting is visible
next to the products and presentation.

### The floors

The safe area is the host's `env()` wherever it reports one — an iPhone
reports the exact value for the phone in hand — and the floor wherever it
reports nothing: the studio, Android WebView (no `env()` for system
bars), and the odd webview. The floor is a fallback, not a minimum: where
`env()` reports an inset, that value is used as is, whether it is above
or below the floor (an iPhone 17e, a notch phone, reports 47px at the top
against the 44px notch floor and gets 47px). To correct a real device's
inset, set `--sw-safe-area-inset-*` on `:root`; a `--sw-safe-area-floor-*`
override only changes previews and Android. The floors per class, keyed
on the attributes the framework stamps on `<html>`:

| Host (`data-sw-platform` · `data-sw-cutout`/`idiom` · `data-sw-presentation`) | top | bottom | sides |
| --- | --- | --- | --- |
| ios · island · fullscreen | 59 | 34 | 0 |
| ios · notch (iPhone X–14 non-Pro, 16e, 17e) · fullscreen | 44 | 34 | 0 |
| ios · none (home button) · fullscreen | 20 | 0 | 0 |
| ios · phone, cutout unknown · fullscreen | 59 | 34 | 0 |
| ios · island/notch · landscape (`(orientation: landscape) and (min-width: 500px)`; a 45% drawer on iPhone 17, 402×393, stays portrait and needs no `insets: { left: "none", right: "none" }`) | 0 | 21 | 59/44 both sides |
| ios · strip (iPhone Duo) · any | 0 | 0 | 0 — `env()` only, see below |
| ios · tablet · fullscreen | 24 | 20 | 0 |
| ios · phone · modal or drawer | 0 (sheet starts below the bar) | 34 (island/notch), 0 (home button) | 0 |
| ios · tablet · modal or drawer | 0 | 0 (the sheet floats) | 0 |
| android · fullscreen | 24 (drawn under the status bar) | 0 (the SDK margins the webview above the nav bar) | 0 |
| android · modal or drawer | 0 (sheet starts below the bar) | 0 (SDK pads it) | 0 |
| any · popup | 0 | 0 | 0 (the SDK insets it) |
| web, including a page an app teleported to (`host` `"web-teleport"`) | 0 | 0 | 0 (the browser owns its chrome) |

A **simulator** reports its host architecture (`arm64`) as `deviceModel`,
not an `iPhone17,1`. SDKs that know it also report the simulated phone as
`device.simulatorModel`, and the framework reads that first everywhere it
needs the model (`data-sw-cutout`, `data-sw-idiom`, `useDevice().cutout`,
the checkout sheet), so the simulator lands on the phone's own row. An
older SDK sends no `simulatorModel`: the cutout can't be derived and the
"cutout unknown" row assumes a modern phone. That is why a paywall can look
right in the studio, which sets the attributes from the preset, and sit
under the island in the simulator — if you see that, check
`document.documentElement.dataset.swCutout` first. Branching on the model
yourself: `device.simulatorModel || device.deviceModel`.

**iPhone Duo** (`iPhone19,4`) is `data-sw-cutout="strip"`, and
`useDevice().cutout` is `"strip"`. Its camera strip sits on the right when
the phone is closed or in landscape and on top when it is open in portrait,
and a host app built with an older iOS SDK runs beside the strip rather
than under it, so no floor is right: only `env()` knows the inset. Nothing
changes for you: lay out with `--sw-safe-area-inset-*` and the defaults,
and the paywall follows the strip. Use `cutout` only for a design choice
the insets can't make.

**Insets the host reports.** A host can send the safe area itself as
`device.safeAreaInsets` (`{ top, right, bottom, left }`); the framework
writes those as the `--sw-safe-area-floor-*`, so they stand in where
`env()` reads 0; where `env()` reports an inset, it wins over them. The
studio's iPhone Duo (Closed) and (Open) presets do
this with the insets measured in Apple's Duo simulator. Not on a page an
app teleported to: it runs in the shopper's browser, below the browser's
own bar, so the framework describes the browser there rather than the
app's phone. `<html>` gets `data-sw-platform="web"`, no `data-sw-idiom` or
`data-sw-cutout`, and `device.safeAreaInsets` is not written as floors, so
only the browser's `env()` applies, as on the pre-rendered first paint.

**Branch logic on `useDevice()`, not on `data-sw-platform`.** On a
teleported page `useDevice().hostPlatform` still reports the app's platform
(`"ios"`) and `useDevice().host` is `"web-teleport"`; only the attributes the
CSS reads say `web`. Key styles on `data-sw-platform`; key behaviour (copy,
which store, whether to show a step) on `hostPlatform` and `host`.

**`useUser()` fills in after load on a teleported page.** It gets the
app's email and every top-level string, number or boolean user attribute
set when the teleport started, shortly after the page loads and never in
its first frame, so the pre-rendered first paint has none of them. They
fill only keys the page left empty (missing, `null` or `""`), and nothing
private is in the link. Attributes other than the email arrive only when
the page opens from its signed link, the normal path. Read them
reactively, and don't branch the first render's layout on them.

**No padding in the browser at all.** Zero the insets for every web host,
a teleported page included, and leave the in-app safe area as it is:

```css
:root[data-sw-platform="web"] {
  --sw-inset-top: 0px;
  --sw-inset-right: 0px;
  --sw-inset-bottom: 0px;
  --sw-inset-left: 0px;
}
```

It applies once the page takes over: the pre-rendered first paint has no
`data-sw-platform` yet and keeps the browser's own `env()` (0 at the top in
Safari), so a page with a bottom `env()` can still move by that much. An
edge `insets` sets in `config.ts` is written inline and wins over this rule.

**In the studio, a teleport shows the browser page.** Walk to the
teleported route in `superwall dev` (tap the button that runs
`router.push(route, { teleport: true })`) and the preview becomes the page
the shopper lands on: `data-sw-platform="web"`, no idiom or cutout, no
in-app floors, and on a portrait iPhone a viewport that ends above Safari's
toolbar. Check the `:root[data-sw-platform="web"]` rules, sticky footers
and safe-area padding there; the toolbar is browser chrome, never padding
the page adds. A landscape iPhone keeps the app's insets with the bar
drawn over the page, and going back to the app restores the in-app frame.

`push` and `noAnimation` are fullscreen. The attributes come from the
device the host reports and are absent, never guessed, until the host's
first message; the studio sets them per preset, so switching devices
there moves the insets. The value on an actual iPhone is `env()`, so a
16 Pro shows 62 on device and 59 in the studio — that 3px is why chrome
sits at inset *plus* spacing.

### iPhone Duo in practice

Measured insets, by posture:

| State | Viewport | Safe area T / R / B / L |
| --- | --- | --- |
| Closed (outer screen), portrait or landscape | 466×678 / 678×466 | 0 / 84 / 34 / 0 |
| Open (inner screen), landscape | 951×669 | 0 / 84 / 34 / 0 |
| Open (inner screen), portrait | 669×951 | 82 / 0 / 34 / 0 |

Folding the phone doesn't change the safe area.

What this means for a paywall:

- **The close button.** Most paywalls put it top-right, which is exactly
  where the strip is when the phone is closed. Inside the inset root it is
  already clear. Over a bleed, inset it from **both** edges:
  `top: calc(var(--sw-safe-area-inset-top) + 8px); inset-inline-end: calc(var(--sw-safe-area-inset-right) + 16px)`,
  with the left inset under `[dir="rtl"]` (see the recipe below).
  Never `inset-inline-end: 16px` alone over a bleed.
- **Never assume left equals right.** The insets are asymmetric. Write each
  edge with its own variable, never `padding: 0 var(--sw-safe-area-inset-right)`.
- **Position is logical, the safe area is physical.** The provider sets
  `dir` on `<html>` from the locale, so place content with logical
  properties (`inset-inline-end`, `padding-inline-start`) and it mirrors
  in Arabic, Hebrew, Persian and Urdu. The safe area belongs to the
  screen, not the reading direction: `--sw-safe-area-inset-left/right`,
  `--sw-inset-left/right` and `insets: { left, right }` keep their
  physical names, and the strip stays on the right in every locale. So
  physical left and right are right in exactly one place: choosing which
  safe-area variable a piece of chrome adds. Chrome at the inline end
  adds the right inset in a left-to-right locale and the left inset in a
  right-to-left one.
- **The fold.** In book posture (open, portrait, folded) a 40px hinge band
  runs across the inner screen at y 456–496; in tabletop (open, landscape,
  folded) it runs down it at x 456–496. Web pages cannot detect whether the
  phone is folded, so keep the primary CTA and the close button out of that
  band on the inner screen (`min-width: 600px` on an iPhone).
- Detect it with `useDevice().cutout === "strip"` only for a design choice
  the insets cannot make; layout itself needs nothing.

## Recipes

**Close button** (`layout.tsx`):

```css
.close { position: absolute; top: 4px; inset-inline-end: 16px; }
```

The root is already inset, so this clears the island, the notch and the
iPhone Duo's camera strip without any variable, and it moves to the left
in a right-to-left locale with no extra rule.

**Pinned CTA that content scrolls under** (last child of the page):

```css
.page   { display: flex; flex-direction: column; min-height: 100%; padding: 16px 20px 0; }
.footer { position: sticky; bottom: 0; margin-top: auto; padding: 24px 0 12px;
          background: linear-gradient(to bottom, transparent, var(--bg) 32px); }
```

`bottom: 0` sticks at the inset, above the home indicator, because the
scroll container's padding is the inset; the content behind it scrolls
on to the screen edge. `pointer-events: none` on the gradient region
only if the fade is a separate element; a sticky footer that is the
button itself needs no pointer tricks. On Android the bottom inset is 0,
so the 12px is what lifts it off the edge. Never `bottom: calc(-1 *
var(--sw-inset-bottom))` or a negative margin to "reach" the edge — the
route already does.

**A footer every page must stay above** (legal links, "Built with"): a
plain flex child of the layout after `{children}`, and
`:root { --sw-page-inset-bottom: 0px; }` so the pages stop at it instead
of reaching under it. The footer then sits above the home indicator on
the root's own padding; nothing overlaps; nothing to position.

**A scrim or sheet inside the paywall that must cover the bars** (an
exit offer, a confirmation): absolute in the layout with
`inset: var(--sw-bleed)`; inside a page's positioned wrapper,
`inset: var(--sw-page-bleed)`. The variables are the four negative
insets, so there is nothing to calculate.

**Full-bleed hero under the status bar**:

```ts
insets: { top: "none" }
```

```css
.close { position: absolute; top: calc(var(--sw-safe-area-inset-top) + 8px);
         inset-inline-end: calc(var(--sw-safe-area-inset-right) + 16px); }
[dir="rtl"] .close { inset-inline-end: calc(var(--sw-safe-area-inset-left) + 16px); }
.hero::after { /* scrim so the bar's clock stays legible in both schemes */ }
```

The close button sits at the inline end, which is the right edge in a
left-to-right locale and the left edge in a right-to-left one; each rule
adds the safe-area inset of the edge it actually lands on.

**Bottom sheet or drawer** (`presentation.style: "modal" | "drawer"`):
top inset is 0 because the sheet already starts below the bar; leave
16–20px above the first element for the grabber. A drawer's viewport is
the drawer's height, not the screen.

**Web funnel**: every inset is 0 and the browser draws its own bars;
the root's `100dvh` already tracks Safari's collapsing toolbar. Design
the page to scroll; don't chase the toolbar.

**Turning it off for one platform** without touching the others:
leave that edge out of config and set it in CSS with the platform
attribute, as above.

## Debugging, in order

Run these in the studio's devtools (or on device via Safari/Chrome
remote inspector) before changing any CSS:

1. `document.documentElement.dataset` → are `swPlatform`, `swIdiom`,
   `swCutout`, `swPresentation` what you expect? Missing platform means
   the host hasn't replied yet (or the device variables have no
   `platform`); a wrong presentation means `config.ts` and what you are
   testing disagree.
2. `getComputedStyle(document.querySelector("[data-sw-root]")).padding`
   → the insets actually applied. Compare to the floor table. The same
   values are the padding of `[data-sw-route]`, whose rect should be
   the full viewport: if it stops short of an edge, something set
   `--sw-page-inset-*` for that edge, or a layout element sits there.
3. `document.documentElement.style.cssText` → what `insets` in config
   wrote inline. If an edge is there, CSS cannot move it.
4. **Under the bar?** It is `position: fixed`, on an edge you turned
   off, or negatively margined. Search the stylesheet for `fixed`,
   `env(`, and `margin-top: -`.
5. **Double gap at the top?** Something adds the inset again: `env(`,
   `--sw-inset-`, or a page padding that was tuned for a preview without
   insets. The root already did it.
6. **The whole paywall scrolls a little, or the footer is cut off?** An
   element of yours is `100dvh`/`100vh` tall, or a sticky footer was
   given a negative `bottom` to reach the edge (it now sticks under the
   home indicator — use `bottom: 0`), or the layout isn't a flex
   column so the routes collapsed (`[data-sw-routes]` height 0 → set
   `--sw-routes-height`, or make the shell `display: flex; flex: 1 1 auto;
   flex-direction: column`).
7. **Chrome jumps during a transition?** It is fixed and inside a page.
   Move it to `layout.tsx` (absolute) or make it sticky in the page.
8. **Right on iPhone, wrong on Android?** Android has no bottom inset
   (the SDK keeps the webview above the nav bar) and its top floor is
   24px; a design tuned to 34px of bottom air needs its own padding, and
   a cutout phone can have a taller bar than 24 — that is what the
   spacing above the first element absorbs.
9. **Right in the studio, wrong on device (or vice versa)?** On an
   iPhone the value is the real `env()`, in the studio it is the floor;
   they differ by a few px either way (a notch phone reports 47px on
   device, its floor is 44px), and the floor never overrides a real
   `env()`. On Android the floor is
   the value on device too, and it is the platform's standard 24px bar:
   a cutout phone whose bar is taller shows chrome closer to the bar than
   the studio did, which is what the spacing above the first element is
   for. The studio's Android presets draw the bar at 24px and reserve the
   navigation bar below the paywall like the SDK does, so what you see
   is what the floors assume. If the two differ by a lot, the attributes
   in step 1 differ between the two.
