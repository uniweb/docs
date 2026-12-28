---
description: "The two ways a component gets data: the author names a query, which a visitor may narrow, or the component fetches from an API it knows."
---

# Component Data Patterns

Uniweb supports two different ways a component ends up with data. They look similar from a distance but answer different questions about *who knows what*:

| | Role 1 — author-driven fetching | Role 2 — component-driven fetching |
| --- | --- | --- |
| **Who knows the endpoint?** | The content author | The component |
| **Who writes the fetch?** | The site author, in `page.yml` / frontmatter | The component, in React |
| **Component's job** | Render whatever `content.data.*` arrives | Fetch its own data, render it |
| **What a visitor picks** | Narrows the author's records, through [`useRecords`](../reference/kit-reference.md#userecords) | Goes into a request the component writes |
| **Component's domain knowledge** | Zero — the same Hero can render any data | Full — the component knows what "search results" means |

Both are valid. Neither is better. They're different tools for different situations, and they coexist cleanly in the same site.

This page explains both, why they're separate, what to use when, and what Uniweb can (and can't) do to make Role 2 nicer.

---

## Why Role 1 exists (and why it's unusual)

Most React frameworks — Next.js, Remix, plain Vite — don't offer a runtime that lets a content author pick a URL and hands the resulting data to a component that doesn't know where it came from. Data fetching in those frameworks is always the developer's job: a component either calls `fetch()` itself or a route loader hard-coded at build time fills its props.

Uniweb is built around Component Content Architecture (CCA): a strict separation between *what the site says* and *how it's built*. Content authors — often non-developers — compose pages by choosing section types and writing markdown. Component developers — often not the same people — build reusable section types. The two roles don't share files and can't break each other's work.

Role 1 falls out of that separation. If a content author is going to reference data in their page (`query: articles`), the author is the one who knows which dataset. The component that renders those articles — a `BlogList`, a `TeamGrid` — is designed to work with *any* articles-shaped data, regardless of where it came from. That's what makes it reusable across sites: it doesn't care.

So the runtime does the fetching. The author names a query — over the site's own records, or an external query declared in `queries.yml` — the runtime fetches; the component receives `content.data.articles` and renders. The component has zero domain knowledge of the backend. That's the feature.

```yaml
# pages/blog/page.yml
title: Blog
query: articles           # author says what to fetch
```

```jsx
// ArticleList — no domain knowledge, no fetch code, no endpoint awareness
export default function ArticleList({ content, block }) {
  if (block.dataLoading) return <DataPlaceholder />
  const articles = content.data.articles || []
  return <ul>{articles.map((a) => <li key={a.$name}>{a.title}</li>)}</ul>
}
```

The component works for *any* site's articles, not just one specific backend. That's the CCA payoff. The author drives; the component is a clean consumer.

See [Working with Data](./working-with-data.md) for the mechanics — queries, what a section receives, parametric pages, whole records.

---

## When Role 2 applies

The moment your component has to know an API — a `q=` query param, a pagination cursor, a filter shape that API understands — it's not a domain-agnostic consumer anymore. It's a domain-aware component.

Examples:

- **A search box that hits a search API.** The component knows the endpoint, knows the query parameter, knows how to parse results.
- **Infinite scroll over an API that pages its results.** The component tracks that API's cursor and issues follow-up fetches. (A long list of the author's own records is not this: see [When a visitor narrows a list](#when-a-visitor-narrows-a-list).)
- **A drill-down selector.** Pick country → fetch provinces. The component knows provinces come from `/api/provinces?country=X`.
- **A data-viz widget talking to its own analytics backend.** It knows the dimensions, the filters, the aggregation API.

Uniweb's answer for these is completely standard: **standard React.** Write a `useEffect + fetch`, manage the response in `useState`, render what you get. There is no framework mechanism between the component and the network, and there doesn't need to be.

```jsx
// Domain-aware search component — it knows what "search" means for its backend
import { useState, useEffect } from 'react'

export default function SearchBox({ params }) {
  const [q, setQ] = useState('')
  const [results, setResults] = useState([])
  const [loading, setLoading] = useState(false)

  useEffect(() => {
    if (q.length < 2) return
    const controller = new AbortController()
    setLoading(true)
    fetch(`${params.endpoint}?q=${encodeURIComponent(q)}`, { signal: controller.signal })
      .then((r) => r.json())
      .then((data) => setResults(data.results || []))
      .finally(() => setLoading(false))
    return () => controller.abort()
  }, [q, params.endpoint])

  return (
    <div>
      <input value={q} onChange={(e) => setQ(e.target.value)} />
      {loading ? <Spinner /> : <ResultList items={results} />}
    </div>
  )
}
```

No framework machinery. No dispatcher. No `page.yml` fetch config — the author didn't have anything to say about this. The component owns the interaction.

This is not second-class. It's the right tool for the job. The `agents.md` guide explicitly says: "once the runtime parses content and hands it to your component as `{ content, params }`, it's standard React." Everything a React component can do, a Uniweb component can do.

---

## How to tell which role you're in

A simple test: **does the component know where its data is, or how to ask for it?**

- **No — it renders what arrives.** Role 1. The author names a query; the runtime fetches; the component reads `content.data`.
- **No — and a visitor picks some of it.** Still Role 1. The component passes on what they picked, in terms of its own key and the records' own fields.
- **Yes — it holds an endpoint, builds that API's requests, issues follow-ups.** Role 2. The component fetches its own data with standard React.

If you find yourself wanting to pass an API's `variables` from a component into a fetch the runtime makes, you're trying to bridge the two roles. Don't. The moment your component knows about those `variables`, it's already a Role 2 component — and Role 2 components fetch on their own. The framework doesn't need to help with that step.

---

## Both roles on the same page

A page can have sections of both kinds side by side. The runtime fetches `articles` for the top of the page; a search widget at the bottom does its own `fetch()` for live results. Nothing about Role 2 conflicts with Role 1. The runtime runs Role 1 fetches at block lifecycle; Role 2 components run their own fetches whenever their internal logic decides.

```text
pages/dashboard/
├── page.yml          # query: articles — Role 1: the runtime fetches this
├── 1-articles.md     # type: ArticleList — reads content.data.articles
└── 2-search.md       # type: LiveSearch, endpoint: /api/search — Role 2: fetches its own results
```

---

## When a visitor narrows a list

A visitor picks a category, types a name, asks for more. This looks like a component fetching its own data, and it isn't: the author still says which records the section shows, and the visitor takes some of them. Which tool to use depends on how many of them the section holds.

**It holds all of them: filter in place.** A site's 40 projects arrive with the page, and a filter reshapes what's visible. Keep the choice in state and pick the records from the ones you have, with `@uniweb/core`'s `matchWhere` for a condition. Nothing is asked. The `academic-metrics` template works this way: its page fetches the members once, a selector writes to `page.state`, and each section recomputes from the members that match ([`usePageState`](../reference/kit-reference.md#usepagestate--usewebsitestate)).

**It holds the first of many: ask for the rest.** A catalogue of 3,000 products gives its section 24. The products of one category are among the 3,000, so the section has to ask, and [`useRecords`](../reference/kit-reference.md#userecords) does:

```jsx
import { usePageState, useRecords } from '@uniweb/kit'

export default function Products({ block }) {
  const [category, setCategory] = usePageState('category', '')
  const { records, loading, next, more } = useRecords({
    block,
    key: 'products',          // the key its meta.js declares
    where: { category },      // what the visitor picked
  })
  // …
}
```

Look at what the component doesn't know: which query the site filled `products` from, where its records are, how a page of them is asked for. That is why it is still Role 1, and why the same section type works on the next site, whatever its author calls the query. What the author wrote holds, too: a section told to show what is in stock never shows anything else, whatever a visitor picks.

**In doubt, ask.** `useRecords` is right in both cases. It asks nothing until a visitor chooses, and a list that grows from 40 records to 4,000 needs no change. Filtering in place is worth it when the page holds everything and an answer without a request matters.

---

## What the framework offers Role 2

Role 2 components are free to do whatever they want with the browser's `fetch` API, `axios`, `@tanstack/react-query`, or anything else. They're not second-class citizens and they don't need the framework's permission.

A component that fetches an address of its own can also use kit's [`useFetched`](../reference/kit-reference.md#usefetched--usecacheentry), which gives it some of the framework's plumbing:

- **The shared cache.** Two components asking for the same request share one fetch and one cache entry.
- **Response unwrapping.** `transform: 'data.items'` picks the records out of a wrapped response, the way an external query's `transform:` does.
- **Abort on unmount.** The request is cancelled when the component goes away — no `AbortController` boilerplate.

```jsx
import { useFetched } from '@uniweb/kit'

function SearchResults({ params, q }) {
  const { data, loading, error } = useFetched(
    q.length >= 2 ? { url: `${params.endpoint}?q=${encodeURIComponent(q)}`, transform: 'results' } : null,
  )
  if (loading) return <Spinner />
  if (error) return <p>{error}</p>
  return <ResultList items={data || []} />
}
```

It is an opt-in convenience, not a requirement: a component that wants full control over its own fetching remains free to reach for raw `fetch()` or anything else.

---

## What the runtime deliberately does NOT do

For clarity, because these come up:

- **The runtime does not run Role 1 fetches again when state changes.** `BlockRenderer` fetches once per block lifecycle, and it does not observe `page.state` for fetch inputs. State is for UI. A component that wants other records of its list asks for them, with `useRecords`.
- **There is no `block.refetch(variables)` method.** What a visitor can change is what a section takes of the author's records: a condition, an order, how many. An API's own variables belong to a component that knows the API, which is Role 2 and uses standard React.

---

## Summary

- **Role 1 (author-driven):** the CCA pattern. Author writes `fetch:`, runtime fetches, domain-agnostic component reads `content.data`. This is Uniweb's distinctive offering and what makes portable foundations possible.
- **Role 2 (component-driven):** standard React. Domain-aware component fetches its own data. Fully supported; no framework machinery needed.
- **The test:** does the component know where its data is, or how to ask for it? Yes → Role 2. No → Role 1.
- **A visitor's filter, order or "more" is Role 1.** Pick from the records the section holds when it holds them all, and ask with `useRecords` when it holds the first of many.
- **Kit's `useFetched`:** gives a Role 2 component the shared cache, response unwrapping and abort-on-unmount. Plain React works too.

---

## See also

- [Working with Data](./working-with-data.md) — Role 1 mechanics: queries, what a section receives, parametric pages, whole records.
- [Data Sources](./data-sources.md) — Role 1 beyond the site's own records: external queries, a host's live records, foundation transports.
- [Data Fetcher Architecture](../architecture/data-fetcher-architecture.md) — Dispatcher internals, cache keys, delivery paths.
