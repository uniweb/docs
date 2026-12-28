---
description: "Records are repeating structured content, added in Uniweb App or as files in records/: where the files live, the folders that organize them, their formats, and what a record holds."
---

# Records

Blog posts, team members, schedules, references — any repeating structured content — are **records**. A site keeps them in one pool, which people add to in Uniweb App and which a project holds as files in `records/`, one for each record. Pages reach them by a query, wherever each was written.

A record saved in the app is live as soon as it's saved, on a published site that serves its records. `uniweb pull` brings it into the project as a file, and `uniweb push` sends the ones written there. [Working with Records](../authoring/collections.md) starts from the app.

This page covers the files: where they live, how they are organized, their formats — `.md` for rich content with body text, `.yml`/`.yaml` for pure structured data, `.json` for data exported from another tool, `.bib` for bibliographic references — and what a compiled record holds. What a query can say about them is [Queries](./queries.md); how a page names a query is [Data Fetching](./data-fetching.md).

## The Data Layer

Three files answer three separate questions, and keeping them apart is the whole design:

| | question | answer |
|---|---|---|
| `records/{schema}/` | what does this site **have**? | one file per record; the directory names its data schema |
| `records/folder.yml` | how is it **organized**? | optional — folders a query can read one of |
| `queries.yml` | how is it **reached**? | named queries; a page names one |

A page names a query, never a file. A site with no backend reads the file a build generates from the query in `public/data/`; the same site published to a host that serves records live reads them from there, with nothing in the page changed.

There are two ways to provide data to components:

**Records** (`records/`) — author content as files. Markdown records get ProseMirror content bodies, excerpts, and co-located assets automatically; YAML and JSON records pass through as they are. Use `.md` for content with body text (blog posts, case studies), `.yml` or `.json` for purely structured data (schedules, pricing tiers).

**External queries** (`url:` in `queries.yml`) — for records another system holds and serves as public JSON. Components receive them the same way, through `content.data`. See [Queries → External queries](./queries.md#external-queries).

**Rule of thumb:** if authors maintain the content, use records in `records/`. If it comes from an external system at request time, use an external query.

> **Don't write to `public/data/`.** It is the build's output directory. A file you put there is overwritten without warning as soon as a query takes the same name, and it gets none of what a record provides — no i18n extraction, no schema validation, no per-record files, no editor support. Data exported from another tool belongs in `records/` as well, one file per record (a `.bib` file holds its entries, each named by its cite key).

---

## Quick Start

### 1. Put records in a schema's directory

Every file in `records/` is a record. The directory names the data schema —
`records/article/` is `@/article`, your foundation's own; `records/std/article/`
is `@std/article`, a shared standard. Every record needs its schema: `@/article`
is the foundation's `schemas/article.yml` ([Data Schemas](../development/data-schemas.md)),
and a directory whose schema nothing defines stops the build, naming the file to write.

```
site/
└── records/
    └── article/
        ├── getting-started.md
        ├── design-patterns.md
        └── advanced-features.md
```

### 2. Write content with frontmatter

```markdown
---
title: Getting Started with Uniweb
date: 2025-01-15
author: Sarah Chen
tags: [tutorial, beginner]
---

Learn how to build your first site with Uniweb.

## Installation

First, create a new project...
```

### 3. Declare a query in `queries.yml`

```yaml
# queries.yml
articles:
  schema: '@/article'
  sort: date desc
```

### 4. Name the query on a page

```yaml
# pages/blog/page.yml
title: Blog
query: articles
```

The query's records reach the page's sections whose component declares `articles`. On a site with no backend, the build generates `public/data/articles.json` from the query, and that is what the page reads. To show fewer — `fetch: { query: articles, limit: 3 }` — see [Data Fetching → Narrowing a query](./data-fetching.md#narrowing-a-query).

---

## The `records/` Folder

Every file in a schema's directory of `records/` is a record — putting it there is what makes it one. **The directory it sits in names its data schema:**

| on disk | schema |
|---|---|
| `records/article/getting-started.md` | `@/article` — the foundation's own |
| `records/std/person/alice.yml` | `@std/person` — the shared standard set |
| `records/acme/project/cinder.json` | `@acme/project` — an organization's |

A file whose name starts with `_` is not a record, and neither is anything in a folder whose name does — a place for work in progress. The one file at the top of `records/` is [`folder.yml`](#folders-recordsfolderyml), its organization; any other file there names no schema and is reported. `site.yml` can move the folder, `folder.yml` included: `paths: { records: ../shared/records }`.

Records of a type another site of the project owns — the same products, team or prices on several sites — stay in that site's folder. The other sites [mount that site's records of the type](./site-configuration.md#mounting-records-from-another-site) under `paths:`, and read them as their own. With a backend, each site then shows the one record: a push places it by reference, never as a copy. Pointing two sites' `paths: { records: … }` at one folder shares the files, which is enough for a static build; with a backend, each site's push sends that folder's records as its own, so the backend holds two of each, and an edit in the app through one site never reaches the other.

Keep schema folders flat. A folder two levels deep names an organization's schema, so `records/article/2025/design-tips.md` is read as the `2025` schema of an `article` organization — outside every `@/article` query. Files three or more levels deep are skipped, with a warning. To group records, place them in [folders](#folders-recordsfolderyml) in `records/folder.yml` instead.

Every record has a data schema. It gives records a typed shape, used for validation, for translation and for the form the app edits a record with — and it decides how a record is written and what a component receives: a schema of one section is written flat, any other by section, and a component receives each record as its **brief** — the brief's fields at the top — or, when it declares its key `whole: true`, **whole**, each section under its own name ([Entity Content → What a component receives](./entity-content.md#what-a-component-receives)). A list carries briefs, so an article's body is never in its list.

### Link records

A link — a video, a page elsewhere, a document online — is a record of **`@uniweb/link`**, a schema every site has without declaring one. Put one file per link in `records/uniweb/link/`, holding its `url` and nothing else:

```yaml
# records/uniweb/link/launch-video.yml
url: https://www.youtube.com/watch?v=abc
```

A link's display text and tags are its [folder entry's](#folders-recordsfolderyml), as for any record — give them in `records/folder.yml`, where a label can be one text or one per language:

```yaml
- path: uniweb/link/launch-video.yml
  label: Launch video
  tags: [media]
```

A query selects links by that schema, and a component declares them the same way:

```yaml
# queries.yml
videos:
  schema: '@uniweb/link'
```

```javascript
// meta.js
data: { videos: '@uniweb/link' },
```

Each link reaches the component as `{ url, $name, $label, $tags }` — `$label` and `$tags` when its entry gives them. A link's `url` is absolute — a scheme and `://`, like `https://…`; a relative path or a `mailto:` is refused when you push. A link record has no body and no other fields, and `uniweb push` sends no `draft: true` link: a link cannot yet be kept off a published site while it is in the site's folder.

A site that goes to a backend must have a component that declares the type — `data: { videos: '@uniweb/link' }` — for a query over it to be accepted.

### File records

A file — a PDF, a spreadsheet, a download of any type — is a record of **`@uniweb/file`**. The file itself is the record: drop it into `records/uniweb/file/`, and it is a record named by its file name without the extension. Nothing in it is read, whatever its type.

```
records/uniweb/file/brochure.pdf        → a record named `brochure`
records/uniweb/file/price-list.xlsx     → a record named `price-list`
```

Its display text and tags go on its [folder entry](#folders-recordsfolderyml), like any record's:

```yaml
- path: uniweb/file/brochure.pdf
  label: Brochure
  tags: [print]
```

A query selects files by that schema and a component declares them the same way (`schema: '@uniweb/file'`, `data: { downloads: '@uniweb/file' }`). Each reaches the component as `{ file, $name, $label, $tags }`, where `file` describes the asset:

```javascript
{
  file: { url: '/records/uniweb/file/brochure.pdf', name: 'brochure.pdf', mime: 'application/pdf', size: 48213 },
  $name: 'brochure',
  $label: 'Brochure',
  $tags: ['print'],
}
```

Link to `file.url`, and show `file.name`, `file.mime` or `file.size` as a downloads list needs. The build publishes each file for the site to serve; `uniweb push` uploads it with the site's other media, and a pull fetches it back into `records/uniweb/file/`. Two files with the same name and different extensions are one name too many — rename one.

---

## Folders: `records/folder.yml`

Folders are the order someone keeps the records in: a year, an issue, a department. They are the ones people make in the app, written in a file, and `records/folder.yml` is optional, since many sites need none. A folder builds no navigation and is no part of any URL; a query can read one. Every record sits at the top of the site's records folder unless `folder.yml` places it in one:

```yaml
# records/folder.yml
- folder: archive
  label: The Archive            # a folder's display text
  records:
    - article/2019-*.md         # in archive
    - path: article/2020-launch.md
      tags: [featured, press]   # what the folder says about this record
      label: The launch
```

A path under a folder is relative to `records/`, naming one file or matching many; `*` matches within one directory. A query reads one folder with [`scope: archive`](./queries.md#scope--a-branch-of-the-folder); a record does not carry its folder. The organization is yours to choose: it does **not** mirror the `records/` layout, which names schemas and nothing else.

**What the folder says about a record.** A record's entry can be `{ path, tags, label }` rather than a path. `tags` are the entry's own labels, kept in the order written, and `label` is its display text. A component receives them beside the record as `$tags` and `$label` — absent when the entry gives none — and a query reads them like any other key: `where: { $tags: featured }`. A pattern gives every record it matches the same tags. A folder takes `tags:` too.

**A label in several languages.** A `label` — a record entry's or a folder's — is one text, in the site's language, or one text per language:

```yaml
- path: article/2020-launch.md
  label: { en: The launch, fr: Le lancement }
```

`$label` is the text for the page's language, else its base language (`fr-CA` → `fr`), else the site's language — and absent when the label has none of those.

**`folder.yml` places a record once.** Placing the same file twice is an error, and the build names both entries. A computed subset — "this year", "the five most recent" — is a **query**, not a second placement. In the app a record can be shown in a second folder as well: `uniweb pull` says which, your files keep the place they have, and a push leaves the other as it is.

`folder.yml` never lists records at the top level — every record in `records/` is one already — so a path there is reported as an error. The exception is an entry that gives a record `tags:` or a `label:`: `- path: news/welcome.md` with `tags: [pinned]` keeps the record at the top and says what the folder knows about it. A `folder.yml` the build cannot read as a list — invalid YAML, or a mapping — stops the build.

It lives in the directory it organizes, the way a pages folder's `folder.yml` does: it moves with `paths.records`, and a records directory several sites build from brings its folders with it. A `records.yml` at the site root — where this file lived before — stops the build and names the move: `git mv records.yml records/folder.yml`.

### With a backend

`uniweb push` sends the site's records, and the backend holds them in the site's folder:

| | on a build (`uniweb build`, `pnpm dev`) | on `uniweb push` |
|---|---|---|
| no `records/` directory | no records | the backend's records are left as they are |
| a `records/` directory | every record in it | every record in it is sent |
| a directory whose data schema nothing defines | the build stops, naming the directory | the push stops, naming the directory — nothing is sent |
| an empty `records/` directory | no records | every record leaves the site's folder — the CLI asks first |

**What people do in the app is kept.** A push that sends records is refused when one was added, removed, moved or given another identifier in the app since your last pull, and it says which. `uniweb pull` brings that into the files — a new record as a new file, another identifier as the file's new name — and the next push goes through.

Records pushed to a backend are served once the site has been published with the `records` service on (`records: true` under `services:` — [Site Services](./site-services.md)). From then on, the live site reads its records from the site's folder as it stands, so a push adds, changes or removes them there with no republish. Pages, by contrast, change on the live site when you publish.

A record that leaves the folder keeps living on the backend until it is deleted. It leaves because its file was deleted, it moved to another schema, or `records/` was emptied. The push that took it out offers to delete it, with a count, and so does each later push until it is answered. With `--yes` it deletes them without asking. With no terminal and no `--yes`, it keeps them and says so. A record another site's folder still places — a site that mounts this site's records — is kept, and said so: that site still shows it until its next push, and a later push of this site deletes it once no folder places it.

**Moving records to another schema.** Move the files into the new schema's directory, renamed or not, and push. A record keeps its type, so each moved record goes up as a new record of the new schema, in the place the old one had in the site's folder, and the push lists them. Leave each file's `$uuid` line as it is: that is how the push knows which record moved. The backend keeps the old records, where no site serves them, and the push offers to delete them. A field holding a secret stays with the old record, so the push names any such field, to be set again in the app. A page that routes records by `[uuid]` ([Parametric Pages](./dynamic-routes.md)) gives a moved record a new address; one that routes them by `[slug]` keeps it.
---

## File Formats

| File type | What it is | A compiled record holds |
|-----------|---------------|--------|
| `.md` | a content record (article-like) | the frontmatter fields, `content`, `excerpt`, `image` |
| `.yml`/`.yaml` | a data record | the fields you write |
| `.json` | a data record | the object's fields |
| `.bib` | bibliographic references | one record per `@entry`, named by its cite key |

Every record also carries `$name`, the identifier it has among the site's records. In a project that is its file's name, or a BibTeX entry's cite key, and `uniweb pull` names the file of a record made in the app by the identifier it was given there. A file holds one record, so the name is always its own: a `slug:` key, or a YAML or JSON file holding a list, stops the build and a push, naming the file. A single schema directory can hold all of them: some team members with a markdown bio, others as plain YAML.

### Markdown

The frontmatter holds the fields, and the body becomes the record's `content` — or, when the query's schema declares a content field, that field's value, in the section that declares it ([Entity Content → Markdown](./entity-content.md#markdown-frontmatter--body)):

```markdown
---
title: Getting Started with Uniweb
date: 2025-01-15
author: Sarah Chen
tags: [tutorial, beginner]
---

Learn how to build your first site with Uniweb.
```

### YAML

For records that are pure structured data — no body text, no excerpts, no images:

```yaml
# records/schedule/keynote.yml
title: Opening Keynote
speaker: Ada Lovelace
time: "09:00"
room: Main Hall
track: general
```

A YAML record skips ProseMirror conversion, excerpt generation and image detection: it compiles to `$name` and the fields you wrote.

### JSON

A `.json` file holds one record, an object, named by the file:

```json
// records/person/alice.json
{
  "name": "Alice",
  "role": "Engineer",
  "avatar": "/images/alice.jpg"
}
```

To bring in a dataset, write each entry to a file of its own, named as the record is (`records/product/widget-a.json`, `records/product/widget-b.json`): a file holding an array stops the build, naming the file.

### `draft: true`

A record with `draft: true` is still a record — it stays in `records/` and in its folder — but it is not delivered: a build for hosting leaves it out of every query, in every format, and copies none of its files. `uniweb dev` leaves it out too, and `uniweb dev --hidden` keeps it, so you can preview it; `uniweb validate` checks it. A record without the field is delivered.

A reference to a draft is left out with it, so a record that points at one is delivered without that field, or with a shorter list, on a static site and a hosted one alike. Nothing changes in the files, and the reference is back once the draft is delivered. In a component, read a reference as a field that may be absent: `talk.speaker?.brief.name`. An item of a list section keeps its place without the reference, and your component decides what to do with it: `project.members.filter((m) => m.member)` leaves out the members with none.

`uniweb push` sends a draft as a draft: a backend keeps it in the site's folder and does not deliver it, and `uniweb pull` writes `draft: true` back into a record kept off the site. Remove the line to deliver it again. (`published: false`, an older spelling, is refused.)

---

## What a Compiled Record Holds

| Field | Source | Notes |
|-------|--------|-------|
| `$name` | The record's identifier: in a project, its file's name | `getting-started.md` → `"getting-started"`, or a BibTeX entry's cite key. A `[slug]` or `[...path]` page matches it, on every site. A `slug:` key in the file stops the build — rename the file instead |
| `$branch` | `records/folder.yml` | The folder the record is placed in — `""` at the root, `"archive"` inside a `folder: archive`. The compiled file holds it for a query's [`scope:`](./queries.md#scope--a-branch-of-the-folder) to read; a component never receives it |
| `content` | Markdown body | ProseMirror JSON. When the query's schema declares a content field, the body is that field's value instead, where the schema puts it |
| `excerpt` | Frontmatter or body | Markdown records — see [Excerpts](#excerpts) |
| `image` | Frontmatter or body | Markdown records — see [Images](#images) |
| *your fields* | Frontmatter / file | Everything you write passes through: `title`, `date`, `author`, `tags`, … |

A record of a data schema is compiled in both shapes a component receives: the query's list, `/data/<query>.json`, holds each record's **brief** — the brief's fields at the top — and a file of its own, `/data/<query>/<name>.json`, holds it **whole**, each section under its own name ([Entity Content → What a component receives](./entity-content.md#what-a-component-receives)).

Once a query delivers a record to a component, it also carries `$route`, the URL of the page that shows it — see [Parametric Pages → Linking to a record](./dynamic-routes.md#linking-to-a-record).

### Example

```json
[
  {
    "$name": "getting-started",
    "$branch": "",
    "title": "Getting Started with Uniweb",
    "date": "2025-01-15",
    "author": "Sarah Chen",
    "tags": ["tutorial", "beginner"],
    "excerpt": "Learn how to build your first site with Uniweb.",
    "content": { "type": "doc", "content": [...] }
  }
]
```

---

## Excerpts

In a static build, a markdown record's `excerpt` is the first of these that exists, cut to 160 characters by default:

1. the record's own `excerpt:` field;
2. the frontmatter field the query's `excerpt.field` names, such as `description`;
3. the body's plain text, cut at a word boundary with `...`.

The query sets the length and the field — see [Queries → `excerpt`](./queries.md#excerpt--a-records-summary).

## Images

A markdown record's `image` is its `image:` field, or else the first image in its body:

```markdown
---
title: My Post
image: /images/hero.jpg  # explicit, from the site's public/ folder
---

Or automatically extracted from:

![Hero](./auto-detected.jpg)
```

---

## Co-located Assets

A record can reference files stored beside it, with a relative path — the record and its images move together.

```
site/
└── records/
    └── article/
        ├── getting-started.md
        ├── getting-started-diagram.svg
        ├── design-patterns.md
        └── design-patterns-architecture.png
```

```markdown
---
title: Getting Started
---

Here's how the architecture works:

![Architecture Diagram](./getting-started-diagram.svg)
```

At build time a `./` or `../` path in a markdown record's body or frontmatter — or in a YAML or JSON record's field — is copied to `public/records/`, at its path under `records/`, and rewritten to that URL:

```
public/
└── records/
    └── article/
        ├── getting-started-diagram.svg
        └── design-patterns-architecture.png
```

```json
{
  "$name": "getting-started",
  "content": {
    "type": "doc",
    "content": [
      {
        "type": "image",
        "attrs": {
          "src": "/records/article/getting-started-diagram.svg",
          "alt": "Architecture Diagram"
        }
      }
    ]
  }
}
```

A file keeps its place under `records/`: beside its record it is `/records/article/pic.png`, in a subfolder `/records/article/img/pic.png`, and a `../shared/logo.svg` elsewhere in `records/` is `/records/shared/logo.svg` — so two files that share a name never collide, and a record reachable by two queries has one copy at one URL. A file outside `records/` is copied to `/records/_external/`, with a short hash of its path in front of its name.

| Path | Resolution |
|-------------|------------|
| `./file.jpg` | The record file's directory |
| `../shared/logo.svg` | Relative to the record file's directory |
| `/images/hero.jpg` | The site's `public/` folder |
| `https://...` | External URL (unchanged) |

Co-located assets work for any media — images, `{role=video}` videos, `{role=pdf}` documents.

---

## Complete Example: Blog

```
site/
├── queries.yml            # how it is reached
├── records/               # every file is a record — the directory names the data schema
│   └── article/
│       ├── getting-started.md
│       ├── design-patterns.md
│       └── advanced-features.md
└── pages/
    └── blog/
        ├── page.yml       # query: articles
        ├── list.md        # type: ArticleList
        └── [slug]/
            └── article.md  # type: Article
```

```yaml
# queries.yml
articles:
  schema: '@/article'
  sort: date desc
```

```yaml
# pages/blog/page.yml
title: Blog
query: articles
```

The `[slug]` directory is a [parametric page](./dynamic-routes.md): it takes its parent's query, and each record gets a page — `/blog/getting-started`, `/blog/design-patterns`. Its sections receive the record the URL names as a list of one, `content.data.articles[0]`. Any other page can show a few of the same records — `fetch: { query: articles, limit: 3 }` — each linking to its page through `$route`.

---

## Development and Build

During development (`pnpm dev`):

- `records/` is watched: a record added, edited or removed regenerates the query files, and the page reloads.
- The runtime fetches local records live, as it would from a host, so what you see matches production.
- `site.yml`, `queries.yml` and `records/folder.yml` are watched too: an edit regenerates the query files and reloads, including a `folder.yml` created while the server runs.

During a production build (`pnpm build`), each query compiles to `public/data/<query>.json` before the Vite build, and the files are included in `dist/`.

---

## Edge Cases

| Situation | Behavior |
|-----------|----------|
| A query's schema directory is missing | Warning logged, the query has no records |
| A query matching no records | Warning logged, the query answers `[]` |
| Invalid frontmatter, YAML or JSON | Error naming the file, the file skipped |
| A `records/folder.yml` that is not a list | The build stops, naming the problem |
| A `records.yml` at the site root | The build stops, naming the move to `records/folder.yml` |
| Two folders with one name at one level of `records/folder.yml` | The build stops, naming both entries — merge them into one |
| A record with `draft: true` | Left out of a build for hosting and of `uniweb dev` (kept by `uniweb dev --hidden`); pushed to a backend, kept there without being delivered |
| A reference to a record with `draft: true` | Left out wherever the draft is: the field is absent, and a list loses the element |
| A record with `published: false` | The build stops, naming `draft: true` |
| Sorting by a field some records lack | Those records sort last, in either direction |
| A directory two levels deep in `records/` | Names an organization's schema |
| A path at the top level of `records/folder.yml` | Reported as an error; every record in `records/` is one already |
| A directory three or more levels deep | Skipped, with a warning |

---

## Translating Record Data

Record text is extracted for translation alongside page content (see [Internationalization](../development/internationalization.md#records-i18n)). A record's data schema says which of its fields are translated: its text and rich-text fields are, and a field that is an enum, a URL or an email, a number, a date, a file, a reference, or marked `translatable: false` is not — the same fields a push to a backend carries in each language.

```yaml
# foundation/schemas/event.yml
name: event
fields:
  title: string                                  # translated
  description: markdown                          # translated
  code: { type: string, translatable: false }    # one value in every language
  type: { type: string, enum: [workshop, talk] } # not translated
  startDate: datetime                            # not translated
  url: url                                       # not translated
```

### When the build cannot read the schema

A site whose foundation is not in the project — a copy of a site made in the app, say — keeps its records' data schemas on the backend, not on disk. There the extractor walks each record and extracts every string that looks like human-readable text. It skips:

- **Structural field names** — `slug`, `id`, `type`, `status`, `href`, `url`, `email`, `icon`, `target`, dates, etc.
- **Structural string patterns** — URLs, email addresses, ISO dates, hex colors, file paths, currency codes, plain numbers

A `records/<query>.schema.js` file beside the records is no longer read: the build names it, and the record's data schema is where its fields are described.

### Record identification

A record is identified in the manifest by its name, `$name`: its file's name, or a BibTeX entry's cite key, so every record has one.

---

## See Also

- [Queries](./queries.md) — which records a query selects: `schema`, `scope`, `where`, `sort`, `limit`
- [Data Fetching](./data-fetching.md) — naming a query from a page or section
- [Parametric Pages](./dynamic-routes.md) — one page per record
- [Working with Records](../authoring/collections.md) — the author's guide to records and queries
- [Entity Content Structure](./entity-content.md) — how a record of a multi-section schema is written
- [Content Structure](./content-structure.md) — how markdown content is parsed
