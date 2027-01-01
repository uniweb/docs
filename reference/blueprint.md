---
description: "blueprint.yml says how a site's Application Engine starts: who may sign up, its teams, who reads and writes each type, what it sells, its integrations and its members' agents."
---

# Blueprint

`blueprint.yml` sits beside `site.yml` in a site that has its own
[Application Engine](../web-apps/the-application-engine.md), the
[`backend` service](./site-configuration.md#accounts). It says how the engine started for the site
begins: who may create an account, its teams, who adds entries of each type and who reads or edits
all of them, what visitors may read, and the integrations it starts with.

```yaml
# site/blueprint.yml
signup: invite_only

teams:
  sales: { label: Sales }
  service: { label: Service }
  paid-members:                  # whoever holds a membership, bought or subscribed
    label: Paid members
    joins: { holds: ['@/membership'] }

access:
  '@/vehicle':
    add: [sales]                 # Sales adds vehicles
    all: { sales: edit }         # …and reads and edits every one, not only its own
  '@/store':
    add: []                      # nobody but the account that runs the site
    all: { members: read }       # every member reads every store

publicQueries:
  '@/vehicle': { whole: true, where: { status: { in: [available, pending] } } }
  '@/store': { whole: true }

integrations:
  meta-catalog: { label: Meta catalog, mapping: '@/vehicle-to-meta', channel: feed, trigger: on_fetch, enabled: true }
  dms-sold:     { label: Sold to the DMS, mapping: '@/vehicle-to-dms', channel: http, trigger: on_match,
                  filter: { where: { status: sold } } }
```

## Every type starts closed

When a backend is started for a site, every type it installs starts closed: the data schemas of
the site's foundations, its primary foundation and each extension. Only the account that runs the
site adds entries of a closed type. A blueprint opens what the site's members or its teams create,
and a type the file doesn't list stays closed.

One entry is still protected by the entry itself: its owner edits it, and shares it as they choose.
The blueprint says who may *add* entries of a type, and who reads or edits *every* entry of it.

## The keys

| key | holds | means |
|---|---|---|
| `signup` | `open` · `invite_only` | who may create an account: anyone, or only someone invited. Absent: `open` |
| `teams` | `<id>: { label, joins? }` | the teams the backend begins with, each one empty. The id is how `access` names the team: lowercase letters, digits and dashes, never `members`. `label` is the team's name, the id when absent, and no two teams share one. `joins` is who the engine keeps in the team ([below](#a-team-the-engine-keeps-by-condition)) |
| `access` | `<type>: { add?, all?, payments? }` | `add`: `open` lets every signed-in account add entries of the type; a list of teams lets those teams add them; `[]` lets nobody but the account that runs the site. `all`: `<team or members>: read` or `edit`, or `<team>: admin`, over every entry of the type, not only one's own. `payments`: a list of teams whose people read the payments for the type's entries ([below](#who-reads-a-types-payments)). A type not listed, or an `add` not given, stays closed |
| `publicQueries` | `<type>: { whole, where?, sort?, limit?, owners_in? }` | visitors who aren't signed in may read the type's entries, except its drafts ([the SDK](../web-apps/the-sdk.md)). `whole` is required: `true` for whole entries, `false` for their briefs. `where`, `sort` and `limit` narrow them, in the language of [queries](./queries.md). `owners_in` names one team the file founds: only the entries whose owner is in that team now are listed, such as a "find a member" page of current members. An entry whose owner leaves the team is unlisted, not changed, and is listed again when they return. What a public query serves, anyone may also reference from an entry they write, though they can't open it. A reference that carries access ([`readable_with`, `sold_with`](../development/data-schemas.md)) gains nothing by it: whoever writes one must be able to read its target, or have bought something that includes it |
| `store` | `{ sells?: [<type>, …], one_of?: [<type>, …] }` | `sells`: the types the solution sells. Where the owner picks what to put in the store, these types are listed first, and every other type stays a choice. Nothing refuses a sale of a type it doesn't name. `one_of`: the types a buyer holds one offering of at a time. See [What the solution sells](#what-the-solution-sells) |
| `integrations` | `<id>: { mapping, channel, trigger, label?, filter?, settings?, enabled?, reply?, reply_about?, requires_role?, vendor? }` | what the backend starts connected to; see [Integrations](#integrations) |
| `agent` | `{ enabled?, limits?: { site_month }, agents?: { <name>: { enabled?, who?, tools?, instructions?, model?, limits?: { member_month, member_month_by_team, agent_month } } } }` | how the [members' agents](../web-apps/an-agent-for-members.md#several-agents) begin: the site's switch and monthly limit, then each agent's settings by its name. `who.teams` names teams the file founds, and so do the keys of `member_month_by_team`, each team's monthly credits per member: a member's month is the highest amount among their teams that have one, and `member_month` otherwise. An amount never admits anyone. An agent left without `enabled` starts off, and one the site's foundations don't declare is left out and named |

A type is named as your foundation names it: `@/vehicle` for its own, and the full name for any
other (`@std/person`). A push sends each one in full, in your foundation's scope. While your
foundation has no scope yet, a push sends `@/vehicle` as written, and says so.

A team's `edit` reaches every entry once its member confirms it is them: until then, a session
holds what a team gives it as a reader. `members: edit`, and a team's `add`, need no confirming.

A team's `admin` administers every entry of the type, also once its member confirms it is them:
it edits, deletes and makes an entry a draft, and reads the entry's holders and writes to them. It never
shares an entry. `members` takes no `admin`, since every member would hold it.

Who is put in a team is never the file's, and neither are roles. They belong to people, and when a
backend starts, no one is there but the site's owner.

### Who reads a type's payments

A team's `admin` over a type doesn't include what people paid for its entries. `payments` lists the
teams that may read that, such as a club's treasurer:

```yaml
teams:
  treasurer: { label: Treasurer }
access:
  '@/membership':
    all: { members: read, treasurer: admin }
    payments: [treasurer]
```

The team's people read the card payments for entries of the type, once they confirm it is them, on a
page your foundation draws with `usePayments` ([The SDK](../web-apps/the-sdk.md)). Each team is one
the file founds, and `members` is refused. With `payments` absent or `[]`, no team reads them, and the
site's owner always does.

## A team the engine keeps by condition

`members` in `access` is everyone with an account. A group that has paid, such as a club's members
or a newsletter's subscribers, is a team the engine keeps by **condition**:

```yaml
teams:
  paid-members:
    label: Paid members
    joins: { holds: ['@/membership'] }
access:
  '@/photo': { add: [paid-members] }    # paid members post photos
```

- **`holds`** lists types. Whoever holds a record of one of them, bought or by a live
  subscription, is in the team, and leaves it when the subscription lapses or the purchase is
  refunded. A list means *any of*: `['@/membership', '@/pass']`. A record given as a gift doesn't
  count.
- **The owner can still put someone in by hand**, an honorary member, and either reason keeps
  them in.
- **The file names types only**, since no record exists when a backend starts. A condition on
  one record ("holds the Annual membership"), and which teams may buy an offering, are set in
  the Solution Owner Console.
- **A site never learns which teams the viewer is in.** It asks what they may do, and a team's
  members get different answers: whether they may add a type (`useMayCreate`), what each
  entry allows (`mayDo`), and whether they may buy an offering (`offeringState` reads
  `'not-eligible'` when the owner sells it only to teams they aren't in, and `who_may_buy` holds
  the owner's own words, such as "Members only").

`joins` takes `holds` alone for now. A uuid in it, or any other key, is refused.

## What the solution sells

A solution's types are not all products. A course or a membership is, and a learner's grade or
submission never is. Only the solution's author knows which is which, so `store.sells` says it:

```yaml
store:
  sells: ['@/course', '@/program', '@/tutor-plan']
```

When the owner adds an offering in the Solution Owner Console, the types listed here come first,
and every other type a store can sell is still there. It is a hint for that choice, never a rule:
a type the list doesn't name can still be sold, and nothing already sold changes. It names types
only, since no record exists when an engine starts. Which records are offered, at what price and
to whom, is the owner's, in the console. Like the rest of the file, it applies once, when the
engine starts, and the owner changes it in the console after that.

Some products are one at a time: a member holds one membership level, never two. `store.one_of`
names those types, in the same way:

```yaml
store:
  sells: ['@/membership-level']
  one_of: ['@/membership-level']
```

A buyer then holds at most one offering of each type it names. Buying another one is a change of
plan: it replaces the subscription they hold at the end of its period.

## Integrations

An integration moves entries of one type to or from another system, through one of your
foundation's **mappings**. A mapping says how a vendor's file translates to and from a type, such
as a catalog feed's CSV from `@/vehicle`. It is a file in the foundation's `src/mappings/`, one per
file, named by the file, the same way `src/schemas/` holds data schemas:

```yaml
# foundation/src/mappings/vehicle-to-meta.yml
label: Meta catalog
model: '@/vehicle'            # the type it translates
direction: out                # in | out
shape: list                   # list | document
format: { type: csv }
key: id
keys_from: '@/dms-inventory'  # optional: another of the foundation's mappings
fields:
  - { title: listing.title }
  - { vin: listing.vin }
```

A mapping can also read related entries through `follow`, a list of one-entry maps, each naming
an alias. A line that names a `model` finds entries of that type, and its `model` is named as the
mapping's own `model` is:

```yaml
follow:
  - { quiz: { field: identity.quiz_ref } }
  - { key:  { model: '@/quiz-key', field: identity.quiz, names: quiz } }
```

A mapping several foundations use can live in a library they share instead, and each foundation
that carries it names it in its `main.js` ([Libraries → Mappings in a library](../development/libraries.md#mappings-in-a-library));
a line then names it in full, `mapping: '@acme/vehicle-to-meta'`.

Everything a mapping may say, and what `register` refuses, is in [Mappings](./mappings.md).

`uniweb register` registers a foundation's mappings with it, each type a mapping names written in
full, in the foundation's scope. A foundation build refuses a mapping that names no `model`, or
names a type (its `model`, or a `model` in `follow`) or a `keys_from` mapping of its own that it
doesn't define. The backend judges the rest of the mapping when the foundation registers.

Each integration line in `blueprint.yml` takes:

| key | means |
|---|---|
| `mapping` | required: the mapping, as the foundation names it (`@/vehicle-to-meta`), sent in its scope. Its `direction` and `shape` fit the channel: a `feed` takes an outbound `list` mapping, an `email` or `http` line an outbound `document`, a `hook` an inbound `list`, and a `file` line any mapping, importing through an inbound one and exporting through an outbound one. A push and a build refuse a line whose mapping doesn't fit, naming it, and `uniweb doctor` reports it |
| `channel` | `file`, `feed`, `email`, `http` or `hook` |
| `trigger` | `file` runs `manual`; `feed` runs `on_fetch`; `email` and `http` run `on_create`, `on_match`, `on_change` (once for each change a person makes) or `manual`; `hook` runs `on_event`, once for each event the other system posts to it |
| `label` | its name; the id when absent. The id is lowercase letters, digits and dashes |
| `filter` | which entries it acts on, `{ where: … }` in the language of [queries](./queries.md) |
| `settings` | `hook` only: how the other system signs its events, which every backend of your solution shares. `signature` is `standard_webhooks`, the default, or `hmac_sha256`: the base64 HMAC-SHA256 of each event's body, in the header `signature_header` names, with the event's id in the header `id_header` names. A build and `uniweb doctor` check that it is a map on a `hook` line; a push refuses a setting the backend doesn't read, naming it |
| `enabled` | `true` starts a `file` or `feed` integration switched on, or an `http` one that names a `vendor`. Leave it out for `email` and other `http` lines: the site's owner gives their address in the Solution Owner Console and switches them on there. A `hook` takes no `enabled` at all: it starts switched off, and its owner switches it on there once its signing key is set |
| `reply` | `http` only: an inbound `document` or `list` mapping, named as `mapping` is, through which the endpoint's answer is written back ([Mappings § An `http` reply](./mappings.md#an-http-reply): a `list` reply takes no `path`). A push and a build refuse one that goes out or is a `set` |
| `reply_about` | with a `reply` that writes a list of entries: the field of the reply's type (`section.field`, such as `identity.submission`) that the backend fills with the entry it sent. Nothing in it is a type, so it is sent as written |
| `requires_role` | only on an integration a person runs, a `file` line or an `email` or `http` line that runs `manual`: the role a member needs to run it, `system_admin`, `unit_admin`, `content_editor`, `content_reader` or `user`. Absent, every member may run it |
| `vendor` | `http` only: a function the platform runs in place of an address, `'@/courses#grade'`: a compute file the site's foundations carry, named as `mapping` is, then `#` and the function it exports. See [Compute Functions](../web-apps/compute-functions.md) |

A `hook` integration is the other way in: it has an address of its own on the site's backend, where
the other system posts its events, and each event is written through the line's mapping, an inbound
`list` mapping. It starts switched off: in the Solution Owner Console its owner gives the key the
other system signs its events with, and then switches it on. By default the other system signs as
Standard Webhooks do, with a key in their form (`whsec_` and base64), which the owner can also have
the backend make, shown once. A system that signs another way is named on the line by its
`settings`, since it signs the same way for every backend of your solution, and its key is then the
one that system gives:

```yaml
integrations:
  stock-arrivals: { label: Arrivals from inventory, mapping: '@/stock-arrivals', channel: hook, trigger: on_event }
  shop-products:
    label: Products from Shopify
    mapping: '@/shopify-product'
    channel: hook
    trigger: on_event
    settings: { signature: hmac_sha256, signature_header: X-Shopify-Hmac-Sha256, id_header: X-Shopify-Webhook-Id }
```

An address, a URL or a key is never the file's: any other key on a line is refused.

A blueprint line ships an integration preinstalled. Once the backend has started, its
administrators add and remove integrations themselves in the Solution Owner Console. When it runs,
an integration acts as an account of its own, holding what its mappings need, so no `access` line
names it.

## When it applies

Once, when an engine is started for the site. That can be the site's own engine, the engine of a
site copied from it when it is a template, or an engine started again after the site's was
destroyed. So send the file before the engine is bought. A first `uniweb publish` does, since it
sends the site before it asks for the payment; an engine bought in Uniweb App before that starts
without the file.

After that, the site's owner changes these settings in the Solution Owner Console, and
those changes are what the engine holds. An edited file is still checked and carried with each
push and pull, but it reaches no backend that is already running. Once the site's backend has
started, `uniweb push` and `uniweb publish` say so when they send a changed file, and
`uniweb status` says it too.

## What is checked, and where

- **A build, a push and `uniweb doctor` refuse a file that isn't a blueprint**, naming the key.
  That includes an unknown key, a level other than `read` or `edit` (or a team's `admin`), a team the file doesn't found
  and a public query without `whole`. A push carrying one is refused whole, content included.
- **A type or a mapping none of the site's foundations declares only warns.** A backend started
  for the site leaves that line out, and the publish that started it says so.
- **`where`, `sort` and `limit` are the backend's to judge**, against the types as it holds them.
  A public query it can't serve is left out the same way, and named.
- `blueprint.yml` needs `site.yml` to name the `backend` service. The blueprint is a file of its
  own: a `blueprint` key under `services.backend` is refused.

A static build carries nothing of the file, since there is no backend to start. A pull writes it
back to `blueprint.yml`, never into `site.yml`, and a pull of what you pushed changes no file.

## In `uniweb dev`

The engine on your machine, its Developer Edition, starts from the blueprint as a live
engine does: every type closed until the blueprint opens it, with its sign-up mode and its teams.
`uniweb dev` sends it `blueprint.yml` the first time it serves the site, and the engine takes it
once. After that, change a setting in the engine's Solution Owner Console, or start the engine over with
`uniweb engine reset`. Who is in each team is set there too, since the file never names people.
To see the entries the blueprint opens to visitors, name the engine's records beside its API in
`$devBackend` ([Testing a Web App Locally](../web-apps/testing-locally.md)).

Two templates are worked examples. In [`app`](../web-apps/the-app-template.md), any member adds
repairs, the staff add the replies and the notices, and visitors read the notices. In `conference`,
the organiser adds the programme's tracks, every member reads them, and each attendee keeps their
own attendance:

```bash
npx uniweb@latest create my-app --template app
npx uniweb@latest create my-event --template conference
```

## See also

- [Site Configuration](./site-configuration.md#accounts) — the `backend` service, and `$devBackend`
- [Building a Solution](../web-apps/building-a-solution.md) — a site whose members sign in, step by step
- [Testing a Web App Locally](../web-apps/testing-locally.md) — the engine's Developer Edition, and the site as published
- [Data Schemas](../development/data-schemas.md) — the types a blueprint and a mapping name
