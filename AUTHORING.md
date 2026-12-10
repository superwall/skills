# Authoring skills

Three toolkit skills, deliberately: `superwall` (the CLI, the API, and the
app-side workflows), `superwall-framework` (screens as code, and the rebuild
playbooks), `superwall-editor` (the visual editor, legacy). Each is a lean
`SKILL.md` router in the [agent skills](https://agentskills.io) format plus
deep reference files, so it installs into any agent with `npx skills add
superwall/skills`, and an agent finds every playbook one hop from a routing
table in the `SKILL.md`. Do not add a top-level skill for a task; add a
playbook file and a row in the table.

Beside them, on `next`, three craft skills that stand on their own:
`mobile-design` (what makes a web screen feel native on a phone),
`onboarding-questions` (what a funnel asks and why) and `animate-onboarding`
(the hand-offs between its pages). On `main`, `teleport` stands beside
them as its own workflow: setting up an app-to-web flow or experiment with
the framework's teleport, while the API facts stay in `superwall-framework`.
`design-system` stands on `main` too, as a craft skill useful without the
framework: making a brand's `DESIGN.md` and tokens, its defaults, and the
review checklist, while where the files live and how a change ships stay in
`superwall-framework/references/design-system.md`.
The rule for what is a skill and what is
a reference, settled by a 75-run benchmark of five packagings (October
2026): **a separate skill when it is useful without the framework or is its
own workflow; a reference inside `superwall-framework` when it only makes
sense with the framework's mechanics** (insets, the sticky footer,
`background` in config). The benchmark found agents discover separate
skills from the catalog description alone, with or without a link, and that
the split costs nothing on quality; the framework skill links to them
anyway. Three things it found matter more than packaging, and are now
rules:

- **Examples are the spec.** Agents copy a skill's worked example over its
  prose rules, so every example in this repo must obey every rule of its
  skill (the Reflective spec once had a five-question demographic run; 13 of
  15 specs reproduced it).
- **A rule that is only stated in a long reference is not followed.** The
  rules builds broke every time (motion on `transform`/`opacity` only, the
  three `purchase()` outcomes) now sit in the framework `SKILL.md` body with
  a code example.
- **Everything runs on the framework's router.** No skill describes a
  custom router, a page swapper or a cloned page for a surface; transitions
  are the router's custom transitions, and anything scripted rides on top
  of them. The web-runtime engine in `animate-onboarding` is kept only for
  flows that stay outside the framework, and says so.

The workflow playbooks are also what the `superwall` CLI composes for the
user's platform and hands to their coding agent headless; the CLI's build
bundles `superwall` and `superwall-framework` from `main` into its package, so
**this repo is the only place skills are written**.

The complete installable plugin is committed under `plugins/superwall`. Edit
skills only under canonical `skills/`; `plugins/superwall/skills/` contains
generated copies. After a skill edit, run `npm run plugin:sync`, which replaces
that generated directory using only Git-tracked canonical files. Stage new
canonical files first. Commit the canonical edits and refreshed copies in the
same PR. Never edit generated copies directly.

`npm run plugin:check` fails CI if the tracked file sets, bytes, or executable
modes differ, then validates a temporary copy of the actual plugin folder.
`npm run plugin:build` exports that folder to ignored `dist/superwall` for ZIP
distribution. Both require new generated files to be staged. The plugin includes
exactly `superwall` and `superwall-editor`; other skills remain outside it.
Keep the portable, Claude, and Codex manifest versions and MCP URLs in sync when
releasing. For OpenAI public submission, ZIP the exported package without local
`.app.json` references or hooks; see [plugin testing](PLUGIN_TESTING.md).
Claude can track `plugins/superwall` on `main`. Cursor repository import uses
the root `.cursor-plugin/marketplace.json` pointing at the same folder.

## Branches: `main` and `next`

`main` is the public skill set: what `npx skills add superwall/skills`,
`superwall login` and `superwall skills` install for everyone. That includes
the `superwall-framework` skill, which is in public beta; the CLI has its
commands on the default channel. `next` is `main` plus anything in private
beta; today that is `superwall-artifacts`. Agents reach `next` only through
the CLI on the `next` channel (`SUPERWALL_CHANNEL=next`) or by installing the
branch URL by hand.

The rules, enforced by the workflows in `.github/workflows/`:

- **Public edits land on `main`, through a pull request.** `guard-main`
  runs `plugin:check` and `plugin:test`, and fails the pull request if it
  adds a `/tree/next` link: public skills install from `main`. When a new
  private beta starts, extend `guard-main` to refuse its skill directory and
  the commands that name it, as it once did for the framework.
- **`main` merges into `next`, never the other way.** `sync-next` merges
  `main` into `next` on every push to `main`. A conflict opens a pull
  request from `sync/main-into-next` against `next`; whoever merged to
  `main` resolves it there (keep `next`'s beta content, take `main`'s
  additions), and runs `npm run plugin:sync` on `next` if a toolkit skill
  changed, since the plugin bundles copies of them. Merge that pull request
  with a merge commit, never a squash, so `next` keeps `main`'s history and
  the next sync merges cleanly. Only an open sync pull request counts: when
  none is open, the next conflict opens a new one. A sync branch holding
  commits that are on neither `main` nor `next` is a resolution in progress
  and is never reset; the workflow comments that `main` moved instead. An
  open pull request against `next` from any `sync/main-into-next*` branch
  counts too, so a resolution on its own branch gets the comment and no
  second pull request opens beside it.
  `npm run sync:test` runs the workflow's script against temporary
  repositories. Never merge `next` into `main` while a beta lasts.
- **Beta edits land on `next` directly**, or through a pull request against
  `next`.
- **When a beta ends**, merge `next` into `main` once and remove that
  beta's gate from `guard-main` and the CLI. Keep `next` for the next one.

The branch rulesets live in `.github/rulesets/` as the JSON GitHub exports
and imports (Settings › Rules › Rulesets › Import a ruleset). `main.json`
requires a pull request with one approval, squash merges, linear history,
signed commits, and the `guard` check. `next.json` only blocks deletion and
force-pushes: `sync-next` pushes merge commits to it with the Actions token,
which has no bypass, so `next` takes no pull-request, linear-history, or
signature rule. A change to a ruleset is a change to its JSON here first,
then a re-import by a repository admin.

| Skill                                        | What it does                                                                           | References                                | Driven by                            |
| -------------------------------------------- | -------------------------------------------------------------------------------------- | ----------------------------------------- | ------------------------------------ |
| [`superwall-integrate`](skills/superwall/workflows/integrate/playbook.md) | Install and configure the SDK in an app for the first time                             | `ios` `android` `expo` `react-native` `flutter` | `superwall integrate`                |
| [`superwall-placements`](skills/superwall/workflows/placements/playbook.md) | Add or audit placements at feature gates and route them to campaigns                 | `strategy` + one framework (`ios` `android` `expo` `react-native` `flutter`) | `superwall integrate` (phase 2)      |
| [`superwall-dashboard`](skills/superwall/workflows/dashboard/playbook.md) | Create the entitlements, products, and campaigns a placement needs to present          | `setup`                                   | `superwall integrate` (phase 3)      |
| [`superwall-review`](skills/superwall/workflows/review/playbook.md)       | Audit an existing setup end to end; `--fix` repairs verified findings                  | `ios` `android` `expo` `react-native` `flutter` | `superwall review [--fix]`           |
| [`superwall-migrate`](skills/superwall/workflows/migrate/playbook.md)     | Move an app off RevenueCat, Adapty, or Qonversion                                      | `revenuecat` `adapty` `qonversion`        | `superwall migrate`                  |
| [`superwall-paywall-migrate`](skills/superwall-framework/references/migrate-from-editor.md) | Rebuild a dashboard (visual editor) paywall as a framework paywall from its `MIGRATION.md` brief; leans on the installed `superwall-framework` skill for the mapping and layout rules | none passed (the loader reads it from `superwall-framework/references`) | `superwall migrate <paywall-id>`, `superwall create --from` |
| [`superwall-screen-migrate`](skills/superwall-framework/references/migrate-from-native.md) | Rebuild a native screen (SwiftUI, UIKit, Jetpack Compose, Android Views, React Native, Flutter) as a framework surface from its `MIGRATION.md` brief; the reference maps each source construct to the framework and shows the `register()` wiring afterwards | `ios` `android` `react-native` `flutter` | `superwall migrate --screen <path>` |

The toolkit skills — `superwall` (resources, analytics SQL, docs, SDK
triage), `superwall-editor` (the visual editor from the CLI) and
`superwall-framework` (paywalls and funnels as code) — live beside them and
are not composed by the CLI; agents read them directly. `superwall login`
installs everything here into the user's agent and `superwall skills` keeps
it updated.

## Shipping a change

1. Edit the skill here. Verify every API against the live docs (below).
2. In the monorepo, `bun run build` in `packages/cli` bundles `main` into
   `dist/skills` (`bun run skills:vendor --from ../../../skills` bundles an
   uncommitted local checkout while iterating). Nothing is committed there;
   `tests/core/agent/skill-contracts.test.ts` checks the bundle against
   `VENDORED_SKILLS` and every `PLAYBOOKS` path.
3. Skill changes and CLI releases ship together: a command rename lands in
   both repos in the same pass (see "Keeping skills in sync").

## How a skill reaches the agent

- **Composed at run time.** `loadBundledSkill(id, reference)` in
  `src/core/agent/skills.ts` (in the monorepo's `packages/cli`) joins `SKILL.md` with exactly the references the
  detected app needs (`FRAMEWORK_REF` in `src/core/agent/actions.ts`;
  placements always adds `strategy`). An Expo agent never sees Swift docs.
  Frontmatter is stripped; a missing reference file is a hard error.
- **Wrapped by the harness.** `prompts/actions/<action>.xml` adds the task
  framing and `[STATUS]` protocol; `prompts/commandments.xml` the guardrails.
  Harness protocol lives there, never in a skill.
- **Or printed.** `superwall integrate|migrate|review --skill` writes the
  composed playbook to stdout for an agent you drive yourself. `integrate
  --skill` is all three phases (integrate → placements → dashboard) in order.
- **Or installed.** `superwall skills` delegates to the `skills` CLI
  (`npx -y skills@latest add …`), which owns locations and agent detection.

## Layout

```
skills/superwall/
  SKILL.md                         router: when to use, the workflow table
  references/<x>.md                CLI, API, ASC, ASA, analytics, docs
  workflows/<job>/playbook.md      the job, ≤ ~80 lines: checklist, flow,
                                   the CLI commands, a Docs access block
  workflows/<job>/<x>.md           the depth — one file per framework or
                                   provider (`strategy.md`, `setup.md` for
                                   the framework-agnostic ones)
skills/superwall-framework/
  SKILL.md                         router with the reference table
  references/migrate-from-*.md     mapping + rebuild playbook, one per source
  references/native/<x>.md         per source framework
```

- Framework and provider file names are the contract: they match the CLI's
  `Integration` values (`ios` for swift, `android`, `expo`, `react-native`,
  `flutter`) or provider slugs, and `PLAYBOOKS` in the CLI's
  `src/core/agent/skills.ts` names each playbook path.
- `SKILL.md` frontmatter is `name` (equal to the directory) and `description`
  written as when-to-use: what the skill does, the situations that activate
  it, and what it is **not** for (pointing at the sibling skill).

### Reference file anatomy, in order

1. One-line context ("You are integrating Superwall into a <X> app.")
2. Lifecycle checklist (markdown checkboxes)
3. Docs access block — always include:
   ```bash
   curl -sL https://superwall.com/docs/llms.txt          # index — find the path
   curl -sL https://superwall.com/docs/{path}.md         # any page as markdown
   ```
4. The steps — verified instructions plus the inline `curl -sL` for each
   step's doc page (baked = fast and offline; fetched = source of truth)
5. Decision points as explicit branches
6. Verify section — build commands, what success looks like
7. Pitfalls — real ones with fixes
8. Deeper docs — the exact URLs used

`> **Important:**` callouts for critical steps; `→ references/x.md` arrows for
routing.

## Content rules

- **Verify every API against live docs before writing it.** Package ids,
  version bounds, signatures, config keys — fetched, not remembered. If a doc
  is ambiguous, write the step and add "confirm against <exact doc url>".
  Never invent sample code for a path with no official doc.
- **Never exaggerate.** Migration skills carry a prominent "what does NOT
  migrate" callout. Paywall designs are rebuilt — as code with the framework
  or in the editor — and the skill says so. Craft guidance (where placements
  go, how many, naming) is introduced as recommended practice, not passed off
  as documentation.
- **Dashboard changes go through the CLI** (`superwall entitlements create …`,
  `campaigns placement …`, `--json` everywhere) — never raw curl when a
  command exists.
- **No harness protocol in skills.** `[STATUS]` lines and report formats come
  from `prompts/`.
- **No customer specifics.** Placeholders are `pk_YOUR_PUBLIC_KEY`,
  `AuthKey_<KEY_ID>.p8`, `<campaignId>`; pitfalls are written generically.

## Keeping skills in sync

Skills quote CLI commands constantly, and the public `superwall` skill
documents this CLI's whole surface. On any command change, sweep:

```bash
grep -rn "superwall <old>" skills                      # this repo
cd <monorepo>/packages/cli && grep -rn "superwall <old>" prompts README.md
```

then `src/core/agent/actions.ts` (action vars, references),
`prompts/actions/*.xml` (task wrappers), and the `superwall` skill's
`references/api.md` here. Smoke the
composition with `superwall <workflow> --skill` in a fixture project of each
affected framework: right reference, no cross-framework leakage, no unresolved
`{{vars}}`.

## Before calling a skill done

- [ ] An agent with only `SKILL.md` + one reference in context could execute it
      flawlessly — no missing steps, no assumed context.
- [ ] Zero unverified API names, or each flagged with its doc URL.
- [ ] Composition tested per framework; grep for leakage.
- [ ] Honesty pass: nothing promises more than the product does.
- [ ] Vendored into the CLI (`bun run skills:vendor`) and `bun run test`
      there is green — `tests/core/agent/skill-contracts.test.ts` checks the
      files the loader expects exist and that the copy matches the lock.
