---
description: "Reference for @uniweb/kit, the API foundations build with: hooks, components such as Link, Image and Icon, utilities, and core's data classes."
---

# Kit & Core Reference

`@uniweb/kit` is the developer-facing API for Uniweb foundations. It provides React hooks for accessing site context, primitive components (Link, Image, Icon), and utility functions. When you need something from the framework, you import it from kit.

The data classes underneath — Website, Page, Block from `@uniweb/core` — are documented below for reference. You access them through hooks and the `block` prop, not by importing core directly.

---

## Hooks

### useWebsite

Access the current website instance.

```jsx
import { Link, useWebsite } from '@uniweb/kit'

function Header() {
  const { website } = useWebsite()

  return (
    <header>
      <h1>{website.name}</h1>
      <nav>
        {website.getPageHierarchy({ for: 'header' }).map(page => (
          <Link key={page.id} href={page.navigableRoute}>{page.label}</Link>
        ))}
      </nav>
    </header>
  )
}
```

#### Return Value

```js
const { website } = useWebsite()
```

| Property | Type | Description |
|----------|------|-------------|
| `website` | Website | The active website instance |

### useRouting

SSG-safe access to routing functionality. Returns hook functions that you call to get routing data.

```jsx
import { resolveRoute, useRouting, useWebsite } from '@uniweb/kit'

function SearchForm({ page = '/search' }) {
  const { website } = useWebsite()
  const navigate = useRouting().useNavigate()

  const submit = (event) => {
    event.preventDefault()
    const words = new FormData(event.target).get('q')
    navigate(resolveRoute(`${page}?q=${encodeURIComponent(words)}`, website))
  }

  return <form onSubmit={submit}><input name="q" type="search" aria-label="Search" /></form>
}
```

`navigate` takes an address as the page's language has it, which `resolveRoute(href, website)` gives: on a French page, `/search?q=ada` becomes `/fr/recherche?q=ada`. For something a visitor clicks, use [`<Link>`](#link-component), which does it for you.

#### Return Value

| Property | Type | Description |
|----------|------|-------------|
| `useLocation()` | function | Returns location object `{ pathname, search, hash }` |
| `useParams()` | function | Returns the route parameters of a parametric page |
| `useNavigate()` | function | Returns navigate function for programmatic navigation |
| `Link` | component | Router Link component (or `'a'` fallback) |
| `isRoutingAvailable()` | function | Check if router context is available |

**SSG Safety**: During SSG/prerender, these return sensible defaults (empty pathname, empty params, no-op navigate) instead of throwing errors.

### useActiveRoute

Active route detection for navigation highlighting.

```jsx
import { Link, useActiveRoute } from '@uniweb/kit'

function NavItem({ page }) {
  const { isActive, isActiveOrAncestor } = useActiveRoute()

  return (
    <Link
      href={page.navigableRoute}
      aria-current={isActive(page) ? 'page' : undefined}
      className={isActiveOrAncestor(page) ? 'active' : ''}
    >
      {page.label}
    </Link>
  )
}
```

#### Return Value

| Property | Type | Description |
|----------|------|-------------|
| `route` | string | The route of the page being read, without its slashes (e.g., `'docs/getting-started'`). It is the page's own, the same in every language |
| `rootSegment` | string | First segment of that route (e.g., `'docs'`) |
| `isActive(pageOrRoute)` | function | Check exact match with current route |
| `isActiveOrAncestor(pageOrRoute)` | function | Check if page or its children are active |

Both `isActive` and `isActiveOrAncestor` accept a **page object** or a **route string**:

```jsx
isActive(page)          // page object with .route property
isActive('/blog')       // route string — same comparison logic
isActiveOrAncestor('/research')  // matches /research, /research/papers, etc.
```

Use `isActiveOrAncestor` for parent nav items that should highlight when child pages are active, and `isActive` for `aria-current="page"`: a highlight reaches the eye only, and the attribute is how a screen reader says which link is the page being read.

**Why `useActiveRoute` instead of `website.activePage`:** The hook reads from React Router's location, which updates synchronously during navigation. `website.activePage` is a property on a vanilla JS singleton — it's always correct but isn't reactive in the React sense, so it won't trigger re-renders on its own. The hook also delegates route comparison to `Website.isRouteActive()`, which handles normalization and base path, and accepts both page objects and strings without branching.

### useSubroute, Subroutes and SubrouteLink

A page's own addresses below it, on a page that says `subroutes: true`
([Page Configuration](page-configuration.md#a-pages-own-addresses-subroutes)): every address below
it that reaches no page below it is that page, and the rest of the address, its subroute, names a
state its section draws.

```jsx
import { Subroutes, SubrouteLink, Text, useSubroute } from '@uniweb/kit'

export default function Board({ content }) {
  return (
    <>
      <nav>
        <SubrouteLink to="/"><Text as="span" text={content.title} /></SubrouteLink>
        <SubrouteLink to="/members"><Text as="span" text={content.items[0]?.title} /></SubrouteLink>
      </nav>
      <Subroutes
        routes={{
          '/': <Overview />,
          '/members': Members,
          '/members/:id': <Member words={content} />,
        }}
        notFound={<NoSuchScreen words={content} />}
      />
    </>
  )
}

function Members() {
  const { navigate } = useSubroute()
  // …a list whose rows open a member: navigate(`/members/${member.uuid}`)
}
```

- **`Subroutes`** draws the state whose pattern matches the subroute. A pattern is written in the
  site's route syntax, from the page's own address: `:id` takes one segment, and a final `:path*`
  takes the rest. A static pattern wins over one with a parameter, then the order you write them
  in. What a pattern captures reaches the state as props (`<Member id="42" words={content} />`).
  `notFound` shows for a subroute no pattern names, and a host that renders the visit's first view
  answers that address as not found. The page's own address, `/`, never is, and neither is any
  address of a page whose first view doesn't draw its `Subroutes`, such as an app behind a sign-in.
- **`useSubroute()`** gives `path`, the subroute (`/members/42`, decoded, without a trailing slash;
  `/` at the page itself, and on a page that owns no path below it), `navigate(to, { replace })`,
  and `href(to)`, the whole address with the site's base, for a copied link or `window.open`.
- **`SubrouteLink`** is the site's own [`Link`](#link-component) to a subroute, marked
  `aria-current="page"` on the one shown. It takes `Link`'s props.

Write every `to` from the page's own address, a query or a fragment included. The page's route is
added for you, in the reader's language, so the code works wherever the site puts the page; a
subroute is never translated. The current query and fragment are `useRouting().useLocation()`'s.
Add no router of your own: the site's router owns the address, and these give the page its part of
it.

### usePageState / useWebsiteState

Bridge observable state on `page` and `website` into React. `page.state` is scoped to the current page; `website.state` is site-wide. Both persist across SPA navigation and are readable from outside React (sibling components, non-React helpers).

```jsx
import { usePageState } from '@uniweb/kit'

function QuerySelector() {
  const [slug, setSlug] = usePageState('selectedQuery', 'all-members')

  return (
    <select value={slug} onChange={(e) => setSlug(e.target.value)}>
      <option value="all-members">Everyone</option>
      <option value="tenured-biology">Tenured biologists</option>
    </select>
  )
}
```

Signature:

```js
const [value, setValue] = usePageState(key, defaultValue?)
const [value, setValue] = useWebsiteState(key, defaultValue?)
```

The hook subscribes to the keyed slot of the active page's (or website's) state, returns the current value (or `defaultValue` if unset), and re-renders the calling component when the slot changes. The setter writes to the same slot and fires listeners across any other subscribers.

**State changes drive React re-renders, not re-fetches.** Components subscribed to the changed slot re-render; the framework does not run a section's fetches again. A component that holds every record recomputes from them, typically via `useMemo` keyed on the state value, or a utility like `@uniweb/core`'s `matchWhere`. One that shows part of a longer list passes the state to [`useRecords`](#userecords), which asks for what it selects. See [Component Data Patterns](../development/component-data-patterns.md) for which is which.

**What belongs in `page.state` / `website.state`:**

| State | Where it goes |
| --- | --- |
| Filter / sort / toggle state of a list — what a visitor coming back to it expects to find as they left it | `page.state` or `website.state` |
| Cross-section coordination on a single page (active tab across a tab group, collapsed sidebar state) | `page.state` |
| Cross-page UI (appearance preference, authenticated user, cart open/closed) | `website.state` |
| Component-internal UI state (modal open, input focus, hover) | React's `useState` — not these hooks |
| Fetched data | `content.data` — not these hooks |

These are small observable value stores — plain keys with values. No reactive derivations, no computed signals; if you want that, compose `useMemo` / `useEffect` in the kit layer around these hooks.

### useVersion

Which version of the docs a page belongs to, where each other version leads from it, and the page tree of what's being read. See [Versioning](./versioning.md).

```jsx
import { Link, useVersion } from '@uniweb/kit'

function VersionSwitcher() {
  const { isVersioned, currentVersion, versions } = useVersion()

  if (!isVersioned || versions.length < 2) return null

  return (
    <ul>
      {versions.map((version) => (
        <li key={version.id} aria-current={version.id === currentVersion.id}>
          <Link href={version.href}>{version.label ?? 'Latest'}</Link>
        </li>
      ))}
    </ul>
  )
}
```

#### Return Value

| Property | Type | Description |
|----------|------|-------------|
| `isVersioned` | boolean | Is the page in a section with version folders? |
| `versions` | array | The section's versions, latest first: `{ id, label, latest, route, href }` |
| `currentVersion` | object | The one being read |
| `latestVersion` | object | The section's latest |
| `isOlderVersion` | boolean | Reading anything but the latest? |
| `versionScope` | string | The route of the folder holding the versions |
| `holds(route)` | function | Does a page belong with what's being read? |
| `hierarchy(options)` | function | `website.getPageHierarchy(options)`, keeping to what's being read |

### useThemeData

Access theme configuration.

```jsx
import { useThemeData } from '@uniweb/kit'

function ColorPalette() {
  const theme = useThemeData()

  if (!theme) return null

  const palettes = theme.getPaletteNames()
  const primary500 = theme.getColor('primary', 500)

  return (
    <div style={{ color: primary500 }}>
      Available: {palettes.join(', ')}
    </div>
  )
}
```

See [Site Theming](./site-theming.md) for the full Theme API.

### useColorContext

The color context a section renders in — `'light'`, `'medium'` or `'dark'`. A section pinned
to `light` or `dark` renders in it in either scheme; one that follows the site renders in the
site's current scheme. `medium` follows the scheme, so it is `'dark'` under a dark one, and a
context the site names in `theme.yml` is `'dark'` under a dark scheme where it has a dark version,
`'light'` otherwise. For a component's own logic that tokens can't cover — a light or dark logo,
say — since `theme` is a setting of the section, not a param.

```jsx
import { useColorContext } from '@uniweb/kit'

function Logo({ block }) {
  const context = useColorContext(block)
  return <img src={context === 'dark' ? '/logo-light.svg' : '/logo.svg'} alt="" />
}
```

### useAppearance

Control light/dark mode.

```jsx
import { useAppearance } from '@uniweb/kit'

function DarkModeToggle() {
  const { scheme, toggle, canToggle } = useAppearance()

  if (!canToggle) return null

  return (
    <button onClick={toggle}>
      {scheme === 'dark' ? '☀️ Light' : '🌙 Dark'}
    </button>
  )
}
```

#### Return Value

| Property | Type | Description |
|----------|------|-------------|
| `scheme` | string | Current scheme: `'light'` or `'dark'` |
| `toggle` | function | Switch between schemes |
| `canToggle` | boolean | Is toggling enabled? |
| `setScheme(s)` | function | Set a specific scheme |

The runtime applies the scheme class to `<html>` before the page paints, and this hook reads it back — so `scheme` is correct on the very first render, with no flash. `toggle` and `setScheme` persist the visitor's choice.

**Don't also write the class or touch `localStorage` from your component.** That makes a second writer racing the runtime's, which is how a toggle ends up needing two clicks. `canToggle` is false unless the site's `theme.yml` enables toggling — if your button never appears, that's the config to check. See [site theming](./site-theming.md#rendering-a-toggle).

### useThemeColor / useThemeColorVar

Convenience hooks for accessing theme colors.

```jsx
import { useThemeColor, useThemeColorVar } from '@uniweb/kit'

function Badge() {
  // Get actual color value
  const accentColor = useThemeColor('accent', 600)

  // Get CSS variable reference
  const primaryVar = useThemeColorVar('primary', 500)

  return (
    <span style={{ background: accentColor, borderColor: primaryVar }}>
      New
    </span>
  )
}
```

### useInView

Detect when an element enters the viewport. Useful for lazy loading and scroll animations.

```jsx
import { useInView } from '@uniweb/kit'

function LazyImage({ src, alt }) {
  const { ref, inView } = useInView({
    threshold: 0.1,
    triggerOnce: true
  })

  return (
    <div ref={ref}>
      {inView ? (
        <img src={src} alt={alt} />
      ) : (
        <div className="placeholder" />
      )}
    </div>
  )
}
```

#### Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `threshold` | number | `0` | Visibility threshold (0-1) |
| `triggerOnce` | boolean | `false` | Only trigger once |
| `rootMargin` | string | `'0px'` | Margin around root |

### useHeadings

The headings of the page being read, and which one the reader is level with. What a table of contents needs, with no opinion about how it looks.

```jsx
import { useHeadings } from '@uniweb/kit'

function PageContents() {
  const { headings, activeId, scrollTo } = useHeadings()
  if (!headings.length) return null

  return (
    <nav aria-label="On this page">
      {headings.map((heading) => (
        <button
          key={heading.id}
          onClick={() => scrollTo(heading.id)}
          className={heading.id === activeId ? 'text-primary' : 'text-subtle'}
        >
          {heading.text}
        </button>
      ))}
    </nav>
  )
}
```

Headings come back nested — each carries `{ id, text, level, children }`. The list is derived from the page's own content, so it is present in prerendered HTML rather than appearing after hydration; only `activeId` needs the browser, because only scroll position does. A DOM scan is the fallback for content the hook cannot see.

The anchor ids match what `<Render>` and `<Prose>` stamp — same generator — so `scrollTo` always finds its target.

Each heading's anchor is its own on its page. Two headings with the same text, such as an *Example* under each entry of a reference, get `example` and `example-1`, numbered in the order they stand across the page's sections, as GitHub numbers a file's headings. An author's own id (`## Setup {#install}`) stays as written, and no number lands on one. A foundation that draws a heading itself, with a link to it for instance, gives it the same anchor with `headingAnchor(element, block)`, from the element of `content.sequence` and the section's `block`. `numberAnchors` is the numbering alone, for a list of `{ authored, text }`.

`activeId` is the last heading to have come up to the line under the header. A page usually ends before its last headings can get that far, so over the last stretch of scrolling the line comes down the screen, and each of them gets its turn. A heading the reader asked for, through `scrollTo` or the page's address, stays marked until they scroll on from it, wherever the page came to rest.

Both `activeId` and `scrollTo` work on the window's scroll. In a layout where an inner element scrolls, such as a `<main>` with `overflow-y: auto` inside a full-height shell, the list still renders, but `activeId` doesn't follow the reader and `scrollTo` doesn't move the page. To use this hook, let the page itself scroll and make the rails `sticky`.

#### Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `levels` | number[] | `[2, 3]` | Heading levels to collect |
| `root` | string | `'main'` | Selector to scan, for the DOM fallback |
| `offset` | number | header height | Scroll offset in px; defaults to how far the header reaches — `--uw-sticky-top` when the header is a sticky section, else `--header-height` — plus a little room |

Pair it with `website.getBranchHierarchy({ route, for: 'left' })` for the other half of a documentation shell — the navigation rail. See [Website](#website).

### useShortcut / useShortcuts / useShortcutLabel

Bind a keyboard shortcut, and render it the way the visitor's platform writes it.

```jsx
import { useShortcut, useShortcutLabel } from '@uniweb/kit'

function Header() {
  const [open, setOpen] = useState(false)
  useShortcut('mod+k', () => setOpen(true))

  return (
    <button onClick={() => setOpen(true)}>
      Search <kbd>{useShortcutLabel('mod+k')}</kbd>
    </button>
  )
}
```

`mod` is the portable modifier: it matches **Meta or Control on every platform**, so a binding cannot silently fail to fire on somebody's machine. Platform detection happens only in the label, where a wrong guess is cosmetic rather than a dead shortcut. `useShortcutLabel('mod+k')` returns `⌘K` on Apple platforms and `Ctrl+K` elsewhere — which is the point: a hardcoded `⌘` names a key that Windows and Linux visitors do not have.

Kit ships **no default binding and knows no action names**. Which key opens what is your foundation's decision, the same way the site owns its theme values.

```jsx
useShortcut('/', focusSearch)                    // bare key
useShortcut('escape', close, { whileTyping: true })
useShortcuts({ 'mod+k': open, escape: close })   // one listener for several
```

Binding syntax: modifiers `mod`, `ctrl`, `alt`/`option`, `shift`, `meta`/`cmd`, joined with `+`; keys are a single character or a name (`escape`, `enter`, `space`, `tab`, `up`/`down`/`left`/`right`). Case-insensitive.

#### Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `enabled` | boolean | `true` | Bind only while true |
| `whileTyping` | boolean | *derived* | Fire while an input, textarea or contenteditable has focus |
| `preventDefault` | boolean | `true` | Call `preventDefault()` when it fires |
| `target` | EventTarget | `window` | Listen somewhere other than `window` |

`whileTyping` defaults from the binding rather than a fixed value: a modifier combo fires while a field has focus — including the field it opens — and a bare key does not, since it would otherwise hijack typing. Pass it explicitly to override; `escape` usually wants `true`.

SSR-safe: everything touching the DOM runs inside an effect, so these are inert during prerender. In development, binding one combo twice logs a warning — both handlers fire and both call `preventDefault()`, which otherwise produces no visible symptom.

`useSearchShortcut` still exists as an alias for `useShortcut('mod+k', …)`, kept so existing foundations keep working. Prefer `useShortcut` in new code: it says the same thing without implying the framework chose the key.

### useSearch

Search the site. Which engine answers is a **deployment** choice — a local index the browser
downloads, or an endpoint the host serves — and a component is written once against both.

```jsx
import { Link, useSearch } from '@uniweb/kit'

function SearchBox({ website }) {
  const { query, results, total, next, more, isLoading, isEnabled } = useSearch(website)

  if (!isEnabled) return null

  return (
    <div>
      <input onChange={(e) => query(e.target.value)} />
      {isLoading && <span>Searching…</span>}
      {total !== null && <span>Showing {results.length} of {total}</span>}
      {results.map((r) => (
        <Link key={r.id} href={r.href}>{r.title}</Link>
      ))}
      {next && <button onClick={more}>More</button>}
    </div>
  )
}
```

| Returns | |
|---|---|
| `results` | what was found, the best first: `limit` of them (10 by default), then those `more()` adds |
| `total` | how many matched in all — the 47 in "showing 10 of 47". `null` when the active provider cannot say |
| `next` | where the results after these begin, or `null` when these are the last |
| `more()` | adds as many again |
| `isLoading` | the words are being looked for: from the first letter typed while there is nothing to show, so `!isLoading && !results.length` means that nothing was found |
| `error` | the `Error` from a failed search, or `null`. Look at it before saying that nothing was found |
| `loadingMore`, `moreError` | the same two, for `more()`. The list stays as it is, and calling `more()` again tries again |
| `lastQuery` | the text of the most recent query |
| `isEnabled` | whether search works on this site — the same answer as [`isSearchEnabled()`](#service-predicates) |
| `query(text, options?)` | run a search (debounced); resolves with the results array |
| `clear()` | drop results and reset |
| `preload()` | warm the index ahead of first use — a no-op for providers with nothing to warm |

**The rest of the results.** What a visitor is after isn't always among the first ones. While there are more, `next` isn't `null` and `more()` adds as many again, each result once. Draw a button that calls it, or call it when the end of the list comes into view.

A list that scrolls inside a box of its own, as in a search window, stays where it was when the words change, so the new results would show from the middle. Take the box back to its top as the visitor types: `boxRef.current?.scrollTo(0, 0)`.

Someone who opens a result and goes Back finds the list as long as they had made it, once the component searches for the same words. So keep the words where they last: in the page's address, or in [`usePageState`](#usepagestate--usewebsitestate).

Numbered pages need a `total`, which not every provider gives, so `more()` is the way that works everywhere. Where there is one, `offset` says where a page begins, and its results take the place of the ones before:

```jsx
const SIZE = 20
query(text, { limit: SIZE, offset: (page - 1) * SIZE })

// One page where there is no `next`: some search servers count more than they can give.
const pages = next || page > 1 ? Math.ceil(total / SIZE) : 1
```

**Searching part of a site.** `query` takes options that say where to look:

| Option | |
|---|---|
| `schema` | only the records of one type, named as your foundation names it elsewhere: `'@/person'`, `'@std/article'`. A type none of the site's [queries](./queries.md) reads finds nothing |
| `route` | only one page and what is under it: `'/docs'` |
| `type` | only one kind of result: `'page'`, `'section'` or `'record'` |
| `limit` | how many results at a time, 10 by default |
| `offset` | where to begin in the list, for numbered pages |

```jsx
// On a page of people, search the people
<input onChange={(e) => query(e.target.value, { schema: '@/person' })} />
```

These narrow the search itself, so someone searching for people gets the ten best people, even
where ten articles match the words better.

**`total` is `null` when unknown, and that is a normal state rather than an error.** A local index
always knows the count; an endpoint knows it only if it reports one. Whether a count arrives is a
property of how the site is deployed, not of its content — so render the count conditionally and the
results unconditionally.

⚠️ `total` is also `null` where a search server counts more than the visitor is shown: it can't look
in the one part of the site you asked for, or the site has several versions of its docs. `useSearch`
leaves out what wasn't asked for, and another version's pages, so the server's count is of something
else.

Every result carries a guaranteed core — `id`, `type`, `route`, `href`, `title`, `pageTitle`,
`excerpt`, `snippetHtml` — so a component may render those unconditionally. Everything else
(`matches`, `item`, `group`, `sectionId`, …) is provider-optional and `null` where unavailable,
for the same reason `total` is. `snippetHtml` contains `<mark>` elements: render it through kit's
`SafeHtml`, never as text. A result for a record has the title its page has
([which fields make it](../development/data-schemas.md#what-stands-for-an-entry-preview)), and its fields in `item`.

Outside React, `createSearchClient(website).queryWithTotal(text, options)` returns
`{ results, total, next }`, with an `error` when the search failed. Pass `next` back as `offset` for
the results after those. Plain `query()` returns the results array.

---

### block.dataLoading and block.dataError

A section's data arrives in `content.data`, under the keys its component declares in `meta.js` `data:`. Two properties on the `block` say where a fetch stands:

```jsx
import { DataPlaceholder } from '@uniweb/kit'

function ArticleList({ content, block }) {
  if (block.dataLoading) {
    return <DataPlaceholder lines={4} />
  }
  if (block.dataError?.articles) {
    return <p>Could not load articles.</p>
  }

  const articles = content.data.articles ?? []
  return <ArticleGrid articles={articles} />
}
```

| Property | Value |
|-------|---------|
| `block.dataLoading` | `true` while a fetch the section waits on is in progress |
| `block.dataError` | `null`, or an object keyed like `content.data` holding each failed fetch's message — `{ articles: 'HTTP 502: Bad Gateway' }` |

A declared key is `null` while its fetch is pending, when it failed, and when nothing on the page fills it; `[]` is an answer with no records. The runtime re-renders the section when the fetch completes. See [Data Fetching → What a section receives](./data-fetching.md#what-a-section-receives).

---

### useRecords

Ask for a section's list again, narrowed by what the visitor chose, and go on past its first page.

A list too long to load whole reaches its section cut short: the page's author gives it the first 24 of 3,000 products. When a visitor picks a category, the products to show are among the 3,000, not among the 24. `useRecords` asks for them. The component says which of its own keys it means and what was chosen, and never learns where the records are or what the site calls its query.

```jsx
import { Link, usePageState, useRecords } from '@uniweb/kit'

// meta.js declares data: { products: '@/product' }
export default function Products({ block }) {
  const [category, setCategory] = usePageState('category', '')
  const [name, setName] = usePageState('name', '')

  const { records, loading, next, more } = useRecords({
    block,
    key: 'products',                                   // content.data.products
    where: { category, name: { contains: name } },     // what the visitor chose
  })

  return (
    <>
      <CategoryPicker value={category} onChange={setCategory} />
      <input type="search" value={name} onChange={(e) => setName(e.target.value)} />

      <ul className={loading ? 'opacity-50' : undefined}>
        {(records ?? []).map((p) => (
          <li key={p.$uuid ?? p.$name}><Link href={p.$route}>{p.name}</Link></li>
        ))}
      </ul>
      {next && <button onClick={more}>More</button>}
    </>
  )
}
```

The author's side is an ordinary fetch, and its `limit` is how many show at a time:

```markdown
---
type: Products
fetch: { query: products, where: { in_stock: true }, limit: 24 }
---
```

| Option | Description |
|-------|---------|
| `block`, `key` | The section, and which of the keys its `meta.js` declares |
| `where` | The visitor's condition, a [where-object](./queries.md#where--which-records-match). A part with no value, `undefined` or an empty text, is left out, so each filter is one line whether it is chosen or not |
| `sort` | The visitor's order, such as `'date desc'` ([one field](./queries.md#sort--in-what-order)) |
| `limit` | How many at a time, when the section's fetch has no `limit` |
| `query` | In place of `block` and `key`, one of the site's queries by its name ([below](#a-query-by-its-name)) |

| Returns | |
|---|---|
| `records` | The list to draw. `[]` when nothing matches. `null` when there is nothing to show: its answer is on its way (`loading`), it failed (`error`), or nothing on the page fills the key |
| `loading` | An answer is on its way. Until it lands, `records` are the ones before it, so the page doesn't jump |
| `error` | Why the last question wasn't answered, or `null`. `records` is `null` then |
| `next` | Whether there are more to show. How many in all isn't known |
| `more()` | Shows as many again |
| `loadingMore`, `moreError` | The same two, for `more()`. The list stays as it is, and calling `more()` again tries again |

**The author's choices are its bounds.** The section above shows products in stock, and no choice a visitor makes brings in another. The visitor's `where` joins the fetch's own, their `sort` takes the place of its order, and nothing reaches past the query's own `limit`.

**The first view asks nothing.** Until a visitor chooses, `records` are the ones in `content.data`, which are in the page's HTML. A choice made again is answered from memory.

**Typing is safe.** Pass the text as the visitor types it: the hook waits for a pause before it asks.

**Going back finds the list at the length the visitor had made it.** Keep what they chose in [`usePageState`](#usepagestate--usewebsitestate), as above, and the filters are as they left them too. That lasts for the visit: a choice isn't in the page's address, so a link somebody shares opens the whole list.

**Records arrive as the key's do:** each with its `$route`, and as a brief or whole, as the key's declaration says. On a page about one of the query's records, a list of the others still leaves that one out. Entries the author wrote in the section, in a data block, are narrowed as well. A foundation's `data` [handler](../development/content-handlers.md) sees what the section was given, not what `useRecords` asks for.

**What a condition can name.** On a host that serves records live, any field of them, one no list carries included: a team's members, say. A static site has only [what a list carries](./queries.md#what-a-list-carries) to look in, and an [external query](./queries.md#external-queries) what its address answers. A field that points at another record is chosen by that record, `'brand.entity': brand.$uuid`, or by its card, `'brand.brief.name': 'Acme'` ([Queries → `where`](./queries.md#where--which-records-match)). To offer the fields a site says can be filtered, use [`useQueryable`](#usequeryable).

To find words anywhere in a record, the best match first, use [`useSearch`](#usesearch) with its `schema` option instead.

A key the section doesn't declare throws, since the component would draw nothing on any site.

#### A query by its name

A panel in a layout, or a dialog, has no list of its own to narrow. It names one of the site's queries, and passes `null` while there is nothing to ask:

```jsx
const { records, loading } = useRecords(
  open ? { query: 'products', where: { name: { contains: text } }, limit: 8 } : null
)
```

A component written this way works on a site that has a query of that name. None of it is in the page's HTML, so give a section's main list a key instead. The query is asked from the page the visitor is on: where its condition says `:slug`, that is this page's.

---

### useWholeRecord

Fetch one record whole, on demand, when a section holds less than the record — a list carries each record's brief, on a static site and on a host alike, and an external query may list summaries and name one record's request with `record:`. A section on a parametric page whose key is declared `whole: true` already receives its record whole ([Component Metadata → Briefs or whole records](./component-metadata.md#briefs-or-whole-records)); this hook is for everywhere else: a hover card, a modal, an expanding row.

```jsx
import { useState } from 'react'
import { useWholeRecord } from '@uniweb/kit'

function ArticleCard({ article, block }) {
  const [open, setOpen] = useState(false)
  const { data: full, loading, error } = useWholeRecord(open ? article : null, {
    block,
    key: 'articles',        // the key the article came under
  })

  return (
    <div>
      <h3>{article.title}</h3>
      <button onClick={() => setOpen(true)}>Read more</button>
      {open && (loading ? <Spinner /> : full ? <ArticleBody article={full} /> : <p>{error}</p>)}
    </div>
  )
}
```

| Argument | Description |
|-------|---------|
| `record` | A record the section received, or one [`useRecords`](#userecords) gave. `null` or `undefined` skips the fetch |
| `options.block`, `options.key` | The section, and the declared key the record came under |
| `options.query` | In their place, the name of the query the record came from |
| `options.param` | The record field its address is built from. Defaults to the one the query's parametric page matches, else `slug` |

Returns `{ data, error, loading }`. `data` is the record whole, as stored — each section under its own name, the brief's included (`full.brief.title`, `full.body.content`). It is `null` while the record is on its way, when the request failed, and when the query no longer has the record. When there is no separate source for one record — an external query with no `record:`, or an entry written in the section — `data` is the record you passed in, so a component can call the hook unconditionally. It shares the cache with section fetches.

---

### useQueryable

Read the [`queryable:`](./queries.md#queryable--fields-a-foundation-can-filter-on) declaration of the query behind one of a section's keys — the fields a site says a reader may filter on — to render filter controls. [`useRecords`](#userecords) then asks for what the reader picks.

```jsx
import { useState } from 'react'
import { useQueryable, useRecords } from '@uniweb/kit'

function Members({ block }) {
  const queryable = useQueryable({ block, key: 'members' })
  const [picked, setPicked] = useState({})   // { department: 'biology', start_year: { gte: 2010 } }
  const { records } = useRecords({ block, key: 'members', where: picked })

  return (
    <>
      {Object.entries(queryable ?? {}).map(([field, def]) => (
        <FilterControl
          key={field}
          def={def}
          value={picked[field] ?? ''}
          onChange={(value) => setPicked({ ...picked, [field]: value })}
        />
      ))}
      <MemberList members={records ?? []} />
    </>
  )
}
```

Returns the declaration as the site wrote it, or `null` when the query declares none. It also takes a query's name, `useQueryable('members')`, for a component that no section fills. Kit ships no filter UI: the foundation renders controls for the types it supports and composes a [where-object](./queries.md#where--which-records-match) from the reader's choices.

---

### useFetched / useCacheEntry

Low-level hooks for a component that fetches an address of its own — a component that knows its endpoint, as described in [Component Data Patterns](../development/component-data-patterns.md). They go through the site's fetcher and share its cache, so a request another component already made is answered from memory.

```jsx
import { useFetched } from '@uniweb/kit'

function ProductCard({ params }) {
  const { data, error, loading } = useFetched({
    url: params.productUrl,
    transform: 'data.product',
  })
  if (loading) return <Skeleton />
  if (error) return <p>{error}</p>
  return <Product {...data} />
}
```

`useFetched(request)` dispatches the request and returns `{ data, error, loading }`, aborting when the component unmounts. `useCacheEntry(request)` observes the same cache entry without fetching: `null` until someone fills it, then `{ data, meta }`. Pass `null` to either to skip. A request takes `url`, and optionally `transform`, `method` and `body`.

---

### useFormSubmit

Submit a form, with the `idle → submitting → success | error` lifecycle. The
destination comes from the site's host or from its own `services.submit` address, so a
component never names an endpoint.

```jsx
import { useFormSubmit } from '@uniweb/kit'

const { submit, status, error, canSubmit } = useFormSubmit({
  block,
  context: { formId: 'contact' },
  summary: (v) => ({ title: v.name, subtitle: v.email }),
})
```

A form a provider of the site's own accepts is reported as a `conversion` named
`form_<formId>`, or `form` with no id, so don't report it again. See
[Conversions and engagements](./site-configuration.md#conversions-and-engagements).

| Returns | |
|---|---|
| `status` | `'idle'` · `'submitting'` · `'success'` · `'error'` |
| `error` | the `Error` from a failed submission, or `null` |
| `response` | the endpoint's reply on success, or `null` |
| `canSubmit` | whether this site declares a destination |
| `canUploadFiles` | whether attachments can be delivered — check before rendering a file input |
| `prepare()` | solve a host's puzzle ahead of Send; wire to the form's first focus (optional) |
| `submit(values, overrides?)` | send; rejects on failure |
| `reset()` | back to `idle` |

When the host protects the address with a puzzle (a `challenge` beside the
endpoint), the hook solves it and sends the answer for you. See
[Protected addresses](../development/receiving-form-submissions.md#protected-addresses);
`prepareProof`, `sendWithProof` and `resolveServiceAddress` do the same for
any other service.

---

### useFormValues

Hold the state of a form an **author** designed — a `yaml:form` block at `content.data.form`. A form-rendering component is the inverse of every other one: it doesn't declare the fields, it receives them and draws whatever it's given. This owns the part that is identical in every such component, so a foundation writes only the controls.

```jsx
import { useFormValues, useFormSubmit, valueAt } from '@uniweb/kit'

const { controls, values, setValue, missing, formData, files } =
  useFormValues(content.data.form)
const { submit, canSubmit } = useFormSubmit({ block })

{controls.map((c) => (
  <MyControl key={c.path} control={c}          // branch on c.type — your design
             value={valueAt(values, c.path)}
             onChange={(v) => setValue(c.path, v)} />
))}
<button disabled={!canSubmit || missing.length > 0}
        onClick={() => submit(formData, { files })}>Send</button>
```

| Returns | |
|---|---|
| `controls` | every control, depth-first, each with the dotted `path` its value lives at |
| `values` | what your inputs bind to — holds `File` objects so a file input can show its selection |
| `setValue(path, v)` | set by dotted path (`'email'`, `'address.street'`) |
| `reset()` | back to the declared defaults |
| `missing` | paths of `required` controls still empty — computed, **not** enforced |
| `formData` | what you submit: JSON-safe, file controls omitted |
| `files` | `[{ file, field }]` for `submitForm`, each tagged with its control |

**`valueAt(values, path)` reads a value back out** — the companion of `setValue`,
exported because every control-rendering loop needs it. ⚠️ **`values` is nested, so
`values[c.path]` does not work**: a control at `address.street` lives at
`values.address.street`, and indexing by the dotted path returns `undefined` for
every nested control — inputs render blank and their answers submit empty, with
nothing failing. Top-level controls happen to work either way, which is what makes
the mistake survive a first test.

**Submit `formData`, not `values`.** They differ for one reason that would otherwise be a silent, success-shaped failure: submissions are sent as JSON, and a `File` inside them serializes to `{}` — an attachment that looks sent and arrives empty. File controls are therefore omitted from `formData` and ride in `files`, each tagged with the control it came from so an endpoint can tell two file inputs apart.

**`missing` is computed, not enforced** — the same line `canSubmit` draws. Whether an incomplete form disables the button, shows a message, or submits anyway is your design. Empty means `undefined`, `null`, `''` or `[]`; a `false` boolean is a *value*, so a required checkbox left unticked isn't "missing" — "must be ticked" is a stronger rule that belongs to the component that knows it's a consent box.

A container control (`type: group` with `children`) nests: its answers appear under its own key in `values` and `formData`, and paths are dotted throughout.

**What a visitor typed stays while the control does.** The definition may be written in the component, or come from another hook as a new object on each render: one that says the same changes nothing. When it does change, a control nobody touched takes its new starting value, and one that went away takes its value with it. To start over for something else, such as another entry in the same form, give the component another `key`.

| Option | |
|---|---|
| `block` | supplies section type / id and page id / label as submission context |
| `context` | your own identifiers (`formId`, …); wins over what `block` supplies |
| `summary` | `{ title, subtitle, tag? }` or `(values) => that` — a readable digest |
| `files` (per call) | `File`s or `{ file, field }` pairs — sent as bytes after the answers |

**The framework never invents an endpoint, but a host may supply one** — a site
on Uniweb Cloud asks for form handling with `submit: true` under `services:` and
names no address. `canSubmit` is false only when neither the host nor an address of
the site's own provides a destination; render no form rather than posting a
visitor's answers nowhere. Companion utilities
`submitForm()` and `resolveSubmitTarget(website)` do the same thing without React.

**Attachments go separately from the answers**, so bytes never ride inside the
JSON: the manifest is derived from the files you pass, then each file's bytes are
sent, then a finalize. Pass them per call and read `canUploadFiles` at render
time, not on submit — a file input someone has already used is too late to
withdraw.

```jsx
await submit(values, { files: [{ file, field: 'photos' }] })
// → { submissionId, filesUploaded: 1, filesRecorded: 1, totalSizeBytes: 4096 }
```

`filesRecorded` is the endpoint's own count of what reached storage. When it is
lower than what was sent, the call throws instead of resolving — every upload
can return 2xx and one can still be absent.

A failure after the first request names what landed — *"submission sub-3 was
recorded, but uploading 'big.pdf' failed"* — so a form can tell a visitor their
message arrived and their attachment did not, rather than reporting a flat
failure or a false success.

---

### trackAction

Report something a visitor did in a section, counted the way the section's author
chose: a `conversion` when `converts` is `true`, an `engagement` otherwise.

```jsx
import { trackAction } from '@uniweb/kit'

<CopyButton onCopied={() => trackAction(block, 'command_copied', params.copyConverts)} />
```

| Argument | |
|---|---|
| `block` | the section's block. The page, the section type and the section are attached from it |
| `name` | what the visitor did, such as `command_copied`. The only field sent |
| `converts` | the section's param saying whether this counts as a conversion. Only `true` does |

It reports each name once per page load, so a second copy is the same copy. With no
tracking destination it does nothing, so a call needs no guard. How to offer the choice
to an author: [What Counts as a Conversion](../development/component-patterns.md#what-counts-as-a-conversion).

---

### Service predicates

One per service, no arguments. Call one **before rendering UI for that service**; `false` means
draw nothing — not a disabled control, not an explanation.

```jsx
import { isSearchEnabled, isSubmitEnabled, isBackendEnabled } from '@uniweb/kit'

if (!isSearchEnabled()) return null
```

| predicate | true when |
|---|---|
| `isSearchEnabled()` | any provider answers search — a server, **or the prebuilt index** a static site ships |
| `isSubmitEnabled()` | form submissions have somewhere to go |
| `isBackendEnabled()` | the site has its own Application Engine, the `backend` service — accounts, per-visitor data |
| `isAssistantEnabled()` | an assistant surface answers |
| `isTrackingEnabled()` | analytics events have somewhere to go |

Each is a synchronous read of the site's own configuration — nothing to await, nothing to retry.
They resolve the active website themselves and delegate to
[`website.isServiceEnabled(name)`](#website), which is also how you ask about a service kit ships
no predicate for.

⛔ **`isSearchEnabled()` is not "is there a search service."** Search is the one service with a
local provider, so the predicate is true on a static site that carries an index and no server at
all. Gating a search box on anything narrower hides it wherever search works without a host.

The hooks that draw a feature return the same answer as a field — `useSearch().isEnabled`,
`useFormSubmit().canSubmit` — so a component already using one needs nothing extra. `uniweb doctor`
warns when a component calls one of those hooks and never reads its gate, because a control drawn
for a service the site does not have is permanently dead. See [Site Services](./site-services.md).

---

### resolveService

Where a named service lives for this site — search, form submission, an
assistant, or anything a foundation defines.

```js
import { resolveService } from '@uniweb/kit'

const { url, source } = resolveService(website, 'assistant')
if (!url) return null // this site has no assistant — render nothing, or degrade
```

To decide only *whether* to draw, a [service predicate](#service-predicates) is shorter —
`isAssistantEnabled()`. Reach for `resolveService` when you need the address itself.

Resolution is the same for every service: what the host offers
(`config.services.assistant` in the served payload), then the site's own
entry (`services.assistant` in `site.yml`) for anything the host does not provide,
then neither. `source` says which tier answered — the thing to check when a value
you set appears not to be taking effect:

| `url` | `source` | means |
|---|---|---|
| an address | `'host'` | the host offers it |
| an address | `'site'` | the site declared it, and no host offers it |
| `null` | `'site'` | the site switched it off — `false` or `{ enabled: false }` — and no host offers it |
| `null` | `'host'` | a host is answering and does not offer it |
| `null` | `null` | nobody declared anything — no host is speaking |

The last two both mean "no address", and a caller that only reads `url` treats them
alike — correct for almost every service. They differ for a caller with a fallback
of its own, and search is the one that has one: a host that publishes a services
block is stating what it offers, so a name *absent* from that block is declined
exactly as a name present with no address. Without that rule, "this host offers
analytics and not search" and "there is no host at all" would be the same value,
and a site would fall back to an index its host never built.

**`url` is the whole answer, and there is deliberately no explanatory string.**
Absence is a rendering decision, not a message: no assistant endpoint → draw no
Ask-AI affordance; no submit endpoint → draw no form, or degrade to something
that still serves the visitor. A visitor has no stake in which services the
operator provisioned, and any wording for that state would be ours to invent, in
one language, bypassing the site's own localization. Text a visitor should read
is *site content* — authored and localized — never a string a service layer
supplies.

A declaration is a string or `{ endpoint }`. Absolute URLs (`https://…`,
`//host/…`) pass through — a service on another origin is not the site's to
relocate — and a root-relative (`/forms`) or bare (`_search`) endpoint is joined
to the site's base path, once.

**The name is open.** The framework ships clients for the services it implements
and resolution for anything, so a foundation can define its own and a host can
fill it with no framework change. `resolveServiceUrl(endpoint, basePath)` is the
join on its own.

See [Receiving Form Submissions](../development/receiving-form-submissions.md).

---

## Data Classes (from @uniweb/core)

You typically access these through `useWebsite()` or the `block` prop. Direct import from `@uniweb/core` is rarely needed.

### Website

The website instance provides access to site-wide data and navigation.

```jsx
function Header({ block }) {
  const website = block.website

  // Site identity
  console.log(website.name)         // 'My Site'
  console.log(website.description)  // 'Site description'

  // Pages
  const pages = website.getPageHierarchy({ for: 'header' })
  const allPages = website.pages

  // Locales (for language switcher UI)
  // Note: Content arrives already localized - no translation lookup needed
  if (website.hasMultipleLocales()) {
    const locales = website.getLocales()    // All locale objects
    const active = website.getActiveLocale() // Current locale code
    const url = website.getLocaleUrl('es')   // URL for switching
    website.switchLocale('es')               // Switch from code (a <select>)
  }

  // Search
  if (website.isServiceEnabled('search')) {
    // Show search UI
  }
}
```

#### Methods

| Method | Returns | Description |
|--------|---------|-------------|
| `getPageHierarchy(opts)` | array | Get pages for navigation |
| `getBranchHierarchy(opts)` | array | Get pages for one branch of the site |
| `getLocales()` | array | Get all locale objects |
| `getActiveLocale()` | string | Get current locale code |
| `getLocaleUrl(code)` | string | Get URL for a locale |
| `switchLocale(code)` | boolean | Show the current page in a locale: the page load a `<Link reload>` to `getLocaleUrl(code)` makes, or the switch of a host that does its own, like an editor's preview. `false` for a locale the site lacks |
| `hasMultipleLocales()` | boolean | Check if multilingual |
| `recordPageFor(query)` | object \| null | The page that a query's records link to, by the query's name: `{ route, paramName }`, such as `/people/:uuid` and `uuid`, with the page's address in the current language. A record a query brings has its own link already, `$route` |
| `isSearchEnabled()` | boolean | Can this site be searched — by a server or the prebuilt index. In a component, prefer [`isSearchEnabled()`](#service-predicates) from kit |
| `isServiceEnabled(name)` | boolean | Is there a provider for service `name`? The one implementation behind kit's [service predicates](#service-predicates); call it directly for a service kit ships no predicate for |

#### getPageHierarchy Options

```js
website.getPageHierarchy({
  for: 'header',        // layout area name — checked against each page's hideIn
  nested: true,         // Include children (default: true)
  includeHidden: false, // Include hidden pages (default: false)
  under: '/docs'        // The pages below this route, whether or not it's listed itself
})
```

`for:` names the **layout area** the menu is being built for, and it is tested against each page's `hideIn:` list. Pass the area you are actually filling — `'header'` for the site menu, `'left'` for a sidebar — so an author can keep a page in one and out of the other. Any area name works, including ones a foundation invents.

Returns:
```js
[
  {
    id: 'about',
    route: '/about',
    title: 'About Us',
    label: 'About',
    description: 'Learn about us',
    order: 2,
    hasContent: true,
    children: [...]
  }
]
```

#### getBranchHierarchy Options

A sidebar shows one branch of a site, not all of it. Give it the active route and it answers that branch's pages.

```js
website.getBranchHierarchy({
  route: location.pathname,  // the active route
  for: 'left',               // layout area, as above
  includeHidden: false
})
```

Under `/docs/reference/cli` it returns the documentation tree; under `/blog/a-post` it returns the blog's. When the route matches no branch — the site root, usually — it returns the whole hierarchy. Pages come back in the order the build settled on, so there is nothing to sort.

It reads the route's first segment as the branch. So it also returns the whole hierarchy under a folder promoted to the homepage, and on a route that starts with a version (`/v1/guide`). Under `/docs`, it returns every version's pages. See [One Version at a Time](./navigation-patterns.md#one-version-at-a-time).

Pair it with [`useHeadings`](#useheadings) for the two halves of a documentation shell.

### Page

Access page metadata and layout configuration.

```jsx
function Layout({ block }) {
  const page = block.page

  // Identity
  console.log(page.route)       // '/about'
  console.log(page.title)       // 'About Us'
  console.log(page.description) // 'Learn about our company'

  // Layout flags
  if (page.hasHeader()) { /* render header */ }
  if (page.hasFooter()) { /* render footer */ }
}
```

#### Properties

| Property | Type | Description |
|----------|------|-------------|
| `route` | string | The page's route, from its folder (`/docs/install`). It is the same in every language, whatever address a language shows the page at: `<Link>` writes that address, and a plain `<a>` doesn't |
| `title` | string | Page title |
| `description` | string | Page description |
| `label` | string | Short nav label |
| `id` | string | Stable page ID |
| `layout` | object | Layout flags |
| `sections` | array | Page sections (blocks) |
| `website` | Website | Parent website |

#### Methods

| Method | Returns | Description |
|--------|---------|-------------|
| `hasHeader()` | boolean | Should render header? |
| `hasFooter()` | boolean | Should render footer? |
| `getAreaBlocks(name)` | Block[] | Get blocks for a named layout area |
| `getLayoutAreas()` | object | Get all layout areas as `{ name: Block[] }` |
| `getLayoutParams()` | object | Get layout params from page.yml |

### Block

The block represents a rendered section.

```jsx
import { ChildBlocks } from '@uniweb/kit'

function Hero({ content, params, block }) {
  // Navigation to related objects
  const page = block.page
  const website = block.website

  // Block identity
  console.log(block.id)   // 'hero'
  console.log(block.type) // 'Hero'

  // Child blocks (for composition)
  if (block.hasChildBlocks()) {
    return <ChildBlocks from={block} />
  }
}
```

`<ChildBlocks blocks={…} />` draws the blocks it is given instead, in their order: some of
`block.childBlocks`, or all of them in another order.

#### Properties

| Property | Type | Description |
|----------|------|-------------|
| `id` | string | Section ID |
| `type` | string | Component name |
| `page` | Page | Parent page |
| `website` | Website | Parent website |
| `childBlocks` | array | Nested blocks (file-based children) |
| `insets` | array | Inline `@Component` references (separate from childBlocks) |
| `data` | object | The section's data — the same object as `content.data` |
| `dataLoading` | boolean | A fetch the section waits on is in progress |
| `dataError` | object \| null | Failed fetches' messages, keyed like `content.data` |
| `hasBackground` | boolean | Engine renders a background behind this section |
| `themeName` | string | Color context (`light`, `medium`, `dark`) |
| `state` | any | Persistent component state |
| `properties` | object | The section's params as its frontmatter writes them, without the section settings (`theme`, `background`, `vars`, `fetch`, `sticky`, …) and without the `meta.js` defaults. A component reads `params`, which has the defaults |
| `rawContent` | object | The section's ProseMirror document before parsing, insets lifted out. For a [content handler](../development/content-handlers.md) that rewrites it: `block.rawContent?.doc ?? block.rawContent`. A component reads `content` |

#### Methods

| Method | Returns | Description |
|--------|---------|-------------|
| `hasChildBlocks()` | boolean | Has nested sections? |
| `getInset(refId)` | Block\|null | Find an inset by its refId |

---

## Component Props

Every foundation component receives these props:

```jsx
function MyComponent({ content, params, block }) {
  // content - Parsed markdown content
  const { title, paragraphs, links, images, items, data } = content

  // params - Frontmatter parameters (with defaults from meta.js). The section's own
  // settings — theme, background, grid, vars — are not among them: read them from `block`
  const { variant, layout } = params

  // block - Block instance for navigation
  const { page, website } = block

  // data - the keys the component declares in meta.js `data:` — fetched
  // records, or a tagged data block's value; null when nothing fills a key
  const { email, message } = data.contact || {}
}
```

### Content Shape

The runtime guarantees this structure (empty values if not in content):

```js
content = {
  // Headings
  title: '',
  pretitle: '',
  subtitle: '',
  headings: [],

  // Body content
  paragraphs: [],
  links: [],
  lists: [],
  quotes: [],

  // Media
  images: [],
  icons: [],
  videos: [],
  insets: [],        // Inline @Component references

  // Structure
  items: [],         // Child content groups
  headings: [],      // Overflow headings

  // Data
  data: {},          // The declared keys: fetched records, tagged blocks

  // Document order
  sequence: []       // All elements in order
}
```

### Params with Defaults

Param defaults from `meta.js` are automatically applied:

```js
// meta.js
export default {
  params: {
    variant: { type: 'select', options: ['plain', 'cards'], default: 'plain' },
    columns: { type: 'number', default: 3 }
  }
}

// Component receives merged params
function Grid({ params }) {
  const { variant, columns } = params
  // variant = 'plain' if not specified in frontmatter
  // columns = 3 if not specified
}
```

### DataPlaceholder

A ready-made loading placeholder for sections waiting on runtime data. Renders animated pulse bars.

```jsx
import { DataPlaceholder } from '@uniweb/kit'

function EventGrid({ content, block }) {
  if (block.dataLoading) {
    return <DataPlaceholder lines={5} />
  }

  return <div>{/* render events */}</div>
}
```

#### Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `lines` | number | `3` | Number of placeholder bars to render |
| `className` | string | `''` | Additional CSS classes |
| `label` | string | none | A word for a screen reader, when you have one |

Uses `animate-pulse` and the `--border` CSS variable for styling. Says `role="status"` and `aria-busy="true"` for accessibility.

### onDemand

Makes a component whose code is a file of its own, which the browser fetches the first time the component is drawn: the app behind a sign-in, an editor, a map. [Loading a Component on Demand](../development/component-patterns.md#loading-a-component-on-demand) says when it pays.

```jsx
import { onDemand } from '@uniweb/kit'

const Board = onDemand(() => import('./board/Board.jsx'), { waiting: Waiting, failed: DidntArrive })

<Board year={2026} words={words} />
```

The first argument imports the file, whose default export is the component. Write its path out, since the build reads it to make the file.

#### Options

| Option | Type | Description |
|------|------|-------------|
| `waiting` | component | Drawn until the file is here |
| `failed` | component | Drawn when the file doesn't arrive, and given `retry` |

Both are given the props the component was drawn with, so a window keeps its title and its close button while its editor is on its way. With neither, the component's place is empty until its file is here. The console always says why a file didn't arrive.

`retry()` fetches the file again, with the rest of the page as it was. The file is one, however many components are drawn from it, so one `retry` brings all of them back. A failure is forgotten once none of them is on the page, so the next one drawn asks again by itself.

Trying again is no help where the file is gone, as when a site on a static host was deployed again after the reader opened it. Loading the page is, so offer both. Kit brings no words, so they are yours, here from the component's own props:

```jsx
const DidntArrive = ({ words, retry }) => (
  <div role="alert">
    <p>{words.didntArrive}</p>
    <button type="button" onClick={retry}>{words.tryAgain}</button>
    <button type="button" onClick={() => window.location.reload()}>{words.loadThePage}</button>
  </div>
)
```

A static build and a host draw `waiting`, and the browser fetches the file. So a page's HTML never holds the component, and what a search engine should read stays outside it.

### Visual

Renders one visual: an item of the section's [`media` slot](./component-metadata.md#media) by its kind, or the first of the candidates you pass. From `@uniweb/kit`.

```jsx
import { Visual } from '@uniweb/kit'

// meta.js: content: { title: 'Headline', media: 'Photo, video or diagram [1]' }
function SplitContent({ content, block }) {
  return (
    <div className="flex gap-12">
      <div className="flex-1">
        <h2 className="text-heading">{content.title}</h2>
      </div>
      <Visual media={content.media} block={block} className="flex-1 rounded-lg" />
    </div>
  )
}
```

Handed `content.media`, it renders the first item — the first image, video or embedded component the author placed, whatever its kind. Handed one item, it renders that one, which is how a gallery renders every item in the author's order:

```jsx
{content.media.map((item, i) => <Visual key={i} media={item} block={block} />)}
```

#### Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `media` | object or array | — | A `content.media` item — `{ kind: 'image' \| 'video' \| 'inset', … }` — or the list, for its first item |
| `block` | Block | — | The section's block. An embedded component (`kind: 'inset'`) resolves through it |
| `inset` | Block | — | Inset Block instance (from `block.insets` or `block.getInset()`) |
| `video` | object | — | Video object with `src` property |
| `image` | object | — | Image object with `src` and `alt` properties |
| `className` | string | — | CSS classes for the visual container |
| `fallback` | ReactNode | `null` | Fallback when no visual is found |

**Without `media`:** the first of the candidates you pass, in the order inset > video > image — whatever order the author placed them in.

A slot narrowed to one type (`media: { types: ['image'] }`, or `image:`) can render with `<Image>` directly. A slot that takes embedded components must render them — `<Visual>` does; kit's `<Media>` is a video player.

`<Media>` plays a video file, or a YouTube or Vimeo address as an author pastes it, with or without `https://`. YouTube is embedded from its privacy-enhanced host, `www.youtube-nocookie.com`, which sets no cookie until the visitor plays, and Vimeo with `dnt=1`. A site with a Content-Security-Policy allows those hosts in `frame-src`.

### ChildGrid

Lays a section's child sections out in the columns the section chose with its `grid` key — `3` (equal columns) or `'40/60'` (relative widths) — one of the layouts the component offers in `meta.js` `children.grid` ([Grid layouts](./component-metadata.md#grid-layouts)). From `@uniweb/kit`.

```jsx
import { ChildGrid } from '@uniweb/kit'

function Grid({ block, params }) {
  return <ChildGrid from={block} fallback={3} headerRow={params.headerRow} className="gap-6" />
}
```

#### Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `from` | Block | — | The section whose `childBlocks` are laid out |
| `fallback` | number \| string | `null` | The layout when the section chose none, or chose something that is not a layout — list it first in `children.grid` |
| `headerRow` | boolean | `false` | The first child spans every column |
| `className` | string | — | Classes on the grid; replaces the default `gap-8` |
| `cellClassName` | string | — | Classes on each child's cell |

One column on narrow screens; from `md`, a layout of up to two columns as chosen and a wider one as two equal columns; from `lg`, the chosen layout. With no layout at all, the children stack. The columns are computed by `gridTemplate` from `@uniweb/schemas/grid`, so a visual editor drawing with the same function draws what renders.

Each child renders as a section, in a `div`: its own `theme:` and `background:` apply.

### SectionBackground

The background the author set on a section, drawn by the runtime's own renderer — for a component that places it itself. The runtime draws a section's background behind every section; a component that paints its own declares `background: 'self'` in `meta.js`, and the runtime then draws none, and leaves the section's surface color to the component too. With `SectionBackground` it can still draw the author's image, video, gradient or color, with its overlay, wherever it wants. From `@uniweb/kit`.

```jsx
import { SectionBackground } from '@uniweb/kit'

function Hero({ content, block }) {
  return (
    <section className="relative">
      <SectionBackground block={block} />
      <div className="relative z-10">…</div>
    </section>
  )
}
```

It fills the nearest positioned ancestor, so place it inside an element with `position: relative`, before the content. The layer sits at `z-index: 0`, set on the element, so a class can't lower it: raise the content above it instead (`relative z-10`), as the example does. A positioned element left at the default stacking paints under the layer. It draws nothing for a section without a background.

| Prop | Type | Description |
|------|------|-------------|
| `block` | Block | The section — its `block.background`, normalized by the runtime |
| `className` | string | Classes on the background layer |

### Render vs Prose

`<Prose>` is `<Render>` inside a typography container: one walk over the same content, plus the `prose` classes that style what it emits. Give either one the `content` a section receives, whole, and it draws what the author wrote in order (`content.sequence`); or a ProseMirror document, which it parses; or only the `block`, for the block's own content. Both render every kind of element a section holds, tables, callouts, insets, icons and math included. Tagged data blocks are left out of both: a component reads them from `content.data`, or [draws them in place](#drawing-an-element-your-own-way).

| | `<Render>` | `<Prose>` |
|---|---|---|
| **Emits** | The elements alone — no wrapper, no classes | The same elements, in a `prose` container whose `size` you pick |
| **Use when** | You supply the container: your own type system, or a `prose` element of your own | You want kit's prose typography with nothing more to write |

```jsx
// A section type that lays out what the author wrote with its own type system
import { Render } from '@uniweb/kit'

export default function Section({ block }) {
  return (
    <div className="doc-body">
      <Render block={block} />
    </div>
  )
}
```

```jsx
// The section as written, with prose typography — and its data rendered your own way
import { Prose } from '@uniweb/kit'

export default function Lesson({ content, block }) {
  return (
    <>
      <Prose content={content} block={block} />
      {content.data.quiz && <Quiz data={content.data.quiz} />}
    </>
  )
}
```

The sequence is the section as written, headline included — so a component that draws `content.title` itself renders it twice if it also hands the whole sequence to either one.

#### Drawing an element your own way

Pass `components` to replace how one type of element is drawn, and kit keeps drawing the rest. `Render`, `Prose`, `Article` and `Section` all take it. An entry is keyed by the element's type and receives `{ element, block, children }`, where `children` holds the rendered contents of a container.

| Type | What the author wrote | What it receives |
|---|---|---|
| `codeBlock` | A fence with a language | `element.text`, `element.attrs.language`, and `title`, `filename` and `highlight` when the fence gives them |
| `dataBlock` | A tagged fence, such as ` ```json:quiz ` | `element.tag`, `element.data` |
| `concept_block` | A ` ```md:faq ` fence | `element.tag`, `children` |
| `blockquote`, `table`, `image`, … | The rest of the vocabulary | `element`, and `children` for a container |

```jsx
import { Prose, Mermaid, SequenceElement } from '@uniweb/kit'

// A fence by its language: a diagram drawn as one, any other fence as kit draws it
function CodeBlock({ element, block }) {
  return element.attrs?.language === 'mermaid'
    ? <Mermaid source={element.text} />
    : <SequenceElement element={element} block={block} />
}

// A data block where the author put it, among the prose
function Block({ element }) {
  return element.tag === 'quiz' ? <Quiz data={element.data} /> : null
}

const components = { codeBlock: CodeBlock, dataBlock: Block }

export default function Lesson({ content, block }) {
  return <Prose content={content} block={block} components={components} />
}
```

A foundation that wants the same everywhere wraps `Prose` once in a component of its own and uses that in its sections.

`SequenceElement` with no `components` draws an element as kit does, so an override hands back what it doesn't change. For a code block, that is the code with the title its fence gives above it (its `title`, else its `filename`) and its highlighted lines marked. To draw code yourself, kit's `Code` marks the lines a fence's `highlight` names, `data-highlighted` on each, from the first paint: `<Code content={element.text} language={element.attrs.language} highlightLines={element.attrs.highlight} />`.

#### Both need the prose stylesheet

`<Prose>` emits a `prose` container, and `<Render>` output is normally placed inside one. Your foundation's stylesheet supplies the rules with one line — there is nothing to install:

```css
/* your foundation's styles.css, after the Tailwind import */
@import "@uniweb/kit/prose-tokens.css";
```

Without it the markup is right and completely unstyled — lists lose their bullets and numbers, headings and spacing their typography. The foundation build warns when it renders `<Prose>` or `<Article>` with no prose styles in its CSS, and `uniweb doctor` flags it too.

The rules are written for what `<Render>` emits — a tight list drawn without paragraphs, a button that says it is one, an image's credit, a document's file card — and take every color from the section's theme tokens, so long-form text follows the site's `theme.yml` and the visitor's light or dark scheme with nothing more to do. A `prose` container may sit inside another: it re-points no color, so its text is `--body` as the outer one's is, and a bare `prose` draws at the base step whatever step surrounds it.

**Size and rhythm.** `size` — `sm`, `base`, `lg` (the default), `xl`, `2xl` — picks a step. The classes are `prose-sm` … `prose-2xl`, and they work behind a breakpoint (`md:prose-lg`). Each step is a ratio of the site's reading size, which a site sets in `theme.yml` with the rest of the scale — `prose-size`, `prose-leading`, `prose-measure`, `prose-flow` and `prose-h1` … `prose-h4` ([Long-form text](./site-theming.md#long-form-text)). Unset, each step keeps Tailwind Typography's tuning for its size — line heights, spacing, heading metrics, code blocks, tables and figures — and inline code is a chip at 0.875em of its text at every step. A code block takes the step's size and line height and keeps its own padding, corners and colors, in one box that stays put when its highlighting loads. `<Prose>` and `<Article>` fill their box (`max-w-none`), so `prose-measure` reaches a `prose` element you write without it; set their width on the box around them. To declare the variables in your foundation, described so an editor can offer them, spread kit's declarations into `main.js`:

```js
import { proseVars } from '@uniweb/kit/prose-vars'

export const vars = {
  ...proseVars,
  // your foundation's own
}
```

**Overriding.** Every rule sits beneath Tailwind's utilities, so a utility class wins — on the container (`<Prose className="text-lg">`), or through an element variant: `prose-headings:tracking-tight`, `prose-a:no-underline`, and one for each element (`prose-p:`, `prose-code:`, `prose-pre:`, `prose-table:` …). `prose-a:` styles links and leaves a content button (`[data-role="button"]`) its own look. `not-prose` opts a subtree out. There are no palette modifiers and no `prose-invert`: the colors are the theme's, and `uniweb doctor` flags any it finds in a foundation's components.

Both stamp an `id` on each heading, from the same generator, so `useHeadings` and any anchor link agree with whichever one rendered.

#### Both lay out an author's placement

An author places an image, a video or a table with `{placement=…}` — `left`, `right`, `wide` or
`full` ([Placement](./content-structure.md#placement--where-a-block-sits)). Both write it as
`data-placement` on the block's box, and `prose-tokens.css` lays the four out: `left` and `right`
beside the text at `--prose-side-width` (half the column), `wide` past the column by
`--prose-wide-bleed` on each side, `full` across the nearest size container. Mark the element your
sections sit in with Tailwind's `@container` class (`container-type: inline-size`) so `full` spans
it rather than the viewport, or set `--prose-full-width`. A component built on them declares
`sequence: { placement: true }` in its `meta.js`, so a visual editor offers its authors all four
([Sequence](./component-metadata.md#sequence--content-rendered-as-written)).

A block placed nowhere sits in the column, and a picture narrower than the column sits in its
middle. An image's figure is as wide as its picture, and never narrower than 12em, so its caption
starts under the picture's edge and wraps at its width, as in a book. A diagram's figure keeps the
column's width to draw in, with its picture in the middle, and a video fills the column. Each figure
kit draws says its kind in `data-kind` — `image`, `video`, `diagram`, `document` or `code` — and
`prose-tokens.css` lays out those kinds alone, so a figure your own component draws in the text keeps
its own layout. To restyle one kind, select `figure[data-kind="image"]` and the like.

### Mermaid

Draws a diagram from its [Mermaid](https://mermaid.js.org/) source. It's your foundation's choice: nothing in kit draws one on its own, so a ` ```mermaid ` fence is a code block until you pass it here. For a fence among the prose, use [`components`](#drawing-an-element-your-own-way):

```jsx
<Prose content={content} block={block} components={{ codeBlock: CodeBlock }} />
```

For a diagram in a slot of its own, an author writes a tagged fence such as ` ```mermaid:flow `, and the section declares `flow` in `meta.js` and draws it:

```jsx
<Mermaid source={content.data.flow} />
```

#### Props

| Prop | Type | Description |
|------|------|-------------|
| `source` | `string` | The diagram's text |
| `alt` | `string` | What the picture says, for someone who can't see it. Defaults to the diagram's own `accTitle` and `accDescr`, else its source |
| `className` | `string` | Classes on the `<figure data-kind="diagram">` |
| `enlarge` | `boolean` | Offer to open it larger when the page shows it smaller than it was drawn, with [`Enlargeable`](#enlargeable). On by default |

#### What a reader meets

The prerendered page holds the source as a code block, since drawing takes a browser. It's what a crawler and a reader without JavaScript get. When the block comes near the view, the engine loads and the diagram replaces the code. The page can move at that moment, by the difference in height. A diagram with a syntax error stays code and leaves a note in the console.

#### Colors and fonts

Colors come from the section's tokens where the diagram sits (`--section`, `--card`, `--body`, `--subtle`, `--border`, and the `--primary-*` and `--secondary-*` shades for a pie chart), so it follows `theme.yml`, the section's context and the visitor's scheme, and it's drawn again when the scheme changes. A diagram can still choose its own: a `classDef` for its nodes, or a `%%{init: {"theme": "forest"}}%%` line. Mermaid only reads `themeVariables` in that line when it also names a theme. A color a diagram sets stays that color in every scheme, so a pale `fill` with no `color` leaves its labels unreadable on a dark page. Labels use the system font, because a picture can't reach a site's web fonts.

#### It is a picture

A diagram's source is content, and whoever wrote it may not be the person who wrote the foundation. So the engine runs in a sandboxed frame with no access to the page, its cookies or its storage, and what it draws is shown as an `<img>`, which can't run a script or style the page. A diagram's nodes therefore can't be clicked, and its text can't be selected.

#### What it costs

A foundation that doesn't import `Mermaid` carries nothing of it. One that does adds about 5 KB, gzipped, and no files to what it registers, because the engine isn't bundled: a page loads an exact release from a public CDN, once, when its first diagram comes near the view. That was about 650 KB for a flowchart on a `docs` page. A page with no diagram loads none of it.

### Enlargeable

A picture a reader can open larger. A column shows a wide picture much smaller than it was made, and on a phone a diagram's labels can come to a few pixels, so this puts the same picture over the page at a size that can be read. `Mermaid` does this on its own. For an image in a page's body, pass `EnlargeableImage` through `components`, which keeps the figure, the caption and the placement:

```jsx
import { Prose, EnlargeableImage } from '@uniweb/kit'

<Prose content={content} block={block} components={{ image: EnlargeableImage }} />
```

It takes the same place in `Render`, `Article` and `Section`, beside whatever else you draw your own way. For a picture a section draws itself, put it around that:

```jsx
<Enlargeable><Image value={content.images[0]} /></Enlargeable>
```

#### Props

| Prop | Type | Description |
|------|------|-------------|
| `children` | `node` | The picture: anything that draws one `<img>` |
| `minScale` | `number` | The smallest it opens at, against its own size, for a picture with words in it. Past that the reader scrolls. `Mermaid` passes `0.75`. Without it, a picture fits the window |
| `disabled` | `boolean` | Draw the picture and offer nothing |
| `whole` | `boolean` | Open what the box draws, drawn again at the open width, rather than its `<img>` alone: the words a [`LabeledImage`](#labeledimage) lays over a picture come along. The open view takes the section's color context, so it shows the version of the picture the page showed |

#### What a reader meets

A small button in the picture's corner, and a zoom cursor over it, once the picture has loaded. The picture opens above the page, and Escape, a click outside it or its close button puts it away. It opens as large as the window allows, up to its own size. When that wouldn't show anything new, as with a wide picture on a phone, it opens at its own size and the reader pans across it.

It's offered only when opening shows the picture at least 1.2 times as large as the page does. So an icon, a photo already at its size and a picture inside a link get nothing. The prerendered page doesn't change, since the button comes after the browser has measured.

It says nothing of its own, so it works in any language. A screen reader hears the button and the open picture named by what the author wrote: the picture's alt text, or the heading above it when the alt is too long to be a name, as a diagram's source is. The button's role says it opens a dialog, and the close button is a `×`. A picture with no alt and no heading above it has nothing to be named by, so its button stays a target for a pointer and a screen reader doesn't meet it. Give a picture an alt.

#### Styling

`[data-enlargeable]` is the box around the picture, and `[data-enlarged]` is the layer it opens in, which is `Overlay`'s. What opens leaves its section behind, so it takes that section's `--section` for its ground.

#### What it costs

A foundation that doesn't import it carries nothing of it. One that does adds about 2 KB, gzipped, and every foundation that imports `Mermaid` has it.

### StructuredData

What a section shows, as schema.org JSON-LD: questions and their answers, an event, a product.
Framework writes what the site and the page are into each prerendered page's head — the site,
its publisher, the page and its breadcrumb trail ([site configuration](./site-configuration.md#seo--social-sharing)) —
so a section states only what its own content means. `StructuredData` adds `@context`, drops
empty values at every depth, and writes every `<` as `\u003c`, so a field holding `</script>`
cannot end the script: text decoded from content (`stripTags`) gives the literal `<` back.
`useStructuredDataIds(block)` gives the `@id`s of the page's nodes (`{ site, publisher, page }`,
null where the site's address is unknown), for a node to point at.

```jsx
import { StructuredData, useStructuredDataIds, stripTags } from '@uniweb/kit'

function Faq({ content, block }) {
  const ids = useStructuredDataIds(block)
  const faq = {
    '@type': 'FAQPage',
    '@id': ids.page,
    mainEntity: content.items.map((item) => ({
      '@type': 'Question',
      name: stripTags(item.title),
      acceptedAnswer: { '@type': 'Answer', text: stripTags(item.paragraphs.join(' ')) },
    })),
  }
  return <>{/* … the questions, as the design draws them … */}<StructuredData data={faq} /></>
}
```

The block renders with the section, in the page's body, on every lane. Derive it from what the
section shows, never from words written for it alone, so it cannot drift from the page.

#### A standard record, in one call

A section showing a standard record states it with `recordStructuredData(block, type, record, options)`,
which maps the record's fields to schema.org for you, with the page's `@id`s and absolute addresses:

| Type | Becomes |
|---|---|
| `@std/location` | a `LocalBusiness` (or the `type` you give, such as `Dentist`): its address in parts, geo point and opening hours; an area you serve, a `Place` |
| `@std/article` | an `Article` (or `BlogPosting`…): headline, author, dates, published by the site's publisher |
| `@std/event` | an `Event`: dates, status, its place or online address, an offer |
| `@std/person` | a `Person`: role, bio in words, profiles from the handles |
| `@std/product` | a `Product`: pictures, price in the `currency` you give, whether it's in stock |
| `@std/service` | a `Service`, provided by the site's publisher |
| `@std/testimonial` | a `Review` of the site's publisher, with its rating out of five |
| `@std/publication` | a `ScholarlyArticle`, `Book`, `Chapter`, `Thesis` or `Report`: authors with affiliation and ORCID, venue, DOI |
| `@academic/publication` | the same, from its citation: authors by name, where it appeared, DOI |
| `@std/session` | an `Event` held every week: its days and hours as a `Schedule` on its place's clock, its season and the days it isn't held, its place, who leads it and where to book it |
| `@std/offer` | an `Offer` of the site's publisher: what is offered, its terms, the days it holds, the place it is offered at and where to take it up |

```jsx
import { StructuredData, recordStructuredData } from '@uniweb/kit'

// a record's own page, under [slug]: the record is the page's subject
<StructuredData data={recordStructuredData(block, '@std/event', content.data.event, { main: true })} />

// a list states each record
<StructuredData data={(content.data.locations ?? []).map((place) =>
  recordStructuredData(block, '@std/location', place, { type: 'Dentist' }))} />
```

The record is as the section receives it, brief or whole. `options` takes `main` (the record is its
page's subject), `url` (its own page, when it isn't this one), `type` (a more specific schema.org
type) and `currency` (an ISO code, for a price). What the record leaves empty is left out, and a type
with no mapping gives `null`, which `StructuredData` draws as nothing.

#### Reading it back

`fromStructuredData`, from `@uniweb/schemas/structured-data`, reads what a page states back as standard
records, for whatever reads a site: a network that lists its members, an import, an assistant. It
reads any site's JSON-LD, not only a Uniweb site's. Each node is read by its type: an `Offer` as an
offer, an event held every week as a session, a `Review` as a testimonial. A place is known by its
type or by its shape (an address, a point on a map or opening hours), and its own type is kept as
`schemaType`. Each record comes in the shape it is stored in, and a reference holds the `id` of the
item it names:

```js
import { fromStructuredData } from '@uniweb/schemas/structured-data'

const items = fromStructuredData(blocks, { base: 'https://stories.example/walks' })
// [{ id: '_:1', type: '@std/location', record: { brief: { name: 'Museum of History', … } }, schemaType: 'Place', url: null },
//  { id: 'https://stories.example/walks#night', type: '@std/session', schemaType: 'Event',
//    record: { days: ['sat'], time: '19:30-21:30', location: '_:1', … }, url: … }]
```

A node with no `@id` gets an id made for it (`_:1`), which holds within one result only: to keep
such an item from one read to the next, key it by what you know of it, such as the page that states
it. A field with no counterpart in schema.org doesn't come back. A node that lacks what its type
requires, such as an event's date, gives nothing.

### Image

A picture, from wherever its address is: a content image, or the picture field of a record, written in a file or uploaded in the app.

```jsx
import { Image } from '@uniweb/kit'

<Image value={content.images[0]} className="w-full" />
<Image value={person.photo} alt={person.name} size="lg" rounded />
```

| Prop | |
|---|---|
| `value` | The picture as you have it: an address, or an object with `url` or `src`. A content image brings its alt text, and its `width` and `height`, which hold its place while the file loads |
| `src`, `alt` | An address and its alt text, for a picture of the component's own |
| `size`, `rounded`, `filter` | A size preset (`xs` to `2xl`, `full`), rounded corners, CSS filters |
| `href` | Makes the picture a link |
| `loading` | `lazy` by default. `eager` for the picture a page opens with |

---

### LabeledImage

A picture with its words drawn over it as text, so it reads in the page's language. A diagram, a screenshot or a map often holds words, and a version of it for each language is a lot to keep. Drawn over it instead, the words are content: a section gives them in a block of the standard type `@std/overlay`, and `uniweb i18n` translates each label's words with the rest of the page. [A Picture in Every Language](../development/words-over-a-picture.md) works through a real case.

````markdown
![The stack](/stack.png)

```yaml:overlay
baked: [en]
sizes: { title: 4.3, label: 1 }
labels:
  - { text: "YOU", x: 20.9, y: 14.65, w: 8.8, h: 7.3, role: title }
  - { text: "NAT Gateway", x: 87.5, y: 24.5, w: 8.6, h: 5 }
```
````

```js
// meta.js: a block holds one overlay
data: { overlay: { schema: '@std/overlay', single: true } }
```

```jsx
import { LabeledImage, Image } from '@uniweb/kit'

const image = content.images[0]
<LabeledImage overlay={content.data.overlay} width={image.width} height={image.height}>
  <Image value={image} />
</LabeledImage>
```

Only a label's `text` is words. `x` and `y` are the center of its box, and `w` and `h` its size, in percent of the picture's width and height, so it keeps its place at any width. The picture is a size container, and a size is a percent of its width, so the words keep their proportion to it too. All of it is in the prerendered page, with no script.

What a label is comes from a short list, and each one is laid out its way:

| `role` | For | Laid out |
|---|---|---|
| `title` | a heading in the picture, of the picture or of a region | one line; a longer translation grows the box |
| `label` | the name of a thing: a node, a part, a place. The default | one line, grows |
| `text` | words in a frame: a card's description, a callout | wraps within `w`, centered in its frame; a longer translation grows it downward |
| `note` | small print: a word on an arrow, a unit | one line, grows |

`align` (`left`, `center` or `right`) names the side of its box a label keeps as it grows, and its lines align to it. It is `center`, or `left` for `text`, unless given, and it is a side of the picture, which doesn't mirror in a language written right to left. `sizes` gives each role's size and a label's own `size` overrides it, in percent of the picture's width, since how large a picture's words are belongs to the picture.

`baked` lists the languages whose picture shows its words itself: its own language, and any a translation gives a picture of its own. A page in one of them shows the picture as drawn, with no labels. A page in any other language covers the picture's words, each label on a ground. A picture made without words has no `baked`, and shows its labels in every language with no ground.

A picture made elsewhere has colors of its own, which no foundation knows, so the overlay can give them, as hex values: `color` for the words and `ground` for what covers the picture's own, for every label, and on a label where it differs. `dark` gives the same for the picture's dark version:

```yaml
color: "#0b1325"
dark: { color: "#fbfdff", ground: "#0a1123" }
labels:
  - { text: "YOU", x: 20.9, y: 14.65, w: 8.8, h: 7.3, role: title, ground: "#fcfdff" }
```

The dark values apply where the page is dark by the theme's own rule: the site's dark scheme, or a visitor's dark system when the site follows it, unless a section pins its own theme. They do from the first paint, through rules in `theme-tokens.css`, the stylesheet every foundation imports. A value the overlay doesn't give for the dark version is its light one. With no color at all, the foundation's style colors the labels.

`uniweb label` places the labels in a browser: draw a box loosely around a picture's words and it fits itself to them.

#### Props

| Prop | Type | Description |
|------|------|-------------|
| `overlay` | `object` | The section's `@std/overlay` block: `labels`, `sizes`, `baked` |
| `width`, `height` | `number` | The picture's own size, for its proportions. Without them, the proportions of the version shown once it loads |
| `enlarge` | `boolean` | Offer to open it larger, with its words ([`Enlargeable`](#enlargeable)'s `whole`). On by default |
| `minScale` | `number` | The smallest it opens at, against its own size; past that the reader scrolls |
| `className` | `string` | Classes for the picture's box |
| `children` | `node` | The picture, or its versions for each color scheme |

#### Styling

It brings no looks and no words. A label carries `labeled-image__label` and `labeled-image__label--<role>`, so a foundation gives each role its font and weight, and its size when the overlay gives none. Where the overlay gives no colors, two custom properties color a label: `--label-ink` for its words and `--label-ground` for the ground it covers the picture's words with, a color or a gradient laid at the picture's size, of which each label shows the part under it. That suits a picture made for the site, in its theme's colors. The overlay's colors win over both. The box covering words carries `labeled-image--covers`. The labels are hidden from assistive technology, since the picture's alt text says what it shows, in the page's language.

---

## Utilities

### cn

Merge Tailwind classes, resolving conflicts so a later class wins over an earlier one. Falsy values are dropped, which makes conditional classes read cleanly.

```jsx
import { cn } from '@uniweb/kit'

cn('px-4 py-2', isActive && 'bg-primary', className)
```

**Order matters, and one pair is surprising.** A font-size class overrides a preceding `leading-*`, because in Tailwind a size class like `text-lg` sets *both* font size and line height. So `cn()` treats a later `text-*` as replacing an earlier `leading-*` — and silently drops it:

```jsx
cn('leading-[1.1] text-[clamp(2rem,5vw,4rem)]')  // → 'text-[clamp(2rem,5vw,4rem)]'  ⚠️ leading gone
cn('leading-tight text-4xl')                     // → 'text-4xl'                      ⚠️ leading gone
cn('text-4xl leading-tight')                     // → 'text-4xl leading-tight'        ✅
```

This bites hardest when the size comes from a lookup and the leading is in a shared base string, because the base is written first. Two ways out — put the size before the leading, or fold the leading into the size with Tailwind's slash syntax:

```jsx
const TITLE_SIZE = { hero: 'text-[clamp(2.8rem,6.5vw,4.5rem)]/[1.1]' }   // size and leading in one class
<H1 className={cn('font-bold tracking-tight', TITLE_SIZE[params.layout])} />
```

The same rule applies to any pair Tailwind fuses into one utility. When a class you passed doesn't show up in the DOM, check whether a later class in the same `cn()` owns that property too.

### getLocaleLabel

Get display name for a locale.

```jsx
import { getLocaleLabel, LOCALE_DISPLAY_NAMES } from '@uniweb/kit'

// From locale object with label
getLocaleLabel({ code: 'es', label: 'Spanish' })  // 'Spanish'

// From locale object without label
getLocaleLabel({ code: 'es' })  // 'Español' (from built-in names)

// From string
getLocaleLabel('es')  // 'Español'

// A code the built-in names don't list — its own name, where the platform knows it
getLocaleLabel('ca')  // 'Català'

// Unknown code
getLocaleLabel({ code: 'xx' })  // 'XX'

// Access built-in names directly
console.log(LOCALE_DISPLAY_NAMES.fr)  // 'Français'
```

### DateText, formatDate and dayOf

Dates as a page writes them: in its language, and the day they name wherever they are read.

```jsx
import { DateText } from '@uniweb/kit'

<DateText value={article.date} className="text-subtle" />
// <time datetime="2026-05-28" class="text-subtle">May 28, 2026</time>, and "28 mai 2026" on a French page
```

A record's date is text at the precision its field declares: a day (`2026-05-28`), a month (`2026-05`) or a year (`2017`), and any of them where the field is [`format: partial`](../development/data-schemas.md#a-fields-rules). JavaScript reads each as a moment, midnight in UTC, so `new Date(date).toLocaleDateString()` writes the day before for every reader in the Americas, and `2017` as December 31, 2016. These write what the date says, and nothing it doesn't: a year is only ever a year.

A date and time reads as it was written: an event that starts at `2026-05-28T16:00:00-04:00`, four o'clock where it is held, says 4:00 PM to everyone, and in the page a host makes ahead of time. With `timeZone` it is written on that clock instead. A moment in UTC (`2026-05-28T20:00:00Z`), as a server records when something happened, a `Date` or its milliseconds is written on the reader's own clock.

```jsx
<DateText value={event.starts} dateStyle="full" timeStyle="short" timeZone={event.timezone} />  // where the event is
<DateText value={new Date(webinar.starts)} timeStyle="short" />                                 // where the reader is
<DateText value={trip.first} until={trip.last} />                                                // May 3 – 5, 2026
<DateText value={role.start} until={role.end} month="short" year="numeric" />                    // Sep 2019 – Jun 2022
```

`formatDate(value, options)` is the same as text, for a string of your own or an attribute:

```js
import { formatDate, dayOf } from '@uniweb/kit'

formatDate('2026-05-28', { month: 'short', day: 'numeric' })   // 'May 28'
formatDate('2026-05', { dateStyle: 'medium' })                 // 'May 2026'
```

#### Options

`formatDate` takes these as its second argument, and `<DateText>` as props, passing every other prop to its element.

| Option | Description |
|------|-------------|
| `dateStyle`, `timeStyle`, `year`, `month`, `day`, `weekday`, `hour`, … | [`Intl.DateTimeFormat`'s own](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat/DateTimeFormat#options). With none, `dateStyle: 'long'` |
| `until` | Where a run of dates ends, written as the language does, saying once what the two share. A run with no end is its first date |
| `timeZone` | The clock to write a date and time on, such as `America/Toronto`. A record that names none, or names one wrong, has its date written as above, and the console says which name it didn't know. A plain date has no clock, so it is never moved |
| `locale` | Another language than the page's, or the page's as one country writes it, such as `en-GB` |

No date is nothing at all: an empty string, or no element. What is no date, such as "Spring 2026", is shown as it was written.

#### Today, and comparing dates

`dayOf()` is today on the reader's calendar, as a date field holds it, `2026-05-28`. `new Date().toISOString()` is in UTC, so in Toronto it already says tomorrow at eight in the evening. `dayOf(moment)` is the day a moment falls on, on the clock `formatDate` would write it on, so `dayOf(event.starts)` is the event's own day.

```js
const upcoming = events.filter((event) => event.date >= dayOf())
const current = !role.until || role.until >= dayOf().slice(0, role.until.length)   // a month or a year, compared as one
```

Dates written so compare as text. `dayOf` is `null` for a month or a year, which names no one day, and for a field that holds no date: `dayOf(member.ends_at)` is never today by accident. What follows the visitor's clock, such as what is upcoming, is settled in the browser: a page made ahead of time holds the day it was made.

### splitContent

Split parsed content at `---` dividers into separate regions. Each region has its own `sequence` slice; grouped fields (title, paragraphs, items) are preserved from the original. Use this when the component needs to route different content regions to different UI.

```jsx
import { splitContent } from '@uniweb/kit'

function Lesson({ content, block }) {
  const [lesson, challenge] = splitContent(content)
  return (
    <div>
      <Prose content={lesson} block={block} />
      <aside className="bg-card p-6 rounded-lg">
        <Prose content={challenge} block={block} />
      </aside>
    </div>
  )
}
```

Returns a single-element array (`[content]`) if no divider exists, so destructuring always works.

**Note:** This is different from Loom's `splitAtDividers`, which splits raw ProseMirror nodes *before* parsing for data-driven iteration. `splitContent` splits *after* parsing for UI layout purposes. See "Dividers — Content Boundaries" in the authoring guide.

### Icon Component

Renders icons from multiple sources: library icons, URLs, direct SVG, or built-in icons.

```jsx
import { Icon } from '@uniweb/kit'
import { LuHouse } from '@uniweb/icons/lu'

// An icon your code draws: imported, so it is in the page from the first render
<LuHouse size={20} />            // drawn by this component; size defaults to 1em

// A name, as an author writes one: its drawing is fetched from the icon corpus
<Icon icon="lu-house" />         // dash format
<Icon icon="lu:house" />         // colon format
<Icon icon="lucide:house" />     // full library name
<Icon library="lucide" name="house" />

// From URL
<Icon url="/icons/custom.svg" />

// Built-in icons (no library needed)
<Icon name="check" />
<Icon name="close" />
```

#### Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `icon` | string/object | — | String ref (`"lu-house"`), URL, or `{ library, name }` object |
| `library` | string | — | Icon library shortcode (`lu`, `hi`, `fi`, etc.) |
| `name` | string | — | Icon name within the library |
| `url` | string | — | URL to fetch SVG from |
| `svg` | string | — | SVG content, such as an icon imported from `@uniweb/icons` |
| `size` | string \| number | — | Icon size: pixels, or any CSS length, over any class. Without it the icon is 24 pixels, and a class (`w-8 h-8`) or a stylesheet sizes it |
| `color` | string | — | Icon color (defaults to `currentColor`) |
| `preserveColors` | boolean | `false` | Keep original SVG colors instead of using `currentColor` |
| `className` | string | — | Additional CSS classes |

A name is the form an author writes, in markdown (`![](lu-house)`), in YAML data (`icon: lu:house`) or in a record's field, and a component passes it on: `<Icon icon={record.icon} />`. Its drawing is fetched, so a name written in your own code can leave an empty box in a prerendered page until the browser has it. Import an icon your code draws instead: `@uniweb/icons` holds Lucide, Heroicons and Feather, one module per icon ([Foundation Configuration](./foundation-config.md#icons)).

### parseIconRef

Parse an icon string reference into its library and name parts.

```jsx
import { parseIconRef } from '@uniweb/kit'

parseIconRef('lu-house')       // { library: 'lu', name: 'house' }
parseIconRef('lu:house')       // { library: 'lu', name: 'house' }
parseIconRef('lucide:house')   // { library: 'lucide', name: 'house' }
parseIconRef('not-an-icon')    // null (prefix not a known library)
```

Useful when you receive icon strings from structured data (`content.data`) and need to pass them to components that expect separate library/name props.

### Overlay Component

Render a modal, command palette, drawer or toast above the page, from anywhere in the tree.

```jsx
import { Overlay } from '@uniweb/kit'

function SearchDialog({ isOpen, onClose }) {
  if (!isOpen) return null

  return (
    <Overlay onClose={onClose} className="items-center">
      <div role="dialog" aria-modal="true" aria-label="Search" className="w-full max-w-2xl rounded-2xl bg-card">
        …
      </div>
    </Overlay>
  )
}
```

#### Why not a `fixed inset-0 z-…` div

Because that does not work, and the reason is invisible.

The runtime gives each layout area a layer above the body, so chrome paints over content, and that makes every area a stacking context, as the body's wrapper is. A `fixed` dialog inside an area is still placed against the viewport — what the area confines is where it paints in the stack. Areas sit above the body, so a dialog rendered from a section paints **under** the header and footer, whatever z-index it carries; one rendered from your Header paints under a footer or sidebar on the header's layer that comes after it. Raising the number looks like it should help and never does, because the elements are not competing in the same stacking context.

`Overlay` renders into `document.body`, outside every area wrapper, where the z-index means what you expect.

#### It contains focus, so `aria-modal` is true

A modal overlay moves focus in on open, cycles Tab within it, pulls focus back if it escapes, marks the rest of the page `inert`, and restores focus to whatever opened it when it closes. **On by default.**

This matters more than it sounds. `aria-modal="true"` tells assistive technology that everything outside the dialog is unreachable. Without containment that is false in the most literal way: a keyboard user Tabs straight out into the page behind and lands on controls a screen-reader user has been told do not exist. Nothing errors, and the people it fails are the least likely to be in the room when it ships.

You still write `role="dialog" aria-modal="true"` on your own box — it is your element — but the promise is now backed.

#### Modal and non-modal

`modal` (default `true`) is the master switch, because the cluster it governs only makes sense together: scrim, focus trap, scroll lock, inert background. A dialog, palette, drawer or lightbox wants all of it.

`modal={false}` is the other real case — a toast or notification. It escapes the stacking context and does nothing else: no scrim, no trap, no scroll lock, and pointer events pass through so the page stays usable. Content opts back in with `pointer-events-auto`.

```jsx
<Overlay modal={false} className="items-end justify-end p-6">
  <div className="pointer-events-auto rounded bg-card p-4">Saved</div>
</Overlay>
```

#### The scrim is a default, not a constraint

A modal overlay dims the page for you. `className` is applied last and Tailwind conflicts resolve in your favour, so every adjustment is a plain override:

| You write | Result |
|---|---|
| *nothing* | the default dimmed scrim |
| `bg-primary/10` | your colour — a theme token works as readily as a fixed one |
| `bg-transparent` | no scrim |
| `backdrop-blur-sm` | kept **alongside** the default |
| `items-center` | content centred instead of top-aligned |

The layer is a flex container, so `items-*` and `justify-*` place your content. The box itself — its width, radius, background, animation — is your foundation's design, the same way kit ships no layout.

#### Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `children` | node | — | The overlay content |
| `onClose` | function | — | Called on Escape and on a scrim click. Omit for an overlay that dismisses some other way |
| `modal` | boolean | `true` | Blocks the page: scrim, focus trap, scroll lock, inert background |
| `className` | string | — | Classes for the scrim / positioning layer, applied last |
| `zIndex` | number \| string | `100` | Stacking order of the layer |
| `initialFocus` | ref \| string \| `false` | first focusable | What to focus on open; `false` leaves focus alone |
| `returnFocus` | boolean | `true` | Restore focus to whatever opened it |
| `trapFocus` | boolean | = `modal` | Turning this off on a modal overlay makes `aria-modal` a false claim — prefer `modal={false}` |
| `lockScroll` | boolean | = `modal` | Prevent the page behind from scrolling |
| `closeOnEscape` | boolean | `true` | |
| `closeOnScrimClick` | boolean | `true` | |

Anything else is spread onto the layer.

#### Details worth knowing

- **Escape is handled on the capture phase**, so it still closes while an input inside the dialog has focus.
- **Only a click on the scrim itself closes.** A click that bubbled out of your content does not, so a text selection ending outside the box is safe.
- **Nesting works.** A confirm dialog over a settings dialog: only the topmost closes on Escape and traps focus, and the inner one closing does not unlock scrolling or restore the page underneath the outer one.
- **Nothing is emitted when server-rendered**, so a prerendered page carries no scrim.

#### When not to use it

An anchored popover, dropdown menu or tooltip wants to be positioned relative to its trigger and to leave the page interactive. A full-screen layer with a scrim and a scroll lock is the wrong shape for those — build them in your foundation, positioned normally.

### Link Component

Client-side navigation with `page:` protocol support.

```jsx
import { Link } from '@uniweb/kit'

function Navigation() {
  return (
    <nav>
      <Link to="page:/">Home</Link>
      <Link to="page:about#team">Our Team</Link>
      <Link to="/external" target="_blank">External</Link>
    </nav>
  )
}
```

With no `title`, a link to a social service, an email address or a phone number shows that name, address or number as its tooltip. Any other link has none, and its text says where it goes. A link holding only an icon should get its name from you, through `aria-label` or `title`.

#### A link back to a list

A link opens its page at the top, as a new step in the visitor's history, even the page they just left. The runtime brings a page back where the visitor left it only when they go back or forward. So on a page that a list leads to, the link back to the list should be a `back` link:

```jsx
<Link to="/store" back>All solutions</Link>
```

When the page before this one is that page, a plain click steps back to it, scrolled where the visitor left it. Steps within this page, such as a link to one of its sections, don't count, and an embedded frame that navigated doesn't get in the way. Otherwise, on a page opened directly or reached from elsewhere, or with a key held for a new tab, it is an ordinary link. It renders as any link does, so the prerendered page and a copied address are unaffected. Pages compare by path: the step back keeps its own query string and fragment. A link to a page that redirects — a folder with no content of its own, to its first page — is the page it leads to, where the visitor actually stood. Browsers that can't tell what the step before was (anything older than Safari 26.2, Firefox 147 or Chrome 102) get the ordinary link.

For a button, such as a close ✕ on a detail view, `useGoBack` does the same:

```jsx
import { useGoBack } from '@uniweb/kit'

function Detail({ block }) {
  const close = useGoBack('/store')
  return <button onClick={close} aria-label={block.properties.closeLabel}>✕</button>
}
```

The list comes back as the visitor left it only if its view does too: keep a filter or a search in [`usePageState`](#usepagestate--usewebsitestate), which stays with the page, rather than in a component's own state, which starts over when the page mounts again.

---

## Stylesheets

Kit's styles come as stylesheets a foundation imports in its `styles.css`, after Tailwind. Each owns one concern, so a foundation takes only what it draws:

| Import | What it does |
|--------|--------------|
| `@uniweb/kit/theme-tokens.css` | Makes the theme's tokens and palette Tailwind utilities (`text-heading`, `bg-section`, `bg-primary-600`), and has Tailwind read the classes of the kit components you use. See [Site Theming → Tailwind Integration](./site-theming.md#tailwind-integration). |
| `@uniweb/kit/prose-tokens.css` | Long-form text, in `Prose` and `Render` ([Both need the prose stylesheet](#both-need-the-prose-stylesheet)), colored by the theme. A site tunes it with `prose-*` variables ([Site Theming → Long-form text](./site-theming.md#long-form-text)). |
| `@uniweb/kit/math-tokens.css` | Lays out equations. Opt-in: a foundation that renders equations imports it as well as the prose stylesheet. |
| `@uniweb/kit/callout-tokens.css` | Draws the concept blocks such as `md:warning`, which are otherwise plain prose. Opt-in. |
| `@uniweb/kit/looks.css` | Makes Tailwind's corners, shadows and line heights, and kit's prose, follow the standard look variables a foundation declares. Opt-in. See [Standard look variables](./foundation-config.md#standard-look-variables). |

```css
/* src/styles.css */
@import "tailwindcss" source("./");
@import "@uniweb/kit/theme-tokens.css";
@import "@uniweb/kit/prose-tokens.css";
@import "@uniweb/kit/looks.css";
```

---

## Words

Kit is bundled into foundations for sites in any language, so its components bring no words of their own. They use what the author wrote, a role or a symbol. Where a word would help, a component takes it as a prop, and where that word comes from is your foundation's to decide: a constant for a foundation made for one site, or the site's content for one made for many.

| Component | Prop | Without it |
|-----------|------|------------|
| `Media` | `playLabel` | The play button is named by the video's caption or alt text, or `▶` |
| `Asset` | `downloadLabel` | The download button is named by the file |
| `Disclaimer` | `closeLabel` | A `×` at the top, and no button at the foot |
| `Prose` | `footnoteBackLabel` | A footnote's link back is the `↩` it shows, with `role="doc-backlink"` |
| `DataPlaceholder` | `label` | `role="status"` and `aria-busy="true"` |

Cross-references are the one place kit holds words, because they're typography: `book.xrefStyle` picks a named style, as a citation style does, and `book.xref.<kind>` or a foundation's `xref.kinds` replaces any of them.

---

## Access Patterns

### From Hooks (Recommended)

```jsx
import { useWebsite, useRouting } from '@uniweb/kit'

function MyComponent() {
  const { website } = useWebsite()
  const { route } = useRouting()

  // Access locale via website
  const locale = website.getActiveLocale()

  // Use hooks throughout the component
}
```

### From Block Props

```jsx
function MyComponent({ block }) {
  const website = block.website
  const page = block.page

  // Access via block reference
}
```

### When to Use Which

| Scenario | Use |
|----------|-----|
| General component logic | Hooks |
| Accessing page/website from nested components | Hooks |
| Simple property access in main component | Block props |
| Non-React code (utilities) | Block props |

---

## See Also

- [Component Metadata](./component-metadata.md) — Defining component interfaces
- [Content Structure](./content-structure.md) — Content shape and guarantees
- [Site Theming](./site-theming.md) — Theme API and hooks
- [Internationalization](../development/internationalization.md) — Locale switching and build-time translation
- [Versioning](./versioning.md) — Version hooks and API
