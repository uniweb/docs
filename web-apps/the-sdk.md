---
description: "@uniweb/sdk is the SDK for a site's Application Engine: React hooks to sign members in, read and write their entries, share them and take payments."
---

# The SDK: `@uniweb/sdk`

`@uniweb/sdk`, the Solution Development Kit, is the SDK for a site's
[Application Engine](./the-application-engine.md). Your section types use it to sign members in,
read and write their entries, share them, take payments and show each member's inbox, as React
hooks. Your foundation writes no routes, tokens or fetch code: the SDK holds the engine's API, and
the engine's address comes from the site's host.

This page covers what a site declares, the habits a component needs, and how the same foundation
behaves on a site with no engine. To run it all on your machine, see
[Testing a Web App Locally](./testing-locally.md).

> **Audience:** foundation developers building components for signed-in members, and site
> developers wiring the engine up. A whole solution (public pages, a members' area and your own
> admin area) is put together in [Building a Solution](./building-a-solution.md).

---

## This is not the same as fetching data

Two different things are easy to confuse, and they have separate guides:

| | you want | read |
|---|---|---|
| **Content** | articles, team members, a product list — the same for every visitor, from the site's files or live from Uniweb App | [Data Sources](../development/data-sources.md) |
| **The site's Application Engine** — the `backend` service | accounts, sign-in, per-visitor data, things members create | **this guide** |

A site can have both, one, or neither. They are declared separately and nothing about one
implies the other.

---

## Declaring it

On a site you publish, one entry asks your host for the site's engine, the `backend` service:

```yaml
# site.yml
services:
  backend: true
```

On Uniweb hosting, the site's first publish with it provisions the engine: a dedicated Application
Engine deployment, with its own PostgreSQL database. `blueprint.yml`, beside `site.yml`, says how
it starts ([Blueprint](../reference/blueprint.md)).

The engine's address comes from your host, and components never read it. They ask
[`@uniweb/sdk`](https://www.npmjs.com/package/@uniweb/sdk), which reads it for them — so **the same
foundation works on a site with an engine and on a site without one**, with no branch in your
build. An engine you run yourself is an address instead — `backend: https://your-backend.example/_api`
under `services:` — and asks your host to leave its own off.

---

## Building before anything is live

You build against a real engine from the first screen. The engine's Developer Edition runs the full
engine on your machine: `uniweb create --template <a solution template>` sets one up for the
project, and `uniweb dev` serves your site against it. `uniweb dev --published` runs your working
copy against a published site's own engine. [Testing a Web App Locally](./testing-locally.md)
covers both.

---

## The app, on addresses of its own

A site's signed-in part is one app: one section type that is a React application, on a page the
site chooses. Its params configure it, its content gives its name and its words, and its screens
are your components. No author composes its parts.

The type declares it, and its page says it:

```js
// src/sections/Board/meta.js
export default { title: 'Board', app: true }
```

```yaml
# pages/board/page.yml
title: Board
app: true
```

That page answers every address below it that no page below it answers, and the app shows them as
its own screens: `/board/members/42` is the app's `/members/42`
([Page Configuration](../reference/page-configuration.md#a-web-apps-page-app)). The SDK takes it
from there:

```jsx
import { Text } from '@uniweb/kit'
import { AppLink, AppRoutes, SignedIn, SignedOut, useAppRoute } from '@uniweb/sdk'

export default function Board({ content }) {
  return (
    <>
      <SignedOut><SignInForm words={content} /></SignedOut>
      <SignedIn>
        <nav>
          <AppLink to="/"><Text as="span" text={content.title} /></AppLink>
          <AppLink to="/members"><Text as="span" text={content.items[0]?.title} /></AppLink>
        </nav>
        <AppRoutes
          routes={{
            '/': <Overview />,
            '/members': Members,
            '/members/:id': <Member words={content} />,
          }}
          fallback={<NoSuchScreen />}
        />
      </SignedIn>
    </>
  )
}

function Members() {
  const { navigate } = useAppRoute()
  // …a list whose rows open a member: navigate(`/members/${member.uuid}`)
}
```

- **`AppRoutes`** shows the screen whose pattern matches the app's address. A pattern is written in
  the site's route syntax, from the app's root: `:id` takes one segment, and a final `:path*` takes
  the rest. A static pattern wins over one with a parameter, then the order you write them in. What
  a pattern captures reaches the screen as props (`<Member id="42" words={content} />`), and
  `fallback` shows for an address no pattern matches.
- **`useAppRoute()`** gives the app's `path` (`/members/42`, decoded, and `/` at the page itself),
  `search`, `navigate(to, { replace })`, and `href(to)`, the full address for a copied link.
- **`AppLink`** is the site's own link to an app address, marked `aria-current="page"` where it
  names the screen shown.

Write every address from the app's root. The page's own address is added for you, in the reader's
language, so the app works wherever the site puts its page. The rest of an address is the app's,
and is never translated. Add no router of your own: the site's router owns the address, and these
give the app its part of it.

A visit's first view is prerendered at the page's own address, with the signed-in parts loading,
and the browser then shows the screen the address names. A page below the app's page keeps its own
address, so a help page at `/board/help` stays a page the site's authors write.

---

## Writing the components

The SDK's own README is the reference — sessions, `useEntities`, `useEntity`,
`useEntityWriter`, the `SignedIn` / `SignedOut` gates, and how concurrency and conflicts are
handled: **[`@uniweb/sdk`](https://www.npmjs.com/package/@uniweb/sdk)**.

Habits worth forming early, each of which the README explains in full:

**Ask whether the site has an engine before you draw.** It is a synchronous read of the site's own
configuration, not a probe:

```jsx
import { isBackendEnabled } from '@uniweb/kit'
if (!isBackendEnabled()) return <StaticVersion />
```

Every site service is asked the same way — `isSearchEnabled()`, `isSubmitEnabled()`,
`isTrackingEnabled()`, `isAssistantEnabled()`. One predicate per service, no arguments, and `false`
always means the same thing: draw nothing.

**Treat "nothing to read" and "nothing there" as different answers.** A read answers `absent`
when there is nothing this viewer may read: no engine, nobody signed in, or an entry that isn't
theirs to see. A list answers `ready` and empty when the engine answered and there is nothing.
Showing *"nothing yet"* for the first tells a visitor their content is missing when it was never
asked for.

**Finish the links the engine mails where they land.** A sign-up's confirmation, a sign-in link
and a password reset each arrive as a link to the site's home page, a token in the address. A
component the home page renders — a header or a layout is on every page — calls `useMailedLink()`,
which says which step the link came for. A confirmation finishes at once; a sign-in waits for the
person's click, and a reset for the new password, since whatever opens a link first, a mail
scanner included, would spend it. An invitation sent to an address with no account comes the same
way, and is taken up once the person signs in.

**Let people sign in the way the owner offers.** `useSignInOptions()` says which ways the site
offers: a password, a code the engine mails, a provider such as Google or Microsoft. For a
provider, `useSignIn().withProvider(id)` leaves for its sign-in and comes back to the page, which
then says how it went.

**Let an administrator act only after confirming it is them.** On a site, an administrator
reads what their role reaches and changes nothing through it until they confirm who they are, by
their password or a code the engine mails them; then, for a while, they act through the role.
`useElevation()` says whether to offer that, does it, and says until when it lasts — draw the
controls that remove or change other people's content from it, and ask each entry what the viewer
may do to it.

**Offer each action only to who it will succeed for.** `useMayCreate({ schemas })` says
whether the viewer may create an entry of each type, and `mayDo(entry, 'edit')` what they
may do to one entry — now, once they confirm it is them, or not — so *New course* shows to
the teachers and *Grade* to whoever may change a submission. Ask; never guess from roles.

**Let members write rich text with the editor that writes what is stored.**
`@uniweb/sdk/rich-text` gives a TipTap editor whose document model is the framework's stored
rich-text vocabulary, so nothing a member writes is lost on save, and a text written anywhere
else loads whole. It underlines, raises and lowers text, for CO₂ and m², and `richTextLength(doc)`
counts a text as a field's `max_length` does, for a counter that says what a save will. Your
toolbar draws it, in your words.

**Let people give access to what they own.** Whoever administers an entry — its owner, or
someone given `admin` on it — can grant other people `read`, `edit` or `admin` on it, and revoke
it. An instructor enrols students in a course this way; you name it as your solution
does — "enrolled", "course staff". `useAccess({ schema, uuid })` lists who holds what and grants
and revokes it; for everyone else it answers `forbidden`, the ordinary answer, so draw nothing.
A person is named by their handle or by an email address they have verified on the site. An
organization's entry goes only to its members, so each refusal comes with a reason your page words:
an address nobody there has verified, `ACCESS_REASON.emailReachesNoAccount` (their handle still
reaches a member), and someone outside the organization, `ACCESS_REASON.notAnOrgMember`. Given
access to an entry of no organization, an address that has no account yet is emailed an offer
instead, which waits among the entry's pending offers until someone signs in to claim it or it is
withdrawn. Withdrawing one that was claimed meanwhile is refused, `ACCESS_REASON.offerClaimed`:
whoever claimed it holds a grant now, revoked like any other.

**Let members keep an entry off the public pages.** A draft is left out of every public query,
whatever the blueprint opens of its type, while the members who may read it still do:
`setDraft(true)` on `useEntityWriter`, and `setDraft(false)` to show it again. Its row says
`disabled: true`. Whoever may delete an entry may make it a draft, its owner or someone given
`admin` on it, and `mayDo(entry, 'draft')` says whether the viewer may. One switch serves every
type, so no type needs a field of its own saying who may see an entry: members read what the
engine's access gives them, and visitors read the blueprint's public queries, less the drafts.

**Ask questions of what a member may read.** A list shows a type's entries newest first; a
question chooses them by what they hold. `useEntityQuery({ schema, where, sort })` answers the
entries the viewer may read that match it, in the language of a site's queries, a page at a time,
and `useItemQuery({ schema, section, where })` answers one section's items across them, such as the
lessons of every course a member may read, each saying the entry it is in. An answer is the
member's alone, so it is the way to a member's own reports; what visitors read is the site's public
queries.

**Land what a member creates where it belongs.** Everything a member creates lands at the
root of the organization the site's engine is founded with, unless the create names one of
its units — a department, a course. `useUnits()` lists the ones the viewer is placed in, and
`createEntity({ …, unit })` lands an entry in one.

**Let a unit's administrators run it.** Whoever administers a unit — a course's instructor —
staffs it, says who reads or edits a type's entries in it, and archives it when its use ends:
`useUnitStaff({ unit })` and `useUnitEntryGrants({ unit, schema })`, once they confirm it is them.
The people they invite answer in `useInvitations()`, drawn where a signed-in member lands.

**Make each new entry once.** A second click on *Add*, or a retry after an answer that never
came, makes a second entry, unless the create names the entry's own `uuid`. Make it with
`uuidv7()` when the person starts adding the entry, and pass it to every create of it: a repeat
then answers with the entry the first one made.

**Give members a form for their entries.** `useEntityForm({ schema, uuid })` makes the form for adding
or editing an entry from its type, as an `@std/form` definition, so your foundation draws it with the
same component it draws every form with. Its `save` checks the type's rules, puts each problem by its
field, and writes the entry.

**Let members upload their files.** `useUpload({ entity })` uploads what a member picked, for an
entry they can edit, and answers the address to store in it. Each file is prepared in the browser
first: a photo goes up as a smaller WebP, turned upright, and nothing goes up with the place it was
taken or the camera that took it.

**Sell what the site sells.** What it sells is an entry of the engine, one your code
creates through the SDK or the owner adds, never a file in `records/`, which the engine never
holds. The owner sets the store's offerings in the Solution Owner Console; `useStore()` reads them,
with whether the viewer holds each, and its `buy` sends the buyer to pay, opens the payment form in
the page with `inPage: true`, or takes a free offering at once. A purchase lets the buyer read what they bought. `useEntitlements()` lists what a member
holds, and lets a member cancel a subscription, or take the cancel back, on the site.

**Show the prices to everyone.** A visitor who isn't signed in sees the store's prices
through a site query on the store's catalog, `@uniweb/catalog`, which the site's
`blueprint.yml` opens to visitors (`publicQueries`). A section that declares it receives each
catalog with its offerings and prices, and the first page a visit lands on already shows them.
It needs the site's engine and its live records.

**Run the owner's integrations from a page.** An integration the owner set to run by hand —
a vendor's file to import, entries to export, an entry to send to another system now — is a
button you draw from `useIntegrations()`, which lists only those the member may run. Each run acts
as the member.

**Tell a member what concerns them.** `useNotifications()` reads their inbox: the unread
count for a badge, and the rows — such as an entry shared with them — when they open it.

**Give members an agent for their work.** Where the owner turns it on, `useAgent()` keeps a
member's conversation with the site's agent, and runs the tools your foundation declares in
`src/tools/` in the page, as the member, so the agent can do nothing they couldn't.
`@uniweb/sdk/agent-panel` draws the conversation ready-made, in your site's theme and your words
([An Agent for Your Members](./an-agent-for-members.md)).

**Build your own admin area; leave the rest to the Solution Owner Console.** The people who run
your solution work in an admin area you build, screens of your app in its own words. The engine's own administration —
the Solution Owner Console, the same for every solution — keeps what every solution has: the
payment account, the teams and who is in them, roles, coupons. Its link is `adminHref` from
`useSession()`.

---

## A site without an engine

Remove `backend` from `services:` and the site still works. `isBackendEnabled()` answers `false`, and the features that need the engine **disappear rather than break**.

⛔ **When the answer is no, draw nothing** — not a disabled button, not an explanation. A
visitor has no stake in which services the operator set up, and *"sign-in is unavailable"*
reads like a breakage when it is simply a feature this site does not have.

This is what lets one foundation serve a marketing site and a members' portal without a flag:
the components that need a session are simply not rendered on the site that has none.

---

## See also

- [The Application Engine](./the-application-engine.md) — what the engine gives a site, and where your logic runs
- [Building a Solution](./building-a-solution.md) — the parts of a site that is also an app, step by step
- [An Agent for Your Members](./an-agent-for-members.md) — the site's agent, with your foundation's tools
- [Testing a Web App Locally](./testing-locally.md) — the engine's Developer Edition, and the site as published
- **[`@uniweb/sdk`](https://www.npmjs.com/package/@uniweb/sdk)** — the SDK's own reference, in full
- [Data Sources](../development/data-sources.md) — content, which is a different problem
- [Site Configuration](../reference/site-configuration.md#accounts) — `services.backend`, and `$devBackend:` for an engine on your machine
