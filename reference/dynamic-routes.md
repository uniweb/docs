---
description: "Parametric pages give each record its own URL from one page, such as a blog's posts: route queries, links, loading states and static generation."
---

# Parametric Pages

One page, many URLs — one per record. Blogs, product catalogs, team directories,
anything where each record needs its own URL. Uniweb calls these **parametric
pages** (other frameworks call them dynamic routes): a page whose URL carries a
parameter, and whose data that parameter narrows to one record.

When the addresses below one page are states of that page instead, such as the screens of a
members' area or the document a viewer shows, the page owns the path below it with
`subroutes: true` ([A Page's Own Addresses](page-configuration.md#a-pages-own-addresses-subroutes)).

## Overview

A directory named in brackets — `[slug]` — is a parametric page. It has a URL for each
record of its **route query**: the query its URL names one record of, normally the one
its **parent** page names ([which query the URL names](#which-query-the-url-names)).

```text
pages/
└── articles/
    ├── page.yml              # query: articles
    ├── list.md               # the list, at /articles
    └── [slug]/               # the parametric page → /articles/getting-started, …
        ├── 1-article.md
        └── 2-related.md
```

```text
/articles                     # the list
/articles/getting-started     # one article, by its name
/articles/advanced-features
/articles/best-practices
```

The page is one, and its URLs follow the records. On a published site that serves them live, an
article added in Uniweb App has its URL as soon as it is saved, with no build and no publish. The
last part is the article's [name](./entity-content.md#names) among the site's records. The
subfolder its editor keeps it in, or the place of its file, is no part of it.

`/articles` is a **query page**: it has no parameter, and its `page.yml` names a query. The
parametric page below it declares no query of its own here. It takes its parent's, and each
URL names one record of it.

---

## Quick Start

### 1. Write the records

In a project, a record is a file under `records/`, in the directory its schema names —
`records/std/article/` for the standard `@std/article`. The file's name is the record's name.
`@std/article` has two sections — `brief`, its card, and
`body` — so a record is written by section, and its body is
`body.content` ([Entity Content](./entity-content.md)):

```markdown
<!-- records/std/article/getting-started.md -->
---
brief:
  title: Getting Started with Uniweb
  excerpt: Learn the basics...
  date: 2025-01-15
body:
  author: Jane Doe
---

Your article content here...
```

```markdown
<!-- records/std/article/advanced-features.md -->
---
brief:
  title: Advanced Features
  excerpt: Deep dive into...
  date: 2025-01-20
body:
  author: John Smith
---

Your article content here...
```

### 2. Declare the query

A **query** is the named question the site asks over its records, and a page names it.
Declare it in `queries.yml`, a bare map at the site root (or under `queries:` in
`site.yml`):

```yaml
# queries.yml
articles:
  schema: '@std/article'   # the Model these records are
  sort: date desc
```

> **`schema:` here is the Model** — which type these records are. It is not the
> `content.data` key a component reads them under; that is the key the component
> declares. See [Queries](./queries.md).

### 3. Name the query on the page

```yaml
# pages/articles/page.yml
id: b7788da4          # stable id — lets other pages point at this one
title: Articles
query: articles       # reaches this page's sections and its child pages', [slug]/ included
```

```markdown
<!-- pages/articles/list.md -->
---
type: ArticleList
---

# Articles
```

### 4. Add the parametric page

```markdown
<!-- pages/articles/[slug]/1-article.md -->
---
type: Article
---
```

### 5. Write the section types

```js
// src/sections/ArticleList/meta.js
// `data:` declares the content.data.articles key, and its schema — a section
// receives the keys its component declares, and nothing else.
export default {
  title: 'Article List',
  data: { articles: '@std/article' },
}
```

```jsx
// src/sections/ArticleList/ArticleList.jsx
export default function ArticleList({ content, block }) {
  if (block.dataLoading) {
    return <div className="animate-pulse">Loading...</div>
  }

  const articles = content.data.articles || []

  return (
    <ul>
      {articles.map(a => (
        <li key={a.$name}>
          {/* a.$route is the page that shows this record — never rebuild it */}
          <a href={a.$route}>{a.title}</a>
        </li>
      ))}
    </ul>
  )
}
```

```js
// src/sections/Article/meta.js
// `single: true` holds the one article the URL names, where a key holds a list by
// default. `whole: true` asks for it WHOLE — its card under `brief`, its body under
// `body`. Without it the page's article would be its brief: the card's fields, no body.
export default {
  title: 'Article',
  data: { article: { schema: '@std/article', single: true, whole: true } },
}
```

```jsx
// src/sections/Article/Article.jsx
export default function Article({ content, block }) {
  if (block.dataLoading) {
    return <div className="animate-pulse">Loading...</div>
  }

  // The one record the URL names — or null when it names none.
  const article = content.data.article

  if (!article) {
    return (
      <div style={{ textAlign: 'center', padding: '4rem' }}>
        <h1>Not found</h1>
        <p>This article does not exist.</p>
      </div>
    )
  }

  // The article whole: the card under `brief`, the rest of it under `body`.
  const { title, date, excerpt } = article.brief ?? {}
  return (
    <article>
      <h1>{title}</h1>
      <p>By {article.body?.author} on {date}</p>
      <p>{excerpt}</p>
    </article>
  )
}
```

---

## How It Works

### The parametric page inherits, it does not re-declare

A fetch reaches four levels — section → page → parent page → site, the site's
reaching only a top-level page — and the most specific fills each key first. The
`[slug]` directory sits one level below `articles/`, so the parent's `query: articles`
reaches it by the same walk that serves the list. Nothing is declared twice.

### One record, or a list of one

The route query reaches both pages. What a section receives is what its key declares —
a list, by default, or one record with `single: true`
([Component Metadata → One record, or a list](./component-metadata.md#one-record-or-a-list)):

| page | a list key — `articles: '@std/article'` | a `single: true` key |
|---|---|---|
| `/articles` | `[ {…}, {…}, {…} ]` — every record the query selects | the first of them |
| `/articles/getting-started` | `[ {…} ]` — the one the URL names | `{…}` — the one the URL names |
| a URL that names no record | `[]` | `null` |

A section that shows the record declares its key `single: true` and reads it as the
record. The key is the one the component declares: the route query fills a key named
after it, and otherwise the component's first key of its schema — so the Article above
receives the record under `article`, although the query is `articles`
([Which fetch fills a key](./data-fetching.md#which-fetch-fills-a-key)).

### Which query the URL names

A URL names one record of one query — the page's **route query**. It is chosen at
the page level:

1. the query the parametric page names itself, in its own `page.yml`; otherwise
2. its parent page's; otherwise
3. the site's, in `site.yml` — for a top-level parametric page only
   (`pages/[slug]/`), because the site's fetch reaches no page further down;
4. and if none of those names one, the query the page's own sections all
   name — when they name the same one.

The first query of the chosen level wins: a parent that fetches two things still
has only one the URL can name, and the other keys reach the parametric page
unchanged.

Every section the route query reaches — through the page, the parent, the site, or
its own fetch of that same query — gets the one record. A section that fetches a
**different** query gets that query's records, so a sidebar of upcoming events on a
member's page is not narrowed by the member's handle. A query two or more levels up
reaches none of the page's sections, and is never its route query either — except for
a [page nested inside a parametric page](#pages-inside-a-parametric-page), which shares
the route query of the page that captured its parameter.

### Which URLs exist

**A parametric page has a URL for each record of its route query's set, and no other.**
The query decides which records exist — its `scope`, `where`, `sort` and `limit` — so a
route query for the 100 most recent articles gives those 100 a page each, and an older
article none, whatever a list elsewhere shows. A `where` or `limit` on a list's
`fetch:` changes what that list shows and never which pages exist. See
[Queries → What a query selects](./queries.md#what-a-query-selects-its-set).

### What the page is called, and how a link to it looks

The record gives the page its title, its description and the picture a shared link shows: by default its `title` or
`name`, its `description`, `summary` or `excerpt`, else the first words of its text, and its `image`. A type whose fields
have other names says which they are, with
[`preview` in its data schema](../development/data-schemas.md#what-stands-for-an-entry-preview). A record with no title
goes by the [label](./content-collections.md#folders-recordsfolderyml) the site gives it, else by its
[name](./entity-content.md#names); one that isn't the site's own has neither, and the page keeps its own title. A line or
a picture it lacks comes from the page's own `page.yml`, then from the site.

### What the URL segment is matched against

The directory's name says what the segment matches:

| directory | URL pattern | matched against |
|---|---|---|
| `[slug]` | `/blog/:slug` | the record's name, `$name` — or the field its route query binds `:slug` to |
| `[...path]` | `/blog/:path*` | the handle, by the last segment ([below](#multi-segment-routes--path)) |
| `[uuid]` | `/items/:uuid` | the record's identity, `$uuid` — a plain `uuid` field when it has none |
| `[id]` | `/products/:id` | the record's own `id` field |
| `[username]` | `/users/:username` | the record's own `username` field |

Every record of the site's own has a `$name`: the identifier it has among the site's records,
which the app makes from its title and a project writes as its file's name. So a `[slug]` page
matches it the same way on every site.

**A record that isn't one of the site's own has no `$name`,** so under `[slug]` it has no page
and no `$route`, and search and the sitemap leave it out. Which directory to use depends on
where it comes from:

- **An entry of your web app** that a [public query](./blueprint.md#the-keys) shows, such as a
  member's profile, carries its identity, `$uuid`. Give its page a `[uuid]` directory.
- **An [external query](./queries.md#external-queries)'s record** carries only its own fields.
  The query binds the URL's last segment to one of them — `where: { slug: :slug }`
  ([Queries → Which field the URL names](./queries.md#which-field-the-url-names-slug)) — and a
  `[slug]` page matches that field instead.

Values compare as strings — `/products/42` matches a record whose `id` is the number `42`.

A field that holds **several values** matches **any member**: a record with
`department: ['biology', 'genetics']` is reached at `/depts/biology` *and* at
`/depts/genetics`. The record's own link — its [`$route`](#linking-to-a-record) — uses
its **first** value. This exists for the ordinary case of a field typed as multi-valued that
holds one value; without it, that page renders not-found with nothing to explain it.

**Routing by a field that is not unique picks one record, and which one is not
guaranteed.** If two records both hold `biology`, `/depts/biology` shows one of them — the
build warns when it happens, and a site served by a host may pick the other one. Route by a
field whose value identifies a single record.

The field must exist on every record and identify one. Name a field that is not
there and nothing matches — the page reports not found. When several records
match, the first is used; the build warns when two records of one query share a
slug.

### Static siblings win over the parametric page

Under `/blog`, a hand-authored `/blog/about` beats the `[slug]` page, which
matches only the paths no static page claims. This holds in the browser and in the
static build alike. The one caveat: if a *record's* slug is also `about`, that
record's page will not exist at that URL — the static page has it.

### Pages inside a parametric page

A directory inside a `[name]` directory is a page too, and a parametric one:
`pages/members/[slug]/cv/` is `/members/:slug/cv`. Its `:slug` was captured by the
`[slug]` page, so it is about the same record: its route query is **the `[slug]`
page's**, found by the rule above at that page — however far up it is declared —
and its sections receive that record.

```text
pages/members/
├── page.yml              # query: members — the route query of [slug]/ and of cv/
├── list.md
└── [slug]/
    ├── profile.md        # /members/alice     — the members record is Alice
    └── cv/
        ├── page.yml      # query: publications — cv/'s own data, under its own key
        └── cv.md         # /members/alice/cv  — the members record is Alice again
```

A query the nested page names itself is delivered under its own key and changes
nothing about what `:slug` names — `publications` above is not searched for `alice`.
Its other keys reach it as usual, from one parent up.

### Directory names

A parametric page's directory is `[...path]`, or a bracket name of letters, digits and `_` —
`[slug]`, `[id]`, `[member_id]`.

The build refuses, and so does `uniweb push`:

- Any other bracketed name — `[my-id]`, or a `[...slug]` or `[...rest]`, which is
  spelled `[...path]`.

- `[dir]` and `[path]` — `:dir` and `:path` are route variables every parametric
  page already has ([below](#multi-segment-routes--path)). `[path]` is usually a
  mistyped `[...path]`.
- Any directory inside a `[...path]` directory — the catch-all takes the rest of the URL,
  so a page below it could never be reached. A directory that holds something other
  than a page is named with a leading `_`, which the build skips.

---

## Linking to a record

A card needs an href. **Read `item.$route` — do not compose it.** Every record a query
delivers into `content.data` carries `$route`, the URL of the page that shows that
record, and there is nothing to declare:

```jsx
{articles.map(a => <a key={a.$name} href={a.$route}>{a.title}</a>)}
```

That page is the parametric page whose [route query](#which-query-the-url-names) is the
record's query — in the Quick Start, `pages/articles/[slug]/` — so an article links to
`/articles/<slug>` wherever a list of articles appears: the list, the homepage, a
sidebar on another article. The URL is filled from the field the page's URL is
[matched against](#what-the-url-segment-is-matched-against) — a `[slug]` page's from
the record's handle, and a [`[...path]`](#multi-segment-routes--path) page's from the
handle too. On a multilingual site it follows the page's translated route.

A record gets **no `$route`** when its query has no parametric page, or when it lacks
the field the page's URL is built from — never a broken link, so a card can tell:

```jsx
const Card = a.$route ? Link : 'div'
```

**A record inside another record has no `$route`.** A talk's `speaker` is a reference, and
arrives as who they are, `{ entity, brief }`, not where their page is. To link it, give the
section the speakers too (`query: [talks, speakers]`), find the one it names, by `$uuid`
where the reference has an `entity`, else by a field of its card such as the name, and use
that record's `$route`.

**`detailPage:` on the fetch picks another page** — a `page:<stable_id>` reference to
the page that renders one record. Use it when a list should link to a page other than
the query's own, or when two parametric pages share a route query: without it, records
link to the first of them in page order.

```yaml
# pages/home/page.yml — a "featured" list linking to the featured layout
fetch:
  query: articles
  limit: 3
  detailPage: page:c0ffee12      # the id: in pages/featured/[slug]/page.yml
```

The `$` marks a field the framework fills, as `$name` does — so the link never lands
on a field of your own. A record's own `route` field (a trail's, a bus line's) is left
exactly as it is.

Rebuilding the link in a component (`` `/articles/${a.$name}` ``) makes a second
producer of a value that already exists — and the two disagree exactly where the
normalization differs, on a field nobody checks until a visitor clicks it.

> **Removed:** `route:` on a query, which had the build write a `route` field into
> every record it compiled. The build stops on it and points here; delete it and read
> `$route`.

---

## Where the record comes from

When the visitor clicks through from the list, the query's records are already cached
and the runtime finds the record the URL names among them. When they land on the URL
directly — a bookmark, a search result — the runtime fetches the route query's records
and finds it there. A host that answers queries is asked for the one record directly —
this record, if the query selects it.

A list carries each record's brief — the card's fields — and the page's record arrives
in the shape its component declares ([Component Metadata → Briefs or whole records](./component-metadata.md#briefs-or-whole-records)).
A component that expects briefs gets the record the list holds. One that declares its key
`whole: true` gets the record whole, from its own source, even when the page found it in a
cached list:

- **a static build** writes one file per record, holding it whole — the page reads it
  with no configuration;
- **a host that serves records live** answers the page's record whole, with no
  configuration either;
- **an [external query](./queries.md#external-queries)** has no schema, and so no brief:
  when its endpoint lists summaries, it names the request for one full record with
  `record:`, and the page asks it whatever the component declares:

```yaml
# queries.yml
articles:
  url: https://api.example.com/articles?fields=summary   # the list: summaries are enough
  record:
    url: https://api.example.com/articles/{slug}         # one article, whole
```

`record.url` and `record.method` default to the query's; `body` and `transform` never
carry over. The name the page's directory uses — `{slug}` for `[slug]`, `{id}` for
`[id]` — is the value from the URL. A `record.url` you write is used as written —
nothing of the list's URL is added to it — so a `?lang=` or a tenancy id the record
request still needs goes in `record.url` too.

Either way the component reads the same thing — the source changes only *how* the
runtime obtained the record, never how you read it.

> **Removed:** `detail:` — `rest`, `query`, a URL pattern and `{ body, envelope }`. An
> external query's `record:` says the same thing, on the query.

---

## Related items

A section on a parametric page can receive the set **minus the current record**. Name
the query and say how the section uses the page's record with `current:`:

```markdown
<!-- pages/articles/[slug]/2-related.md -->
---
type: RelatedArticles
fetch:
  query: articles
  current: exclude   # the query's records without the one this page is about
  limit: 3           # three others
---

# More articles
```

`current: only` is the default — the record: one, for a `single: true` key, and a list of
one otherwise — and `current: include`
gives all of them with the record among them, for a previous / next pager. The order
of work is the query's records, then the fetch's `where` and `sort`, then remove the
record, then `limit` — so the others never include a record the query does not select.

`current:` follows the **query** the fetch names, not the key its records land under.
Give the others a key of their own with `as:` — `{ query: articles, as: related,
current: exclude }` — and the section receives the others under `related` beside the
record under `articles`. A fetch of **another** query receives that query's records,
and reads `current:` only when you write one: `{ query: featured, current: exclude }`
is the featured articles without this one.

Under the query's own name, a section's fetch takes the place of the page's. On a page whose
query is `rooms`, a section that asks for `{ query: rooms, current: include }` no longer receives
the room itself. Give the list another key, as above, or ask for the room too:
`{ query: rooms, as: room }`.

```jsx
export default function RelatedArticles({ content, block }) {
  if (block.dataLoading) return <div className="animate-pulse">Loading...</div>

  const related = content.data.articles || []
  if (related.length === 0) return null

  return (
    <section>
      <h2>More Articles</h2>
      <ul>
        {related.map(a => (
          <li key={a.$name}><a href={a.$route}>{a.title}</a></li>
        ))}
      </ul>
    </section>
  )
}
```

This is the shape of a typical parametric page: one section rendering the whole
record, another showing a few of its siblings.

```text
pages/articles/[slug]/
├── 1-article.md      # type: Article           → content.data.article, single: true
├── 2-author.md       # type: AuthorBio         → content.data.article, single: true
└── 3-related.md      # type: RelatedArticles   → fetch: { query: articles, current: exclude, limit: 3 }
```

Each section reads what it cares about. The page offers the data; what to render
with it is the section type's decision.

---

## What links to the record

An author's page often lists what they wrote, and a car model's page the cars in stock. The page's
record doesn't hold them: each article points at its author, and each car at its model. A section of
the page asks for the records that point at the page's own.

A reference holds the **identity** of the record it points at, whatever that record is called, and
its card comes along: a component receives `{ entity, brief }`. A section's fetch can use the page's
address, `:slug`, but not the page's record itself. So the address has to hold one of the two.

**Its identity.** The page's directory is `[uuid]`, and the condition takes `entity`:

```markdown
<!-- pages/authors/[uuid]/2-articles.md -->
---
type: ArticleList
fetch:
  query: articles
  where: { author.entity: :slug }
---
```

`author` is the article's field that points at a person, and `entity` the identity it holds. So
`content.data.articles` holds this author's articles, each with its `$route`. Names can change, and
two people can share one; an identity stays, and is theirs alone.

It needs a host that serves records live, since a record has no identity until a backend holds it.
To see it as you develop, use `uniweb dev --published`. On a static site, write the reference on the
record the page is about instead: an author with a
[field that lists their articles](../development/data-schemas.md#field-types-and-formats) receives
each one's card.

**A field of its card.** For an address people can read, name the page's directory after a field that
tells the records apart, such as a model's `code`, and match that field on the card:

```markdown
<!-- pages/models/[code]/2-cars.md, for /models/q5 -->
---
type: CarList
fetch:
  query: cars
  where: { model.brief.code: :slug }
---
```

This one works on every host. The field has to be in the model's `brief`, which is the card; text,
since an address is text and a condition never matches a text with a number; and different for each
model. On a static site the car's reference is in its own `brief` too, the part of it a list carries.

Both follow a reference inside a list as well: a guide's page finds the tours that list them, with
`{ guides.entity: :slug }` or `{ guides.brief.code: :slug }`.

- **Not under `[slug]`.** That address ends with the record's name, which is what the site calls it
  and no part of the record. A reference doesn't hold it, so nothing matches.
- **Let the fetch choose, not the component.** A section that takes every car and picks out the
  model's own looks right, and each model's page then carries them all.
- **The condition goes on the section's fetch,** which narrows the site's one `articles` query. A
  second query, declared only for this, would have no parametric page of its own, and its records
  no `$route`.

When the list is long, or visitors filter it, the section type asks for more of it with
[`useRecords`](./kit-reference.md#userecords), as for any list.

### A page for each topic

The articles about one topic are found the same way, by a tag. Write each topic as a record, declare
a query over the topics, and name it on the page, so that the page's URLs name topics:

```text
records/topic/
├── design.md
└── travel.md
pages/topics/
├── page.yml          # query: topics
├── topics.md         # the topics, at /topics
└── [slug]/           # the parametric page → /topics/design, /topics/travel
    ├── 1-topic.md    # the topic's own words
    └── 2-articles.md # fetch: { query: articles, where: { tags: :slug } }
```

`/topics/design` takes its title from the topic, and its second section holds the articles whose
`tags` include `design`, each with its `$route`. A tag that no record names has no page.

The `topics` query is what makes the URLs name topics. Without it, the page has the one query its
sections name, `articles`, so its URLs would name articles, and `/topics/design` would be looked
for among them.

### When one record needs its page different

Every record of the set shares the page and its sections, so what one of them needs different goes
on the record. A room that should show its tours before its works has a field that says so, and a
section that holds both as child sections draws them in that order:

```jsx
// sections/RoomContents/index.jsx. Its meta.js has children: true, and declares
// data: { room: { schema: '@/room', single: true } }
import { ChildBlocks } from '@uniweb/kit'

export default function RoomContents({ content, block }) {
  const first = content.data.room?.tours_first ? 'Tours' : null
  const parts = [...block.childBlocks].sort((a, b) => (b.type === first) - (a.type === first))
  return <ChildBlocks blocks={parts} />
}
```

For a record whose page has little in common with the others, write a page at its address, which
[wins over the parametric page](#static-siblings-win-over-the-parametric-page).

---

## Loading, failed and not-found states

`block.dataLoading` is true while a fetch is outstanding:

```jsx
if (block.dataLoading) {
  return <div className="animate-pulse">Loading...</div>
}
```

`block.dataError` is set when a fetch **failed** — `{ articles: 'HTTP 502: Bad Gateway' }`,
keyed the way `content.data` is, or `null`. A failed key is `null` in `content.data`;
it is never delivered as `[]`, because `[]` is an answer ("no records") and a failure
is not one:

```jsx
if (block.dataError?.articles) {
  return <p>Could not load articles.</p>
}
```

When the URL names no record, a `single: true` key is `null`, and a list key is `[]`. Say
so in the type that draws the record:

```jsx
export default function Article({ content, block }) {
  const { article } = content.data
  if (!article) return block.dataLoading ? <Placeholder /> : <NotHere />
  // …
}
```

An old link to a record somebody removed leads here. A host that renders pages on request
draws the page as its author composed it, with no record in it, so a type that returns
nothing leaves the visitor the page's other sections, and no word about the record. The page's title is set to `"Not found"`
and `page.notFound` to `true` for you, just as the title is set from the record on a hit,
and the answer's status is `404`. On a static site the host answers that address with the
site's own 404 page, `pages/404/`.

| record field | page property |
|---|---|
| the fields its data schema gives as its title ([`preview`](../development/data-schemas.md#what-stands-for-an-entry-preview)); else `title`, `name`, its folder entry's `label`, or the record's handle, the first there is | page title (browser tab) |
| the fields it gives as its description; else `description`, `summary` or `excerpt`; else the first words of its text | meta description |
| the picture it gives; else `image` | the picture a shared link shows |

The title rule is the same everywhere a record is named — the page in the browser, the
prerendered page, and the record's entry in the search index — so a record with no
`title` field still titles its own page: a person by its `name`, or by the first and family
names its schema gives as its title, and a [link](./content-collections.md#link-records) by
its folder entry's `label`. Only text counts: a field holding an object is skipped for the
next one.

---

## Static generation

Parametric pages are fully static-generatable. At build time each one expands
into one concrete page per record of its route query, each rendered to HTML —
every record the query selects, and no other. A query's own `limit` counts: a query
for the 100 most recent articles makes 100 pages. A `limit` on a list's `fetch:`
does not — a list showing three still leaves every one of the 100 its page:

```text
dist/
└── articles/
    ├── index.html                  # /articles
    ├── getting-started/index.html
    ├── advanced-features/index.html
    └── best-practices/index.html
```

No server needed. If the route query is `prerender: false`, or it is an external
query the build does not fetch, the parametric page is kept as a pattern and
matched in the browser instead — and so is a route with more than one parameter
(`/orgs/:org/members/:slug`), which one query's records cannot fill.

---

## Multi-segment routes — `[...path]`

A directory named exactly `[...path]` captures **the rest of the URL**, however many
segments, where `[slug]` captures one. It is one fixed spelling: `[...slug]`,
`[...rest]` and `[...]` are not the marker, because authors do not name how the URL
is parsed.

```text
pages/blog/
├── page.yml          # query: posts
├── posts.md
└── [...path]/        # → /blog/my-post, /blog/rust/my-post, /blog/rust/2025/my-post
    └── post.md
```

The capture is split into three standard variables a query can reference — the
same three every parametric page has:

```text
/blog/rust/2025/my-post   →   :path = rust/2025/my-post   the whole capture
                              :dir  = rust/2025           everything before the last segment
                              :slug = my-post             the last segment — the record's handle
```

`:slug` means the same thing under both route kinds — under `[slug]` (or any
`[name]`) it is the whole segment, `:path` equals it and `:dir` is empty — so a
query written for one behaves the same under the other. **The record is delivered
by its handle**, exactly as under `[slug]`: a page under `[...path]` receives the record
as a `[slug]` page does.

**Where a record's URL comes from.** Its handle, exactly as under `[slug]`. A record's
`$route`, and the page a static build writes for it, is `/blog/my-post` wherever
`records/folder.yml` places it. A record does not carry its folder: folders organize the
records, and a query reads one with `scope:`. The router still matches a longer URL —
`/blog/rust/2025/my-post` finds `my-post` — and binding `:dir`, below, makes the directory
choose the folder.

**Binding the parts is opt-in.** A URL segment has no meaning until a query gives it
one; write a variable where it should mean something:

```yaml
# queries.yml — one saved query serves /blog and the parametric page under it
posts:
  schema: '@std/article'
  scope: :dir              # the URL's directory is the folder branch — deliberately exposing it
  # or:
  # where: { tag: :dir }   # a content field — the folder stays private
```

**Unbound means the clause drops.** On `/blog` there is no `:dir`, so a
`scope: :dir` or a `where: { tag: :dir }` simply vanishes and the whole set is
delivered; on `/blog/rust/my-post` it binds to `rust`. An **empty** variable drops
its clause too: on `/blog/my-post` there is no directory, and `scope: :dir` reads the
whole folder. That is what lets one query serve both pages. Only `:path`, `:dir` and
`:slug` are variables — anything else, a misspelling included, is an ordinary value
that matches only a record holding it literally. A variable fills a value, never a
key, an operator or `schema:`. What drops inside `and`, `or`, `not` or a list is in
[Queries → Route variables](./queries.md#route-variables).

This works the same on a static site and on a host that answers queries: the build
compiles the query's file without the clauses the route binds, and each page
applies them for its own URL.

**Without `scope: :dir`, the directory is decoration.** `/blog/anything/my-post`
finds `my-post` wherever it is placed, and when two folders each hold a `my-post`,
the first one is used. Bind `:dir` to `scope` when the branch should decide which.

---

## Examples

```text
# Blog
pages/blog/
├── page.yml          # query: articles
├── list.md           # type: ArticleList → /blog
└── [slug]/
    ├── 1-article.md  # type: Article     → /blog/<slug>
    └── 2-related.md  # type: RelatedArticles, fetch: { query: articles, current: exclude, limit: 3 }

# Team directory
pages/team/
├── page.yml          # query: team
├── overview.md       # type: TeamGrid
└── [username]/
    └── profile.md    # type: PersonProfile

# A member's page, and a page under it about the same member
pages/members/
├── page.yml          # query: members
├── list.md
└── [slug]/
    ├── profile.md    # /members/<slug>
    └── cv/
        └── cv.md     # /members/<slug>/cv
```

---

## Troubleshooting

**Nothing arrives in `content.data`.**
Check that the component declares the key it reads, in its `meta.js` `data:` — a
section receives only the keys its component declares. Then check what fills it: a
fetch whose `as:` is the key (the query's name by default), or a fetch of a query
whose schema is the key's. `schema:` on a fetch was the old spelling of `as:` and is
no longer read (the build warns). `uniweb validate` reports a section on a page that
fetches data none of which fills its keys.

**The query delivers nothing at all.**
A query must be declared in `queries.yml` or `site.yml::queries`. Records in
`records/` are not reachable until a query names their Model.

**`/articles` shows an article instead of the list.**
The list's sections are in a directory below it. `pages/articles/index/` is the page
`/articles/index`, not `/articles`: only the site root promotes a page to its parent's
route. `/articles`, having no sections of its own, takes the visitor to its first child
with content. Put the list's sections in `pages/articles/` itself, beside `page.yml`.

**Records missing from the output.**
Every record needs the field the directory names. `[slug]` and `[...path]` need a
`$name` on each record — or the field their route query binds `:slug` to — and
records without it get no page, and
the build says how many — *"3 of 5 records have no "slug""* — once per page. A record
outside the route query's set — excluded by its `where`, or past its `limit` — has no
page either.

**Every record shows on a parametric page.**
The page has no route query: neither it, its parent nor — on a top-level page — the
site names a query, and its sections name different ones. Name the query in the parent's
`page.yml` (`query: articles`), or give all the sections the same one.

**A section rendered nothing and the console is clean.**
Read `block.dataError` before reading `content.data`: a fetch that failed leaves
its key `null` and puts the message there. It is never delivered as `[]`, which
means "no records" and is an answer. And check the component declares the key: a
section receives only the keys its `meta.js` `data:` names.

**The section shows "not found".**
The URL segment matched no record of the route query's set. Usually the right signal —
show a proper not-found state. If it is wrong, check which query is the page's route
query (its own, its parent's, or the site's), that the record is in that query's set,
and that the field the directory names exists on every record. Remember a key holds a list
unless it is declared `single: true`: the record is `content.data.articles[0]` for a list key.

**A card's link is wrong or doubled (`/blog//my-post`).**
Something is rebuilding the href. Read `item.$route`.

**A card has no link — `item.$route` is undefined.**
The record's query has no parametric page: no `[slug]` page names it as its route
query. Check which query that page's URL names, or point the fetch at a page with
`detailPage:`. A record missing the field the URL is built from — its handle, for a
`[slug]` page — gets no link either.

---

## See Also

- [Queries](./queries.md) — what a query selects: `schema`, `scope`, `where`, `sort`, `limit`, external queries
- [Data Fetching](./data-fetching.md) — naming a query, narrowing it, what a section receives, `current:`
- [`useRecords`](./kit-reference.md#userecords) — a list a visitor filters, orders or goes further into
- [Working with Data](../development/working-with-data.md) — one query across a site: a list, a parametric page, a "more to read" section
- [Working with Records](../authoring/collections.md) — records and queries, for authors
- [Component Metadata](./component-metadata.md) — the `meta.js` reference
