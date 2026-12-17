# App Store Connect — the full ASC API via the signed proxy

`superwall asc` proxies the **entire** App Store Connect API through Superwall's
signed request — no `.p8` file or JWT locally. It is schema-aware: it builds
JSON:API request bodies from flat params and validates them against Apple's own
OpenAPI spec before anything reaches App Store Connect. This lets an agent create
and manage subscriptions, IAPs, prices, and offers directly.

## Who can use it

`superwall asc` and its MCP tools (`asc_*`) need the Owner, Admin or (legacy)
User role in the organization: only those roles hold the
`app_store_connect:proxy` scope. Editor, Reader and Analyst get a 403 naming
that scope, from the CLI and the MCP connector alike. It is a role
requirement, not an OAuth or consent setting: reconnecting the connector or
signing in again changes nothing. An Owner or Admin has to change the person's
role, or run the command themselves. An API key works only when
`app_store_connect:proxy` was picked when the key was created.

## Docs access — do this before every write

Never guess a request body. Before any `asc post` / `asc patch` / `asc delete`
with `-d`, look up the
exact schema:

```bash
superwall asc docs                            # catalog: every resource root
superwall asc docs "introductory offer"        # find endpoints by keyword
superwall asc docs /v1/subscriptions post      # exact schema: required fields, enums, relationships, example
```

If you send a malformed body, the proxy **blocks it locally** and returns the
precise fix — a missing required field, an invalid enum value — before it ever
hits Apple's opaque errors. Read the correction and retry. Keep validation enabled
and correct the payload.

The schema is fetched from Apple on first use (a one-time few-second load),
cached under `~/.superwall`, and refreshed automatically in the background when
stale. Force an update with `superwall asc docs --refresh`.

## Flat params, not hand-written JSON:API

Pass flat `-d key=value`; the proxy assembles the JSON:API envelope
(`data.type` / `attributes` / `relationships`), casts values by declared type,
and wraps each relationship id. A relationship takes an id or a
`{"type":…,"id":…}` object, a to-many one a list of them; any other value is
refused before anything is sent, `--force` included (needs a CLI newer than 2.7.2).

```bash
superwall asc post /v1/subscriptions \
  -d name="Premium Monthly" -d productId=com.acme.pro.monthly \
  -d subscriptionPeriod=ONE_MONTH -d group=<subscriptionGroups id> --json
```

An already-enveloped body (`-d data[type]=…`) is passed through untouched.

`included` and `meta` are JSON:API top-level members, not attributes: flat
`-d included:=[…]` and `-d meta:={…}` stay beside `data`, so Apple's inline
creates (`${local-id}`) work with flat fields:

```bash
superwall asc post /v1/appCustomProductPages -d name=Spring -d app=<asc app id> \
  -d 'appCustomProductPageVersions:=["${v1}"]' \
  -d 'included:=[{"type":"appCustomProductPageVersions","id":"${v1}","relationships":{"appCustomProductPageLocalizations":{"data":[{"type":"appCustomProductPageLocalizations","id":"${l1}"}]}}},{"type":"appCustomProductPageLocalizations","id":"${l1}","attributes":{"locale":"en-US","promotionalText":"…"}}]'
```

Only `data` is checked against Apple's schema: an `included` entry's
attributes and relationship names are sent as given. The CLI checks only the
ids in `included`: each entry needs a string type and id, and every `${local}`
id a relationship names, in `data` or inside an `included` entry, needs an
`included` entry with the same type and id, or the CLI stops the body before
sending it (`--dry-run` shows the refusal; `--force` skips the check). Sent
anyway, Apple answers 409 `RELATIONSHIP.INVALID` "expects an included
resource". These id checks need a CLI newer than 2.7.2.

A subscription offer code and its price in one request: `prices` names the
inline-created price, and the `included` entry gives its territory and price
point (`superwall asc docs /v1/subscriptionOfferCodes post` lists every field):

```bash
superwall asc post /v1/subscriptionOfferCodes -d name=Winback \
  -d 'customerEligibilities:=["EXPIRED"]' \
  -d offerEligibility=STACK_WITH_INTRO_OFFERS -d duration=ONE_MONTH \
  -d offerMode=PAY_AS_YOU_GO -d numberOfPeriods:=1 -d subscription=<subscriptionId> \
  -d 'prices:=["${p1}"]' \
  -d 'included:=[{"type":"subscriptionOfferCodePrices","id":"${p1}","relationships":{"territory":{"data":{"type":"territories","id":"USA"}},"subscriptionPricePoint":{"data":{"type":"subscriptionPricePoints","id":"<pricePointId>"}}}}]'
```

### One-time-use offer codes come back as CSV

Create a batch with `asc post /v1/subscriptionOfferCodeOneTimeUseCodes` (or
`/v1/inAppPurchaseOfferCodeOneTimeUseCodes` for an IAP); `superwall asc docs
<path> post` lists its fields. Apple's schema types `numberOfCodes` as a plain
integer, but App Store Connect accepts 500 to 25,000 codes per batch (10 to
10,000 for sandbox codes), and at most 1 million offer codes per app per
quarter. Apple may take only certain steps inside that range; a refused count
comes back as a 409 whose detail names what it accepts. A custom code's
redemption limit goes up to 25,000. For more codes, create another batch.

Read the codes from the batch's `values`. Apple answers that path only as
`text/csv`, so `asc get` asks for CSV and prints it as-is; under `--json` and
MCP `asc_get` it returns `{ "content_type": "text/csv", "body": "<csv>" }`:

```bash
superwall asc get /v1/subscriptionOfferCodeOneTimeUseCodes/<id>/values > codes.csv
superwall asc get /v1/inAppPurchaseOfferCodeOneTimeUseCodes/<id>/values --json
```

This needs a CLI newer than 2.10.0: older ones ask for JSON and Apple answers
406 `NOT_ACCEPTABLE`. `asc get /v1/financeReports` and `/v1/salesReports`
are refused before anything is sent: Apple answers them only as gzip, and
`asc get` reads only JSON and text.

### Relationship endpoints

On a `/relationships/<name>` path, pass the related id as `-d id=<id>` (the
relationship name works too: `-d builds=<id>`). A to-one PATCH sends
`{data:{type,id}}`; a to-many POST or DELETE sends `{data:[{type,id},…]}`,
with `-d id=` repeated for several ids.

```bash
superwall asc patch /v1/appStoreVersions/<id>/relationships/build -d id=<build id>
superwall asc post /v1/betaGroups/<id>/relationships/builds -d id=<build id> -d id=<build id>
superwall asc delete /v1/betaGroups/<id>/relationships/builds -d id=<build id>
superwall asc patch /v1/appStoreVersions/<id>/relationships/build -d 'data:=null'   # clear a to-one
```

A `-d` key the operation does not define is refused before it reaches Apple,
unless `--force`. `superwall asc docs <relationships path> <verb>` shows the
`Body → data: …` shape.

## Recipe: a subscription ready for review

Apple needs a group, the subscription, its localization, where it is sold, a
price in every territory, and a review screenshot. The resource commands do
each in one step on Apple's current endpoints and end by reporting what is
still `missing`:

```bash
# 1. A group (one per app is typical), with its en-US name
superwall asc subscription-groups create --asc-app <bundle-id> --reference-name Pro --display-name Pro --json

# 2. The subscription: localization, availability, the price equalized to every territory, a free trial
superwall asc subscriptions create --group <group-id> --asc-app <bundle-id> \
  --product-id pro_monthly --name "Pro Monthly" --subscription-period ONE_MONTH \
  --price 9.99 --display-name "Pro" --description "Everything unlocked" --trial ONE_WEEK --json

# 3. The App Review screenshot, then submit (an app's first products go with a version: asc release submit)
superwall asc screenshots upload --subscription <id> review.png
superwall asc submit --asc-app <bundle-id> --group <group-id> --subscription <id>
```

Add `--dry-run` to any write to see every request first. Reach for raw
requests (`asc get|post|patch|delete`) only for what these don't cover.

## Products: the asc resource commands

Selling something on the App Store takes many Apple calls (product, version,
localization, availability, a price in every territory, a review screenshot).
The resource commands do each job in one step, on Apple's current endpoints.
Reach for them before raw requests:

```bash
superwall asc apps --json                                   # ASC apps for the team
superwall asc products <bundle-id | asc-app-id> --json       # everything one app sells
superwall asc subscription-groups list <bundle-id> --json
superwall asc subscriptions list <bundle-id> --json
superwall asc iaps list <bundle-id> --json

# A subscription ready for review: localization, availability, price equalized everywhere
superwall asc subscriptions create --group <id|name> --asc-app <bundle-id> \
  --product-id pro_monthly --name "Pro Monthly" --subscription-period ONE_MONTH \
  --price 9.99 --display-name "Pro" --description "Everything unlocked" --trial ONE_WEEK

superwall asc iaps create --asc-app <bundle-id> --product-id coins_100 --name "100 coins" \
  --in-app-purchase-type CONSUMABLE --price 0.99 --display-name "100 coins"

superwall asc prices points --subscription <id> --territory USA --price 9.99   # Apple's price tier
superwall asc prices set --subscription <id> --price 12.99 --preserve-current-price
superwall asc offers create --subscription <id> --offer-mode FREE_TRIAL --duration ONE_WEEK   # every territory
superwall asc offers list --subscription <id>
superwall asc availability set --iap <id> --available-territories USA,CAN
superwall asc localizations add --subscription <id> --locale de-DE --name "Pro" --description "…"
superwall asc screenshots upload --subscription <id> review.png   # needed before review
superwall asc submit --asc-app <bundle-id> --group <id> --subscription <id>
```

Releases have their own commands:

```bash
superwall asc versions create --asc-app <bundle-id> --version-string 1.4.0
superwall asc builds list <bundle-id> --version-string 1.4.0
superwall asc builds attach <build-id> 1.4.0 --asc-app <bundle-id>
superwall asc metadata update 1.4.0 --asc-app <bundle-id> --locale en-US --whats-new "…"
superwall asc release submit 1.4.0 --asc-app <bundle-id> [--subscription <id>]   # first in-app products ship with a version
superwall asc release status 1.4.0 --asc-app <bundle-id>
superwall asc release phased start 1.4.0 --asc-app <bundle-id>
```

Raw requests to an endpoint Apple has replaced print a warning naming the replacement.

Every write takes `--dry-run` (prints each request, sends nothing). `create`
ends by reporting the product's `state` and anything still `missing` before it
can be submitted. `superwall asc <resource> --help` lists each one's operations.

Everything else goes through the raw proxy (`asc get|post|patch|delete /v1/…`),
which is where validation applies. The raw writes take `--dry-run` like the
resource commands (`asc post|patch|delete … --dry-run`): the body is built and
checked against Apple's schema, then the request is printed and nothing is sent
(`--json` gives `{ "dryRun": true, "requests": [...] }`). A body the schema
refuses still fails in dry-run unless you pass `--force`.

## Connecting ASC credentials

Connecting an app's Apple keys, pointing Apple's server notifications at
Superwall, and choosing the revenue provider are in the
[Apple setup reference](apple-setup.md). Read it before running any
`superwall asc keys`, `superwall asc notification-url`, `superwall setup apple`
or `superwall apps update --revenue-provider` command.

The short version: look at what is saved (`superwall apps get <app>`), import a
key the organization already has (`superwall asc keys import --app <app>`), and
have the user create only what is still missing. Do not ask for, inspect, or
upload an Apple password, private key, JWT, or authentication secret.

### Several keys for one Apple team

An organization can keep several App Store Connect keys for the same Apple
team. That is normal: `asc` commands keep working, and the team's default key
signs. List the keys and see which is the default:

```bash
superwall asc keys list --json   # without --app: each org key's team, key id and is_default
```

To sign with another key, pass `--key <key id>` (MCP tools: input `key`). Every
`asc` command takes it: `asc get|post|patch|delete`, `asc apps`, `asc products`,
`asc submit` and every resource command. The team is found from the key. A key
the organization doesn't hold, or one on another team than `--team`, is refused
before anything is sent. `--team` only picks a team, never a key.

| To | Run |
| --- | --- |
| Sign one call with a specific key | `superwall asc <command> … --key <key id>` |
| Remove one key | `superwall asc keys delete <team id> --key-id <key id>` |
| Replace one key (the user runs it; it reads a `.p8`) | `superwall asc keys update --team <team id> --replace <old key id> --key-id <new key id> --issuer <id> --key-file <path.p8>` |

Without `--key-id`, `asc keys delete <team id>` removes the team's **default**
key and the next one becomes default. Without `--replace`, `asc keys update`
replaces the default. No command sets the default: it follows the keys' Apple
access. To change it, delete the current default
(`asc keys delete <team id> --key-id <old key id>`) or pass `--key` on each call.

### "App Store Connect isn't connected" on an app with a saved key

The signed proxy, and every `asc_*` command that goes through it, uses only the
organization's keys, never a key saved on one app. `--app` on an `asc` command
only picks the organization; the app's own key never signs. Older app keys were
never copied to the organization. So when an `asc` command fails with "App Store
Connect isn't connected" but `superwall asc keys list --app <app> --json` shows
an `api_key`, copy that key to the organization, then retry the command:

```bash
superwall asc keys promote --app <app> --json   # MCP tool: asc_keys_promote
```

It copies the app's saved API key to the organization's keys under its Apple
team, inside Superwall. It creates nothing at Apple and needs access to every
project in the organization (403 otherwise). An app with no saved API key gets
a 404. `--json` prints `{ object, application_id, organization_id, key_id,
team_id, outcome }`:

| `outcome` | Exit | What it means | Next |
| --- | --- | --- | --- |
| `saved` | 0 | The key is now the organization's key for that team | Retry the `asc` command |
| `exists` | 0 | The organization already has a key for that team; nothing changed | Retry; if it still fails, pass `--team <id>`, or `--key <key id>` to sign with a specific key (`asc keys list`) |
| `no_team_id` | 1 | Apple didn't say which team the key belongs to; nothing copied | Have the user add an organization key (`superwall asc keys create --help`) |
| `apple_unavailable` | 1 | Apple couldn't be reached; nothing copied | Run it again later |
| `failed` | 1 | The copy couldn't be saved | Run it again, or have the user add an organization key |

Nothing copies keys automatically, and you never should either: run `promote`
only as the fix for that error, on the app the user is working on.

When the command was given `--app`, the error itself says which case it is and
names the next command. Without `--app` it stays generic; rerun with `--app
<app>` to find out.

| The error says | Next |
| --- | --- |
| "…run `superwall asc keys promote --app <id>` to give the organization the API key … saved on …" | Run that `promote`, then retry |
| "…the API key … saved on … has no private key, so it can't sign" | The user saves the `.p8` with `superwall asc keys update api_key --app <id> --key-id … --issuer … --key-file <path.p8>`, then you run `promote` and retry. Never ask for or handle the file yourself |
| "…has no API key saved" | The user creates one with `superwall asc keys create api_key --app <id>` (see `--help`). Saving it also gives the organization a key for that team when it has none, so retry; run `promote` only if it still says isn't connected |
