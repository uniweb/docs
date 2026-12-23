---
description: "A working web app to start from: a public site and its members' app in one project, how its code is put together, and how to make it yours."
---

# The App Template

`app` is a small web app, finished. It is the site of a repair workshop: anyone reads its pages, members send in what's broken and follow its repair, and the staff answer them and write notices for everyone. It is one project, on one domain, and all of it runs on your machine.

Start from it when you're building a web app, or read it to see how the parts fit.

> **Audience:** developers, and the agents working for them. The page assumes React, and says what is particular to Uniweb as it comes up.

---

## Start it

```bash
npx uniweb@latest create my-app --template app
cd my-app
npm install
npx uniweb dev
```

`create` makes the project, then gives it an [Application Engine](./the-application-engine.md) on your machine, the backend its members sign in to. The engine needs Docker, or Apple's `container` on macOS 26 and later, and your sign-in to Uniweb ([Testing a Web App Locally](./testing-locally.md)). Until there is one, the site runs and its public pages are complete, while its members' page says that signing in isn't open. `npx uniweb engine setup` adds the engine when you're ready.

With an agent, name the template in the prompt's command:

```text
Build a website or web app with Uniweb.
Start with `npx uniweb@latest start --template app`

I want to build: [describe your web app]
```

---

## Use it before you read it

Go through it once as each of the people it is for:

1. **A visitor** opens the home page, which says what the workshop does and shows its latest notices.
2. **A member** follows *Send in a repair*. They sign in with a code sent to their address, say their name, and are on the form they asked for, at `/members/new`. The engine on your machine mails nobody: `npx uniweb engine guide` says where it keeps the messages, the code among them.
3. **The staff** open the same address, `/members`, and find a workbench: every repair, by where it stands, with the ones nobody has answered first. To see it, open the link `npx uniweb engine status` prints. It signs you in as the site's owner, who may do all that the staff may, and it holds on your site too, at the `localhost` address `uniweb dev` prints. Answer a repair, and write a notice.
4. **The member** then sees where the repair stands, and **the visitor** reads the notice.

---

## How it is put together

```mermaid
flowchart LR
  page["pages/members<br/>subroutes: true"] --> section["sections/App<br/>one section type"]
  section -- "title, text, words" --> app["app/App.jsx"]
  app --> signin["app/sign-in/"]
  app --> screens["app/screens/"]
  app -. "fetched for the staff" .-> staff["app/staff/"]
```

| in the foundation, `src/` | |
|---|---|
| `sections/` | the section types an author places on pages. `App` is the whole app, as an author sees it |
| `app/` | the app: a React application, in plain components. Its `README.md` is the map |
| `components/` | what the section types and the app both draw with |
| `schemas/` | the types of what members and staff write |

| in the site, `site/` | |
|---|---|
| `pages/` | the public pages, and the one page the app is on |
| `blueprint.yml` | how the site's engine starts: who may join, and who adds and reads each type |
| `queries.yml`, `records/` | what visitors read: a query for the notices, and one notice kept as a file |

### The page gives the app its addresses

`pages/members/page.yml` says `subroutes: true`, so every address below `/members` is that page, and the rest of the address names one of the app's screens ([Page Configuration](../reference/page-configuration.md#a-pages-own-addresses-subroutes)). The page holds one section:

```markdown
---
type: App
---

# Your repairs

Send in something broken, follow its repair, and see when it's ready to collect.
```

The file is `app.md`. A number at the front of a name, as in `1-hero.md`, orders the sections of a page that has several, so a page with one section has nothing to number.

### The section type is the app's front desk

`App` does what any [front desk](../development/component-patterns.md#the-front-desk-pattern) does. It reads what the author wrote, turns it into ordinary props, and gives the app the room it has on the page:

```jsx
// src/sections/App/index.jsx
const App = onDemand(() => import('../../app/App.jsx'), { waiting: Waiting, failed: DidntArrive })

export default function AppSection({ content }) {
  const { title, paragraphs, data } = content
  const words = Object.fromEntries(
    Object.entries(LABELS).map(([group, labels]) => [group, { ...labels, ...data[group] }]),
  )

  return (
    <div className="mx-auto max-w-(--max-content-width) px-6 py-10 lg:py-16">
      {isBackendEnabled() ? (
        <WordsProvider value={words}>
          <App title={title} text={paragraphs} />
        </WordsProvider>
      ) : (
        <Door title={title} text={paragraphs}>
          <p className="text-subtle">{words.signIn.notOpen}</p>
        </Door>
      )}
    </div>
  )
}
```

A section type takes its name from its directory, `sections/App/`, so the function in it can have another, and `App` is left for the app. That is all the app has to do with Uniweb's section types. An author places a section of this type, names it and words it, and never meets the app's parts. You get a React application with no section types in it, whose components take the props you give them.

### The app says who comes in, and what each address shows

```jsx
// src/app/App.jsx
export default function App({ title, text }) {
  return (
    <Entrance title={title} text={text}>
      <Screens />
    </Entrance>
  )
}
```

`Entrance` is the one place that deals with whoever isn't signed in. It draws the sign-in at the address they asked for, so a member who follows a link to a repair signs in there and is on that repair. The mail that brings the code also holds a link that signs them in. It opens the site's home page, and the template's `Header` takes whoever follows it on to the screen they asked for it on. No screen asks who is there, because none is drawn until someone is.

`Screens` maps addresses to screens with kit's `Subroutes`. What an address captures arrives as a prop:

```jsx
<Subroutes
  routes={{
    '/': staff ? <Workbench /> : <Repairs />,
    '/new': <NewRepair />,
    '/repairs/:id': <Repair staff={staff} />,   // drawn with id="…"
    '/account': <Account />,
    // …the staff's, when they are the staff
  }}
  notFound={<NoSuchScreen />}
/>
```

---

## What loads, and when

Most people who open the site read its public pages and never sign in, so those pages don't carry the app. Its section type names it with a dynamic import, and the browser fetches that file when someone opens the members' page. It is about 32 KB compressed, more than all the code a public page of this site runs from the foundation.

`App.jsx` does the same with the staff's screens, which no member downloads. Both name their files with kit's [`onDemand`](../reference/kit-reference.md#ondemand), which draws `Waiting` until a file is there, and `DidntArrive` when it doesn't come:

```jsx
// src/app/App.jsx
const states = { waiting: Waiting, failed: DidntArrive }
const Workbench = onDemand(() => import('./staff/Workbench.jsx'), states)
```

`DidntArrive`, in `parts/States.jsx`, says so and offers two ways on. Trying again fetches the file where it stands, so what someone typed elsewhere on the page is still there. Loading the page again is for a site that has changed since they opened it, whose old file is gone.

Split where the people split. Each split costs a wait the first time someone goes there, so a screen every member opens belongs in the app's own file.

There is one consequence to plan for. A static build, and a host that renders the first page of a visit, draw `Waiting`, and the browser draws the app. For an app behind a sign-in that is right, since nobody is signed in until the browser says so. Never put behind it what a search engine should read.

---

## What the engine holds

| type | who writes it | who reads it |
|---|---|---|
| `repair` | a member | that member, and the staff |
| `repair-reply` | the staff | the staff, and the member whose repair it is about |
| `workshop-notice` | the staff | everyone, signed in or not |

The types are in `schemas/`, and `blueprint.yml` says who adds and reads each:

```yaml
access:
  '@/repair': { add: open, all: { staff: read } }
  '@/repair-reply': { add: [staff], all: { staff: read } }
  '@/workshop-notice': { add: [staff], all: { staff: admin } }

publicQueries:
  '@/workshop-notice': { whole: false, sort: date desc, limit: 20 }
```

**A reply is an entry of its own**, not a field of the repair, because someone else writes it. An entry is its owner's to change, so a status kept on the repair would be the member's to set. Where a repair stands is what its latest reply says. The reply's reference to the repair says `readable_with: read`, so whoever may read a repair may read its replies, and no code grants anything.

**Visitors read the notices through a public query.** The home page has a section of type `Notices`, which asks for the query `notices` and receives records, as it would from files: what the staff wrote in the app, and the one kept in `records/`. Its section type draws them all alike. Taking a notice down makes it a draft, which no public query answers, so no type needs a field that says who may see it.

---

## Habits worth copying

**Ask what someone may do, never who they are.** The staff are whoever may reply to a repair:

```jsx
// src/app/staff/useStaff.js
const asked = useMayCreate({ schemas: [REPLY] })
return { ...asked, staff: asked.types[REPLY] === 'now' }
```

The engine decides on every write, whatever a screen shows. Asking it first means a screen never offers what would be refused, and the day the owner lets another team reply, no code changes.

**Let the type make the form.** `EntityForm` draws a field for each one the type declares, with its label, its choices and its rules. Adding a field to a schema adds it to the form, and the engine holds the same rule the form shows.

**Settle a read before you draw it.** An answer can be on its way, refused or failed, and every screen starts the same way: `if (repair.status !== 'ready') return <Unanswered read={repair} />`. What follows needs no checks. `App.jsx` does the same with `useStaff`, so one of the staff whose connection dropped is told that, and isn't shown the members' screens instead.

**Word every failure.** The SDK gives each one a `kind`, and often a `reason`, and one component turns them into words for the reader. Its `detail` is for you, so no screen shows it.

**Keep the words out of the code.** Every word the app says is in `labels.js`, by screen, and `meta.js` declares each group. A page rewrites or translates any of them in its content:

````markdown
```yaml:menu
repairs: My repairs
```
````

**Draw what people wrote as text.** `{brief.item}` is safe whatever a member typed. Kit's `P` and `H1` draw markup, and are for what the page's author wrote.

---

## Make it yours

The workshop is the example. Keep the shape, and replace the subject:

1. **Name who comes, and what each of them does.** The template has visitors, members and staff. [Building a Solution](./building-a-solution.md) starts from the same question.
2. **Write your types** in `schemas/`, and name them in `app/types.js`. Give a type of its own to what someone else writes, or to what other people may read ([The Entity Model](./the-entity-model.md)).
3. **Say who adds and reads each** in `blueprint.yml`. An engine takes the file once, so start the one on your machine over with `npx uniweb engine reset --yes`, which deletes its test members and entries.
4. **Rewrite the screens** in `app/screens/` and `app/staff/`, with their addresses and menu in `App.jsx`. `sign-in/` and `parts/` stay as they are.
5. **Rewrite the public pages** in `site/pages/`, and the look in `theme.yml`. The app draws with the same colors and fonts, so it follows.

Then walk it as each of those people, as you did above. When it's ready, `npx uniweb publish` takes the site live on Uniweb hosting, with an engine of its own.

### Add the app to a site you have

A website can grow an app at any time, in the same project. Bring the template beside your site to copy from, then delete it:

```bash
npx uniweb add project workshop --from app
```

1. Install `@uniweb/sdk` in your foundation, and copy `app/`, `sections/App/`, `schemas/` and the files of `components/` they use.
2. Add a page with `subroutes: true` in its `page.yml` and one section, `type: App`.
3. Ask for the engine, with `backend: true` under `services:` in `site.yml`, and copy `blueprint.yml` beside it.
4. Link to the page from your header, which also passes the links the engine mails on to the app, as the template's `Header` does.
5. Run `npx uniweb engine setup`, then `npx uniweb dev`.

---

## See also

- [Building a Solution](./building-a-solution.md): the parts of a site that is also an app, from its roles to its first publish
- [The SDK](./the-sdk.md): `@uniweb/sdk`, and the habits a component needs
- [The Entity Model](./the-entity-model.md): what belongs in one type, and what gets its own
- [Testing a Web App Locally](./testing-locally.md): the engine on your machine, and the site as published
- [Component Patterns](../development/component-patterns.md): the front desk, and how a foundation is organized
- [Blueprint](../reference/blueprint.md): everything `blueprint.yml` may say
