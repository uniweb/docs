---
description: "Reference for the uniweb CLI: each command to start, develop, build, check, translate, deploy and publish a project, with its options."
---

# CLI Commands Reference

The Uniweb CLI (`uniweb`) scaffolds projects, builds foundations and sites, generates documentation, diagnoses issues, and manages translations.

## Quick Reference

```bash
uniweb start                   # A guide for an AI agent building a site for someone
uniweb guide [name]            # Print a guide to building with Uniweb: content, foundation, theme, …
uniweb create [name]           # Create a new project (default: starter)
uniweb add <type> [name]       # Add a project, foundation, site, extension or library
uniweb dev                     # Start a dev server for a site
uniweb build                   # Build the current project
uniweb snapshot                # Compose a preview image of a site (its site.yml preview:)
uniweb snapshot --share        # Make a site's link preview image (its site.yml seo.image)
uniweb export                  # Build dist/ for any static host (no Uniweb account)
uniweb inspect <path>          # Show the parsed content shape of a section or page
uniweb rename <type> <old> <new>  # Rename a foundation, site, or extension workspace-wide
uniweb docs                    # Generate component documentation
uniweb doctor                  # Diagnose project configuration
uniweb validate                # Check content against the data schemas your foundation declares
uniweb compute run <file>#<fn>  # Run a compute function on this machine, under the rules it runs by
uniweb engine setup           # A solution's own engine on this machine (register, start, stop, status, reset)
uniweb update                  # Reconcile workspace state with the running CLI
uniweb i18n <command>          # Manage translations
uniweb label [file]            # Place a picture's words over it, in a browser on this machine
uniweb login                   # Authenticate with Uniweb platform
uniweb register                # Register a foundation + its data schemas
uniweb publish                 # Publish a site to Uniweb hosting (brings the foundation along)
uniweb deploy                  # Ship a site to a host (asks where, if not yet configured)
uniweb add ci --host=<adapter>  # Set up CI so every push deploys (+ PR previews)
uniweb push                    # Push local site content to the Uniweb backend
uniweb pull                    # Pull backend site content to local files
uniweb refresh                 # Catch up with the git remote and the backend (never pushes)
uniweb sync                    # Catch up, then push (refresh + push)
uniweb clone <site-uuid>       # Start a local project from a backend site
uniweb status                  # What changed in the app, in git and in Uniweb — and what to run
uniweb forget --server <url>  # Forget one backend (--all: make a copied project a new one)
uniweb site <list|unpublish|delete|secret|admin|visit>  # The sites in a workspace — list, take offline, delete, set a secret, open as the owner
```

---

## uniweb start

Print a short guide for an AI agent building a website for someone.

```bash
npx uniweb@latest start
npx uniweb@latest start --template docs
```

The guide, in Markdown, takes the agent through the whole path: create a project from `starter`, or from the template `--template` names, read its `AGENTS.md`, install and run it, sign the person in through their browser (`uniweb login --browser`), and bring the site into Uniweb App (`push`) or take it live (`publish`). It assumes the person doesn't use a terminal: the agent runs every command, and the person only signs in, and pays when the site goes live, in their browser.

Inside a Uniweb project, the guide starts from that project instead of creating one, and names the project's own package manager. Inside a workspace of another kind, it says to create the project somewhere else, since `create` does not make one inside another workspace. In a folder holding a Uniweb project one level down, it names that project, so a later session goes there instead of creating another.

`start` asks nothing, writes nothing and makes no network request, so an agent can run it in any folder. The guide comes with the CLI that prints it, so `@latest` gives the current one. To run a site's dev server, use [`uniweb dev`](#uniweb-dev).

---

## uniweb guide

Print a guide to building with Uniweb, in Markdown.

```bash
uniweb guide                     # list the guides
uniweb guide content             # print one
uniweb guide content foundation  # print several
uniweb guide content --path      # print where its file is, to read instead
```

A project's `AGENTS.md` says which guide a task needs. The guides ship with the CLI, so in a project they describe the version the project pins. They need no network and no project, so `npx uniweb@latest guide start` works in an empty folder. See [AGENTS.md and the Guides](./agent-guides.md).

---

## uniweb create

Create a new Uniweb project.

```bash
uniweb create [name] [options]
uniweb create .                  # Scaffold into the current directory
```

### Arguments

| Argument | Description |
|----------|-------------|
| `name` | Project directory name (prompted if omitted), or `.` to scaffold into the current directory |

### Options

| Option | Description |
|--------|-------------|
| `--template <type>` | Template to use (default: starter) |
| `--blank` | Create an empty workspace (grow with `uniweb add`) |
| `--name <name>` | Project name (overrides slugified basename when used with `.`) |
| `--no-git` | Skip git repository initialization |
| `--no-engine` | A solution template: no engine yet; `uniweb engine setup` gives it one later |
| `--engine <dir>` | A solution template: take the engine's files from `<dir>` (a `compose.yaml`) instead of downloading them |

**A solution template gets its own engine.** When the template's site asks for a `backend`
service and has a `blueprint.yml`, `create` runs [`uniweb engine setup`](#uniweb-engine) as
its last step. The engine runs on your machine, in Apple's `container` or in Docker, and the
site's `$devBackend` names it. The CLI stays signed in to Uniweb. If a step can't finish (neither runs,
no sign-in), the project
has no engine until it does, and the output says how to finish: `uniweb engine setup`.

### In-place mode (`uniweb create .`)

Scaffolds into the current directory instead of creating a new one. Pairs with the GitHub-first workflow — create the repo on GitHub, clone it locally, then run `uniweb create .` inside the clone:

```bash
gh repo create my-site --public --clone
cd my-site
uniweb create . --template marketing
uniweb add ci --host=github-pages   # Optional: add CI for GitHub Pages
```

**Naming.** The project name comes from the cwd basename, slugified to a valid npm name (`MyProject` → `myproject`, `my_site` → `my-site`). If the slug is empty, the verb errors and asks you to pass `--name=<slug>` explicitly. The *site* is named after the project too, unless the template gives its site a name of its own in `site.yml` — the official templates do, so a site made from `marketing` starts as `Product Launch`.

**Conflict handling.** Pre-existing `README.md` and `.gitignore` are overwritten — the scaffold's versions (project-shaped README, Vite/Node-aware ignores) are more useful than what `gh repo create` puts in a fresh repo. Any other collision aborts with the list of conflicting files; move or remove them and re-run. Files outside the scaffold's write set (e.g. `LICENSE`) are left alone.

**Git.** `git init` is skipped when a repository already holds the directory — the clone you run it in, or a repository it sits inside. A folder a repository ignores gets a repository of its own.

### Default Behavior

Without `--template` or `--blank`, the CLI scaffolds a working project with foundation + site + starter content. In interactive mode, you're prompted to choose a template. In non-interactive mode (CI, scripts, agents), it defaults to starter.

### Templates

**Built-in:**

| Template | Description |
|----------|-------------|
| `starter` | Foundation + site + starter content (default) |
| `none` | Foundation + site with no content |

**Official templates:** `uniweb template list` prints the ones your CLI scaffolds, and the [templates repository](https://github.com/uniweb/templates#live-demos) lists them all, each with a live demo. A CLI scaffolds the templates of the release it was published with, so `npx uniweb@latest template list` shows the current set.

**External templates:**

| Format | Example |
|--------|---------|
| Local directory | `./path/to/template` |
| npm package | `@myorg/uniweb-template` |
| GitHub repo | `github:user/repo` |
| GitHub URL | `https://github.com/user/repo` |

### Examples

```bash
# Foundation + site + starter content (default)
uniweb create my-site

# Interactive (prompts for template)
uniweb create

# Foundation + site with no content
uniweb create my-site --template none

# Empty workspace (grow with add)
uniweb create my-workspace --blank

# Use official marketing template
uniweb create my-site --template marketing

# Use npm package template
uniweb create my-site --template @acme/corporate-template

# Use GitHub template
uniweb create my-site --template github:myorg/custom-template

# Use local template
uniweb create my-site --template ./my-template

# Scaffold into the current directory (e.g., a freshly-cloned GitHub repo)
uniweb create .
uniweb create . --template docs
uniweb create . --name=my-app
```

> **Backward compatibility:** `--template blank` still works as an alias for `--blank`.

### Troubleshooting Template Downloads

Official templates are fetched from GitHub Releases. If download fails:

1. **Check network access** — Corporate networks may block GitHub API
2. **Use the starter** — Run `uniweb create my-site --template starter` to use the built-in starter
3. **Check rate limits** — GitHub API has rate limits for unauthenticated requests

---

## uniweb add

Add a project, foundation, site, extension or library to an existing workspace.

```bash
uniweb add project [name] [options]
uniweb add foundation [name] [options]
uniweb add site [name] [options]
uniweb add extension <name> [options]
uniweb add library <name> [options]
uniweb add section <Name> [options]
uniweb add ci [options]
uniweb add version <name> [options]
```

Run this from a workspace root (the folder `uniweb create` made), once its dependencies are installed: `add` needs the workspace's `@uniweb/build`. If there's no workspace yet, create one with `uniweb create --blank`, then run `pnpm install` in it.

### Common Options

| Option | Description |
|--------|-------------|
| `--from <template>` | Apply content from a template after scaffolding |
| `--path <dir>` | Custom directory for the package |

### Project Options

| Option | Description |
|--------|-------------|
| `--from <path>` | A copy of the project at that path in this workspace (`./marketing`), as a new site and a new foundation. A bare name is a template, as above |
| `--dry-run` | With `--from <path>`: say what the copy would be, and write nothing |

`uniweb add project marketing-v2 --from ./marketing` copies the project's foundation and site to `marketing-v2/src/` and `marketing-v2/site/`, and makes the copy a project of its own:

- It leaves out the original site's own state: `sync.json`, `deploy.yml` and the `.uniweb/` folder, which holds the site's local caches and the record of its running dev server, along with `node_modules` and `dist`. The copy's first push creates a new site, and its `uniweb dev` starts a server of its own.
- It names the foundation for the new project, in the original's scope (`'@acme/marketing'` becomes `'@acme/marketing-v2'` in `main.js`), so its first release registers a new foundation rather than the original's next version.
- It names the packages `marketing-v2-src` and `marketing-v2-site`, points the site's dependency and `foundation:` at the copy's foundation, keeps any other `file:` dependency reaching what it reached, and adds the site's scripts.

The path names a directory that holds one site and the foundation it uses. The copy holds the original's files as they are on your machine, so run `uniweb pull` in the original first if it may have been edited in Uniweb App. What a copy can't take, it says: the original's secrets, and its Application Engine's members and their data. [Redesigning a Live Site](../development/redesigning-a-live-site.md#a-new-site) shows where the command fits.

### Foundation Options

| Option | Description |
|--------|-------------|
| `--project <name>` | The project's foundation, at `<name>/src/` (package `<name>-src`), named `<name>` in `main.js`. Takes no name of its own |

### Site Options

| Option | Description |
|--------|-------------|
| `--foundation <name>` | Foundation to wire to (prompted if multiple exist) |
| `--project <name>` | The project's one site, at `<name>/site/` (package `<name>-site`). Takes no name of its own — for several sites, name each folder: `add site <name>/sites/<site>` |

### Extension Options

| Option | Description |
|--------|-------------|
| `--site <name>` | Site to wire the extension URL into |

### Library Options

A library is a package that foundations share code through: section types, components, logic and data types. `add library` makes one, lists it in the workspace, and wires each foundation it names: a `file:` dependency, and an import of the library's stylesheet in the foundation's `styles.css`. Run on a folder that holds a package already, it wires that package without changing it. A folder beside the workspace (`../acme-shared`), another repository's say, is made or wired there and listed in the workspace by that path, so the package manager links it. See [Libraries](../development/libraries.md).

| Option | Description |
|--------|-------------|
| `--foundation <a,b>` | Foundations that use it (the workspace's foundation when there is only one). Run again with another to wire one more |
| `--schemas` | Give it a `schemas/` folder for the data types its foundations share |
| `--scope <@org>` | The scope those types are named under (`@org/<file name>`); by default, the one the wired foundations' names share |

```bash
uniweb add library libraries/ui --foundation classic,modern   # make it, and wire both
uniweb add library libraries/ui --foundation docs             # wire one more
uniweb add library libraries/data --schemas --scope @acme     # data types named @acme/<file>
uniweb add library ../acme-shared --foundation classic        # a library beside the workspace
```

### Section Options

Adds a section type to a foundation — a component file and a `meta.js` beside it — or, with `--library`, to a library that foundations offer it from.

| Option | Description |
|--------|-------------|
| `--foundation <name>` | Foundation to add the section to (prompted if several exist) |
| `--library <name>` | Put the section type in this library (its folder, or its package's name), and have each foundation offer it. With it, `--foundation <a,b>` names those foundations; by default, the ones that depend on the library. A library installed from npm offers the types it has |
| `--starter` | Generate starter content for the section type from its `content:` declaration — what an author would begin editing |
| `--preset <name>` | With `--starter`: use that preset's params as the frontmatter |
| `--write <file>` | With `--starter`: write the markdown to a file instead of printing it |
| `--json` | With `--starter`: emit the parsed declaration, the content structure and the ProseMirror document |

`--starter` works two ways. On a section type that **already exists** it generates content
from that section's real declaration and writes nothing. On a **new** one it scaffolds the
section and gives its `meta.js` a `content:` declaration derived from the family the name
resolves to, so the three pieces agree: a declaration, a component, and content that fills it.

```bash
uniweb add section Hero --starter          # an existing section — nothing is written
uniweb add section Pricing --starter       # scaffold it, plus content that fills it
uniweb add section Hero --starter --json   # the declaration and the content, pipeable
```

The content is derived from what the component says it expects — there is no key to author
it in. See [Component Metadata → Content](./component-metadata.md#content).

With `--library`, the section type goes in the library, at `<library>/sections/<Name>/`, and each
foundation offers it with two files in its own `sections/<Name>/` that pass on the library's
`index.jsx` and `meta.js`. Authors pick a section type from a foundation, so this is how several
foundations offer the same one: a change to the library's files reaches each of them at its next
build. A foundation named that doesn't depend on the library yet is wired to it first, as
`add library` would. Run it again with another `--foundation` to offer the type there too; nothing
is written if a foundation has a section type of that name of its own. See
[Libraries → Section types](../development/libraries.md#section-types).

A library installed from npm works the same way for the types it has, and nothing is written to the
package. Name a type it doesn't have, and the command lists those it does. See
[Libraries → A library from npm](../development/libraries.md#a-library-from-npm).

```bash
uniweb add section Banner --library ui                    # in ui, offered by each foundation that uses it
uniweb add section Banner --library ui --foundation docs  # offered by one more
uniweb add section Hero --library @acme/components        # one an installed library has
```

### Version Options

`uniweb add version` freezes a site's docs as an older version beside them, in a folder named `v2` or `v2.1`, and leaves the docs themselves as they were. See [Versioning](./versioning.md).

```bash
uniweb add version v2                  # freezes pages/docs as pages/docs/v2
uniweb add version v2 --in manual      # another folder under pages/ (. for all of it)
uniweb add version v2 --label "2.x"    # what a version switcher calls it
uniweb add version v2 --keep-in-search # leave it open to search engines
uniweb add version v2 --dry-run        # say what would happen, and write nothing
uniweb add version v2 --json           # what it did, pipeable
```

With no `--in`, it uses the folder that already holds versions, or else `docs`. In a workspace with several sites, `--site <name>` says which.

### CI Options

`uniweb add ci` scaffolds a deploy workflow for a host, and PR-preview workflows where the
host supports them. Its options are listed by `uniweb add --help`; the deployment guides
cover the hosts themselves — [Deploying](../development/deploying.md).

### Placement

The CLI creates exactly the folder you ask for. The name argument is taken verbatim as the folder name (and the package name) — no silent nesting under `foundations/` or `sites/`. Pass a slash-bearing argument or `--path <parent>` when you want the foundation or site to live under a parent directory.

**Resolution rules** (foundation example; same shape for site):

| Input | Folder | Package name |
|-------|--------|--------------|
| `add foundation` (no name) | `src/` | `src` (folder name = package name) |
| `add foundation ui` | `ui/` | `ui` |
| `add foundation foundations/ui` | `foundations/ui/` | `ui` (last segment of the path) |
| `add foundation ui --path libs` | `libs/ui/` | `ui` |
| `add foundation --path foundations/effects` | `foundations/effects/` | `effects` (last segment of `--path`) |
| `add foundation --project docs` | `docs/src/` | `docs-src` (co-located convention) |
| `add foundation core --project docs` | — refused | `--project` names the folder itself; the command stops and names `add foundation docs/core` |

Same shape for `add site` (default folder `site/`, default package `site`, co-located `<project>/site/` with package name `<project>-site`). `add site guide --project docs` stops and names `add site docs/sites/guide`, the form for a project with several sites.

**Collision handling.** Before scaffolding, the CLI checks two things:

1. **The target folder doesn't exist.** If it does, the command stops with the suggested alternatives (different name, or `--path` to a different parent).
2. **The package name isn't already in use.** Detection uses `classifyPackage` from `@uniweb/build`, so a foundation and a site can't collide on the same name even if they live in different folders. If the name is taken, the command stops and suggests picking a different one.

**Why no silent nesting?** The framework classifies packages by their *contents* (presence of `package.json::main` matching `_entry.generated.js`, presence of `site.yml`, etc.) — not by their location. So the folder name is purely organizational; no specific layout is required. The CLI honors that: if you write `add foundation ui`, you get `ui/`. If you want it under `foundations/`, ask for it explicitly with `add foundation foundations/ui`.

**Extension placement:**

The same rule: `add extension effects` creates `effects/`, `add extension extensions/effects` creates `extensions/effects/`, and `--path` is the folder it goes in. An extension needs a name, or a `--path` that names its folder.

The new extension's Tailwind classes work only inside an element with its own class (`ext-effects`), and `add section --foundation effects` puts that class on the outermost element of the section type it writes ([An extension's classes](../development/extending-your-site.md#an-extensions-classes)).

A site loads a workspace extension from its own origin at `/<name>/entry.js`. The build finds it in `<name>/` or `extensions/<name>/`, in the folder the site is in or a folder above it up to the workspace root — the nearest first — and copies it into the site's output; `uniweb dev` serves it from the same folder. `add extension --site` writes that URL into the site's `site.yml` when the new extension is the one the site will find there; otherwise it writes nothing and says why.

### Package Naming

The package name equals the name you provide (or the default `src` for foundations, `site` for sites). For `add project`, names are suffixed for workspace uniqueness: `{name}-src` and `{name}-site`. A foundation whose name a site already uses becomes `{name}-src`, and an extension whose name is taken becomes `{name}-ext`; any other collision stops the command with guidance.

A package name is a workspace name. What a foundation or extension **registers as** is `name` in its `main.js`, which `add` writes too: the name you gave, before any suffix — or, for `add foundation` with no name, the workspace's. If another foundation in the workspace already registers as that, it gets the suffixed package name instead, so no two register as one. See [`uniweb register` → Identity](#identity-scope--name).

### The `--from` Flag

The `--from` flag applies content from a template after scaffolding structure. Structural files (`package.json`, `vite.config.js`) come from the CLI; content (section types, pages, theme, and a foundation's `main.js`) comes from the template. A template's `main.js` that names no foundation is given the name `add` would have written.

```bash
# Scaffold a foundation with marketing sections
uniweb add foundation marketing --from marketing

# Scaffold a site with docs pages
uniweb add site blog --from docs --foundation marketing
```

When applying site content, the CLI reports which section types the template expects. If your foundation doesn't provide them, you'll get a build error — a clear signal of what to add.

### Examples

```bash
# Add a co-located foundation + site pair
uniweb add project docs
uniweb add project docs --from academic

# A new site and foundation, from a copy of a project in this workspace
uniweb add project marketing-v2 --from ./marketing

# Add a foundation (first goes to root)
uniweb add foundation
uniweb add foundation ui

# Add a site wired to a specific foundation
uniweb add site blog --foundation marketing

# Add an extension and wire it to a site
uniweb add extension effects --site site

# Co-located layout via --project flag
uniweb add foundation --project docs
uniweb add site --project docs
```

### Workspace Config

The `add` command lists the new package in `pnpm-workspace.yaml` and `package.json::workspaces` — only where no pattern there covers its folder already, so a workspace listing `*/sites/*` keeps its file unchanged when a site is added under it. It edits just the `packages:` list: comments and the file's other settings stay as they are. It also adds the root `package.json` scripts a new site needs: `dev` and `preview` for the workspace's first site, `dev:<site>` and `preview:<site>` for each one after it, and `build` when the workspace has none. A site that is a project's own — `<project>/site`, as `--project` and `add project` place it — goes by its project's name (`dev:shop`), any other by its package's. It never changes a script that is already there, adds none under a name the workspace already uses or for a command it already runs, and says which scripts it added. `uniweb rename` updates the scripts of the site it renames.

---

## uniweb dev

Start a development server for a site.

```bash
uniweb dev                  # the site you are in, or the workspace's single site
uniweb dev <site>           # a specific site: its package name, or its project's folder
uniweb dev --site <name>    # same, explicit flag form
uniweb dev --port <n>       # on that port, or not at all
uniweb dev --status         # print the running dev server's address
uniweb dev --stop           # stop the running dev server
uniweb dev --published      # this copy, against the services of the site as published
uniweb dev --hidden         # also show what is hidden, marked as hidden
```

A thin wrapper around the package manager's workspace-filtered `dev` script
(`pnpm --filter <site> dev`, or `npm -w <folder> run dev`). With no name, the
folder you stand in says which site: the one you are in, or the one in your
project's folder. From the root of a multi-site workspace the first site runs,
with a notice pointing at `--site` for explicit selection.

`push`, `pull`, `publish` and `status` read the folder the same way: from
`marketing/` or `marketing/src/`, they work on `marketing/site`.

Markdown, `theme.yml`, and component edits hot-reload. New section types are
picked up without restarting.

**The dev server says where it is.** It takes a free port, moving past one another
server holds, and once it listens `uniweb dev` prints `Serving <site> at <url>`. Read
the address there, or from `uniweb dev --status`, rather than assuming a port: the one
you would guess may be another project's server. While a site's dev server runs, a
second `uniweb dev` points at it instead of starting another, and `uniweb dev --stop`
stops it. These know the server `uniweb dev` started, not one started with `vite` in
the site's folder. `--port <n>` asks for that port and fails when it is taken, rather
than moving to another.

**What is hidden stays hidden.** A hidden section or page (`hidden: true`) and a draft record
(`draft: true`) are left out of what `uniweb dev` serves, as they are on the published site and
in the app's preview, and the dev server says how many it left out. To work on them, start it
with `uniweb dev --hidden`: it shows them, each hidden section outlined and labeled, and a
banner on a hidden page, so none passes for part of the published page.

**Against the site as published.** `uniweb dev --published` serves your foundation and
pages, with live reload, against the services of the site as you published it to the
backend you are logged in to: its own Application Engine, its records, its forms. The dev server
reads their addresses from the published page and forwards each request, so members sign
in to the site's real engine and pages show the records its visitors see. Without the
flag, `$devBackend` and your record files answer, as always. Publish the site first
(`uniweb publish`). What you do then reads and changes the published site's real data,
and the output says so.

**A project with its own engine** (`$devBackend` naming the engine `uniweb engine setup`
started): `uniweb dev` starts the engine if it is stopped, and answers the engine's calls to your
compute functions on the port the engine was given for them. It registers the project's data schemas on the engine, with
the engine's own key, when they changed since the last time, and again whenever `src/schemas` changes while it runs
(`uniweb engine register` does the same on its own). After the
first registration it sends the site's `blueprint.yml`, which the engine takes once: change a
setting afterwards in the engine's Solution Owner Console, or start over. The CLI never signs in to the engine,
so nothing registered there reaches Uniweb. The engine upgrades a
changed type in place, keeping its entries. A change those entries can't take is refused, and
`uniweb dev` says to start the engine over: `uniweb engine reset --yes`.

**A site's workspace extensions** (`extensions: [/effects/entry.js]`) are served from
their builds. `uniweb dev` builds any that isn't built, or whose sources changed since
its last build, before the server starts. Nothing watches an extension while the server
runs: after editing one, run `uniweb build` and reload.

**A site whose foundation is a released version** — `foundation: '@org/name@1.2.0'`,
as in every [`uniweb clone`](#uniweb-clone) — has no build of that foundation in the
project. `uniweb dev` asks the backend the site is on (the one you are logged in to)
which version a publish would give the site, the one it names or a later release of
its major ([A new version reaches a site at a publish](#a-new-version-reaches-a-site-at-a-publish)),
and where that version is served, and runs the dev server against it for that run only:
nothing is written, and `site.yml` keeps the version. Images the site keeps as the
backend's own URLs are fetched from that backend as well. When the backend does not
say where the version is served, `uniweb dev` says so and does not start — pushing,
pulling and publishing do not need it. Running `vite` directly skips the question,
and the site's build stops at the version it cannot resolve.

---

## uniweb inspect

Print the parsed content shape of a markdown file or folder — the
`{ content, params, … }` object components actually receive. This is the fastest
way to answer "why isn't my section getting X?" without reasoning through the
parsing rules.

```bash
uniweb inspect pages/home/hero.md              # one section
uniweb inspect pages/home/                     # every section on the page
uniweb inspect pages/home/hero.md --full       # include empty fields (matches runtime)
uniweb inspect pages/home/hero.md --sequence   # include the sequence array
uniweb inspect pages/home/hero.md --raw        # the ProseMirror AST instead
```

| Option | Description |
|--------|-------------|
| `--full` | Include empty fields, matching exactly what the runtime hands the component |
| `--sequence` | Include the `sequence` array (all elements in document order) |
| `--raw` | Print the ProseMirror AST rather than the flat shape |

Paths resolve against the current working directory, so run it from the site
package (the one containing `pages/`).

---

## uniweb build

Build the current project (foundation, site, or workspace).

```bash
uniweb build [options]
```

The CLI auto-detects the project type:

| Indicator | Type |
|-----------|------|
| `package.json` whose `main` is `_entry.generated.js` | Foundation |
| `site.yml` or `pages/` | Site |
| `pnpm-workspace.yaml` | Workspace (builds all) |

When run at workspace root, builds all foundations first, then extensions, then sites.

Builds of one project take turns. Two sites that share a foundation can be built side by side: the first brings the foundation up to date, and the second waits for it and goes on.

### Options

| Option | Description |
|--------|-------------|
| `--target <type>` | `foundation` or `site`. At a workspace's root, builds its foundations alone, or its sites alone. In a package, says which of the two it is |
| `--prerender` | Force static HTML generation (overrides site.yml) |
| `--no-prerender` | Skip static HTML generation (overrides site.yml) |
| `--foundation-dir <path>` | Path to foundation (for site prerendering) |
| `--host <name>` | The host the output is for, such as `vercel`, `netlify` or `github-pages`: it decides the host's own files, such as redirects |

### Foundation Build

When run in a foundation directory:

1. Discovers section types from the foundation's `sections/` folder
2. Generates entry point (`_entry.generated.js`)
3. Runs Vite build
4. Processes preview images (converts to WebP)
5. Generates `meta/schema.json` with full metadata

**Output:**

```
dist/
├── entry.js            # The foundation's code; larger parts load from files beside it
├── entry-ssr.js        # The same code as one file, for a host that renders pages
├── runtime-pin.json    # The runtime version it was built with
├── meta/
│   ├── schema.json     # Component metadata
│   └── previews/       # Preview images
│       └── [Component]/
│           └── [preset].webp
└── assets/
    └── style.css       # Compiled CSS
```

```bash
cd foundation
uniweb build
```

### Site Build

When run in a site directory:

1. Runs Vite build for the site
2. If `build.prerender: true` in `site.yml`, generates static HTML for all pages

```bash
cd site
uniweb build
```

A page that fails to render stops the build, the site's own 404 page included. It exits non-zero and names the error, the section type and the pages, so a deploy doesn't go on with pages missing.

### Pre-rendering (SSG)

Pre-rendering generates static HTML at build time for fast loads and SEO.

**Enable in site.yml:**
```yaml
build:
  prerender: true
```

**Or via CLI:**
```bash
uniweb build --prerender
```

**Output:**
```
dist/
├── index.html          # Homepage
├── about/
│   └── index.html      # /about
├── docs/
│   └── getting-started/
│       └── index.html  # /docs/getting-started
└── assets/
```

### Examples

```bash
# Build entire workspace (from root)
uniweb build

# Build foundation only
cd foundation && uniweb build

# Build site with prerendering
cd site && uniweb build --prerender

# Build for Vercel
uniweb build --host vercel
```

---

## uniweb snapshot

Compose a preview image of a site from the site itself. It opens the site in a headless browser, captures what a visitor sees, and arranges the captures on a background in the site's theme colors.

```bash
uniweb snapshot                     # build, capture, write site/public/preview.webp
uniweb snapshot --dev               # capture the dev server instead (no build)
uniweb snapshot --url https://example.com --out card.webp   # a site that is already running
```

By default the image becomes the site's card image. The command writes `site/public/preview.webp` and sets `preview: /preview.webp` in `site.yml` ([Site Configuration](site-configuration.md#identity)). It sets `preview` when `site.yml` has none, or holds a value that is not an image address, such as the one a pull once wrote there for a card image the app generated. A URL or image path you wrote stays, and the command says so. `--no-set-preview` leaves `site.yml` alone.

### Requirements

The command uses the `@uniweb/snapshot` package, which a new project doesn't include. Add it once:

```bash
pnpm add -D -w @uniweb/snapshot
```

It drives a browser that is already installed, Google Chrome or Microsoft Edge, and downloads nothing. To use another Chromium, set `UNIWEB_SNAPSHOT_BROWSER` to its executable, or install one with `npx playwright-core install chromium --only-shell`.

### Layouts

| Layout | For | Shows |
|--------|-----|-------|
| `split` | pages that scroll | The first view in a browser window, beside a long strip of the page |
| `device` | pages that don't scroll as a page, such as a docs shell or an app | The page in a desktop browser window, with a phone showing it in front |

With `--layout auto` (the default), a page at least 1.6 viewports tall gets `split` and anything shorter gets `device`. With `--tone auto`, a light page goes on a deep background and a dark page on a light one.

### The look

How the two frames sit together. Lengths are pixels on a 1600×1000 image, and scale with it.

| Option | Default | Description |
|--------|---------|-------------|
| `--gap <px>` | `48` for `split` | Space between the two frames |
| `--overlap <px>` | `31` for `device` | How far they overlap instead; use `--gap` or `--overlap`, not both |
| `--strip <width>` | `fit` | `split` only: `fit`, or `1:N` for a strip one wide by N tall. A narrower strip shows more of a long page, and a short page as a smaller card |
| `--side <side>` | `right` | Where the strip or the phone goes: `right`, `left` |
| `--frame <style>` | `browser` | `browser`, a window with a title bar, or `plain` |
| `--tone <name>` | `auto` | The background: `auto`, `light`, `deep` |

### Choosing a look

What looks best depends on the site, so compare before you choose:

```bash
uniweb snapshot --compare
```

This captures the site once and puts several looks on one sheet: the current look, then one change each (spacing, strip width, side, frame, tone, and the other layout). Each look is captioned with the flags that produce it. The sheet goes to `site/.uniweb/snapshot/compare.webp`, which a new project already ignores. `site.yml` isn't touched.

Take the look you like with its flags, and add `--save` to keep it:

```bash
uniweb snapshot --strip 1:2.5 --save
```

`--save` writes this run's flags into `site/snapshot.yml`. Later runs start from that file, and flags still override it. Keep the file with the site, and anyone who runs `uniweb snapshot` gets the same look.

```yaml
# site/snapshot.yml
route: /research
strip: '1:2.5'
side: left
```

It takes the same settings as the flags, without the dashes: `route`, `layout`, `tone`, `gap`, `overlap`, `strip`, `side`, `frame`, `size`, `scale`, `quality`, `hide` (a list), and `out` (relative to the site folder). Nothing else reads this file: building and publishing the site leave it alone.

### A link preview image

What a link to your site shows when someone shares it is a different image from its card: one screen, large enough to read in a feed. `--share` makes it, as the first view of the page filling a 1200×630 PNG, with no frame and no background.

```bash
uniweb snapshot --share                            # build, capture, write site/public/share-card.png
uniweb snapshot --share --route /pricing           # from another page
uniweb snapshot --share --css share-card.css --save  # arrange it, and keep that for next time
```

It writes `site/public/share-card.png` and sets `seo.image` in `site.yml` when it has none, so every page without an image of its own shows it ([SEO & Social Sharing](site-configuration.md#seo--social-sharing)). An image you named is never replaced, and `preview:` is left alone.

A first view is made for visitors, and a picture often wants less of it: no menu or buttons, and larger text. `--hide` hides elements by selector, and `--css` applies a stylesheet before capturing, which can arrange the view however suits the image. The capture is 1440 pixels wide, so sizes in the stylesheet are in that scale.

```css
/* share-card.css */
header nav, .hero-buttons { display: none; }
.hero h1 { font-size: 72px; }
```

`--save` keeps this run's flags in `site/snapshot.yml`, under `share:`, apart from the card's look:

```yaml
# site/snapshot.yml
share:
  hide: ['.cookie-banner']
  css: share-card.css
```

`--share` takes `--route`, `--size`, `--scale`, `--quality`, `--out`, `--hide`, `--css`, `--save` and where the site comes from (`--dev`, `--url`, `--no-build`), and none of the look. What is pinned to the lower half of the view, such as a chat button, is left out.

### Options

| Option | Description |
|--------|-------------|
| `<site>`, `--site <name>` | The site (default: the one you're in, or the only one) |
| `--dev` | Capture the site's dev server instead of a build |
| `--url <address>` | Capture a site that is already running |
| `--no-build` | Capture the existing `dist/` without rebuilding |
| `--route <path>` | The page to capture (default: the home page) |
| `--layout <name>` | `auto` (default), `split`, `device` |
| `--gap`, `--overlap`, `--strip`, `--side`, `--frame`, `--tone` | [The look](#the-look) |
| `--compare` | Put several looks on one sheet instead of writing the image |
| `--save` | Keep this run's flags in `site/snapshot.yml` |
| `--size <WxH>` | Image size (default `1600x1000`; `1200x630` suits social cards) |
| `--scale <n>` | `1` (default), or `2` for a double-density image |
| `--quality <n>` | Encoder quality, 1–100 (default 82) |
| `--out <file>` | Where to write the image, or with `--compare` the sheet: `.webp`, `.png`, `.jpg` or `.avif` |
| `--hide <selector>` | Hide matching elements before capturing, such as a cookie banner (repeatable) |
| `--no-set-preview` | Write the image without changing `site.yml` |
| `--share` | Make [a link preview image](#a-link-preview-image) instead of the card |
| `--css <file>` | With `--share`: a stylesheet to apply before capturing |
| `--no-set-image` | With `--share`: write the image without changing `site.yml` |

### Examples

```bash
# The card from a specific page
uniweb snapshot --route /pricing

# A narrower strip on the left, kept for next time
uniweb snapshot --strip 1:3 --side left --save

# A social image, leaving site.yml alone
uniweb snapshot --size 1200x630 --out site/public/og.png --no-set-preview

# Without the chat widget
uniweb snapshot --hide '#chat-launcher'
```

---

## uniweb docs

Generate documentation from your foundation's component schemas.

```bash
uniweb docs [subcommand] [options]
```

### Subcommands

| Subcommand | Description |
|------------|-------------|
| *(none)* | Generate `COMPONENTS.md` from foundation schema |
| `site` | Show `site.yml` configuration reference |
| `page` | Show `page.yml` configuration reference |
| `meta` | Show component `meta.js` reference |

### Options

| Option | Description |
|--------|-------------|
| `--output <file>` | Output filename (default: `COMPONENTS.md`) |
| `--from-source` | Read `meta.js` files directly instead of `schema.json` |
| `--target <path>` | Specify foundation directory |

### Generated Documentation

The `COMPONENTS.md` file includes for each component:

- Title and description
- Family (the standard section type it claims, when declared)
- Content expectations (what markdown elements it uses)
- Parameters with types, options, and defaults
- Available presets

### Examples

```bash
# Generate COMPONENTS.md in current foundation
cd foundation
uniweb docs

# Generate with custom filename
uniweb docs --output REFERENCE.md

# Generate from source (no build required)
uniweb docs --from-source

# Show site.yml reference
uniweb docs site

# Show page.yml reference
uniweb docs page

# Show meta.js reference
uniweb docs meta
```

---

## uniweb doctor

Diagnose project configuration issues.

```bash
uniweb doctor
```

The doctor command checks your workspace and reports errors (✗), warnings (⚠) and recommendations (→). What it checks is where you run it: inside a site, that site and what it is built from — its foundation and its extensions; inside a foundation, the site beside it when that site is built from it, and otherwise that foundation; at the workspace root, every site and foundation. Only an error makes it exit `1`; a recommendation is an improvement, never a failure. `uniweb doctor --fix` repairs what it can, in what it checked.

### What It Checks

**Workspace structure:**
- Discovers all foundations, extensions, and sites

**For each site:**
- `site.yml` exists, and names a foundation there is: one in your workspace, a released version (`@acme/marketing@1.2.0`) or a URL
- For a foundation in your workspace, its dependency in `package.json` (correct `file:` path)
- The installed foundation is the one in your workspace, and resolves the `@uniweb/*` versions it declares — a `file:` dependency satisfied by a copy rather than a link leaves the dev server serving code your builds never see
- That foundation is built (`dist/entry.js` exists)
- Where the site lives: an address for its canonical URLs, `sitemap.xml` and social image, from its host or `seo.origin`. A site you pushed to Uniweb, or cloned from it, has one: Uniweb hosting states it
- What a link to it shows: the social image (`seo.image`, the site's or a page's) is in the project, in a format link previews draw, and close to 1200×630; each page has a description, under about 160 characters
- The favicon `site.yml` names is in the project, and one in `public/` is named in `site.yml`
- The touch icon `site.yml` names is in the project: a PNG, square, at least 180×180, with no transparent pixels; an `apple-touch-icon.png` in `public/` is named in `site.yml`, and a site with none is recommended one
- The pages read as the build reads them: a `page.yml` that does not parse stops `uniweb build`, and doctor names it

**For each foundation:**
- `styles.css` names what Tailwind has to read: it warns about a `@source` that finds nothing, and about a folder that writes classes no `@source` names, since a site build and `uniweb dev` would miss every class only that folder uses. `@import "tailwindcss" source("./")`, which new projects have, reads the whole foundation and leaves no folder to name
- Each [library](../development/libraries.md) it bundles is read by its `styles.css` too: a library whose classes neither a `@source` nor an import of its stylesheet reads is a warning, with the line to add (`unread-library`). One installed from npm counts when it brings a stylesheet for this
- Its default section type, the one that renders a section naming no `type:`. That's the `defaultSection` in `main.js`; without one, a section type named `Section` if the foundation has one; otherwise none, where each section names its own and one that doesn't shows "Component not found". Only a `defaultSection` naming no section type is a warning. Where one of the foundation's types stands out as a default, doctor suggests it

**For each extension:**
- Declares `extension: true` in `main.js`
- Doesn't declare theme variables (`vars`) or layouts
- Extension is built
- Extension URLs in `site.yml` resolve to built extensions

**Cross-references:**
- Warns if a foundation with `extension: true` is wired as a primary foundation instead of listed under `extensions:` in `site.yml`
- A data type defined in two packages of the workspace, a library and a copy in a foundation say, with the files: keep one definition, and name the type in full elsewhere (`type-defined-twice`, a recommendation)

### Examples

```bash
# From workspace root
uniweb doctor

# From a site directory (finds workspace root automatically)
cd site && uniweb doctor
```

---

## uniweb validate

Check a project's file-based data against the data schemas your foundation declares for the sections that consume it.

```bash
uniweb validate [path]
```

Where `doctor` checks your project against framework conventions, `validate` checks your *data* against the contracts you declared in `meta.js` (`data: { … }`) — "does my content match what I said it should be?" A violation fails it (exit `1`); `--lax` reports without failing. It never blocks a build: the live render path stays tolerant (a record reaches its component as stored, with no field filled in), so this is a pre-ship / CI gate you run on purpose — and the one `uniweb push` and `uniweb publish` run before they send anything.

### What It Checks

For each section with a file-based data input, it resolves the schema bound to that input and checks every record — and it checks **every record file in `records/`** against the schema its folder names (`records/member/` → `@/member`), whether or not a section reads it, since a push sends them all. Each record is checked for:

- Missing **required** fields
- **Type** mismatches against the field's declared type
- Values outside an **enum**
- **Format** violations (`url`, `email`, and a `date` that is not a real `YYYY-MM-DD` day or a `datetime` that is not a time to the second with its offset from UTC, such as `2027-02-28T17:00:00-05:00`)
- Nested object and array fields, recursively
- What a push cannot carry: a field the record's schema does not declare, at any depth, and a markdown body with no field in the schema to hold it. The next pull would write the file without it, so a push refuses the record. For a type your foundation defines, declare the field or remove it. A standard type (`@std/…`) can't be given a field, so the finding names the fields it has: use one of them, remove the field, or give the records a type of your own. `uniweb build` and `uniweb dev` note such a record too, and leave what the schema has no place for out of what the site delivers. A hosted site never holds it, so a component receives the same record on any host.

A record of a `sections:` schema is checked as its file holds it, **written by section**: each section under its own key, a list section as a list of records, child sections included. Only a schema of one single section holds its fields at the top of the file. A field written at the top of any other, the retired flat form, is reported with the section it belongs under, and a build and a push stop on it.

It does not flag an absent optional field.

### Deferred

Data that isn't in your project is reported as **deferred**, never silently skipped: a remote (`url:`) source, fetched where the page renders. Validate it by pointing the source at live data. A data block whose component declares its schema inline is reported as deferred too.

Everything else with a schema is checked — a schema whose root is a list, like `@std/nav`, as the list: the records a query delivers, a data block's array, or the list a record file holds under its section's key. A reference field (`ref`) must name a record of its schema — by its file's name or `slug:` — and one that names none is reported; an `options` value is not checked against the list it names.

### Options

| Option | Description |
|--------|-------------|
| `--lax` | Report violations without failing (exit `0`) |
| `--json` | Machine-readable output for CI annotations |
| `--site <name>` | Check one site in a multi-site workspace |

Exit codes: `0` clean (or `--lax`), `1` violations, `2` setup error (e.g. not in a workspace).

### It also runs when you ship

`uniweb push` and `uniweb publish` run the same check first and **stop before sending anything** if a record doesn't conform. They register your foundation before sending content, so the backend checks the records against the very schemas checked here — a record that does not conform would be refused on arrival, or lose a value on the way.

`uniweb deploy` to a static host runs the check too, and **warns and carries on**. Nothing downstream enforces a schema there, and a schema can be newer than the content that was valid when it was authored — refusing to deploy over that would make your site hostage to a schema release.

The check is silent when everything conforms, and also when there's nothing to check against — a site whose `foundation:` is a registry ref or a URL has no schemas on disk. Pass `--no-validate` to any of those commands to skip it; on `push` and `publish` that leaves the records to the backend to accept or refuse.

### Examples

```bash
# Check every site in the workspace — fails (exit 1) on any violation; wire into CI
uniweb validate

# Report violations without failing
uniweb validate --lax

# Machine-readable output
uniweb validate --json

# One site in a multi-site workspace
uniweb validate --site blog
```

---

## uniweb compute run

Run one [compute function](../web-apps/compute-functions.md) on your machine, under the rules it runs by on the platform.

```bash
uniweb compute run <file>#<function> --input <file.json>
```

A test that imports a compute file runs it in Node, which allows what the platform takes away: Node's globals work, `fetch` works, and the built-in prototypes can be changed. Where the function runs, its console output is discarded, so a function that passes its tests can fail there with little to go on. This command fails it here instead, and shows its console output.

It enforces:

- the standard web globals, and not Node's: `process`, `Buffer` and `require` aren't there;
- no network: `fetch` throws;
- frozen built-in prototypes, so assigning a property one of them has (`error.name = 'X'`) throws;
- a JSON object as input, and a JSON object as the answer, each within its size;
- a call still running after 5 seconds is stopped, and one that takes longer than a call may take where it runs is warned of.

It runs nothing from a file the build would refuse, and it prints the build's warnings for the file. A pass means the function keeps the contract. It is not the platform's runner, and the time it reports is this machine's.

`<file>` is named as an integration names it, or by its path:

| You write | The file |
|---|---|
| `courses` or `@/courses` | `src/compute/courses.js` in a foundation, `compute/courses.js` in a library |
| `@acme/grading` | a library's file, found in the workspace |
| `src/compute/courses.js` | that path |

### Options

| Option | Description |
|--------|-------------|
| `--input <file.json>` | The function's input, required. `--input -` reads it from stdin |
| `--json` | Print one object, `{ ok, answer \| failure, warnings, wallMs, cpuMs }`, on stdout |

Exit codes: `0` with the answer on stdout, `1` with why it failed on stderr.

### Examples

```bash
# A foundation's own file
uniweb compute run courses#grade --input test/submission.json

# The input from another command
echo '{"key":[{"question":"q1","correct":"b"}],"answers":[{"question":"q1","chosen":"b"}]}' | uniweb compute run courses#grade --input -

# A library's file, for a script
uniweb compute run @acme/grading#score --input in.json --json
```

---

## uniweb engine

The engine on your machine: a solution's Application Engine, run in a container, one per project.
Its files live in `~/.uniweb/engines/<name>/`, outside the project, since they include its
keys. A project finds its engine by the address its `site.yml::$devBackend` names.

```bash
uniweb engine setup             # give this project its engine, and point the project at it
uniweb engine register          # register the project's data schemas on it, then send blueprint.yml
uniweb engine status            # whether it runs, its addresses, and the organizations it holds
uniweb engine start | stop      # start it and wait until it answers; stop it, keeping its data
uniweb engine reset --yes       # wipe it and start over: the next `uniweb dev` registers and sends the blueprint again
uniweb engine guide             # print the engine's own guide, for you or your AI agent
uniweb engine update            # move it to the release offered now, keeping its data when the release opens it
uniweb engine get [<dir>]       # download the engine's files for this machine, for `setup --engine <dir>`
uniweb engine licence           # show the engine's licence, and whether your account accepted it
uniweb engine licence --accept 1   # accept version 1 of it for your account
```

`setup` picks what runs the engine: Apple's `container` where it runs (macOS 26 and later),
otherwise Docker, or the one `--container` names. The engine keeps what it was set up on. Then it takes your
handle from the backend you are signed in to (Uniweb, by default). If your account hasn't accepted
the engine's licence, it shows it to you and asks. Then it gets the engine's files from that
backend, loads the engine's images, and starts the engine. The engine's owner is your handle, and at each
check-in it takes your account's organizations, so your foundation's types register under the same
names on the engine and on Uniweb, such as `@acme/…`. Then
`site.yml` names the engine's addresses. `uniweb create` runs it for a solution template. The CLI
never signs in to the engine, and `uniweb login` refuses it: you stay signed in to Uniweb, where
`uniweb publish` takes the site live.

`update` moves the project's engine to the release its backend offers now. It first checks that this CLI can drive the release (otherwise it says to update the CLI) and that the release opens the engine's data. If it does, the engine keeps its members, entries and settings. If it doesn't, updating wipes them, so `update` asks, or run unattended takes `--yes`, and nothing changes until then. It gets the engine a check-in when it has none, downloads the release, and restarts the engine on it, leaving it running or stopped as it was. `update <dir>` refreshes a folder of the engine's files, as `get` wrote it.

**The licence is yours to accept.** At a terminal, `setup` shows it and asks. Run by an AI agent,
the CLI accepts nothing for you: the agent shows you the licence (`uniweb engine licence`) and, with
your yes, runs `uniweb engine licence --accept <version>`. The version names the text you read, so a
licence that changed since is refused until you read the new one.

`register` does what `uniweb dev` does as it starts: it registers the project's data schemas on the
engine with the engine's own key, then sends `blueprint.yml` once. It is a registration, never a
publish, and `uniweb dev` makes it again whenever the schemas change.

| Option | Description |
|--------|-------------|
| `--engine <dir>` | `setup`: take the engine's files from `<dir>` instead of downloading them |
| `--container docker\|apple` | `setup`: run the engine with Docker, or with Apple's `container`, instead of the one picked |
| `--yes` | `reset`, or an `update` whose release can't open the engine's data: go ahead and wipe it |
| `--accept <version>` | `licence`: accept that version of the engine's licence for your account |
| `<name>` | `status`, `start`, `stop`, `reset`, `guide`, `update`: an engine by its name, instead of this project's |

**Reset before going live.** Your site goes live with a new engine that starts from
`blueprint.yml` and your types, not from your local engine's test data or settings. Starting
the local engine over and checking the site still works is how you know those files are right.

---

## uniweb update

Reconcile a workspace's state with the running CLI. Two convergence steps:

1. **Align workspace deps** — edit every `package.json` so `@uniweb/*` and `uniweb` versions match the CLI's bundled matrix, and so do those of the tools `@uniweb/build` runs on: Vite, its plugins and Tailwind CSS. Then run the workspace's package manager (auto-detected from the lockfile: `pnpm-lock.yaml` → pnpm, `yarn.lock` → yarn, `package-lock.json` → npm). Then move every `@uniweb/*` package the lockfile holds to the newest version its range allows, including the ones your project reaches only through another package, such as the content parser it gets through `@uniweb/core`. So an existing project ends with the versions a new one would get, and the run lists each package it moved. With yarn, it names the command to run instead. When the `package.json` files already match, but what `node_modules` holds isn't what the lockfile holds, it names each package that differs and runs the install. That's the state after a `git pull` brings a teammate's update: the files name the new versions, and your copy still runs the old ones. So `git pull`, then `npx uniweb@latest update --yes`, leaves a copy on what its teammate installed. And when they match but the lockfile holds an `@uniweb/*` package older than a patch released since, it names each one and moves them, asking first unless you pass `--yes`.
2. **Refresh `AGENTS.md`** from the CLI's bundled partial.

```bash
uniweb update [options]
```

### It does not update the CLI itself

This is the part worth reading twice, because the name suggests otherwise.

`uniweb update` reconciles a project against **the version matrix of the CLI that runs it**. It never upgrades that CLI. So if the CLI is out of date, the command is a no-op that reports everything aligned — correctly, because the project matches the matrix it was asked about.

That matters most when the CLI is project-local, which is the usual case: `pnpm uniweb update` runs the copy in your `node_modules`, pinned by your own `package.json`, and that copy has no way to know a newer release exists.

To move forward:

```bash
npx uniweb@latest update    # fetch the latest CLI, align the project, and bump the pin
```

npx runs the newest published CLI, which carries its own matrix — and because the project's `uniweb` dependency is one of the deps it aligns, the pin moves too. A globally installed CLI is upgraded through its package manager instead (`npm i -g uniweb@latest`, `pnpm add -g uniweb@latest`).

When a newer CLI exists, `update` says so at the end of the run and names the command for your situation.

### Why both steps together

`AGENTS.md` is regenerated from the CLI's current partials and stamped with the CLI version. Refreshing it while the workspace's declared `@uniweb/*` deps lag the CLI silently produces a doc that documents features the installed code doesn't have. The verb's drift gate refuses that combination unless you pass `--allow-mismatch`. A `--dry-run` moves no deps, so it says what the real run would do: refresh `AGENTS.md` once the deps it lists are installed.

**Project notes survive in one place.** Everything in `AGENTS.md` is rewritten except a block that starts with a `<!-- project-notes:start -->` line and ends with a `<!-- project-notes:end -->` line, each on a line of its own. `update` carries every such block over verbatim, to the end of the new file. If the markers don't pair up, it leaves `AGENTS.md` as it is and says why. Notes of any length are better kept in a file of your own, with a line in the block pointing to it.

### Options

| Option | Description |
|--------|-------------|
| `--deps-only` | Only align deps; skip `AGENTS.md`. |
| `--agents-only` | Only refresh `AGENTS.md`; skip deps. |
| `--no-deps` | Skip the deps-alignment step. |
| `--no-agents` | Skip the `AGENTS.md` step. |
| `--dry-run` | Print the survey and would-be writes; make no changes. |
| `--verbose` | List every surveyed dep. By default only those needing attention are listed, with the aligned ones collapsed to a count. |
| `--allow-mismatch` | Allow `AGENTS.md` to refresh even when declared deps lag. |
| `--yes` | Skip confirmation prompts. |
| `--non-interactive` | Auto-detected; never auto-installs from a script. |

### What you see

The verb prints a version survey first, regardless of flags:

```
uniweb CLI:             v1.2.3
AGENTS.md stamp:        v1.1.0

Workspace deps (declared):
  (root)/
    ✗ uniweb  ~1.1.0     → ~1.2.3      minor · BREAKING
  foundation/
    ✗ @uniweb/core   ~1.1.2     → ~1.1.4      patch
    ✗ @uniweb/kit    ~1.0.6     → ~1.2.0      minor · BREAKING
    ✗ @uniweb/build  ~1.3.1     → ~1.3.2      patch
  site/
    ✗ @uniweb/runtime  ~1.1.0     → ~1.1.3      patch
    ✗ @uniweb/build    ~1.3.1     → ~1.3.2      patch

⚠  2 packages cross a breaking boundary:
     uniweb  ~1.1.0 → ~1.2.3  (minor)
     @uniweb/kit  ~1.0.6 → ~1.2.0  (minor)
   A minor version is where Uniweb's breaking changes go (a major is rarer still),
   so these are releases you may need to act on: build and check before shipping.
```

**Vite moves with the framework.** `@uniweb/build` runs on your project's own Vite, so each package of yours that builds with it lists `vite`, `@tailwindcss/vite`, `tailwindcss` and `vite-plugin-svgr`, and `update` moves them to what the new build needs. When that crosses a major version of Vite, the survey says so. A project whose `vite.config.js` is the one the CLI wrote has nothing to do. If yours adds Vite plugins or build options, check them against [Vite's migration guide](https://vite.dev/guide/migration): a plugin has to support the new version. A foundation that uses an npm package shipped only as CommonJS may stop building with `Element type is invalid`, naming the section type that uses it, since such a package's default import is now the whole module: use a version or a package that ships ES modules. A tool your project lists at a newer version than the CLI's is left as it is.

`update` writes tilde ranges (`~1.0.1`) for Uniweb's packages. A patch release — a fix or a feature — falls within one: a new project gets it at once, and an existing one at its next `update`, which moves each `@uniweb/*` package to the newest patch its range allows (a lockfile otherwise keeps the version it holds). A new minor version is where Uniweb puts breaking changes, so it arrives only through `update`, which lists every package that crosses one.

Each row is one declared dep in one workspace `package.json` that needs attention: one the CLI ships a newer version of, labelled with how far it moves — `patch`, or `minor · BREAKING` and `major · BREAKING` for a version that may ask you to act — or one `ahead of CLI`, left untouched since `update` never downgrades. The packages that cross a breaking boundary are named again after the table, so the log of an `update --yes` still says what it crossed. Deps already aligned are collapsed to a count rather than listed, because on the command's most common outcome — a no-op — every row would otherwise read `~1.0.1 → ~1.0.1 aligned` and bury the lines that matter. `--verbose` lists them all. See [Framework Versions](./framework-versions.md) for what each part of a version means.

After the survey, each step prompts in TTY; `--yes` accepts the defaults; non-interactive prints the plan without mutating.

### Install failures

If the package manager's install step fails after `package.json` edits succeed, the edits are **kept**. The verb prints a `git checkout --` revert command and the install command to retry. There's no automatic rollback — install failures usually need human attention (peer-dep conflicts, lockfile contention) that hiding the diff would only obscure.

### Project-local installs

When the running CLI lives in `node_modules` (project-local), its version is pinned by your project's `package.json` — so it aligns the project to whatever matrix that pinned version carries, which may be an old one. Both steps still run; they just answer about the pinned release. `npx uniweb@latest update` is how you move off it.

### Examples

```bash
# Reconcile against the CLI you already have
uniweb update

# Reconcile against the LATEST release, and move the project's pin with it
npx uniweb@latest update

# Just align workspace deps and run install
uniweb update --deps-only

# CI: print plan without mutating, exit non-zero on drift
uniweb update --dry-run --non-interactive

# CI: align deps and refresh AGENTS.md without prompts
uniweb update --yes --non-interactive
```

---

## uniweb i18n

Manage internationalization and translations.

```bash
uniweb i18n <command> [options]
```

### Commands

| Command | Description |
|---------|-------------|
| `extract` | Extract translatable strings to manifest (alias: `sync`) |
| `generate [locale...]` | Start locale files from the manifest (alias: `init`) |
| `status [locale]` | What is left per locale: strings, and free-form translations |
| `audit` | Find stale and missing string translations (`--clean` removes the stale ones) |
| `status --freeform` | Each free-form translation: up to date, stale or orphaned |
| `init-freeform <locale> <path> <id>` | Start a free-form translation from its source: a section, or a record's body |
| `update-hash <locale> [<path> <id>]` | Mark a reviewed free-form translation current (`--all-stale` for every one) |
| `move <old-path> <new-path>` | Move free-form translations when pages move |
| `rename <path> <old-id> <new-id>` | Rename a free-form translation when its section is renamed |
| `prune --freeform` | Remove orphaned free-form translations |
| `words` | Sections that leave out their type's own words, which then show in the source language on every page (`--write` writes them in) |

### Options

| Option | Description |
|--------|-------------|
| `--target <path>` | Specify site directory |
| `--verbose` | Show detailed output |
| `--dry-run` | Show changes without writing (extract, prune) |
| `--json` | Machine-readable output (status) |
| `--missing` | List every untranslated string (status) |
| `--write` | Write a type's words into each section that holds none of them (words) |
| `--all` | Also list a section whose block leaves some of its type's words out (words) |
| `--records-only` | Your records' strings, in `locales/records/`, instead of the pages' (extract, generate, status, audit) |

### Workflow

**1. Extract strings:**
```bash
uniweb i18n extract
```

Parses all content and generates `locales/manifest.json` with translatable strings keyed by content hash.

**2. Provide translations:**

Create `locales/{locale}.json` with translations:

```json
{
  "a1b2c3d4": "Translated text here"
}
```

**3. Check coverage:**
```bash
uniweb i18n status
```

Shows which strings are translated per locale. A site with free-form translations also gets each locale's count of them, naming any that are stale (their source changed) or orphaned (their section is gone); `uniweb i18n status --freeform` lists each one.

**4. After content changes:**
```bash
uniweb i18n sync
```

Detects changes, updates the manifest and flags strings needing re-translation. A small edit keeps its old translation until someone reviews it, flagged `outdated` in the locale file.

### Examples

```bash
# Extract all translatable strings
uniweb i18n extract

# Check translation status
uniweb i18n status

# Status for specific locale
uniweb i18n status es

# Sync after content changes (dry run)
uniweb i18n sync --dry-run

# Sync and update manifest
uniweb i18n sync

# Sections whose type's own words would stay in the source language
uniweb i18n words
uniweb i18n words --write
```

**A section type's own words.** The words a section draws itself, such as a search box's placeholder or "No results", are a block its type declares, with the foundation's words as defaults. Only what a section holds is translated, so on a site in several languages a section that leaves the block out shows the defaults of the words it draws on every language's page, and the build says nothing. `uniweb i18n words` names those sections, and `extract` and `status` say how many there are. A type declares its words once for all its layouts, so a section whose layout draws none of them is named too, and needs no block. `--write` writes the type's words into each one as its block, where the section reads it as its own, so they are translated with the page. A section whose block leaves some words out chose them, so it is listed with `--all` and never edited.

---

## uniweb label

Place a picture's words over it, in a browser on this machine.

```bash
uniweb label                         # The sections with a picture's words to place
uniweb label pages/backend/1-hero.md # Open one
```

A picture's words drawn over it as text are translated with the page (kit's [`LabeledImage`](./kit-reference.md#labeledimage), from a block of the standard type `@std/overlay`). This opens the section's picture with each label as a box. Draw a box loosely around the words a label stands for and it fits itself to them; move it, size it, give it its words, its role, the side it keeps and its size. *From the picture* takes a label's colors from the picture shown, its words' and the ground around them, or every label's at once, where what they share becomes the overlay's; show the dark version and do it again for its colors. A button for each language shows the labels' words in it, from the site's translations, and *Covers* shows the boxes as a page in another language draws them. Save writes the block back into the section's file, and nothing else in the file changes; a file changed on disk while it is open is not overwritten without asking. With `uniweb dev` running, it links to the section on its page, in each language, where the foundation's fonts show how the words fit.

It finds the sections by their type: those whose type declares a key as `@std/overlay`.

| Option | Description |
|--------|-------------|
| `--key <name>` | The data key, when a section type declares more than one `@std/overlay` |
| `--port <n>` | Where to serve it on this machine (default: 4780, or any free port) |
| `--no-open` | Print the address without opening a browser |

It serves on this machine only, and stops with Ctrl-C.

---

## uniweb login

Log in to a Uniweb backend. **You are logged in to one backend at a time:** logging in to another logs you out of the first, once the new login succeeds — a cancelled or failed login leaves you where you were. One login is kept although it exits non-zero: it signs you in but chooses no workspace (see *Which workspace*), and says so. The session is stored in `~/.uniweb/registry-auth.json`; `uniweb logout` removes it.

```bash
uniweb login [options]
```

### Which backend

`--server <url>` names it. Without the flag, `login` logs in to **https://uniweb.app** (or `UNIWEB_SERVER`, when set) — to work with any other backend, name it.

⭐ **The backend you are logged in to is where the backend commands go** — `push`, `pull`, [`publish`](#uniweb-publish), `status`, `register`, `clone` — so logging in is how you switch between backends. Logging in to the backend you are already on does nothing, unless it no longer accepts the session you have: then it signs you in again. Add `--password`, `--browser`, `--token-paste` or `--token` to log in again anyway. No command talks to a backend you are not logged in to. A script can aim a single run elsewhere with `UNIWEB_SERVER`, without touching the login; set to anything but an `http://` or `https://` address, it stops the command rather than send the run somewhere else.

### Which workspace

A login works in **one workspace** — your personal one, an organization you belong to, or a sub-organization or project in one, named like `@studio:acme` — and every push, pull and publish works in it: a site it creates is created there, and a site kept in another workspace is refused. If you belong to no organization or project, it is your personal workspace. Otherwise `login` asks, or you name it with `--org @acme` or `--personal`. Already logged in, `uniweb login --org @other` (or `--personal`) switches the workspace on the backend you are logged in to, without logging in again — with no `--server` needed, whichever backend that is.

### Options

| Option | Description |
|--------|-------------|
| `--server <url>` | The backend to log in to |
| `--org @org` | Work in `@org` — an organization, sub-organization or project you belong to (`@studio:acme`); a unit with no handle is named by its uuid |
| `--personal` | Work in your personal workspace |
| `--browser` | Log in through the browser |
| `--password` | Log in with a username and password |
| `--token-paste` | Paste a token instead of opening a browser |
| `--token <bearer>` | Store this token, after the backend confirms it |

Without a method flag, `login` asks which one to use. Without a terminal it needs `UNIWEB_USERNAME` and `UNIWEB_PASSWORD`, or `--token`.

**Without a terminal** — an agent, a script — sign in with `uniweb login --server <url> --token $TOKEN --org @acme` (or `--personal`): the token is checked against that backend before it is stored, and a login that belongs to organizations must name its workspace — one that names none signs you in but exits 2, and `uniweb login --org @acme` (or `--personal`) finishes it without signing in again. To authenticate a single process without storing anything, set `UNIWEB_TOKEN` instead — with `UNIWEB_SERVER` for a backend other than the default, and `UNIWEB_WORKSPACE=@acme` (or `personal`) for its workspace. Such a process needs no login: `uniweb login` there stores nothing — it checks the token with the backend the process's commands go to, says which account and workspace they work as, and exits non-zero if the token is refused or the workspace is unsettled. The backend commands themselves take no `--server` or `--token`.

### Examples

```bash
# Log in to the default backend, https://uniweb.app
uniweb login

# Log in to another Uniweb backend — push, pull and publish now go there
# (never the engine on your machine, which the CLI doesn't sign in to)
uniweb login --server https://backend.example.com

# Work in an organization's workspace (switches without logging in again)
uniweb login --org @acme

# Switch back to the default backend (this logs you out of the local server)
uniweb login

# Log out — of the one backend you are logged in to
uniweb logout
```

### When It's Needed

Login is required for every command that talks to a backend, `publish`, `register`, `push` and `pull` among them. The CLI prompts you to log in automatically if you run one of these commands without credentials. (`uniweb deploy --host=<adapter>` authenticates with the third-party host, not with Uniweb.)

---

## uniweb register

Register a foundation — together with the data schemas it renders — to the Uniweb registry. Re-registering ships a **new version**; a registered version is immutable.

```bash
uniweb register [options]
```

Run from a foundation directory, a workspace root (you're prompted if there are several foundations), or a **schemas-only package** — a package holding a `schemas/*.yml` folder, such as a [library](../development/libraries.md#data-types-in-a-library)'s, or one that exports schemas — which registers just the data schemas (no foundation).

From a foundation, `register` first registers each data schema it names that a library defines, from the library, as `uniweb register` there would: the registry takes a foundation only once the types it names are registered. `uniweb push` and `uniweb publish` release a site's local foundation through `register`, so they do too. A library under a scope you aren't a member of isn't registered from here; when the registry holds its types, the foundation is released against them as registered.

### Options

| Option | Description |
|--------|-------------|
| `--scope @scope` | A foundation whose name has no scope yet: register it under `@scope` — your personal scope or an organization's (resolves `@/x` → `@scope/x`) — and write the scope into its name in `main.js`. Refused when the name already carries a different scope. A schemas-only package: publish under `@scope`; default `package.json::uniweb.scope`. |
| `--org @org` | Work in `@org` for this command: a name with no scope yet registers under it. A sub-organization or project names no scope: working in one, a name with no scope yet registers under its organization's — `@studio` for `@studio:acme` — when you are a member of that organization, and is otherwise asked for one, as when no workspace is chosen. |
| `--personal` | Work in your personal workspace for this command: a name with no scope yet registers under your personal scope. |
| `--schema-only` | Register the data schemas only; skip the foundation code delivery. |
| `--dry-run` | Print the `.uwx` (and the code-file plan); submit nothing. |
| `-o <file>` | Write the `.uwx` to a file; submit nothing. |
| `--json` | Porcelain: one compact JSON line on stdout (`{ok,scope,origin,entities:[{name,uuid,version,unchanged}]}`); human output to stderr. |

> Note: registering a version moves no published site; see [A new version reaches a site at a publish](#a-new-version-reaches-a-site-at-a-publish) below. **Access policy** (`--edit-access`) from the legacy `publish` isn't wired into `register` yet. The retired `--local` flag is gone; to register on a local backend, log in to it (`uniweb login --server <url>`).

### Identity (scope + name)

A registered foundation's name has two pieces — a **scope** (the org it's registered under) and its **name**: `@acme/marketing`. Sites name it that way, with a version.

#### Name

The name is **`name` in the foundation's `main.js`**, else `package.json`'s `name`:

```js
// src/main.js
export default {
  name: 'marketing',
}
```

`uniweb create` and `uniweb add` write one — the project's name, or the name you gave `add`. Lowercase letters, digits and hyphens, and — once it has one — the organization it registers under: `@acme/marketing` (see [Scope](#scope)).

**`src` and `foundation` are refused** — they name the folder the code lives in, and every project in an org would register the same one. A foundation with no other name (a project scaffolded before names moved to `main.js` has `package.json` name `src`) is asked for one the first time you register, with a suggestion made from its folder; the answer is written to `main.js`, so it is asked once. Non-interactively (`--non-interactive`, CI, `--json`) and in a preview (`--dry-run`, `-o`), `register` refuses before anything is built or sent, and prints the line to add. The same holds when `uniweb push` or `uniweb publish` releases a local foundation, since they release through `register`.

**The `@uniweb` scope is refused too** — it names the Uniweb framework's own packages and the system account of every Uniweb backend, so nothing registers under it, neither a foundation nor a data schema. `uniweb create` and `uniweb add` refuse a name typed under it (`uniweb create @uniweb/marketing`) before writing anything. `register` refuses a foundation already named under it — asking for another name at a terminal, and refusing otherwise, as above — and any scope it would register under that is `@uniweb`, whether it comes from `--scope`, `package.json::uniweb.scope` or the workspace you work in. So do `push` and `publish`, which release through `register`.

`package.json::uniweb.id` and `uniweb.scope`, which used to set the name and the scope, are no longer read for a foundation: `register` refuses them and prints the `main.js` line that replaces them.

#### Scope

A **scope** is a namespace, and **it is part of the name**: a foundation named `@acme/marketing` registers under `@acme`. So do the data schemas it defines — `@/article` registers as `@acme/article` — which is the name a site's records and queries use for them. A scope is either **your personal scope**, `@<your handle>`, which needs no organization and only you can publish into, or an **organization's**, which its members can publish into. Scopes belong to their owners on one backend: a name registers on another backend only where its scope has the same owner there — and on another backend your handle, and so your personal scope, may be someone else's.

A name with no scope has not been registered yet. The first `register` chooses one:

1. **`--scope @scope` flag** — explicit.
2. *(real submit only)* **the workspace you work in** — see [the workspace you work in](#the-workspace-you-work-in--and-who-owns-a-new-site): an organization's scope when you work in that organization, your personal scope when you work in your personal workspace. Said, not asked — so a team logged in to `@acme` registers `@acme/…`, which any of its members can release.
3. *(real submit only)* when no workspace is chosen — you belong to organizations and named none — a choice between your personal scope and your organizations at a terminal. Without one, `register` refuses: choose a workspace, or pass `--scope`.

…and writes it into the name in `main.js` (`name: '@acme/marketing'`), so it is chosen once and later runs need no flag. A `--scope` that names a different scope than the name's is refused; to move a foundation to another scope, change its name and register it there. A preview (`--dry-run`, `-o`) writes nothing: a name with no scope previews under `--scope`, or unscoped.

A foundation with no resolvable scope is rejected — bare `@/…` names can't be registered.

A **schemas-only package** has no `main.js` to carry a scope: it registers under `--scope @scope`, else `package.json::uniweb.scope`, else one derived from your login as above, which is then saved to `uniweb.scope`.

#### Renaming

A registered version is immutable, so there is **no registry-rename flag**. To rename:

- The **workspace package** (pnpm links, `file:` deps, `site.yml::foundation` refs) → `uniweb rename foundation <old> <new>`. It does not change what the foundation registers as, once `main.js` names it.
- The **registered name** → change `name` in `main.js` and register again; consuming sites repoint their `foundation:` ref, and the old versions stay reachable under the old name. Moving a foundation to another organization is the same act — its scope is part of its name.

### Foundation runtime policy

A foundation's build records the `@uniweb/runtime` version it actually linked against — read from `node_modules`, not chosen — into `dist/runtime-pin.json`, and `uniweb register` sends it with the foundation, so the version it built against travels with it. (What that version is for is covered below.)

**There is nothing to declare for this.** Whether two runtime versions are compatible is determined by the framework, not by a per-foundation setting: a foundation author has no way to evaluate whether anything their code can reach has changed between two runtime releases.

**The escape hatch.** For the one case only a foundation author can know — the foundation reaches into undocumented runtime internals, or has been audited against exactly one runtime build and must not move — declare:

```json
{
  "name": "@myorg/foundation",
  "version": "1.0.0",
  "uniweb": {
    "runtimePolicy": "exact"
  }
}
```

The field is emitted into `dist/runtime-pin.json` alongside the resolved runtime version. It is not sent at register, and the framework does not act on it; whether a host reads the file is that host's to say:

```json
// dist/runtime-pin.json (auto-generated)
{ "runtime": "0.11.4", "policy": "exact" }
```

`policy` appears only when set.

> **`auto-patch` and `auto-minor` are no longer recommended.** Earlier releases documented them here, which asked foundation authors to infer a compatibility rule from framework version numbers — not a judgement they are positioned to make, and not one the version numbers reliably carried. Both values are still accepted so existing foundations keep working; neither is worth setting on a new one.

#### The pin is a compatibility floor, not a selector

This is the part that is easy to read backwards, so it is worth stating plainly.

`runtime-pin.json` **records what your build binds to**. It does not choose the runtime a site runs, and structurally it cannot: a site loads a primary foundation **plus any extensions**, and each of those emits its own pin — while a site has exactly **one** runtime. **Pins are plural; the choice is singular.** The runtime a site runs is the host's to select.

The pin's use is **validation**: checking that a site's chosen runtime satisfies the floor of *every* foundation that site loads. That is `max()` over the primary foundation's floor and each extension's — so only something holding all of them can compute it, which is why it is not done at build time.

`uniweb register` reads the pin and carries it with the foundation, so a floor stated at build time reaches whatever resolves the site later. The framework states the floor and carries it; acting on it is the host's. On Uniweb hosting it sets the lowest runtime a publish gives the site ([Deploying](../development/deploying.md#how-a-published-site-gets-new-code)). Don't design around `runtimePolicy` having an effect.

#### What happens when fields aren't set

| Scenario | What happens |
|----------|--------------|
| `uniweb.runtimePolicy` not set in `package.json` | `dist/runtime-pin.json` is emitted with the runtime version and no `policy` field. This is the normal case. |
| `@uniweb/runtime` not resolvable at build time | The build skips emitting `runtime-pin.json` and succeeds. The runtime arrives transitively through `@uniweb/build`, so this only affects unusual workspace setups. |
| `runtime-pin.json` missing from a built foundation | `register` sends no floor for it. ⚠️ That means **unknown, not unconstrained** — a foundation whose floor nobody stated cannot be shown compatible with any runtime, so a validator should treat it as blocking rather than skip it. |

*(An earlier version of this page described a resolver that applied `runtimePolicy` at serve time, a publish step that rejected a foundation whose pinned runtime wasn't deployed, and a legacy fallback path for a missing pin. None of those existed. They were removed on 2026-08-06 after the pin's consumers were checked directly and found to be none.)*

### A new version reaches a site at a publish

Registering stores a version and moves no published site. A site names the version of its foundation that its content was composed with, and a publish, yours or an author's in Uniweb App, gives it the newest release of that version's major, or the version it names when there is none newer. So a release reaches every site on its major at its next publish, and another major reaches a site only when the site names it. The runtime is chosen at each publish, from the floors of the versions it gives the site. See [Deploying → How a published site gets new code](../development/deploying.md#how-a-published-site-gets-new-code).

Since every release of a major reaches the sites on it, a release must keep everything the release before it in its major has. The registry refuses one that removes something, such as a section type, a param or one of its options, a layout, a theme variable or a section type's data key, or changes its type, and `uniweb register` lists what it removes and the version that opens the next major, which takes it:

```
✗ @acme/marketing@1.5.0 was not registered: it removes or changes what 1.4.7, the newest 1.x release before it, has.
    • section type Timeline
  Every site on 1.x takes the newest 1.x release at its next publish, so a 1.x release keeps everything 1.x has.
  Keep them, or release this as a new major: set "version" to "2.0.0" in the foundation's package.json, then run the command again. Sites move to 2.0.0 only when they name it.
```

A version registered under an older major after a newer one opened, such as `1.4.8` after `2.0.0`, reaches the sites that name `1.x`. `0` is a major like any other: a `0.x` release keeps everything `0.x` has.

A foundation's version is three numbers, `major.minor.patch`, with no label: `register` stops on a version such as `2.0.0-beta.1` before it builds anything, and says what to write instead.

*(`runtimePolicy` governs the **runtime**, not the foundation, and it is recorded rather than consumed. Two different artifacts, two different versions.)*

### What Happens

1. Settles the name and its scope — the scope in `main.js`'s name, else `--scope`, else one derived from your login membership, written into the name — before anything is built, so the build carries the name the foundation registers as. Checks that the version in `package.json` is three numbers.
2. Builds-if-stale, then reads `dist/meta/schema.json` for the foundation version and the data schemas it declares.
3. Submits a names-only `.uwx`; the registry authorizes the org scope against your membership.
4. A version already registered is **immutable** — the schema submit no-ops (the CLI resumes any unfinished code delivery; completed files are idempotent).
5. Delivers the foundation's `dist/` code (skipped by `--schema-only`).

### Examples

```bash
# Register the foundation + its data schemas under an org you belong to
uniweb register --scope @myorg

# Once main.js names it '@myorg/marketing' — the first register writes that — no flag is needed
uniweb register

# Register just the data schemas (from a foundation or a schemas-only package)
uniweb register --schema-only

# Preview the .uwx (and the code-file plan); submit nothing
uniweb register --dry-run

# Register on another backend: log in there first
uniweb login --server https://backend.example.com
uniweb register
```

### After Registering

```
✓ Registered @myorg/marketing@1.0.0 + 2 data schema(s)
```

---

## uniweb push

Push a site's content to the Uniweb backend — the **local → backend** direction of the git-style site-content sync. It sends two lanes: the static half (pages, sections, layout, theme, foundation ref) and the dynamic half (records).

```bash
uniweb login
uniweb push
```

Run from a site, or a workspace with one site. The **first push creates the site** (the backend mints its id and `uniweb push` records it in [`sync.json`](#which-site-this-is--syncjson)); later pushes update it.

**A push never overwrites someone else's work blind.** What someone changed, added or removed since your last pull — typically an author editing in Uniweb App — stays as they left it, and the push names those files until a pull brings the change in. If you changed the same page or section too, the push is refused before anything is written, and it reports which. A push that sends records is also refused when one was added, removed, moved to another folder or given another identifier there, and it says which: a push states the site's whole list of records, so it would undo that. Merge the changes in with `uniweb pull` (or `uniweb refresh`), then push again; `--force` overwrites the backend's changes deliberately. A push is also refused when the copy has not taken the site from the backend — a fresh clone that has not pulled yet, or a branch that no longer holds what the last pull merged (after `git merge --abort`, say) — because it could not tell what it would be changing.

**Where a page or a section sits is the exception, for now.** A push puts each one where your files have it, so one that someone moved in the app goes back. [`uniweb sync`](#uniweb-sync) pulls first and keeps the move, so use it rather than `push` when other people arrange the site in the app.

**A page you rename or move is still that page.** When a page's directory has a new name, or sits under another page, the push works out which of the site's pages it is, by its [`id:`](page-configuration.md#why-use-ids) or by what it says, and tells you: `pages/contact is now pages/reach-us`. Whoever has it open in Uniweb App goes on working on it, and what they changed on it since your last pull stays. A section whose file you rename, or put on another page, is recognized the same way. Anything the push doesn't recognize goes up as new. The page's old address stops working, unless you [leave a redirect there](../development/redirects-and-subsites.md#when-to-use-redirects).

**In a git repository, a push sends what you have committed.** If the site's content has changes you have not committed, the push is refused before anything is sent, and it lists the files: commit them and push again, or run `uniweb push --commit -m "…"` to commit them first — the site's content only, so anything else you have staged stays staged. The commit a push is made from is where the next pull merges from, yours and a teammate's, which is how that pull tells your changes from the backend's. What the push then writes into your files — the ids the backend assigned, in `sync.json` and in new record files — it commits itself, as `uniweb`. Outside a repository, the files are sent as they are.

**Pages mounted from another repository go only when current.** A page folder that [`paths:` mounts](site-configuration.md#per-subfolder-mounting) from a repository of its own — a git submodule, or a clone beside the site — is sent as it is on disk, and a pull never writes into it. So the push stops when such a folder is not current: behind the latest of the branch it follows, a submodule checked out at a commit other than the one your repository records, or holding changes no commit has. In a terminal it offers to take the latest first, as [`uniweb refresh`](#uniweb-refresh) does; `--yes` takes it without asking. A submodule's checkout ahead of what your repository records is committed with `--commit`. `--mounts-as-is` sends the folders as they are. A remote that cannot be reached is said, and its folder goes as it is.

**What the backend removes from your content, the push names.** The backend stores rich text only as far as a page can show it, and removes the rest as it stores it — a link a page would never follow, a style name that is not one. The push prints each removal beside the file it came from, and says so when this version of Uniweb would have kept it. The file keeps what was removed, so a pull would write the file without it.

**The services you ask for** — [`services:` in `site.yml`](site-configuration.md#site-services) — go up with the content, and only what you changed since your last sync. If the site's services changed in the meantime, the push shows the difference and offers to update `site.yml` rather than send your older choice; if you both changed the same service, it asks which to keep.

When the site uses a local foundation whose code changed since its last release, push brings it along the way `publish` does — it releases the code before the content goes up, because Uniweb App can only open a site against a released foundation. `--no-release` sends the content against the version already released.

A registered version never changes, so changed code is released under a new one: when the foundation's `package.json` still names the registered version, push releases the change as the next version of its major (`1.4.2` → `1.4.3`) and writes that version into `package.json`. In a git repository the push commits it, unless the file holds edits of yours; otherwise commit it yourself. Unchanged code is not released again. The version picked is always the next patch, three numbers, as every foundation version is. Every release of a major reaches every site on that major at its next publish ([A new version reaches a site at a publish](#a-new-version-reaches-a-site-at-a-publish)), so for a change a site's owner should choose, such as a redesign, or one that removes something, set the next major version in `package.json` yourself before you push.

If the registry holds a version of your major *newer* than yours — released from another copy of the project — push stops before sending anything, since your copy may not have that release's code. Pull the change first, or pass `--bump` to release yours above it. A newer major doesn't stop it: a copy on `1.x` releases `1.x` versions while `2.x` moves on.

### The workspace you work in — and who owns a new site

Every push, pull and publish works in **one workspace**: your personal one, or an organization's. It is chosen when you log in (see [`uniweb login`](#uniweb-login)), and it decides two things:

- **A site a push or publish creates is created there** — owned by it, with its storage billed to it — and that is not editable from the CLI afterwards. The command says where before it creates anything.
- **A site kept in another workspace stops the command**, which names that workspace and how to switch — rather than acting in the wrong one.

To work in another workspace for a single command, name it:

```bash
uniweb push --org @acme     # work in @acme for this push
uniweb push --personal      # work in your personal workspace for this push
```

### Which site this is — `sync.json`

The first push to a backend records what that backend assigned — the site's id, its owner, the ids of its records and uploaded files — in `sync.json`, beside `site.yml`. It belongs in your history — it is how a teammate's clone reaches the same site instead of creating a second one — so in a git repository the push commits it, in a commit of its own. The CLI writes it; you never edit it.

A project can sync with more than one backend — say, a local development server and production. Each gets its own section of `sync.json`, so the two sites never mix. **`push`, `pull` and `publish` go to the backend you are logged in to** — see [`uniweb login`](#uniweb-login); a script can aim a single run with `UNIWEB_SERVER`. They never talk to a backend you are not logged in to: logged in nowhere, they ask you to log in first, to https://uniweb.app unless you name another. If the backend they go to has no site for this project while it has one elsewhere, `push` and `publish` say so before creating a new site there.

Record files keep their own `$uuid`. It is the record's id in your project, not any backend's, and `sync.json` maps it to each backend's id for the same record.

### Copying a project

In a workspace, [`uniweb add project <name> --from ./<project>`](#project-options) makes the copy for you: a new site and a new foundation, with nothing that names the original's site.

A copy made by hand with `cp -R` carries the original's `sync.json`, so its first push would update the **original's** site. To start a new site from such a copy, run [`uniweb forget --all`](#uniweb-forget) in the copy first.

Until you do, a push or publish from either of the two is refused when both are in the same workspace:

```
✗ Another project in this workspace holds the same site on https://uniweb.app:
    ../my-site
  One of them is a copy of the other, so a push from either one updates that site.
  In the copy, run:  uniweb forget --all
```

A copy placed outside the workspace cannot be told apart from a teammate's clone — both hold the same site, and for the clone that is correct — so there, running the command is up to you. `uniweb create --template` never copies a template's `sync.json` or `deploy.yml`: a project made from a template always starts as a new site.

A copy that holds its foundation's source holds the same foundation, under the same name, and two copies that release under one name share one line of versions. Before the first push, give the copy's foundation a name of its own (`name` in its `main.js`) to make it a new foundation, or copy only the site, to keep the original's. [Redesigning a Live Site](../development/redesigning-a-live-site.md#a-new-site) has the steps for each, and says when a git branch fits better than a copy.

### Options

| Option | Description |
|--------|-------------|
| `--dry-run` | Report what would be pushed, and the workspace the push works in; submit nothing |
| `-o <file>` | Write the `.uwx` package(s) instead of submitting |
| `--org @org` | Work in `@org` for this push, instead of your login's workspace — see [the workspace you work in](#the-workspace-you-work-in--and-who-owns-a-new-site) |
| `--personal` | Work in your personal workspace for this push |
| `--all` | Send every record (bypass the changed-only cache) |
| `--force` | Overwrite changes made on the backend since your last pull, instead of refusing |
| `--commit` | In a git repository, commit the site's content before pushing it — with `-m <message>`, or *Update the site's content* |
| `--mounts-as-is` | Send the page folders mounted from other repositories as they are, current or not |
| `--no-release` | Send the content against the foundation version already released; release nothing |
| `--bump` | When the registry holds a newer version of the foundation than yours, release yours above it instead of stopping |
| `--foundation <dir>` | Use this local foundation for the data-schema shape |
| `--no-validate` | Skip the content-conformance check, which stops a push whose records do not conform — see [`uniweb validate`](#uniweb-validate) |

`uniweb push` sends content but does **not** make it live — run `uniweb publish` afterward. (`uniweb publish` can also bring everything along itself — foundation, content, go-live — in one step.)

---

## uniweb pull

Bring the backend's copy of a site back down to local files — the **backend → local** direction, the read-side mirror of `uniweb push`. It projects the returned content to `site.yml`/`theme.yml`, `pages/**`, and the record files — the services the site has included, into `site.yml`'s `services:`.

```bash
uniweb login
uniweb pull
```

**In a git repository, a pull is a merge** — like `git pull`, with the backend as the remote. It commits the backend's content (*"The site's content on https://uniweb.app"*) and merges that commit into your branch, from the last state of the site your history shares with the backend:

- **Your work is kept**, committed or not: uncommitted changes are set aside for the merge and put back after it. Where they overlap what the merge brought, that is a conflict like any other: the markers are in your file, git keeps your changes in the stash as well, and pull exits non-zero — settle the markers and `git add` each file, then `git stash drop`. A push is refused while any file of the site is in conflict.
- **A teammate's work arriving through git is kept like your own**, and a file the backend never had — a section nobody has pushed yet — is never deleted.
- **What changed on the backend arrives**: edits, new pages, sections and records, renames — a record given another identifier in the app has its file renamed, with its translations — and what the backend removed — a page, a section, a record, a query, a value cleared in the site's settings — removed here too, unless you changed it, which is a conflict. The pull names each record it removes; to keep one, bring its file back from your history and push it, and it goes up as a new record.
- **A page's directory goes where the page goes.** When someone gives a page another name or address in the app, or moves it under another page, its directory moves with everything you keep in it: the pictures its text shows, a README, a section you have not pushed yet, files your repository ignores. `pages/2-about/` becomes `pages/2-our-story/`. The page's place in `pages:`, its translated addresses in `i18n:`, its entry in `agents.exclude` and its translations under `locales/` follow.
- **A page deleted in the app takes its directory with it**, as you last synced it, and a picture that another page still shows moves beside the text that shows it. What you added to the directory since then is yours, committed or not: the pull leaves it there, lists it and exits non-zero, because every directory under `pages/` is a page and your next push would bring this one back. Move those files or delete them, or push to bring the page back with what is there.
- **Edits to different parts of a file combine silently**; only a genuine overlap gets conflict markers. Pull then exits non-zero, so `uniweb pull && uniweb push` never pushes conflict markers. Settle the conflict as in any merge, then `git commit`.
- **What your files can't say stays as the app has it.** A record shown in a second folder there keeps, in `records/folder.yml`, the one place it had: the pull names it, and a push leaves the other as it is.
- **When the backend has nothing new, the pull says so** — and lists the files where yours hold changes it does not have yet, which `uniweb push` sends.
- **Words the backend never received stay in your files.** It holds each file as the `uniweb` version that pushed it read it, and a newer version may read more there, such as a heading an older one skipped. The pull keeps the file as it is and lists it with those to push.

The first pull of a project whose history shares nothing with the backend yet — a repository started from files that were never pulled into it — has no common state to merge from: a file both sides hold alike merges silently, and every difference is a conflict to settle, your version against the backend's. A fresh clone of a repository that has been pushed from but never pulled into is in the same position when the backend cannot say which commit the last push was made from; when it can, the pull merges from that commit. `uniweb pull --force` takes the backend's version of every file that differs instead, and lists them; what they held stays in your history, in the commit before. Either way, later pulls merge from there. A pull in a repository needs git 2.27 or later.

What your repository ignores travels in no commit, so no merge can bring it: media a pull fetches into a folder you keep out of git are placed where your files lack them, and never over a file you have.

**Pages mounted from outside the site's folder** ([`paths:` mounts](site-configuration.md#per-subfolder-mounting)) take the app's edits like the site's own pages, merged with them, where your site's repository holds the folder, and as a commit in the submodule where one holds it: the pull merges it there, records it in your repository, and says to push the submodule first. A mounted folder the pull cannot merge into — a clone beside the site that your repository does not record — keeps its text, and the app keeps the author's: the pull names each such page as held, and a push leaves it alone while its file is unchanged. See [Edits made in the app](site-configuration.md#edits-made-in-the-app).

**A page whose files cannot say the author's change** is held too, wherever it is. Such a change is a second section on a page in a [folder of pages](site-configuration.md#content-mode), or a setting an `.md` page has no place for, such as a description. The pull names each such page and what its files cannot say, and writes nothing for it. The site keeps the author's version, and a push leaves the page out while its file still says what it said at the pull. That holds in any copy of the project, a fresh clone included, since its own first pull records it. A push stops if you changed the file since the pull. Undo the change in the app and pull, or undo yours; `uniweb push --force` sends your file's version over the author's.

Outside a git repository there is nothing to merge against: pull rewrites your files to match the backend, **deleting** pages, sections and records that no longer exist there (guarded so an empty payload never wipes the tree), and asks before it overwrites anything of yours — refusing when it cannot ask. A page's directory goes where the page goes there too. A site in a folder that the repository around it ignores — a scratch directory, say — is outside git too: that repository can never hold its history.

A project that was never pushed has no id to pull by — pull is a no-op with a clear message.

### Options

| Option | Description |
|--------|-------------|
| `--force` | Take the backend's version, discarding your local changes to the site's content |
| `--no-delete` | Keep local files that have no backend item |
| `--no-records` | Pull pages only; skip the records lane |
| `--no-assets` | Don't download media files the project doesn't have yet; the content keeps their URLs. `assets.download: false` in `site.yml` makes this the project's default |
| `--dry-run` | Write nothing. In a git repository, name each file the pull would change, and in a YAML file such as `site.yml` the keys whose values it changes. A file you also changed since your last pull is marked: the pull merges the two, and stops on any part changed both ways for you to settle. When it can't tell, it says why and exits 1. Outside a repository, say what it would fetch |
| `--org @org` | Work in `@org` for this pull, instead of your login's workspace |

### Moving a project to another repository

A synced site meets the backend in its git history: each pull commits the site's content as the backend holds it, and the next pull merges from that commit. Copy the project into another repository and that history stays behind, and so does `.uniweb/`, which git never holds. The copy still knows which site it is, since `sync.json` comes along, but not where it last met the backend.

To move one:

1. In the old copy, run `uniweb sync`, so the backend holds what the files hold and nothing made in the app is waiting to be taken.
2. Copy the project into the new repository without its `.git/`, and commit it there.
3. Sign in to the site's workspace (`uniweb login --org @org`, or `--org` on the next command), then run `uniweb pull` in the site's folder. It merges the site's content once and records where the copy and the site meet; with step 1 done there is nothing to settle. Pulls and pushes work from there.

When the old copy could not sync first, `uniweb status` says the copy shares no history with the site's content, and lists the files that say something else than the site does. The first `uniweb pull` makes each of them a conflict, yours against the backend's, and which side is right is yours to say: an edit made in the app since the last push is the backend's, a change made in the copy and never pushed is yours. A file that says the same, written another way, is left as it is. Don't use `--force` in either direction: it keeps one side in every file, and the other side's edits are gone.

---

## uniweb refresh

Catch up with everything outside your working copy: your teammates' commits on the git remote, content authors' edits on the backend, and the latest of any repository the site mounts a page folder from. Running only `git pull` misses every edit made in Uniweb App; running only `uniweb pull` misses your teammates.

```bash
uniweb refresh
```

It runs `git pull` first — merging, never rebasing, since a rebase would rewrite the commits a pull of the backend made — then takes each mounted repository to the latest of the branch it follows, then runs `uniweb pull`, and ends by reporting what it checked, what it skipped, and whether you have unpushed changes.

A mounted repository follows, for a git submodule, the branch `.gitmodules` names for it (`git config -f .gitmodules submodule.<name>.branch <branch>`), else its remote's default branch; for a clone on a branch, that branch's upstream. A submodule is checked out at the commit your repository records first (a `git pull` moves the record and leaves the checkout), then moved to that branch's latest, and its new pin is committed on its own. A clone is fast-forwarded. Neither moves over uncommitted changes in it, backwards, or from a commit its branch does not contain — a pin somewhere else on purpose — and refresh says which it left. A submodule whose checkout holds work of its own — a pull's commits, or yours, which no remote branch has yet — is the exception to the last: where its branch has moved on too, the two are merged, as `git pull` merges your branch, and a merge that conflicts is left in the submodule for you to settle. A checkout another remote branch holds is a pin placed on purpose, and stays where it is. It **never pushes** — it cannot ship anything, so it is safe to run at the start of every working session. It stops if `git pull` fails or leaves conflicts — where it could not put your uncommitted changes back, too — and exits non-zero if the merge leaves conflicts.

### Options

| Option | Description |
|--------|-------------|
| `--no-git` | Skip every git remote, the mounted repositories' too; backend only |
| `--no-mounts` | Leave the mounted repositories where they are |
| `--no-backend` | Skip the backend; git only |

---

## uniweb sync

Catch up, then share: `uniweb refresh` followed by `uniweb push`, and nothing more — `uniweb refresh && uniweb push` behaves identically. If the refresh leaves conflicts, sync stops before pushing.

```bash
uniweb sync
```

It does **not** publish: your changes reach the backend's draft, and going live stays a separate step (`uniweb publish`). Not to be confused with `uniweb i18n sync`, which updates the translation manifest.

### Options

`sync` accepts the options of both halves. The common ones:

| Option | Description |
|--------|-------------|
| `--no-git` | Skip the git remote half of the refresh |
| `--no-mounts` | Leave the mounted repositories where they are; the push then stops on one that is not current |
| `--force` | Passed to the push only: overwrite changes made on the backend since your last pull |
| `--commit` | Passed to the push only: commit the site's content first, with `-m <message>` |
| `--mounts-as-is` | Passed to the push only: send the page folders mounted from other repositories as they are |

---

## uniweb clone

Materialize a backend site as a **brand-new local file project** — the "git clone" of the site-content model. Use it to bootstrap a project from a site that already lives on the backend (typically authored in Uniweb App).

```bash
uniweb login
uniweb clone <site-uuid> [name|.]
```

`clone` scaffolds a full site package whose foundation is loaded by URL (the site carries its own foundation ref), records the site's id in `sync.json`, installs dependencies, and then runs the project-local `uniweb pull` to fill in the content. Like `uniweb create`, it puts a new project under git — unless a repository already holds its folder — and the first commit holds the site as the backend has it, so your first `uniweb pull` merges from it. A repository with no commits yet, such as a new one cloned from GitHub, gets that first commit too, holding the project's files and nothing else. Sites are private — authenticate with `uniweb login` first.

Preview the clone with [`uniweb dev`](#uniweb-dev), which asks the backend which version of the site's foundation a publish would give it, and where that version is served.

### Options

| Option | Description |
|--------|-------------|
| `<name>` / `.` | New workspace named `<name>`, or `.` for in-place / the current workspace |
| `--path <dir>` | A parent folder: the site goes in `<dir>/<name>`, or in `<dir>` itself when no name is given (segregated layout) |
| `--project <dir>` | Co-locate as `<dir>/site`. Takes no name: with `<name>` as well, clone stops and names `<dir>/sites/<name>` |
| `--no-records` | Pull pages only; skip records |
| `--no-git` | Don't start a git repository for the new project |
| `--org @org` | Work in `@org` for this clone, instead of your login's workspace |

---

## uniweb publish

Publish a site to **Uniweb hosting**, the host we recommend for its full set of hosting features ([why](../development/deploying.md#uniweb-hosting--recommended)) — the smart path for going live. Run it from a site directory and it resolves which site, **brings the foundation along** (releasing the site's local foundation to the catalog under your `@org` when its code changed), syncs the content, and makes the site live. This is the command to reach for when you mean *"make my site live."*

```bash
uniweb login
uniweb publish
```

`publish` pushes your local content first — the same push as `uniweb push`, refused the same ways: if the site changed on the backend since your last pull; in a git repository, if its content is not committed (`--commit` commits it first); or if a page folder mounted from another repository is not current (`--mounts-as-is` publishes it as it is) — and then makes the backend's current version live, including edits made in Uniweb App. What goes live is always the backend's copy of the site, whether the publish comes from the CLI or from the app.

The **first** publish of a site also creates it on the backend, in the workspace you work in — see [the workspace you work in](#the-workspace-you-work-in--and-who-owns-a-new-site) under `uniweb push`.

**Records a push took out of the site's folder** — their files deleted, or moved to another schema — leave the live site without a publish, and stay on the backend until they are deleted. A page the host had already rendered can still show one for a few minutes. `push` and `publish` offer to delete them, with a count, including a push that has nothing else to send. `--yes` deletes them without asking. With no terminal and no `--yes`, they stay and the command says how to finish. Declined, they stay and aren't asked about again. A record another site's folder still places — a site that [mounts this site's records](site-configuration.md#mounting-records-from-another-site) — is kept and said so, and a later push deletes it once no folder places it.

**When the backend needs something first.** If the site can't go live until something is settled — a plan, a payment, a change to what the site's plan covers — `publish` shows the backend's message and opens the page in the app where you settle it; run `uniweb publish` again afterwards. Your content is already pushed, so nothing is lost. When the only thing owed is a change to a plan the site already has, such as one more language, the backend may let you confirm it at the terminal instead. `publish` then shows its sentence, which names the change, its price and the card, and asks:

```
  1) Confirm and publish
  2) Open it in the app
  3) Cancel (default)
```

For a change that charges, Enter cancels and only you can confirm it. `--yes` doesn't answer it, and with `--yes` or no one at the terminal (`--non-interactive`, CI, or no TTY) nothing is asked: `publish` prints the message and the link and exits non-zero. A change that only lowers what the site pays asks *Continue and publish?* instead, and Enter continues; `--yes` answers it without asking, with or without a terminal.

**When the site's own backend is still starting.** A site with its own [Application Engine](../web-apps/the-application-engine.md) goes live once that engine runs. Starting one takes about a minute, usually once in a site's life, and `publish` waits for it: it says so, keeps asking for up to three minutes, and the site goes live by itself. Ctrl-C stops the wait, and the site stays as it was. An engine can take up to 15 minutes when a server has to be opened for it, so past three `publish` stops and says so; run it again later. Setting `backend: false` under `services:` publishes the site without the engine: nobody can sign in there, and it is billed as before.

**When it can't go live yet.** `publish` shows any other refusal in the backend's own words: only an administrator of the site may settle what it pays for, say. Nothing goes live, and what you pushed stays on the backend as a draft. Once that is settled, run `uniweb publish` again. If the refused publish had already changed what the site pays for, it says so, since the next one won't ask for it again.

### Where it goes: the backend you are logged in to

`uniweb publish` goes live on **the backend you are logged in to** — the one you last chose with [`uniweb login`](#uniweb-login), as `push` and `pull` do. To go live somewhere else, log in there (`uniweb login --server <url>`); a script can aim a single run with `UNIWEB_SERVER`. Not logged in, it asks you to log in first — to https://uniweb.app unless you pass `--server`.

The publish is recorded in `deploy.yml` under the target for that backend. If no target names it, one is added, named after the backend (`localhost:8080`, say); your `default:` and other targets are left alone. `uniweb deploy --host=uniweb` is `uniweb publish`, so it goes to the same place. A Uniweb target's `backend:` in `deploy.yml` records where that target's publishes went; it does not route. Naming one whose backend is not the one you are logged in to (`uniweb deploy --target staging`) is refused — log in there first.

### Options

| Option | Description |
|--------|-------------|
| `--dry-run` | Resolve everything; release, sync and publish nothing. It names the backend and the workspace the publish works in, and warns when `sync.json` records the site as created in another — a site kept in another workspace stops the publish. |
| `--yes` | Skip confirmations (CI); never block on a prompt. Answers a change that only lowers what the site pays — never one that charges. |
| `--force` | Overwrite changes made on the backend since your last pull, instead of refusing — as `uniweb push --force`. |
| `--commit` | In a git repository, commit the site's content before publishing it — with `-m <message>` — as [`uniweb push --commit`](#uniweb-push). |
| `--mounts-as-is` | Publish the page folders mounted from other repositories as they are, current or not — see [`uniweb push`](#uniweb-push). |
| `--no-release` | Ship the content against the foundation version already released; release nothing. Refused if the foundation was never released. |
| `--bump` | When the registry holds a newer version of the foundation than yours, release yours above it instead of stopping — as [`uniweb push --bump`](#uniweb-push). |
| `--no-save` | Skip recording this publish in `deploy.yml`. |
| `--no-validate` | Skip the content-conformance check, which stops a publish whose records do not conform — see [`uniweb validate`](#uniweb-validate). |
| `--org @org` | Work in `@org` for this publish, instead of your login's workspace. |
| `--personal` | Work in your personal workspace for this publish. |

> **Unknown flags are rejected.** `uniweb publish`, `push`, `pull`, `refresh`, `sync`, `clone`, `register`, `status`, and `forget` exit with an error on a flag they do not recognize, rather than ignoring it. `--server` and `--token` are not flags of these commands: they go to the backend you are logged in to, with that login's session, and passing either is rejected with a pointer to `uniweb login`.

---

## uniweb status

What to know before working on a site, and what to run about it. It opens with what the site is — **synced** with a backend, so it can be edited in Uniweb App; **published** on Uniweb Cloud; **deployed** to another host — then says what changed in the app since your copy last synced, what git holds, where the site is live and with which services, whether a newer Uniweb is out, what `uniweb doctor` finds, and whether the dev server is running. It changes nothing, and ends with the commands to run, in the order to run them.

```bash
uniweb status             # every check
uniweb status --offline   # only what this machine knows: no backend, npm, git remote or dev server
uniweb status --json      # one JSON document: { schema: 1, checks, next }
```

Run it when you begin, when you come back to the project, before you push, publish or deploy, and after a command refuses. Run from a site, or a workspace with one site. At the root of a workspace with several sites it says what each one is — synced where, deployed where, built with which foundation, with pages from where, in how many languages — from their files alone, and how to get one site's checks. In a [library](../development/libraries.md) it names the foundations and extensions that bundle it and the sites each one serves, which is what a change there reaches (`scope: "library"` under `--json`).

| Group | Checks |
|---|---|
| `project` | the workspace's sites and foundations, from its globs; the foundation this site is built with — its source here, or from the catalog or a URL — and the other sites a change to it reaches; the libraries it bundles; its extensions; pages it takes from outside its folder, and whether that folder is its own git repository; the languages it is written in |
| `git` | files in conflict, a merge waiting for its commit, the site's content not committed — in a git repository a push sends what is committed, a page folder mounted from elsewhere in the same repository included — the project's other files not committed, such as an update or the foundation's source, which a push neither sends nor waits for; and commits on the git remote you do not have |
| `app` | your session and workspace; what changed on the backend since this copy last synced, by file — the files `uniweb pull` would change, translations and records included; what you hold that the backend lacks; who has the site open in the app; your foundation against its registered versions, and for one the site names from the catalog, the version a publish gives the site and the one live |
| `hosting` | where the site is live on the backend, and when it was published; the other hosts in `deploy.yml` — deployed by CI on every push, by hand and how far behind, or never from this copy, which is a host the site has not gone to yet or one it left; workflows in a project's own `.github/`, below the repository's top, which GitHub never runs; the services the live site has, beside what `site.yml` asks for |
| `uniweb` | whether a newer Uniweb release is out than the project runs |
| `health` | what `uniweb doctor` finds |
| `dev` | the dev server, and its address |

Each check ends in a state: `ok`, `attention`, `blocking` (a push or publish would be refused), `unknown` (it could not tell: no network, or not signed in), or `skipped`. A check it could not make is `unknown`, never `ok`. It signs nobody in: when you are not signed in, it says how.

**Next** lists the commands to run, in an order that works from the top: settle conflicts and finish a merge, take what others did (`uniweb refresh`, or `uniweb pull`), commit what else changed, push, then go live. A step marked *ask the person first* — a commit, sharing commits, going live, which may cost money — is the site owner's to decide. When a newer Uniweb is out, the step is `npx uniweb@latest update`, then build and look at the pages.

```
Acme — synced with https://uniweb.app · live on Uniweb Cloud at https://acme.example/ · also deployed to GitHub Pages

App — https://uniweb.app
  ✓ Signed in to https://uniweb.app as @ada, working in @acme (your login).
  ✗ 2 files changed on the backend since this copy last synced — in the app, or pushed from another copy. You changed 1 of those files here too.
      pages/home/1-hero.md
      pages/about/page.yml
  → Open in the app now: Ada Lovelace (@ada).
      pages/home/1-hero.md (/) · changed 3 min ago

Hosting
  → Live on Uniweb Cloud at https://acme.example/, published 2 days ago — the app holds changes that are not live yet.
  ✓ Also deployed to GitHub Pages.
      GitHub Pages — target `pages`: deployed by CI on every push to main or master (.github/workflows/deploy-github-pages.yml)
  ✓ Services on the live site: `search`, `submit`.

Next
  1. npx uniweb pull
     take the 2 files changed on the backend
  2. npx uniweb push --commit -m "<what you changed>"
     commit your changes and send them to the app
  3. npx uniweb publish
     ask the person first — make those changes live — the person decides
```

"Open in the app" names each tab a person has open by its file in your copy; a page or section added in the app since your last pull has no file yet, so it shows as, for example, `a section not in this copy (/blog)`. "Changed" is when that page or section last changed, by anyone, not necessarily that person. This is presence, not a lock: nothing stops a push because someone has the site open.

| Option | Description |
|--------|-------------|
| `--offline` | Ask nothing beyond this machine: no backend, npm, git remote or dev server. |
| `--json` | One JSON document, below. |
| `--org @org` | Ask the backend in `@org`'s workspace for this status, instead of your login's. |
| `--personal` | Ask in your personal workspace for this status. |

### `--json`

One document, versioned by `schema`:

```json
{
  "schema": 1,
  "uniweb": "1.21.1",
  "summary": "Acme — synced with https://uniweb.app · live on Uniweb Cloud at https://acme.example/",
  "site": "site",
  "backend": "https://uniweb.app",
  "workspace": "@acme",
  "synced": ["https://uniweb.app"],
  "offline": false,
  "checks": [
    {
      "id": "app.changes",
      "state": "attention",
      "summary": "1 file changed on the backend since this copy last synced — in the app, or pushed from another copy.",
      "blocks": [],
      "files": ["pages/home/1-hero.md"]
    }
  ],
  "next": [
    { "command": "npx uniweb pull", "why": "take the 1 file changed on the backend", "ask": false }
  ]
}
```

Check ids are stable, and include `project.workspace`, `project.foundation`, `project.mounts`, `project.languages`, `git.conflicts`, `git.uncommitted`, `git.other`, `git.remote`, `git.mounts`, `app.session`, `app.site`, `app.changes`, `app.unpushed`, `app.live`, `app.editors`, `app.foundation`, `app.services`, `hosting.deploys`, `hosting.workflows`, `uniweb.version`, `health.doctor` and `dev.server`. The document's `summary` is the line the status opens with, and `synced` lists every backend this copy holds a site on. Its `scope` is `site`; at a workspace of several sites it is `workspace`, with a `sites` list of what each one is. A check may carry `files`, `lines` and a `detail` of its own. A `next` step's `command` is `null` when the step is not one command — settling conflicts, say — and its `why` says what to do.

`app.site`'s `detail.site_state` is `live`, `gone` or `unknown`. `gone` is said only on the backend's own word that it holds no such site — never for a failure to reach it — so a script can forget a binding on `gone` (`uniweb forget --server <url>`) without risking a second copy of a site that still exists.

The exit code is 0 whenever a status is produced, and 2 for a usage error: read the document, not the exit code, for what needs doing.

---

## uniweb forget

Remove what this project recorded about where it synced — **local files only**. Every site stays where it is on its backend.

```bash
uniweb forget --server <url>    # one backend
uniweb forget --all              # everything — for a copy that should become a new project
```

**`--server <url>`** removes that backend's section of `sync.json` and of the local cache, and the records of past publishes to it in `deploy.yml`. Its targets in `deploy.yml` stay — a target is where you chose to ship — so the next push or publish there creates a new site. Other backends are untouched. Use it when you are done with a backend: a scratch server you pushed a template to, or one you will start over on.

**`--all`** deletes `sync.json`, `deploy.yml` and the local cache: everything that names the sites and destinations of the project this one was copied from. `deploy.yml` goes whole, targets included, because a copy's targets are the original's destinations. To duplicate a project:

```bash
cp -R my-site my-site-2
cd my-site-2
uniweb forget --all
```

The next push from the copy creates a new site. Neither form touches `site.yml` or your record files — a record's `$uuid` is its own id, not a backend's. Nor does either rename a foundation the copy holds the source of: see [Copying a project](#copying-a-project).

`--server` is required even when the project has synced with only one backend: forgetting a backend you still use means its next push creates a second site there, so you name it. Both forms are safe to repeat; nothing recorded means nothing to do.

⚠️ `sync.json` and `deploy.yml` are committed files. If you run `--all` in the original by mistake, restore them from git.

---

## uniweb site

The sites in a workspace on the backend you are logged in to: list them, take one offline, delete one, or set a secret one of its services uses.

```bash
uniweb site list [--json]                        # each site's name, uuid, and whether it is published
uniweb site unpublish [<site-uuid>]              # take a site offline — its content stays
uniweb site delete [<site-uuid>]                 # delete a site — final
uniweb site secret <service> <name> [<site-uuid>]          # set a secret; it asks for the value
uniweb site secret <service> <name> --clear [<site-uuid>]  # clear it
uniweb site admin [<site-uuid>]                  # open the administration of the site's backend, signed in as its owner
uniweb site visit [<site-uuid>]                  # open the site, signed in as its owner
```

The workspace is the one you chose at login, or `--org @handle` / `--personal` for this command. Without a uuid, every command but `list` acts on the site this project is synced to on that backend. `uniweb site list` shows each site's uuid — the one [`uniweb clone`](#uniweb-clone) takes, too.

**`secret` sets a value a service of the site needs and no file may hold,** such as an ad platform's token (`uniweb site secret x token`, [Ad platforms](./site-configuration.md#ad-platforms-x-and-meta)). A key the page's own code uses in the browser, such as a map provider's, is not a secret: it goes in the site's [`placeholders`](./site-configuration.md#placeholders).

- **It asks for the value** at a prompt that doesn't show what you type, and answers with only its last characters.
- **No argument or file ever carries the value.** With no terminal to ask in, the command refuses. A value typed as an argument is refused without being shown, since it is already in your shell's history.
- **Only an admin of the site can set one.**
- **The live site has it from its next publish.** That goes for `--clear` too, which asks first and takes `--yes`.

**`admin` and `visit` sign the site's owner in from the terminal,** without opening the app first. `admin` opens the administration of the site's backend: its payment account, teams, roles and an integration's keys. `visit` opens the site itself, signed in.

- **Only the site's owner can use them,** and the site's backend must be running, so publish the site first.
- **The address they open signs you in once, for a short time, so it is never printed.** Where no browser can open, the command says so and stops. Run it where one can.

**`delete` is final**: there is no trash and no restore. Only the site's owner, or an admin of its workspace, can delete it.

- **A published site is not deleted** — unpublish it first.
- **Anything else still active is named** when the delete is refused — a hosting plan, a custom domain, form messages visitors sent — and is resolved in the app.
- **Records the site pushed stay** in the workspace.
- **Deleting the site this project is synced to also removes the project's record of it**, as `uniweb forget --server` does, so the project's next push creates a new site.

Both `unpublish` and `delete` ask before they act. In a script, pass `--yes`; without a terminal and without `--yes`, they refuse and exit with code `2`, so nothing is reported done that was not.

With `--json`, `list` prints one JSON object on stdout:

```json
{ "backend": "https://…", "workspace": "@acme", "sites": [
  { "uuid": "…", "name": "Blog", "status": "published", "published": true, "url": "https://…", "updated_at": "…" }
] }
```

`status` is `null` for a site that was never published. `url` is where the site's visitors go: its own domain while one is active, otherwise the address it was published to.

---

## uniweb deploy

Ship a site to a host. Run it with no destination configured and it asks:

```
? Where should this site go?
❯   Uniweb Cloud · recommended · paid, live data + visual editing
    GitHub Pages · free, CI on push
    Cloudflare Pages · free, CI on push
    Netlify · free, CI on push
    Vercel · free tier, CI on push
    S3 + CloudFront · your AWS account
    Somewhere else · export a folder
```

**Uniweb Cloud**, the host we recommend, runs [`uniweb publish`](#uniweb-publish). Pick a static host and it asks *how* — set up a workflow so every push deploys, or upload from this machine now. **Somewhere else** runs [`uniweb export`](./deployment.md). Your answer is recorded in `deploy.yml`, so later runs go straight there.

```bash
uniweb deploy [options]
```

Run from a site directory or workspace root. If the workspace has multiple sites, you're prompted to choose one.

### Options

| Option | Description |
|--------|-------------|
| `--host <adapter>` | The host to ship to: `github-pages`, `cloudflare-pages`, `netlify`, `vercel`, `s3-cloudfront`. `--host=uniweb` delegates to [`uniweb publish`](#uniweb-publish). Overrides the target in `deploy.yml`. |
| `--host` (no value) | Open the wizard, even when `deploy.yml` records a target. |
| `--target <name>` | Pick a named target from `deploy.yml` (default: its `default:` field). |
| `--dry-run` | Show what would be deployed without deploying. |
| `--no-save` | Skip recording this deploy under `deploys:` in `deploy.yml`. |
| `--no-validate` | Skip the content-conformance check. For a static host it only warns; `--host=uniweb` is `uniweb publish`, which stops on it — see [`uniweb validate`](#uniweb-validate). |

### How the destination is resolved

First match wins, and nothing is assumed when they all miss:

1. `--host <name>` — explicit.
2. `--host` with no value — an explicit "ask me"; opens the wizard even if `deploy.yml` has a target.
3. `--target <name>` — a named target from `deploy.yml`.
4. `deploy.yml`'s `default:` target.
5. Nothing configured — the wizard asks. Non-interactively, `deploy` exits with the list of real options rather than picking one for you.

### What Happens

1. Resolves the destination (above) and validates the adapter and its required config.
2. Builds a self-contained `dist/` with the adapter's `postBuild` hook (e.g. `_redirects`, `.nojekyll`, `cloudfront-function.js`). The foundation is bundled into the site's `dist/` — there is no separate foundation step.
3. Hands `dist/` to the adapter's `deploy` hook, which drives that host's own CLI — `wrangler`, `netlify`, `vercel`, `aws`, or `git` for GitHub Pages. A missing tool or credential surfaces as a message naming exactly what to install or export.

### Examples

```bash
# Ask where this site should go
uniweb deploy

# Push straight to a host
uniweb deploy --host=cloudflare-pages
uniweb deploy --host=s3-cloudfront

# Preview what would be deployed
uniweb deploy --host=cloudflare-pages --dry-run

# Set it up to deploy on every push instead
uniweb add ci --host=cloudflare-pages
```

### Configuring the destination in `deploy.yml`

Destination config lives in **`deploy.yml`, a sibling of `site.yml`** — not in `site.yml` itself. Safe to commit.

```yaml
# site/deploy.yml
default: production
targets:
  production:
    host: s3-cloudfront
    bucket: my-bucket
    distributionId: E1ABC...
    region: us-east-1
    profile: my-aws-profile    # optional; sets AWS_PROFILE for the subprocess
  preview:
    host: cloudflare-pages
    projectName: my-site-preview
```

Each adapter reads its own keys: `bucket` / `distributionId` / `region` for `s3-cloudfront`, `projectName` for `cloudflare-pages`, `siteId` for `netlify`, `branch` for `github-pages`.

**Credentials are never read from `deploy.yml`** — it's a committed file. Host tokens come from the environment (`CLOUDFLARE_API_TOKEN`, `NETLIFY_AUTH_TOKEN`, `VERCEL_TOKEN`, the AWS credential chain) or from that host's own login session.

`deploy` also maintains a `deploys:` block recording when each target was last shipped to, and its URL where the host reports one. Turn that off per-run with `--no-save`, or permanently with `saveDeploys: false`.

### Static Hosting Alternative

For hosts not covered by a built-in adapter, use `uniweb export` to produce `dist/` and upload manually — see [Deployment](./deployment.md) for per-host recipes.

---

## Project Structure

The CLI produces these workspace layouts:

### Default (create)

```
my-project/
├── src/                 # React components — the foundation package
│   ├── main.js          # Foundation declarations (name, vars, defaultLayout, …)
│   ├── styles.css
│   ├── sections/
│   ├── components/
│   ├── package.json     # name: "src"
│   └── vite.config.js
├── site/                # Content and configuration
│   ├── pages/
│   ├── layout/
│   ├── site.yml
│   ├── theme.yml
│   └── package.json
├── package.json
└── pnpm-workspace.yaml
```

### After Growing with `add`

```
my-project/
├── src/                    # Original foundation (name: "src")
├── site/                   # Original site
├── foundations/
│   └── blog/               # Added: uniweb add foundation foundations/blog
├── sites/
│   └── docs/               # Added: uniweb add site sites/docs
├── extensions/
│   └── effects/            # Added: uniweb add extension extensions/effects
├── package.json
└── pnpm-workspace.yaml
```

### Co-located Layout (add project)

```
my-workspace/
├── marketing/
│   ├── src/                # name: "marketing-src"
│   └── site/               # name: "marketing-site"
├── docs/
│   ├── src/                # name: "docs-src"
│   └── site/               # name: "docs-site"
├── package.json
└── pnpm-workspace.yaml
```

Created with `uniweb add project marketing` and `uniweb add project docs`, or equivalently with `--project` flags on individual `add foundation`/`add site` commands.

---

## Environment Detection

The CLI auto-detects context:

| Directory Contains | Detected As |
|-------------------|-------------|
| `package.json` whose `main` is `_entry.generated.js` | Foundation |
| `site.yml` or `pages/` | Site |
| `pnpm-workspace.yaml` | Workspace (builds all) |

Workspace builds discover foundations, extensions, and sites from the patterns in `pnpm-workspace.yaml`, read the way pnpm reads them: `*`, `?` and `[...]` within a folder name, `**` for any depth, `{a,b}`, and `!` to exclude — `*/src` and `*/sites/*` included. A folder a wildcard finds counts when it holds a `package.json`. Every command that looks for packages (`build`, `dev`, `update`, `doctor`, …) reads them the same way, and the build checks each package for foundation or site markers.

---

## Exit Codes

| Code | Meaning |
|------|---------|
| `0` | Success |
| `1` | Error (invalid arguments, build failure, etc.) |

---

## See Also

- [Site Configuration](./site-configuration.md) — `site.yml` reference
- [Page Configuration](./page-configuration.md) — `page.yml` reference
- [Component Metadata](./component-metadata.md) — `meta.js` reference
- [Internationalization](../development/internationalization.md) — Translation workflow
- [Registering a Foundation](../development/publishing-and-clients.md) — Making a foundation a catalog product
- [Deployment](./deployment.md) — Static hosting and platform deployment
