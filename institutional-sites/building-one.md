---
description: "Build a research hub on an institution's own entries: its queries, lists that visitors narrow, a page for each person, links, search and going live."
---

# Building an Institutional Site

You are building a research hub, and what it shows is already written: 2,000 people keep it up to date in their institution's app. Your part is what a visitor sees of it. This guide goes from the site's queries to going live, with the parts that [these sites](./overview.md) have of their own.

> **Audience:** foundation developers who have built a Uniweb site before. If this is your first, start with the [Quickstart](../getting-started/quickstart.md).

Before you start, ask the institution for two things: an account in its Uniweb, and the name of an administrator there, who [turns your site on](#see-it-as-you-work) once.

---

## Ask for the entries

A query names a type. There is no `records/` directory: the entries are the institution's.

```yaml
# queries.yml
people:
  schema: '@academic/profile'
  sort: family_name
projects:
  schema: '@academic/project'
  sort: start_date desc
groups:
  schema: '@academic/group'
  sort: name
units:
  schema: '@academic/unit'
  sort: name
publications:
  schema: '@academic/publication'
  sort: date desc
articles:
  schema: '@std/article'
  sort: date desc
```

```yaml
# site.yml
services:
  records: true       # the site's records, live
  search: true
```

One query for each type is enough. A section takes what it needs from it, with a condition, an order and a limit of its own, and an entry's link leads to the page of its query. A build notes that these queries match no records, because your project holds no files of them. Here that is as it should be.

---

## A list a visitor narrows

No page should ask for everybody. A section shows the first entries and asks for more as a visitor chooses, with [`useRecords`](../reference/kit-reference.md#userecords):

```markdown
<!-- pages/people/1-list.md -->
---
type: People
fetch:
  - { query: people, limit: 24 }
  - { query: units }
---

# People
```

```jsx
// src/sections/People/index.jsx
// its meta.js: data: { people: '@academic/profile', units: '@academic/unit' }
import { Link, usePageState, useRecords } from '@uniweb/kit'
import { inUnit, nameOf, withWords } from '#utils/entries.js'

export default function People({ content, block }) {
  const [name, setName] = usePageState('people:name', '')
  const [unit, setUnit] = usePageState('people:unit', '')

  const { records, loading, next, more } = useRecords({
    block,
    key: 'people',
    where: { ...withWords(name, ['first_name', 'family_name']), ...inUnit(unit, ['unit', 'second_unit']) },
  })

  return (
    <>
      <input type="search" value={name} onChange={(e) => setName(e.target.value)} aria-label="Name" />
      <UnitPicker units={content.data.units} value={unit} onChange={setUnit} />
      <ul aria-busy={loading}>
        {(records ?? []).map((person) => (
          <li key={person.$uuid}>
            <Link href={person.$route}>{nameOf(person)}</Link>
            <p>{[person.position_title, person.unit?.brief?.name].filter(Boolean).join(', ')}</p>
          </li>
        ))}
      </ul>
      {next && <button onClick={more}>Show more people</button>}
    </>
  )
}
```

`UnitPicker` is yours: a `<select>` of the units, whose empty choice is everyone. The two conditions, which every list of these types can share:

```js
// src/utils/entries.js
export const nameOf = (person) => [person?.first_name, person?.middle_name, person?.family_name].filter(Boolean).join(' ')

/** Every word somebody typed, each in one of the fields: "ana roy" finds Ana Roy and Roy, Ana. */
export function withWords(text, fields) {
  const words = text.trim().split(/\s+/).filter(Boolean)
  return words.length ? { and: words.map((word) => ({ or: fields.map((field) => ({ [field]: { contains: word } })) })) } : {}
}

/** What belongs to a unit: to it, or to a department in it. */
export const inUnit = (uuid, fields) =>
  uuid ? { or: fields.flatMap((field) => [{ [`${field}.entity`]: uuid }, { [`${field}.brief.parent.entity`]: uuid }]) } : {}
```

- **A faculty means its departments too.** A person belongs to a department, and the department to a faculty, so `inUnit` asks for either.
- **Accents don't matter:** `cote` finds *Côté*.
- **An order takes one field.** People sorted by `family_name` come in no order within one family name.
- **A publication's authors are names in a list,** where `contains` means a whole one. Use `starts_with` and `ends_with`: *boateng* then finds *Ama Boateng*.

---

## The page about one entry

An entry has an identity and no name, so its page's directory is `[uuid]`. Compose it like any page: the entry first, then a section for each thing worth showing beside it.

```
pages/people/
  page.yml               query: people
  1-list.md
  [uuid]/
    page.yml
    1-person.md          type: Person
    2-projects.md        type: Projects
    3-groups.md          type: Groups
    4-publications.md    type: Publications
```

**What the entry holds comes with it.** A person's biography, degrees and publications are in their profile, so the section types that draw them declare the profile whole:

```js
// src/sections/Person/meta.js
data: { person: { schema: '@academic/profile', single: true, whole: true } }
```

**What points at the entry is asked for.** A profile doesn't list the person's projects: each project lists its members. The section takes them from the projects' side, and any list type you have draws them:

```markdown
<!-- pages/people/[uuid]/2-projects.md -->
---
type: Projects
fetch: { query: projects, where: { members.member.entity: :slug }, limit: 6 }
---

# Projects
```

[All of these questions](./the-academic-types.md#from-one-entry-to-another), such as a group's projects or the people of a faculty, are on the types' page. A list with nothing in it should draw nothing, its heading included: many people have no group.

### Say it when the entry isn't there

People leave, and people make their page private, and the links to it stay. The page is then drawn with no entry in it, so the type that draws the entry says so:

```jsx
export default function Person({ content, block }) {
  const { person } = content.data
  if (!person && block.dataLoading) return <Placeholder />
  if (!person) return <NotHere />        // the way back, and a link to the search
  // …
}
```

Look at `dataLoading` first, or somebody whose entry is slow to arrive is said to have left.

---

## Link one entry to another

An entry that a query brings has its page's address, `person.$route`. An entry named inside another one, such as a project's member, has its identity and its brief alone. Its page is the one that the site has for its type:

```js
// src/utils/entries.js
import { useWebsite } from '@uniweb/kit'

/** `const personAt = usePageOf('@academic/profile')`, then `personAt(member.entity)`; null on a site with no such page. */
export function usePageOf(type) {
  const { website } = useWebsite()
  const names = Object.entries(website.config?.queries ?? {}).filter(([, query]) => query?.schema === type).map(([name]) => name)
  const page = names.map((name) => website.recordPageFor(name)).find((found) => found?.paramName === 'uuid')
  return (uuid) => (page && uuid ? page.route.replace(':uuid', uuid) : null)
}
```

```jsx
// src/components/Team.jsx
import { Link } from '@uniweb/kit'
import { nameOf, usePageOf } from '#utils/entries.js'

export function Team({ project }) {
  const personAt = usePageOf('@academic/profile')
  const people = (project.members ?? []).map((row) => row.member).filter((member) => member?.brief)   // a private person's row names nobody

  return (
    <ul>
      {people.map(({ entity, brief }) => {
        const address = personAt(entity)
        return <li key={entity}>{address ? <Link href={address}>{nameOf(brief)}</Link> : nameOf(brief)}</li>
      })}
    </ul>
  )
}
```

The address follows the site's own pages and the page's language, so the same section type works on a hub at `/people` and on a French one at `/fr/personnes`.

---

## Say a choice in words

A choice arrives as its value: a member's `role` is `principal_investigator`. Its words, in English and in French, are its type's, in [`@uniweb/schemas`](https://github.com/uniweb/schemas/tree/main/src/academic). A small script writes the ones you draw into a module of the foundation. Run it from the project's root, with `@uniweb/schemas` among its dev dependencies:

```js
// scripts/choices.mjs
import { writeFileSync } from 'node:fs'
import { schemas } from '@uniweb/schemas/academic'

const { enum: roles } = schemas.project.sections.members.fields.role
const french = schemas.project.i18n.fr
const words = Object.fromEntries(roles.map(({ value, label }) => [value, { en: label, fr: french[`section.members.field.role.option.${value}.label`] ?? label }]))
writeFileSync('src/utils/roles.js', `export default ${JSON.stringify(words, null, 2)}\n`)
```

A component then says it in the page's language:

```jsx
// src/components/Role.jsx
import { useWebsite } from '@uniweb/kit'
import ROLES from '#utils/roles.js'

export function Role({ value }) {
  const { website } = useWebsite()
  const words = ROLES[value]
  return <>{words?.[website.getActiveLocale()] ?? words?.en}</>
}
```

---

## Search

With `search: true`, kit's [`useSearch`](../reference/kit-reference.md#usesearch) finds people, projects, groups and articles by any word of theirs, the best match first, in the page's language. Its `schema` option keeps to one type. It gives the best 20 at most and has no next page: it is for finding, and a list with `useRecords` is for going through everyone.

An entry is found where it has a page. On a site whose publications have none, no publication comes up in a search.

---

## See it as you work

`uniweb dev` has no entries to show. Publish once, and then work with `--published`, which shows your copy of the pages and of the foundation, as you save, with the institution's own entries and search:

```bash
uniweb login --server https://uniweb.example.edu --org @example
uniweb publish
uniweb dev --published
```

The address and the organization are the institution's, and you sign in as its people do. The first publish releases your foundation under that organization, and writes the full name, `@example/hub`, in `main.js`.

**Then an administrator turns the site on.** In the app, under *Admin* and then *Institutional sites*, they pick it as the institution's Research Hub or add it under *Other websites*. Until they do, the site asks and gets nothing: its lists are empty, and nothing says why.

**After that, only your own changes need a publish.** A profile somebody edits, or makes private, changes on the site by itself, within about five minutes on a page that was just visited.

---

## The addresses the institution's app links to

People open their own page on the site from the app they write in, once it is the institution's Research Hub. The app links to these addresses, so keep them there:

| entry | address |
|---|---|
| a person | `/people/{uuid}` |
| a project | `/projects/{uuid}` |
| a group | `/groups/{uuid}` |
| an article | `/articles/{uuid}` |

A page with a translated address keeps this one too: `/fr/people/{uuid}` leads to `/fr/personnes/{uuid}`.

---

## Check before you go live

- The page of somebody who has filled in a name and nothing else.
- A project with a private member, a group with nobody in it, a faculty with no departments.
- An address that names nobody: `/people/` and any made-up identity.
- Two people of one family name, and a name with an accent.
- Each language, a phone's width, and Back from a page to the list you had narrowed.

## See Also

- [What Is an Institutional Site?](./overview.md)
- [The Academic Types](./the-academic-types.md)
- [Parametric Pages](../reference/dynamic-routes.md)
- [`useRecords`](../reference/kit-reference.md#userecords), [`useSearch`](../reference/kit-reference.md#usesearch)
