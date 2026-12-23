---
description: "A solution is a site that is also a web app: public pages, and an app for its members and the people who run it, in one foundation on the Application Engine."
---

# Building a Solution

A **solution** is a site that is also a web app. Visitors read its public pages. Its members sign in to an app of its own — a learner's courses, a client's orders — where the people who run it also work, in an admin area made for what it does. All of it is built in one foundation, on the site's own [Application Engine](./the-application-engine.md): the `backend` service under `services:`.

You don't write the server. Accounts, sign-in, roles, each member's entries and who may read them, a store, an inbox, and integrations with other systems are already there in the engine. Your foundation declares what the app needs and draws every screen people use.

> **Audience:** developers, and the agents working for them, building a site where people sign in. [The SDK](./the-sdk.md) covers `@uniweb/sdk` itself; this page puts the parts of a solution together.

---

## The four parts

| part | who uses it | what it is |
|---|---|---|
| **Public pages** | visitors, signed in or not | section types an author composes, as on any site; records the site shows; forms a visitor fills with no account |
| **The members' area** | each kind of member: a learner, a client, an attendee | the screens of the site's app: one section type that is a React application, on a page whose addresses below it are its screens, reading and writing the member's own entries through [`@uniweb/sdk`](https://www.npmjs.com/package/@uniweb/sdk) |
| **Your admin area** | the people who run the solution: its instructors, its sales team, its staff | the app's screens for them, branded, in the solution's own words |
| **The Solution Owner Console** | the site's owner | the engine's own administration, the same for every solution |

**The app is one section type, and nobody composes its parts.** Its params configure it, its content gives its name and its words, and its screens are your components, each at an address of its own below the app's page. An author places the app on a page and writes its words; a screen is never a section type or a page of its own.

**Your admin area is the solution's; the Solution Owner Console is every solution's.** Build an admin area that speaks your solution's language and does its work: a course's roster and grading, a dealership's inventory and requests. Leave to the console what every solution has, done the same way for all of them: the site's payment account, the teams and who is in them, roles, an integration's address and keys, the store's offerings and coupons, with the types your solution sells listed first (`store.sells` in [`blueprint.yml`](../reference/blueprint.md#what-the-solution-sells)). A member the console admits reaches it from your site through its Admin link (`adminHref` from `useSession()`).

---

## The path, step by step

### 1. Name the roles

Start from the people, not the pages. Who comes to the site, and what does each one do? A course platform has visitors, learners, instructors and the owner; a dealership has shoppers, sales and service staff. List the screens each role needs, the ones it grows into included: a member's profile and settings, and where a mailed link lands.

### 2. Model the types, with their rules

Each kind of entry is a Model, written as a data schema: a course, a lesson, a submission. [The Entity Model](./the-entity-model.md) says what belongs in one Model and what gets a Model of its own; [Data Schemas](../development/data-schemas.md) has the syntax. The engine applies a schema's rules on every write, whatever the screen does, so put the rules there:

- `append_only` on a section that is added to and never edited, such as attendance;
- `readable_with: edit` on a reference, so the people who edit the course read every submission to it;
- `sold_with: true` on a reference, so whoever bought the course reads its lessons;
- `grantable: false` on a type whose entries are never shared one by one;
- `visitor_fills: true` on the fields a visitor with no account may fill.

### 3. Write the blueprint

`blueprint.yml`, beside `site.yml`, says how the site's engine starts ([Blueprint](../reference/blueprint.md)): who may sign up, the teams it founds, who adds entries of each type, who reads or edits all of them, what visitors who aren't signed in may read, and the integrations it starts with.

**Every type starts closed**: only the account that runs the site adds entries of it. Open the types that need opening — the ones members create, and the ones a team keeps — and leave closed what only the owner writes. The blueprint applies once, when the engine starts; after that, the owner changes these settings in the Solution Owner Console.

### 4. Build the app

The members' area and your admin area are one app: a section type that declares `subroutes: true` in its `meta.js`, on a page that says `subroutes: true` in its `page.yml` and so owns the path below it. Every address below that page is one of the app's screens, which kit's `Subroutes` chooses ([The SDK § The app](./the-sdk.md#the-app-on-its-pages-addresses)):

```jsx
// app/App.jsx
<Subroutes
  routes={{ '/': <Courses />, '/courses/:id': <Course />, '/grading': <GradingQueue /> }}
  notFound={<NoSuchScreen />}
/>
```

Keep the section type small. It reads what the author wrote and hands it, as ordinary props, to an `App` component of yours. What is behind that component is a React application in a folder of its own, which knows nothing of sections. The section type imports it on demand, so your public pages don't carry it.

Its screens read and write through `@uniweb/sdk`:

- **The session:** `useSession`, sign-in and sign-up (`useSignIn`, `useSignUp`), through a provider the owner offers too (`useSignIn`'s `withProvider`), and the links the engine mails (`useMailedLink`).
- **Entries:** `useEntities` lists them, and finds those whose summary holds a member's words (`words`); `useEntity` reads one, and `useEntityWriter` writes it.
- **Sharing:** `useAccess` grants a person `read`, `edit` or `admin` on an entry, such as an instructor enrolling a student, and `useUnits` says where a new entry lands.
- **Units:** a unit's administrator staffs it, says who reads or edits a type's entries in it, and archives it when its use ends, a course at the end of its term (`useUnitStaff`, `useUnitEntryGrants`). The people they invite answer in `useInvitations`.
- **Acting for the solution:** an administrator acts through their role only after confirming it is them (`useElevation`). Draw your admin area's controls from what each entry says the viewer may do, since the engine decides.

Ask whether the site has an engine before drawing any of it: `isBackendEnabled()` from `@uniweb/kit`. The same foundation then also serves a site without one, where what needs the engine draws nothing, and the app's own page says that signing in isn't open.

### 5. If it sells

What a site sells is an entry of its engine, such as a course or a membership, which your admin area creates through the SDK or the owner adds. A file in `records/` can't be sold: it's the site's content, kept with its pages, and the engine never holds it. The owner sets what the site sells in the Solution Owner Console, and connects their own Stripe account there. Your section types draw the store and its checkout:

- `useStore` reads the store's offerings, and whether the viewer holds each. Its `buy` sends the buyer to the payment page, or takes a free offering at once.
- Its `stateOf` says what a Buy button draws from that one read (`offeringState` outside React).
- `useCoupon` previews a code the buyer types, with what it takes off or why it can't apply, and `buy` takes the code it accepted. The owner makes the codes in the Solution Owner Console; the field and its words are your section type's.
- `buy(offering, { inPage: true })` keeps the buyer on your page: the payment form opens in a frame you draw (kit's `Overlay`), and the store says when the offering is theirs.
- `useEntitlements` lists what a member holds, for a "My courses" page.
- A member cancels a subscription on the site, or takes the cancel back, through `useEntitlements`; `ends_at` says when their access ends.

And your admin area runs it:

- `useHolders` lists who holds an entry, for an instructor's roster or a club's members. Its `give` gives the entry to someone who paid another way, for good or until a day, and `end` takes that back.
- A gift to an address nobody has signed up with waits until someone does; `useGiftOffers` lists those waiting.
- `messageHolders` writes to everyone who holds an entry, in their inbox and by email.
- `usePayments` lists the payments the store took, for the team the blueprint gives them to ([Blueprint § Who reads a type's payments](../reference/blueprint.md#who-reads-a-types-payments)).
- `useChanges` lists who added, changed, deleted or gave an entry, for whoever administers its type.

A purchase, or a gift, gives read access to what an offering sells, and, through it, to what its `sold_with` references point to. The [`@uniweb/sdk` README](https://www.npmjs.com/package/@uniweb/sdk) has the details, under *Selling* and *Who holds an entry*.

### 6. Tell people what concerns them

The engine writes to each member's inbox: an entry someone shared with them, an invitation. `useNotifications` reads it — a badge with the unread count, and the rows when the member opens them.

### 7. Connect other systems

An integration moves entries of a type to or from another system, through one of your foundation's mappings: a catalog feed out, a lead in ([Blueprint § Integrations](../reference/blueprint.md#integrations)). One the owner set to run by hand is a button on your pages: `useIntegrations` lists those the member may run, `useImport` brings a vendor's file in after a preview, `exportFile` takes entries out to a file, and `useSendEntry` sends one entry now. Small logic, such as grading a quiz against an answer key a learner must never see, can be a [compute function](./compute-functions.md) your foundation ships, which the platform runs.

### 8. Work on your machine

Build against the real engine from the start. The engine's Developer Edition runs it on your machine: `uniweb create` sets one up for a site that asks for `backend` and has a blueprint, and `uniweb dev` sends it your blueprint and types and serves your site against it, so every type is closed until the blueprint opens it, each entry is its owner's, and `append_only` holds, as in production. Walk each role's screens with an account in that role, and check that each can do what it must. `uniweb dev --published` runs your working copy against a published site ([Testing a Web App Locally](./testing-locally.md)).

### 9. Publish, and hand over

`uniweb publish` takes the site live on Uniweb hosting, and the site's first publish with the `backend` service provisions its engine: a dedicated Application Engine deployment, with its own PostgreSQL database, started from its blueprint. Uniweb hosting and the engine are paid. The first time, the browser opens to the page where the site's owner pays.

Then the owner sets up what is theirs, in the Solution Owner Console: their payment account, the people in each team, roles, and an integration's address. None of it belongs in your files.

---

## Where to start

Start from the `app` template, a small solution that works: a repair workshop's site, whose members send in repairs and follow them, and whose staff answer them. It has the roles, the types, the blueprint, the app and an engine on your machine, so you replace its subject with yours one step at a time, with something that runs all along:

```bash
npx uniweb@latest create my-solution --template app
```

[The App Template](./the-app-template.md) walks through it, and says how to add the app to a site you already have.

The `conference` template is another one to read. Its members have no area of their own: what they do is on the public pages. An attendee marks the sessions they attend on the programme every visitor reads, and the organiser edits it in place.

```bash
npx uniweb@latest create my-event --template conference
```

---

## See also

- [The App Template](./the-app-template.md): a small solution to start from, and how its code is put together
- [The Application Engine](./the-application-engine.md): what the engine gives a site, and where your logic runs
- [The Entity Model](./the-entity-model.md): how to model a domain with Models and entities
- [The SDK](./the-sdk.md): `@uniweb/sdk`, and the habits a component needs
- [Testing a Web App Locally](./testing-locally.md): the engine's Developer Edition, and the site as published
- [Blueprint](../reference/blueprint.md): how a site's engine starts
- [Compute Functions](./compute-functions.md): small logic the platform runs for your foundation
- [Data Schemas](../development/data-schemas.md): the types, and the rules the engine holds
- [`@uniweb/sdk`](https://www.npmjs.com/package/@uniweb/sdk): the SDK, in full
- `uniweb guide backend`: the same, written for the agent building it
