---
description: "What an institution's entries hold as a component receives them: profiles, projects, groups, units, publications and articles, and the links between them."
---

# The Academic Types

What an institution's people keep in its Uniweb, as a section type of yours receives it. A list carries each entry's **brief**, its fields at the top; a key declared `whole: true` receives the brief under `brief`, and the entry's other sections beside it. Every field but the ones marked with a star may be empty, since each person fills in what they want to show. The files, with what each field is for: [`src/academic`](https://github.com/uniweb/schemas/tree/main/src/academic).

---

## What each holds

| type | in the brief, so in every list | in the entry whole |
|---|---|---|
| **`@academic/profile`**, a person | `first_name`, `middle_name`, `family_name`★, `name_suffix`, `pronouns`, `member_type`, `position_title`, `unit`, `second_unit`, `short_bio`, `keywords`, `photo`, `cover` | `contact` (`email`, `phone`, `office`, `orcid`), `biography.text`, `research.description`, `links`, `office_hours`, `teaching`, `degrees`, `appointments`, `affiliations`, `supervision`, `publications`, `articles` |
| **`@academic/project`** | `title`★, `summary`, `status`, `start_date`, `end_date`, `funding_sources`, `keywords`, `unit`, `groups`, `cover` | `about` (`abstract`, `homepage`), `members`, `partners`, `publications`, `articles` |
| **`@academic/group`**, a lab, a centre or a research group | `name`★, `kind`, `unit`, `summary`, `keywords`, `photo` | `about` (`description`, `homepage`, `email`), `members`, `partners`, `publications`, `articles` |
| **`@academic/unit`**, a faculty, a school or a department | `name`★, `short_name`, `kind`★, `parent`, `homepage`, `image` | `about.description`, `contact` (`email`, `phone`, `address`) |
| **`@academic/publication`** | the whole citation: `title`★, `authors`, `date`, `type`, `status`, `published_in`, `volume`, `issue`, `pages`, `publisher`, `doi`, `url`, `pdf`, `keywords`, `image` | `about.abstract`, `materials` (code, data, slides, video), `details` |
| **`@std/article`** | `title`★, `author`, `date`, `excerpt`, `image`, `tags` | `body` |

---

## What the values are

| a value | arrives as | draw it with |
|---|---|---|
| a picture (`photo`, `cover`, `image`) | an object with its `url` | kit's [`<Image value={person.photo}>`](../reference/kit-reference.md#image) |
| another entry (`unit`, `parent`, a member, a publication) | `{ entity, brief }`: its identity and its brief. The `unit` inside another entry's brief names its own `parent` by its `entity` alone | its page, from its type ([linking entries](./building-one.md#link-one-entry-to-another)) |
| a choice (`status`, `kind`, `role`, `member_type`, `link_type`) | its value, `principal_investigator` | [its words](./building-one.md#say-a-choice-in-words), in English and French |
| a date | `2026`, `2026-05` or `2026-05-14`, whichever its author knew | kit's [`<DateText>`](../reference/kit-reference.md#datetext-formatdate-and-dayof) |
| a long text (`biography.text`, `abstract`, `description`) | a rich-text document | kit's [`<Render>`](../reference/kit-reference.md#render-vs-prose) |
| `authors` of a publication | a list of names, in order | `formatReference(publication, { style })` from `@uniweb/scholar`, in the citation style you choose |

A text comes in the page's language when its author wrote it in that language, and otherwise in the one they wrote.

A person's `unit` and `second_unit` are units the institution has placed them in, so the people of a department are the ones it says. The `appointments` in a profile are the person's other positions, each with its unit and its title.

**An entry its owner made private is left out wherever it is named:** a project's list of members holds the people whose profile is public. A row can then arrive with a role and nobody in it, so check for the brief: `members.filter((row) => row.member?.brief)`.

---

## From one entry to another

Some links are in the entry, and come with it whole: a person's publications and articles, a project's members and groups, a group's members. The others are asked from the other side, with a condition on the section's fetch. On a `[uuid]` page, `:slug` is the entry the page is about.

| on the page of | show | the section's fetch |
|---|---|---|
| a person | their projects | `{ query: projects, where: { members.member.entity: :slug } }` |
| a person | their groups | `{ query: groups, where: { members.member.entity: :slug } }` |
| a group | its projects | `{ query: projects, where: { groups.entity: :slug } }` |
| a unit | its departments | `{ query: units, as: parts, where: { parent.entity: :slug }, current: exclude }` |
| an article | who lists it | `{ query: people, where: { articles.article.entity: :slug } }` |
| an article | the project it is about | `{ query: projects, where: { articles.article.entity: :slug } }` |

A faculty's people include those of its departments, and a person may belong to two units:

```yaml
fetch:
  query: people
  limit: 12
  where:
    or:
      - { unit.entity: :slug }
      - { unit.brief.parent.entity: :slug }
      - { second_unit.entity: :slug }
      - { second_unit.brief.parent.entity: :slug }
```

---

## See Also

- [Building an Institutional Site](./building-one.md)
- [Data Schemas](../development/data-schemas.md)
- [Queries → `where`](../reference/queries.md#where--which-records-match)
