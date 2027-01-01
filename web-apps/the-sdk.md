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
engine on your machine: `uniweb create` sets one up for a project made from a web app's template,
such as [`app`](./the-app-template.md), `uniweb engine setup` for one you have, and `uniweb dev`
serves your site against it. `uniweb dev --published` runs your working
copy against a published site's own engine. [Testing a Web App Locally](./testing-locally.md)
covers both.

---

## The app, on its page's addresses

A site's signed-in part is one app: one section type that is a React application, on a page the
site chooses that owns the path below it (`subroutes: true`,
[Page Configuration](../reference/page-configuration.md#a-pages-own-addresses-subroutes)). Its
params configure it, its content gives its name and its words, and its screens are its states,
drawn with kit's `Subroutes`
([Kit Reference](../reference/kit-reference.md#usesubroute-subroutes-and-subroutelink)). No author
composes its parts.

The section type is what an author sees of it. It reads what they wrote, and hands it to the app as
ordinary props:

```jsx
// sections/App/index.jsx
import { onDemand } from '@uniweb/kit'

const App = onDemand(() => import('../../app/App.jsx'), { waiting: Waiting, failed: DidntArrive })

export default function AppSection({ content }) {
  return <App title={content.title} words={content.data.words} />
}
```

The app is a React application, in plain components that know nothing of sections:

```jsx
// app/App.jsx
import { Subroutes } from '@uniweb/kit'
import { SignedIn, SignedOut } from '@uniweb/sdk'

export default function App({ title, words }) {
  return (
    <>
      <SignedOut><SignInForm title={title} words={words} /></SignedOut>
      <SignedIn>
        <Subroutes
          routes={{
            '/': <Overview />,
            '/members': Members,
            '/members/:id': <Member words={words} />,
          }}
        />
      </SignedIn>
    </>
  )
}
```

Kit's `onDemand`
([Loading a component on demand](../development/component-patterns.md#loading-a-component-on-demand))
keeps the app out of your public pages: the browser fetches it when someone opens the app's page.
[The App Template](./the-app-template.md) is a whole app built this way, to start from.

A visit's first view shows the app loading, and the browser then draws it for whoever is there. A
page below the app's page keeps its own address, so a help page at `/board/help` stays a page the
site's authors write.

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

**Leave it to the SDK to keep a list current.** What a member reads is kept for their visit, so a
screen they go back to is there at once. Other people add entries meanwhile, so a list is read again
as someone comes back to it, and shows what it had until the answer lands, with `refreshing: true`:
no timer, and no button to reload it. One entry, `useEntity`, stays as it was read, and its
`refresh()` reads it again.

**Finish the links the engine mails where they land.** A sign-up's confirmation, a sign-in link
and a password reset each arrive as a link to the site's home page, a token in the address. A
component the home page renders — a header or a layout is on every page — calls `useMailedLink()`,
which says which step the link came for. A confirmation finishes at once; a sign-in waits for the
person's click, and a reset for the new password, since whatever opens a link first, a mail
scanner included, would spend it. An invitation sent to an address with no account comes the same
way, and is taken up once the person signs in. The answer's `from` is the page they asked for the
link on, when they open it in the same browser, so your site can take them back to where they were.

**Let people sign in the way the owner offers.** `useSignInOptions()` says which ways the site
offers: a password, a code the engine mails, a provider such as Google or Microsoft. For a
provider, `useSignIn().withProvider(id)` leaves for its sign-in and comes back to the page, which
then says how it went.

**Let an administrator act only after confirming it is them.** On a site, an administrator
reads what their role reaches and changes nothing through it until they confirm who they are, by
their password or a code the engine mails them; then, for a while, they act through the role.
`useElevation()` says whether to offer that, does it, and says until when it lasts — draw the
controls that remove or change other people's content from it, and ask each entry what the viewer
may do to it. Ask for it where they act: `run(() => deleteEntity({ uuid }), 'Delete the course')`
does it at once for someone who has confirmed, and otherwise keeps it, with `asking` for your dialog
to open on, until they have. It asks whoever holds a role, whatever they are about to do, so where an
entry may be their own, ask `mayDo` first, as below, and call `run` only when it says they must confirm.

**Offer each action only to who it will succeed for.** `useMayCreate({ schemas })` says
whether the viewer may create an entry of each type, and `mayDo(entry, 'edit')` what they
may do to one entry — now, once they confirm it is them, or not — so *New course* shows to
the teachers and *Grade* to whoever may change a submission. Ask; never guess from roles.

**Let members write rich text with the editor that writes what is stored.**
`@uniweb/sdk/rich-text` gives a TipTap editor whose document model is the framework's stored
rich-text vocabulary, so nothing a member writes is lost on save, and a text written anywhere
else loads whole. It underlines, raises and lowers text, for CO₂ and m², and `richTextLength(doc)`
counts a text as a field's `max_length` does, for a counter that says what a save will. Your
toolbar draws it, in your words. Put your editor in a file of its own and load it with kit's
[`onDemand`](../reference/kit-reference.md#ondemand), since only someone writing needs it.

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
engine's access gives them, and visitors read the blueprint's public queries, less the drafts. A page
the host had already rendered can still show the entry for a few minutes, so don't promise members
that it disappears at once.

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

**Call people by the name they gave.** `nameOf(person)` is that name, else their handle, for the
member signed in, an entry's owner, or anyone else a row names. An account's `username` is what it
signs in by, and no name to show.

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

An amount is in the currency's smallest unit, a cent or a yen, and `formatMoney(price, currency)`
writes it in the page's language.

**Give people what you don't sell them.** Whoever administers an entry can give it to someone, for
good or until a day: a membership to a member who paid by cheque, a course to a colleague.
`useHolders({ schema, uuid })` lists everyone who holds it, bought or given, and its `give` and `end`
change that. A gift to an address nobody has signed up with waits for whoever signs up with it, in
`useGiftOffers`. `messageHolders` writes to everyone who holds an entry, in their inbox and by email.

**Show staff what was done, and what was paid.** `useChanges()` reads who added, changed or deleted
an entry, and who gave one to whom, for whoever administers its type. `usePayments()` reads the
payments the store took, for the team the blueprint gives them to. Both open once the person confirms
it is them, so offer `useElevation` where they answer `forbidden`.

**Show the prices to everyone.** A visitor who isn't signed in sees the store's prices
through a site query on the store's catalog, `@uniweb/catalog`, which the site's
`blueprint.yml` opens to visitors (`publicQueries`). A section that declares it receives each
catalog with its offerings and prices, and the first page a visit lands on already shows them.
Leave out an offering that says `on_sale: false`: the owner has switched it off, and only the
signed-in store leaves those out itself.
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

**The app's own page is the exception.** Nothing else is on it, so whoever follows a link there
would find it empty. Show the page's title and text, and a line that says signing in isn't open, in
words the page can change.

This is what lets one foundation serve a marketing site and a members' portal without a flag:
the components that need a session are simply not rendered on the site that has none.

### An engine that can't be reached

A site that has an engine can still fail to reach it, while it's being updated, say, or after it was
stopped. `isBackendEnabled()` answers whether the site has one, not whether it answers now, so it stays
`true`. `useSession()` is the one that knows: the visitor is `anonymous`, and `error` says why.

```jsx
const { status, error, refresh } = useSession()
if (error) return <CantBeReached onRetry={refresh} />   // error.kind === 'unavailable'
if (status === 'anonymous') return <SignIn />
```

Ask it on the app's own page, before the sign-in form, which would fail the same way. Say that the app
can't be reached right now, in words the page can change, and offer to try again. A read answers
`absent` meanwhile, as it does for any visitor who isn't signed in. Your public sections need nothing:
they draw what they draw for a visitor.

---

## See also

- [The App Template](./the-app-template.md) — a working web app to start from, and how its code is put together
- [The Application Engine](./the-application-engine.md) — what the engine gives a site, and where your logic runs
- [Building a Solution](./building-a-solution.md) — the parts of a site that is also an app, step by step
- [An Agent for Your Members](./an-agent-for-members.md) — the site's agent, with your foundation's tools
- [Testing a Web App Locally](./testing-locally.md) — the engine's Developer Edition, and the site as published
- **[`@uniweb/sdk`](https://www.npmjs.com/package/@uniweb/sdk)** — the SDK's own reference, in full
- [Data Sources](../development/data-sources.md) — content, which is a different problem
- [Site Configuration](../reference/site-configuration.md#accounts) — `services.backend`, and `$devBackend:` for an engine on your machine
