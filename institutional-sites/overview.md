---
description: "Websites that show what an institution's people keep in its own Uniweb: a research hub, an experts' directory. What they are, and what differs."
---

# What Is an Institutional Site?

An institution, such as a university, can run a Uniweb of its own: Uniweb Academic, under the institution's name. Its people sign in with the account the institution gave them, and keep their profile, their projects, their groups, their publications and their articles there. What they make public, the institution's websites can show.

An **institutional site** is one of those websites: a research hub, where anyone finds who works on what; an experts' directory for journalists; a faculty's site with its people and their work. The people are its authors. There can be thousands of them, and nobody edits the site when one of them changes a line of their biography.

---

## Is this your case?

| You're building | Read |
|---|---|
| **a site that shows what an institution's people keep in its own Uniweb** | these pages |
| a site for a professor, a lab, a department or a school, whose content its authors write for that site | [Getting Started](../getting-started/quickstart.md). You need nothing from here: a person is a [`@std/person`](../reference/component-metadata.md#data) record |
| a website and web app whose own members sign in | [Web Apps](../web-apps/the-application-engine.md) |

---

## How it fits together

```mermaid
flowchart LR
  people["the institution's people"] --> app["its app, where each<br/>keeps their entries"]
  app --> store["the institution's Uniweb"]
  store -->|"what is public"| hub["a research hub"]
  store -->|"what is public"| experts["an experts' directory"]
  store -->|"what is public"| faculty["a faculty's site"]
```

- **The people write in the app,** not in your site. Each entry is public unless its owner makes it *Private*.
- **An administrator of the institution lets your site show them,** in the app, under *Admin* and then *Institutional sites*. It is one setting for each site, and the only step that isn't yours. Your next publish after it shows them.
- **Your site asks for them with [queries](../reference/queries.md),** as any site asks for its records. Its host answers with what is public at that moment.

What you build is what a visitor sees, and it is a Uniweb site like any other: a foundation with section types, pages composed in Markdown or in the app, a theme, languages. The accounts, the forms people fill in, who may see what, and the search are there already.

---

## What is different

| On most sites | Here |
|---|---|
| the site's records are files in `records/`, or entries its authors make in the app | the project holds none, and the site's authors edit none. A query names a type, and the entries are the institution's |
| you define the types, or use the `@std` ones | the types are given: [`@academic/profile`, `project`, `group`, `unit` and `publication`](./the-academic-types.md), and `@std/article`. They are the same at every institution, so one foundation can serve a hub, an experts' directory and several faculties |
| a page's address ends with a name you chose, `/team/ada` | an entry has no name of its own, only an identity, so its page is a [`[uuid]`](../reference/dynamic-routes.md) one |
| a list can load whole | a list is long: a section shows the first of it, and asks for the rest as a visitor chooses |
| a record changes when you or an author changes it | any of them changes at any time, and may stop being public. The site follows within minutes, with no publish |
| `uniweb dev` shows the site's records | it has none to show. [`uniweb dev --published`](./building-one.md#see-it-as-you-work) shows the institution's as you work |

---

## See Also

- [Building an Institutional Site](./building-one.md)
- [The Academic Types](./the-academic-types.md)
