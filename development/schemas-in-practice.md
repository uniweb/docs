---
description: "Where a data schema's file lives, how another project uses it, and when registering it with the registry is needed and when it isn't."
---

# Schemas in Practice

[Data Schemas](./data-schemas.md) covers how to write a schema — fields, types, sections. This guide covers everything after that: where the schema file lives, how a second project uses it, and whether any of it requires an account.

The short version: a schema has to be **on disk where the build can find it**, always. Registering it with the Uniweb registry is a *separate* thing you do for a *separate* reason. Most confusion in this area comes from treating those as one decision.

---

## Two questions, not one

When you reference `@acme/person` from a section type's `meta.js`, two independent questions apply:

| Question | Answer decides | When it matters |
|---|---|---|
| **Where does the build find the definition?** | whether `uniweb build` succeeds | every single build, always |
| **Is the schema registered?** | whether authors can create records of this type in Uniweb App | only when you work with app authors |

They don't substitute for each other. Registering a schema does **not** put it where the build can find it, and having it on disk does **not** register it.

That first question has no network in it at all. Schema references resolve from local files — a folder in your foundation, another package of your workspace or a library your foundations share, a folder you point at, or an installed package. If you never touch the second question, you never need an account, and your site builds and deploys to any static host.

---

## `@acme/person` is not an npm package

This trips people up, and the shape is genuinely misleading: a schema ref looks exactly like an npm scoped package.

**They are different namespaces that happen to share a syntax.** A schema ref's `@scope` is an **organization in the Uniweb registry**. An npm scope is an organization on npm. Nothing connects them.

The clearest proof is the standard schemas:

```yaml
# You write this ref:
data: { people: '@std/person' }
```

`@std` is an org in the Uniweb registry. But the file it resolves to ships in an npm package named **`@uniweb/schemas`**. The ref scope and the package scope aren't even spelled the same.

For every other org, the two *coincide by convention* — `@acme/person` looks for a package named `@acme/schemas` — but that's a default lookup rule, not an identity. And the moment you use a routed directory (below), npm leaves the picture entirely while the ref stays `@acme/person`.

So: **`@acme` in a ref names who owns the schema, not how it's delivered.** Delivery is a separate choice you make.

---

## The namespaces

| Ref | Who owns it | Where the build looks |
|---|---|---|
| `@/product` | this foundation | `<foundation>/schemas/product.{js,json,yml,yaml}` |
| `@std/person` | the Uniweb standards | the `@uniweb/schemas` package |
| `@acme/person` | an org — yours or someone else's | a routed directory, else an `@acme/schemas` package |
| `@uniweb/person` | — | rejected; `@uniweb` is reserved |

Worth noticing: **your own org and a third party's org resolve identically.** There is no build-time distinction between `@acme/person` when you're an Acme member and when you aren't. The difference only appears when you *register* — membership over a scope is what authorizes registering into it.

`@/` is the odd one out in a useful way. It means "whoever ends up owning this," so the same foundation can be registered under any org without editing a single ref. Registering resolves `@/product` into `@acme/product` at submit time.

---

## Where the build finds a schema

### 1. In the foundation itself — `@/`

A `schemas/` folder at the foundation root, beside `main.js`:

```text
foundation/
├── main.js
├── schemas/
│   └── product.yml        →  referenced as '@/product'
└── sections/
```

No configuration. This is the right default for a schema that belongs to one foundation.

### 2. Another package of the workspace, or a library — `@acme/product`

A type another package defines, named in full. The build reads it with nothing configured from:

- a package of the workspace that defines it: a foundation whose name gives the `@acme` scope, with the type in its own `schemas/`, or a schemas package;
- a library the foundation depends on, wherever it is: a package whose `package.json` gives `"uniweb": { "scope": "@acme" }`, with the type in its `schemas/` ([Libraries](./libraries.md#data-types-in-a-library)).

Two packages defining the same type stop the build, naming both: a type has one definition. This is the right default for types several foundations of one team share.

### 3. A folder anywhere — routed with `schemas.config.js`

Point a scope at a directory of schema files. No package, no install, no npm:

```js
// foundation/schemas.config.js
export default {
  '@acme': '../shared/acme-schemas',
  '@brand': process.env.BRAND_SCHEMAS,   // unset → falls back to the package rule
}
```

`@acme/person` then resolves to `../shared/acme-schemas/person.yml`. Relative paths resolve against the foundation root.

Because it's plain JS, the directory can be anything you can compute — which makes this the natural fit for a **shared git repo**. A submodule, a sibling clone, or a folder in the same monorepo all work the same way:

```text
workspace/
├── acme-schemas/          # a plain git repo — no npm, no package.json needed
│   └── person.yml
└── foundation/
    └── schemas.config.js  # { '@acme': '../acme-schemas' }
```

Two things worth knowing, neither obvious from the config shape:

- **A routed scope has no fallback.** If `@acme` is routed and `person.yml` isn't in that directory, the build fails — it will not then try the `@acme/schemas` package. That's deliberate: silently loading a *different* definition of `person` is worse than a clear error. To fill one gap, use a per-schema override (below) rather than relying on a fallback.
- **A scope value is a directory; the schema name is appended to it.** For a single file, use a per-schema key instead.

#### Overriding one schema — a per-schema key

A key can also name a **single schema** and point it at an exact file. This wins over the scope directory for that one name, so you can keep a whole scope routed to a shared catalog while swapping in one local definition:

```js
// foundation/schemas.config.js
export default {
  '@acme': '../shared/acme-schemas',        // the catalog, for every @acme/*
  '@acme/person': './schemas/acme-person.yml', // …except person, which is local here
}
```

`@acme/person` resolves to the local file; `@acme/project`, `@acme/event`, and the rest still come from the shared folder. This is the clean alternative to the workarounds it replaces — symlinking a file into the shared folder, or forking the whole scope to change one schema. Precedence is most-specific-first: a per-schema file beats the scope directory, which beats a package of the workspace or a library, which beats the `@acme/schemas` package.

A per-schema value is a **file** (the extension is optional — `./schemas/acme-person` finds the `.yml`). `@/` and `@uniweb` are never routable — put your own schemas in the foundation's `schemas/`, and use `@std` for the standards.

### 4. An installed package — `@acme/schemas`

The convention lookup: `@acme/person` → the `@acme/schemas` package, resolved from the **foundation's** `node_modules`, in its `schemas/` folder or in what its entry exports. A pnpm workspace package, a private npm package, and a public one all behave identically. A [library from npm](./libraries.md#a-library-from-npm) with types of its own is read the same way, when its `package.json` gives the scope (`"uniweb": { "scope": "@acme" }`).

Resolving from the foundation (rather than from the build tool) means each foundation can pin its own version of a shared catalog.

### Choosing between them

| | Routed directory | Package |
|---|---|---|
| **Setup** | one config line | a package + a dependency entry |
| **Versioning** | whatever git gives you | real semver, pinned per foundation |
| **Sharing across machines** | path must exist on each one | `pnpm install` |
| **Good for** | a team's shared repo, active co-development | a stable catalog many projects consume |

---

## Do you need to register?

Registering submits your schemas to the Uniweb registry so they become content types authors can create records against.

| You're doing this | Register? |
|---|---|
| Static site, content in markdown and YAML files, deployed to GitHub Pages or any static host | No |
| Running `uniweb validate` against your file-based data | No |
| Sharing schemas across your own foundations | No — put them on disk (above) |
| Content authors creating and editing records in Uniweb App | Yes |
| Syncing site content to Uniweb hosting | Yes |

What registering does **not** do, and this is the part worth internalizing: it does not make a schema resolvable for someone else's build. If a teammate's foundation binds `@acme/person`, registration doesn't help them — they still need the file on disk, via a routed directory or a package. Registration and delivery are genuinely separate pipes.

This is a deliberate consequence of the framework being usable with no backend: builds don't reach the network, so a registry can't be a build dependency. The cost is that a shared catalog needs *both* — registered for the app, distributed for the build.

---

## Four scenarios

### Solo project, static host

You write schemas in `foundation/schemas/`, reference them as `@/product`, keep records in `records/`, and deploy the built site anywhere. Standards like `@std/person` work too — add `@uniweb/schemas` as a foundation dependency. No account, no registration, no network.

### An agency catalog reused across client projects

Keep one catalog, reference it from every foundation. Either delivery works; pick by how the projects are laid out.

If clients live in one workspace, a package is tidy:

```text
workspace/
├── acme-schemas/          # { "name": "@acme/schemas" }
│   └── schemas/person.yml
├── client-a/foundation/   # depends on @acme/schemas
└── client-b/foundation/   # depends on @acme/schemas
```

If they're separate clones, route a directory instead — each foundation's `schemas.config.js` points at wherever that machine keeps the catalog repo, with the path from an env var if it varies.

Either way you fix `person` once and every project picks it up. Nothing here is registered yet, and nothing needs to be.

### A type another of your foundations defines

Any foundation can use a data schema another one defines, whatever its own scope: it names the type in full. A scope is a namespace that keeps two publishers' names from colliding, not a limit on who uses a type. So when `press` needs the `member` type that `hub` defines as its own `@/member`, and `hub` is `@acme/hub`, `press` names `@acme/member` and keeps no copy of its file. A copy would be a second definition of the same type, and the two would come apart the first time one was edited.

In a workspace, `press` needs nothing else: its build reads `@acme/member` from `hub`, the package of the workspace whose name gives the `@acme` scope and whose own `schemas/` defines `member`.

```js
// press/sections/Authors/meta.js — member is hub's; press only names it
export default { data: { authors: '@acme/member' } }
```

Two packages of the workspace defining `member` stop the build, naming both: a type has one definition. When the types several foundations use belong to none of them, keep them in a [library](./libraries.md#data-types-in-a-library) the foundations depend on, and they resolve the same way. When the defining files live in no such package, `schemas.config.js` routes the type, and wins over the workspace:

```js
// press/schemas.config.js
export default {
  '@acme/member': '../../shared/member.yml',
}
```

A site on `press` keeps its member records in `records/acme/member/`, which is `@acme/member`; `records/member/` would be `press`'s own `@/member`, which it doesn't define. Registering `press` names `@acme/member` and sends no definition of it; registering `hub` sends the one definition. `uniweb doctor` points out a type that two foundations whose names give one scope each keep a file for.

### Bringing app authors into an existing project

Now the schemas need to exist as content types. Register the catalog under your org:

```bash
uniweb login
cd acme-schemas
uniweb register --scope @acme
```

Your foundations are unchanged — they still resolve `@acme/person` from disk exactly as before. You've added a capability, not migrated anything. Re-registering an unchanged schema is a no-op, so this is safe to re-run.

### Consuming someone else's schemas

You need their definitions on disk. Two paths, and it's their choice which they offer:

- **They publish an npm package** named `@theirorg/schemas` — install it, reference `@theirorg/person`.
- **They publish a public git repo** — clone or submodule it, route the scope at that folder. No npm involved.

If they've only registered with the Uniweb registry and published nothing, you can't build against their schemas today. That's a real gap, not a configuration you're missing.

---

## Publishing a catalog for others

A schemas catalog is recognized two ways, and you can use whichever fits:

**A package that exports schemas** — the same contract `@uniweb/schemas` uses:

```js
// index.js
export const schemas = { person, project }
export const getSchema = (name) => schemas[name]
export const getSchemaNames = () => Object.keys(schemas)
```

**A folder of schema files** — no index, no exports, and no `package.json` required:

```text
acme-schemas/
└── schemas/
    ├── person.yml
    └── project.yml
```

Either can be registered on its own, with no foundation involved:

```bash
cd acme-schemas
uniweb register --scope @acme
```

Set `"uniweb": { "scope": "@acme" }` in `package.json` to drop the flag on later runs. A bare folder with no `package.json` can't record it, so pass `--scope` each time. Preview the exact submission without authenticating using `--dry-run`.

A package holding both registers its `schemas/` folder: that is what a foundation's build reads from a package of its workspace or a library, and a library's entry exports its components.

---

## When it fails

| Message | Cause | Fix |
|---|---|---|
| `Data schema '@acme/person' is defined nowhere this foundation can read: …` | nothing routed, and no package of the workspace, library or installed package of that scope defines the type | install the package that defines it, or route `@acme` in `schemas.config.js`; the message lists every way |
| `Data schema '@acme/person' not found in the directory '@acme' is aliased to (…)` | scope routed, file missing there | add the file, fix the path, or override just that one with a `'@acme/person'` key |
| `Data schema '@acme/person' is aliased to '…', but no schema file exists there` | per-schema key points at a missing file | fix the path; the value is a file, not a directory |
| `'@uniweb' is reserved and cannot be aliased` | tried to route `@uniweb` in `schemas.config.js` | use `@std` for the standards |
| `'@uniweb' is the reserved platform system namespace` | used `@uniweb/person` as a ref for a standard | use `@std/person` |
| `Data schema '@/product' not found. Expected one of: schemas/product.js, …` | `@/` ref with no matching file | add `schemas/product.yml` at the foundation root |

---

## See Also

- [Data Schemas](./data-schemas.md) — writing the schema: fields, types, sections, registering
- [Designing Data Schemas](./designing-data-schemas.md) — modeling decisions across a set of related types
- [Working with Data](./working-with-data.md) — how data is fetched and delivered at runtime
- [Component Metadata → Data](../reference/component-metadata.md#data) — the `data:` declaration reference
- [CLI Commands](../reference/cli-commands.md) — `register`, `validate`, and the rest
