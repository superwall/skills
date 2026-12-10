<p align="center">
  <a href="https://superwall.com/">
    <img src="https://user-images.githubusercontent.com/3296904/158817914-144c66d0-572d-43a4-9d47-d7d0b711c6d7.png" alt="Superwall" height="100" />
  </a>
</p>

# Superwall Agent Skills

Official agent skills for integrating Superwall SDKs, managing Superwall
resources, analyzing data, and building paywalls.

The [Superwall plugin](plugins/superwall/README.md) bundles these skills with
the authenticated Superwall MCP connector for Codex, Claude, and other Agent
Plugins clients. Run `npm run plugin:build` to generate the installable package
at `dist/superwall`. The standalone skill installation below remains available.
See [plugin testing](PLUGIN_TESTING.md) for the local checks and agent-by-agent
smoke tests.

## Install

We recommend using [skills.sh](https://skills.sh) CLI to install the skills.

Install all skills (works for all frontier agents):

```bash
npx skills add superwall/skills --agent claude-code universal --global --yes 
```

Install one skill:

```bash
npx skills add superwall/skills --skill superwall --agent claude-code universal --global --yes 
npx skills add superwall/skills --skill superwall-editor --agent claude-code universal --global --yes 
```

## Set up the CLI

The `superwall` skill uses the official CLI for authenticated resource and data
access. The user installs it and signs in once; agents use the installed CLI
without automatically installing or upgrading it:

```bash
npm install --global superwall
superwall login
superwall whoami --json
```

For CI, authenticate without a browser:

```bash
superwall login --api-key <key>
```

The session is stored under `~/.superwall`. Agents should pass `--json` to data
and mutation commands.

## Included skills

- `superwall`: Resources, App Store Connect, Apple Search Ads, ClickHouse analytics, docs, SDK
  integration, migration, and review workflows.
- `superwall-editor`: Live paywall, onboarding, and web-to-app editing through a
  paired browser session.
- `superwall-framework`: Authoring code-first paywalls, funnels, and web
  checkout flows as React mini-apps with the `superwall` npm package — the
  framework's full documentation. Public beta: `superwall login` and
  `superwall skills` install it from `main`. To install the skill by hand:
  ```bash
  npx skills add https://github.com/superwall/skills --skill superwall-framework --global --yes --agent claude-code universal --full-depth
  ```
- `teleport`: Set up an app-to-web flow or experiment with the framework's
  teleport — start in the iOS app, pay on the web with Apple Pay — with
  today's recommendations: `teleport.route` in config, the Apple Pay gate,
  fallbacks to the store, blocked prepaid cards, A/B tests by paywall. To
  install it by hand:
  ```bash
  npx skills add https://github.com/superwall/skills --skill teleport --global --yes --agent claude-code universal --full-depth
  ```
- `design-system`: Make and review the design system behind a set of
  screens — the `DESIGN.md` that says the brand in words and the
  `design/tokens.css` that holds its values. Derives both from a website,
  Figma file, screenshot or App Store page with a fixed procedure, or starts
  from opinionated defaults (one accent, a text ladder by role, 4px spacing,
  a six-step type scale, one corner, contrast minimums, dark mode); writes
  components as contracts; makes the paywall choices (plan picker, price
  hierarchy, trial copy, one primary action); and runs a review checklist
  before a screen is shown. The framework skill points at it for styling.
  To install it by hand:
  ```bash
  npx skills add https://github.com/superwall/skills --skill design-system --global --yes --agent claude-code universal --full-depth
  ```
- `mobile-design`: Make a web screen feel native inside a phone app — press
  feedback, hover gating, inputs and the keyboard, motion with real easing
  and durations, size-aware type, worst-case content, dark mode, iOS vs
  Android conventions, the responsive matrix, and the audit before it
  ships. Stands on its own for any WKWebView / WebView screen; the
  framework skill points at it for every surface. `next` only for now.
- `onboarding-questions`: Write the brains of an onboarding or web2app funnel
  from an App Store URL — every question, answer, order, branch, statement and
  transition, built on ARPU data from 411 apps — as a spec that ships as a
  Superwall surface. `next` only for now.
- `animate-onboarding`: Animate a tap-through onboarding or web funnel so the
  motion tells its story — hand-offs tied to the copy, the chosen answer
  flying into the progress bar, answer ↔ photo morphs — mapped onto the
  framework's router and its custom transitions, with the shipped engine as
  reference code. `next` only for now.
- `wwdc`: WWDC session lookup, comparison, citation, summarization, and
  transcript navigation using [wwdc.ai](https://wwdc.ai/).

The `superwall` skill carries the app-side workflow playbooks under
`workflows/` (`integrate`, `placements`, `dashboard`, `review`, `migrate`),
one playbook plus one file per framework or provider; `superwall-framework`
carries the two rebuild playbooks (`references/migrate-from-editor.md`,
`references/migrate-from-native.md` with `native/<framework>.md`). Those are
also what the `superwall` CLI runs headless for `superwall
integrate|review|migrate`: its build bundles both skills from `main` into the
package (`packages/cli` in the
[superwall monorepo](https://github.com/superwall/superwall)) and it installs
the live repo over that copy at `superwall login`. Edit them here; see [AUTHORING.md](AUTHORING.md).
