---
description: "Manage repeating content, such as posts, team members and products, as records: added in Uniweb App or as files, organized as you like, and shown on pages by queries."
---

# Working with Records

Records are the content of a site that keeps growing: blog posts, team members, products, case studies, publications. Each one is an entry with named fields, such as a title, a date and a picture. You add them in Uniweb App, or as files in the site's project, and the pages show them wherever they belong.

This guide covers everything you need to know as a content author. No coding required.

---

## What Records Are

Most of your content is **pages**: a fixed set of them, each a composition of sections. Records are different. A site keeps them in one place, a pool of content you keep adding to, much like a folder in a cloud drive. The pages don't hold them. Each page asks for the ones it shows, with a **query** such as "articles, newest first". So a new article appears on the blog, on the home page and on a page of its own, and nobody edits any of those pages.

### In Uniweb App

Open your site's **Records** and choose *Add content*. You get a form with the record's fields. Save it, and that's all: once your site has been published, a record you add or change shows on it within minutes, with nothing to publish again. Publishing is for your pages and your site's settings.

- **Folders are yours.** Make the ones you like, by year, by issue, by whoever looks after them, and move records between them at any time. They keep your content in order, and a query can read just one of them. They are never part of an address: a record you move keeps its page where it was.
- **A record's address comes from its title.** The app gives each record an *identifier*, which ends the address of its page: *Fog over the Breakwater* is at `/blog/fog-over-the-breakwater`. You can change it with *Rename…*, in the record's menu. The address changes with it, so do that before you share the link.
- **Not ready to show it?** Make it a draft, in its form or, once it's saved, under its title. It stays off the site until you set it to *Ready*.

### In files

A site's project holds the same records as files, one each, in its `records/` directory. `uniweb push` sends them to the site's records, and `uniweb pull` brings what people added in the app back as files. Once the site has been published, a push changes its records there with no publish, as a save in the app does (`records: true`, under `services:` in `site.yml`, is what has a published site read them live). On a static host the files are all there is, and a change shows once the site is built and uploaded again.

Three things in a project concern records, and keeping them separate is what makes the rest simple:

```
site/
├── pages/               ← your site's pages
│   ├── home/
│   ├── about/
│   └── blog/
├── records/             ← 1. YOUR RECORDS — every file in a schema's directory is one
│   ├── article/
│   │   ├── getting-started.md
│   │   ├── design-tips.md
│   │   └── our-roadmap.md
│   ├── person/
│   │   ├── alice.md
│   │   ├── bob.md
│   │   └── carol.md
│   └── folder.yml       ← 3. OPTIONAL — the folders you keep them in
├── queries.yml          ← 2. HOW THEY ARE REACHED
└── site.yml
```

**1. `records/{schema}/` — your records.** Putting a file here is what makes it a record; nothing else lists it. The directory it sits in names its **data schema**, the kind of record it is, and says nothing about any page or address:

| on disk | schema |
|---|---|
| `records/article/…` | `@/article` — your foundation's own |
| `records/std/person/…` | `@std/person` — the shared standard set |
| `records/acme/project/…` | `@acme/project` — an organization's |

Keep those directories flat. `records/article/design-tips.md` works; `records/article/2025/design-tips.md` is read as the `2025` schema of an `article` organization, which is not what you meant. A file whose name starts with `_` is not a record — somewhere to keep work in progress.

**2. `queries.yml` — how content is reached.** A page never walks the records; it asks a **named query** for a set of them. A query names a schema, and the site's records of that schema are its rows:

```yaml
# queries.yml
recent:
  schema: '@/article'
  sort: date desc
  limit: 10

team:
  schema: '@/person'
  sort: order asc
```

**3. `records/folder.yml` — the folders you keep them in.** The ones you make in the app, written in a file. It is optional, and the one file in `records/` that is not a record — see [Organizing Records into Folders](#organizing-records-into-folders).

None of these reaches a page until a query asks for it.

> **An empty `records/` directory removes the site's records** at the next push, and the CLI asks before it does that. A project with no `records/` directory leaves them alone.

---

## Choosing a File Format

In a project, a record's file can be markdown, YAML, JSON, or BibTeX. Pick the format that matches the content:

| Format | Best for | Why |
|---|---|---|
| **Markdown** (`.md`) | Items with prose — articles, blog posts, case studies | Frontmatter holds structured fields (title, date, tags); the body below holds text the author edits in a familiar writing environment |
| **YAML** (`.yml` / `.yaml`) | Structured records with no prose body — team members, products, datasets | Cleaner than squeezing structured data into a markdown frontmatter with an empty body |
| **JSON** (`.json`) | Same as YAML | Pick it if the data is exported from another tool or you prefer JSON syntax |
| **BibTeX** (`.bib`) | Bibliographic references — academic citations, reading lists, archival metadata | Drop the file your reference manager already exports; each `@entry{key, ...}` becomes one record, with the cite key as the lookup id |

All four produce the same shape at runtime — the foundation components see records, not files.

### One file per record, or one file with many

For the three pure-data formats (YAML, JSON, BibTeX), the same authoring choice applies:

- **One record per file** — write a single mapping at the top of the file. The file's name is the record's identifier: `alice.yml` is `alice`. To change it, rename the file — a `slug:` key inside it stops the build, and so does a file holding a list of records.
- **BibTeX** — a `.bib` file holds many entries, each named by its cite key. This is the typical pattern for an exported bibliography (a Zotero `.bib`).

Within a single schema's directory you can mix formats, and the framework merges everything into one list. So a `bibliography/` directory can hold an exported `refs.bib` next to a hand-written `extras.yml`; a `team/` directory can hold a YAML file per member alongside an `alice.md` markdown bio for someone who needs a long prose introduction.

Format-specific niceties: on a static site, markdown items get automatic excerpts and first-image extraction. BibTeX entries are normalized to CSL-JSON fields (`author`, `title`, `issued`, `container-title`, `DOI`, …); LaTeX accents (`\"u`, `\'e`) are converted to Unicode automatically.

---

## Organizing Records into Folders

Folders are how you keep your records in order, for reasons of your own: a year, an issue, a
department. Make them in the app, under your site's *Records*, or in a project, in
`records/folder.yml`. Many sites need none, since **queries do the choosing**: a `sort:`, a `where:`
or a `limit:` decides what a page shows.

A folder is never part of an address, and it doesn't split anything: a query over your articles
finds them all, in whatever folder they are. When a page should show one folder's records only, its
query [reads that folder](#reading-one-folder).

In a project, folders are declared in `records/folder.yml`, not as directories. Every record sits at
the top unless `folder.yml` places it in a folder, so a record that belongs at the top needs no line:

```yaml
# records/folder.yml — news/announcement.md sits at the top
- folder: 2024
  label: 2024                   # a folder's display text
  records:
    - news/spring.md            # in 2024
    - folder: q1
      records:
        - news/report.md        # in 2024/q1

- folder: 2023
  records:
    - news/retrospective.md     # in 2023
```

A record's entry can also say something about the record: write it as
`{ path, tags, label }` rather than a path.

```yaml
- folder: 2024
  records:
    - path: news/spring.md
      tags: [featured]          # the entry's own labels, in the order written
      label: Spring update      # its display text
```

A component receives them beside the record as `$tags` and `$label`, and a query can
ask for them: `where: { $tags: featured }`. A record that sits at the top can be
listed at the top level for this, and only for this.

On a site in several languages, a label — a record's or a folder's — can give one
text per language, and each page shows the one for its language:

```yaml
    - path: news/spring.md
      label: { en: Spring update, fr: Nouvelles du printemps }
```

### Reading one folder

To ask for the records of one folder, give the query a `scope:` — it belongs to the query, so a
`fetch:` that names the query can't carry one:

```yaml
queries:
  news2024:
    schema: '@/news'
    scope: '2024'                      # 2024 and everything inside it
```

A record doesn't carry where it sits, so no `where:` can name a folder: `scope:` is the only way to read one. See [Predicates](./predicates.md) for `scope:` and the rest of the query language.

**Three things to know.**

- **A folder makes no page.** Pages are in `pages/`, and folders are for whoever looks after the
  records.
- **`folder.yml` places a record once.** Listing the same file twice in it is an error, and
  the build names both entries. In the app you can show a record in a second folder too: a pull says
  so, your files keep the place they have, and a push leaves the other as it is. A computed subset —
  "everything from this year", "the five most recent" — is a **query**, not a second placement.
- **Give each record of a kind its own identifier.** Two news items called `notes` both claim
  `/news/notes`, whatever folders they are in, and only one can have it. In a project, that is
  `notes.md` beside `notes.yml`, or one cite key in two `.bib` files: the build warns and names
  both, and you rename one.

---

## When to Use Records

Records and items-in-a-section can both show repeating content. Here's how to choose:

| | Items in a section | Records |
|---|---|---|
| **Where content lives** | In the section, with the page | In the site's records, each an entry of its own |
| **Best for** | A few items that belong together (3–6 features, a short FAQ) | Many items that grow over time (blog posts, team members) |
| **Individual pages** | No | Yes — each item can have its own URL |
| **Sorting and filtering** | No | Yes — by date, tags, or any field |
| **Example** | Feature cards on a landing page | Blog articles with their own pages |

**Rule of thumb:** If you'll keep adding items over weeks and months, use records. If it's a fixed set that belongs to one section, use items in a single markdown file.

---

## Writing a Record

In the app, a record is a form. In a project it is a file, and a markdown one has two parts: **frontmatter** (the metadata at the top) and **body content** (the text below). A YAML or JSON item is a single structured record — no frontmatter/body split, just the fields.

### The Frontmatter

Frontmatter is the block between `---` lines at the top of the file. It holds structured information about the item — things like the title, date, and tags.

| Field | What it does | Example |
|-------|-------------|---------|
| `title` | The item's display name | `title: Getting Started` |
| `date` | When it was published | `date: 2025-03-15` |
| `tags` | Categories or labels | `tags: [tutorial, beginner]` |
| `image` | A thumbnail or hero image | `image: ./hero.jpg` |
| `description` | A short summary | `description: Learn the basics` |
| `draft` | Keep it off the live site (default: no) | `draft: true` |
| `author` | Who wrote it | `author: Sarah Chen` |

Which fields a record can have is its schema's to say: a product's may have a `price`, an event's a `location`. A field the schema doesn't have is left out of the site, and the build tells you so; `uniweb push` stops on one.

### The Body Content

Below the frontmatter, write standard markdown — the same kind you use for page sections. Headings, paragraphs, images, links, lists — it all works.

### A Complete Example

Here's a blog article:

```markdown
---
title: Design Tips for Small Teams
date: 2025-06-10
author: Alice Park
tags: [design, teams]
image: ./design-tips-cover.jpg
description: Practical advice for teams without a dedicated designer.
---

# Design Tips for Small Teams

You don't need a full design team to ship something that looks good.

## Start with Constraints

Pick one font, two colors, and a consistent spacing scale. Constraints make decisions easier.

## Borrow Patterns, Not Pixels

Look at sites you admire. Notice how they handle navigation, cards, and whitespace — then adapt those patterns to your own content.

![Spacing example](./spacing-diagram.svg)

## Ship and Iterate

Don't wait for perfection. Ship something simple, get feedback, and improve.
```

And here's a team member, first as markdown:

```markdown
---
title: Alice Park
role: Lead Designer
image: ./alice.jpg
order: 1
---

Alice leads the design team. She specializes in design systems and accessibility.

Previously at Figma and Google. Speaker at Config and SmashingConf.
```

For a team member, the bio is short and there's no long-form prose — YAML is often cleaner:

```yaml
# records/person/alice-park.yml
title: Alice Park
role: Lead Designer
image: ./alice.jpg
order: 1
bio: Alice leads the design team. She specializes in design systems and accessibility. Previously at Figma and Google. Speaker at Config and SmashingConf.
```

Notice the differences: the article has `date`, `tags`, and `author`; the team member has `role` and `order`. Each schema uses whatever fields make sense for its content.

---

## Declaring Queries

### `queries.yml` — how pages ask for records

A query names a schema, and the site's records of that schema are its rows:

```yaml
recent:
  schema: '@/article'
```

If the query's name matches the schema's, you can leave the schema out —
`articles:` alone means `@/articles`. You can also write the whole map under
`queries:` in `site.yml` instead of a separate file, if you prefer one file.

### With options

```yaml
recent:
  schema: '@/article'
  sort: date desc
  where:
    tags: featured
  limit: 100
```

| Option | What it does | Example |
|--------|-------------|---------|
| `schema` | Which records this query is over | `'@/article'`, `'@std/person'` |
| `sort` | Order records by a field | `date desc` (newest first) |
| `where` | Include only matching records (predicate) | `{ tags: featured }` |
| `limit` | How many records the query selects — the first N in its `sort`. Only those get pages | `100` |
| `scope` | One folder of records, and everything inside it | `archive` |
| `excerpt` | How a markdown record's summary is made | `{ maxLength: 200 }` |
| `queryable` | Fields a foundation can offer for filtering UI (see below) | (object) |
| `url` | A public JSON endpoint instead of the site's records | `https://api.example.com/articles` |

Every key, in full: [Queries](../reference/queries.md).

**Sorting:** Add `asc` (A→Z, oldest first) or `desc` (Z→A, newest first) after the field name. For example, `sort: date desc` shows newest articles first. `sort: title asc` sorts alphabetically.

**Filtering:** Narrow with a `where:` predicate. Common shapes:

| Goal | `where:` |
|---|---|
| Tagged "featured" | `{ tags: featured }` |
| Written by one author | `{ author: 'Sarah Chen' }` |
| From 2025 onward | `{ date: { gte: '2025-01-01' } }` |

To read one folder of records and everything inside it, the query takes a
`scope: archive` beside its `where:`, not a predicate.

See [Predicates](./predicates.md) for the full operator reference.

### Several queries, and several over one schema

A site can have as many queries as it needs — and **more than one over the same
records**, which is the usual way to show the same set two ways:

```yaml
recent:
  schema: '@/article'
  sort: date desc
  limit: 5

everything:
  schema: '@/article'
  sort: date desc

team:
  schema: '@/person'
  sort: order asc
```

### Lean lists

A list carries each record's **brief** — the card: its title, date, excerpt. When a record's schema
keeps its heavy parts in a section of their own — `@std/article` keeps its body in `body` — every
list leaves them out, on every site, and a page that shows one article in full gets it whole.
Nothing to configure. A schema that keeps a heavy field in its brief — a `fields:` schema, which is
all brief — ships it in every list; the developer moves it to a section of its own to leave it out.

**External queries.** The above describes the site's own records — the build writes each one's own file at `/data/<name>/<name of the record>.json` automatically. An external query — `url:` instead of a `schema:` — reads records the site doesn't hold. When its list carries less than a whole record, name the request for one with `record:`:

```yaml
queries:
  articles:
    url: https://api.example.com/articles             # an external query
    where: { slug: :slug }                             # a [slug] page names each article by its slug
    record:
      url: https://api.example.com/articles/{slug}    # how to fetch one full record
```

`where: { slug: :slug }` says which field the page's URL names — the site's own records have an identifier each, and an API's have none until the query says so.
Both the `[slug]` page and `useWholeRecord` use `record:` when it's set. See [Data Fetching → External queries](../reference/queries.md#external-queries).

> **Removed:** `detailUrl:` — its case is `record: { url }`.

### Filterable surfaces with `queryable:`

For sites where readers compose their own filtered views — a department dropdown, a "show only featured" toggle, a date-range slider — you declare which fields are filterable, with their type and any type-specific metadata:

```yaml
queries:
  members:
    schema: '@/member'
    queryable:
      department:
        type: enum
        label: Department
        options: [biology, physics, chemistry, geology]
      tenured:
        type: boolean
        label: Tenured
      start_year:
        type: range
        label: Start year
        min: 1800
        max: 2025
```

You declare the *surface* — what the foundation can offer. The foundation reads the metadata and renders matching controls (dropdown, toggle, slider). When the reader picks values, the foundation composes a predicate and fetches the matching records. No extra wiring on your side.

See [Predicates](./predicates.md) for the full pattern, including saved views.

---

## Displaying Records on Pages

Once a query is declared, you can show its records on any page.

### The `query:` shorthand

The simplest way is the `query:` line in `page.yml`:

```yaml
# pages/blog/page.yml
title: Blog
query: articles
```

This tells the page to run the `articles` query. The page's section types then display those articles — as a grid of cards, a list, or however the site's design presents them.

### Showing a few items on another page

Want to show the latest three articles on your homepage? Use `fetch:` in a section's frontmatter:

```yaml
---
type: ArticleTeaser
fetch:
  query: articles
  limit: 3
  sort: date desc
---

# Latest from the Blog
```

This pulls just three articles, sorted newest first, for a teaser section. The full blog page still shows everything.

A `fetch:` like this narrows the query for one section: its `where:` keeps the records that also
match, its `sort:` puts them in another order, and its `limit:` takes the first few. It can never
add a record the query leaves out — a `limit:` larger than the query's still shows only what the
query selects — and it cannot change the query's `scope:`: for another folder, declare
another query.

---

## Individual Pages for Records

Records become even more useful when each one gets its own page — like `/blog/design-tips` for a blog article or `/team/alice` for a team member.

### The [slug] page

A page whose name is in square brackets is a **parametric page** — one page with an address for each record (other tools call these dynamic routes). It sits under the page that names the query:

```
pages/
└── blog/
    ├── page.yml          ← The blog page: names the query
    ├── list.md
    └── [slug]/           ← One page, with an address for each article
        ├── page.yml
        └── article.md
```

```yaml
# pages/blog/page.yml
title: Blog
query: articles
```

`[slug]` stands for the record's identifier. The article whose identifier is `design-tips` is at `/blog/design-tips`, and one added in the app tomorrow has its address as soon as it's saved. You make the page once: its sections show whichever article the address names.

**The query decides which records get a page.** A query with `limit: 100` gives the 100 records it selects a page each, and no other; a `where:` on the query does the same. A `limit:` or `where:` on a section's `fetch:` only changes what that section shows.

The section inside `[slug]/` receives the individual item's content automatically. You don't need to do anything special in the markdown file — just set the section type:

```markdown
<!-- pages/blog/[slug]/article.md -->
---
type: Article
---
```

These addresses don't appear in navigation menus. They're meant to be reached through the list or direct links — and every list of the query links each record to its page, wherever the list appears.

### More from the same query, beside a record

A record's page often shows a few of its siblings — "more articles", "related posts". Add a section to the `[slug]` page that names the same query and leaves out the record the page is about:

```markdown
<!-- pages/blog/[slug]/more.md -->
---
type: ArticleTeaser
fetch:
  query: articles
  current: exclude   # every article except this page's
  limit: 3
---

# More from the blog
```

`current: exclude` works on a section of a `[slug]` page. `current: include` shows all of them, this one included — for a previous / next pager.

For the full blog recipe with step-by-step setup, see [Recipes](./recipes.md). For everything about these pages — pages below one, `[...path]`, what the URL matches — see [Parametric Pages](../reference/dynamic-routes.md).

---

## Drafts

To keep a record off your live site without deleting it, make it a draft. In the app you choose under the record's title, *Ready* or *Draft*. In its file it is `draft: true`, in the frontmatter:

```markdown
---
title: Upcoming Feature Announcement
date: 2025-07-01
draft: true
---

This article won't appear on the site until it's no longer a draft.
```

A draft is still a record — it stays in `records/` — but it's left out wherever the site is shown: a build for hosting leaves it out of every query, and so does `uniweb dev`. To preview it where it will appear, start the dev server with `uniweb dev --hidden`. Records without `draft:` are delivered.

Where another record points at a draft, such as a talk whose speaker isn't announced yet, the site shows that record without it, and shows it again once the draft is out.

This is useful for:

- **Drafts** you're still writing
- **Scheduled content** you've prepared ahead of time
- **Archived items** you want to keep but take off the site

When it's ready, remove the line (or set `draft: false`).

To keep a file out of the site's records altogether — work that isn't a record yet — start its name with `_`: `_new-idea.md` is never read.

---

## Keeping Images with Your Content

You can store images and other files right next to your markdown files. This keeps everything for one item in the same place.

```
records/article/
├── design-tips.md
├── design-tips-cover.jpg     ← Cover image for the article
├── spacing-diagram.svg       ← Diagram used in the article
├── getting-started.md
└── getting-started-hero.jpg
```

Reference these files with `./` in your markdown:

```markdown
---
title: Design Tips for Small Teams
image: ./design-tips-cover.jpg
---

![Spacing example](./spacing-diagram.svg)
```

The `./` means "in the same folder as this file." The build processes these references automatically — you don't need to worry about where the files end up in the final site.

**Tip:** Name your images to match the markdown file they belong to. `design-tips-cover.jpg` clearly belongs to `design-tips.md`. This keeps things organized as your records grow.

---

## Beyond Blogs

Records work for any repeating content, not just articles. Here are a few common patterns.

### Team directory

```
records/person/
├── alice-park.md
├── bob-silva.md
└── carol-wu.md
```

```markdown
---
title: Alice Park
role: Lead Designer
image: ./alice-park.jpg
order: 1
---

Alice leads the design team with a focus on accessibility and design systems.
```

```yaml
# site.yml
queries:
  team:
    schema: '@/person'
    sort: order asc
```

### Product catalog

```
records/product/
├── starter-plan.md
├── pro-plan.md
└── enterprise-plan.md
```

```markdown
---
title: Pro Plan
price: $49/month
features: [Unlimited projects, Priority support, Custom domains]
image: ./pro-plan-icon.svg
order: 2
---

Everything you need to grow. Includes all Starter features plus priority support and custom domain mapping.
```

```yaml
# site.yml
queries:
  products:
    schema: '@/product'
    sort: order asc
```

### Case studies

```
records/case/
├── acme-corp.md
├── globex.md
└── initech.md
```

```markdown
---
title: Acme Corp
industry: Manufacturing
image: ./acme-logo.svg
date: 2025-04-20
tags: [enterprise, manufacturing]
---

## The Challenge

Acme needed to consolidate 12 regional websites into a single platform.

## The Solution

We built a multilingual site with dynamic routing for each region.

## Results

- 60% reduction in maintenance costs
- 3x faster content updates
```

```yaml
# site.yml
queries:
  cases:
    schema: '@/case'
    sort: date desc
```

---

## Excerpts

When records are displayed as a list — blog cards, product summaries, search results — each item needs a short preview. These are called excerpts.

**Write one** in the record's `excerpt` field:

```markdown
---
title: Design Tips for Small Teams
excerpt: Practical advice for teams without a dedicated designer — constraints, borrowed patterns, and the art of shipping early.
---
```

A list's cards show it. So do the preview of a link to the article's page and a search result, unless the record has a `description` or a `summary`, which come first there.

**If you don't write one,** a static site makes it from the first ~160 characters of the body. A site hosted by Uniweb shows each record as you wrote it, so its card has no excerpt, while a link's preview and a search result use the first words of the text.

For a static site, the query can say how long an automatic excerpt is, or name a field to take it from:

```yaml
queries:
  articles:
    schema: '@/article'
    sort: date desc
    excerpt:
      maxLength: 200          # Characters (default: 160)
      field: description      # Use this field when the record has it
```

---

## Tips

- **Start with two or three items.** You can always add more later. Starting small lets you settle on the right frontmatter fields before writing dozens of files.

- **Choose identifiers people can read.** A record's identifier ends its address (`/blog/design-tips`). The app makes one from the title; in a project it is the file's name, so use lowercase words joined by hyphens.

- **Keep schema directories flat.** Put every file directly in its schema's directory. `records/article/design-tips.md` works; `records/article/2025/design-tips.md` is read as the `2025` schema of an `article` organization, which is not what you meant. Group in `records/folder.yml` instead.

- **Items vs. records — a rule of thumb.** If you're writing content that fits naturally in one section (a few feature cards, a short FAQ), use items in a single markdown file. If the content is a growing catalog (blog posts, team members, products), use records.

- **Use consistent frontmatter.** If your blog articles use `date`, `author`, and `tags`, add those fields to every article — even if some are optional. Consistency makes your content predictable and easier to maintain.

- **Preview with `pnpm dev`.** Records update automatically during development: add or edit a file in `records/`, or change `records/folder.yml` or `queries.yml`, and the site refreshes.

---

## Quick Reference

| What you want to do | How to do it |
|---------------------|-------------|
| Add a record | In Uniweb App: your site's *Records*, *Add content*. In a project: a file in `records/<schema>/` |
| Have it show on the site | Nothing more, once the site has been published: it shows within minutes. A static host needs a new build |
| Change its address | In the app: *Rename…*, *Identifier*. In a project: rename the file |
| Keep a file out | Start its name with `_` |
| Organize them into folders | In the app: *New subfolder*. In a project: `- folder: archive` in `records/folder.yml` |
| Reach them | Add a query to `queries.yml` — `recent: { schema: '@/article' }` |
| Sort them | `sort: date desc` or `sort: title asc` on the query |
| Filter them | `where: { tags: featured }` on the query |
| Show on a page | `query: articles` in `page.yml` |
| Show a subset | `fetch: { query: articles, limit: 3 }` in section frontmatter |
| Give each record a page | Add a `[slug]/` page under the page that names the query |
| Show more beside a record | `fetch: { query: articles, current: exclude, limit: 3 }` in a section of the `[slug]/` page |
| Keep a record off the live site | Make it a draft: under its title in the app, `draft: true` in its file |
| Add an image | Store next to the `.md` file, reference with `./` |
| Write an excerpt | Add `excerpt:` to its frontmatter |

---

## What's Next?

- **[Predicates](./predicates.md)** — Filtering with `where:` clauses and saved views
- **[Writing Content](./writing-content.md)** — How to write sections in markdown
- **[Recipes](./recipes.md)** — Copy-paste patterns including a full blog setup
- **[Site Setup](./site-setup.md)** — Site configuration, pages, locales, and more
- **[Translating Your Site](./translating.md)** — Add multiple languages

For technical details, see [Records](../reference/content-collections.md) and [Queries](../reference/queries.md).
