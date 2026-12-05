---
description: "Work on a redesign of a live site out of visitors' sight: on a git branch of its project, or as a new site started from it, with the same foundation or a new one. What each keeps, the steps for each, and how your domain moves to the new site."
---

# Redesigning a Live Site

A redesign changes both halves of a site. Its foundation, the code, gets new section types, a new layout or a new look, and its content, the site itself, is recomposed with them. You want to work on it where visitors can't see it, and you may decide against it.

On Uniweb hosting a site is [synced](./deploying.md#synced--you-in-files-authors-in-the-app): its content is on the backend as well as in your files, whether or not anyone edits it in Uniweb App. What you push is what the app shows, and a publish, yours or an author's in the app, takes it live. The foundation is in the catalog as released versions, each of which never changes, and the site names the version it renders with. So a redesign stays out of sight as long as nothing of it reaches the backend, or as long as it has a site of its own.

That gives two ways to work: a git branch of the project, which becomes the same site's next content and its foundation's next version, or a new site, started from a copy of this one's content, which takes the old one's place when your domain moves to it. A site on a static host is simpler, and has [a section of its own](#on-a-static-host).

---

## A branch or a new site

| | A branch | A new site |
|---|---|---|
| **The site** | the same one, with the branch's content once you merge and publish | a new one, its content copied from this one |
| **The foundation** | its next version | the same foundation, or a new one started from its code |
| **What carries on** | everything the site has: its address and domain, its records, its secrets and its services, an Application Engine's members and their data included | none of it: the new site has its own |
| **Edits made in Uniweb App meanwhile** | merge in through git | stay with the old site |
| **Where you see the work** | `uniweb dev`, on your machine | at the new site's own address, and in Uniweb App |
| **Going live** | merge, then `uniweb publish` | move your domain to the new site, in Uniweb App |
| **Going back** | revert the merge, then publish again | move the domain back |

A branch keeps everything the site has gathered, and is how a site gets its next design. A new site is for when you want the redesign at an address of its own first: to try it on phones, show it, or have it edited in Uniweb App before it takes the old one's place. It is also how you start a different site from one you have.

---

## A branch

Work on a branch as in any project:

```bash
git switch -c redesign
uniweb dev
```

`uniweb dev` shows the branch's foundation and content, with the records in your files. `uniweb dev --published` shows them against the published site's records and services instead. Those are the live site's, so what you do there acts on its real data ([Testing a Web App Locally](../web-apps/testing-locally.md#the-site-as-published)).

**Send nothing from the branch to the backend until it's merged:** no `push`, `publish`, `sync` or `register`. The backend holds one version of the site's content, the one Uniweb App edits, and the foundation's released versions:

- A push makes the branch's content the site's: Uniweb App shows it, and the next publish, yours or an author's, takes it live. Records the branch added, changed or removed are live at once on a site that serves them, since a published site reads its records as the backend holds them.
- A push also releases the branch's foundation code as the foundation's next version, the one the app shows the site with and the next publish takes live.
- A version the branch registers with `uniweb register` becomes the foundation's newest. A push from your main branch then stops on it, and a publish of the site, an author's in Uniweb App included, may take it if it's a newer patch of the version the site names.

Nothing in the CLI knows the branch isn't meant to go live, so tell any agent that works on it.

**Edits made in Uniweb App meanwhile** come in as usual: run `uniweb pull` on your main branch, then merge it into the redesign.

**When it's ready,** merge the branch, check with `uniweb status`, and run `uniweb publish`. It releases the foundation's next version and takes the content live with it.

**If other sites use this foundation,** each moves to the redesigned code at a publish: when it names the new version, or, for a patch, as Uniweb hosting decides ([How a published site gets new code](./deploying.md#how-a-published-site-gets-new-code)). A publish releases changed code as the next patch, so for a redesign that isn't backwards compatible, set a higher minor or major version in the foundation's `package.json` first ([`uniweb push`](../reference/cli-commands.md#uniweb-push)). Or give the redesigned site a foundation of its own, as [a new site](#a-new-site) can have.

**To go back,** revert the merge and publish again. A released foundation version never changes, so the earlier code goes out as a newer version.

---

## A new site

A new site starts from a copy of this one's content. The copied directory still names the original site in its `sync.json`, so the first thing it needs is to forget it. Its foundation depends on what you're trying:

- **The same foundation,** when the new site uses the vocabulary as it is. A foundation can serve several sites, and each moves to a new version of it at a publish ([How a published site gets new code](./deploying.md#how-a-published-site-gets-new-code)). Copy only the site's directory: see [Keeping the same foundation](#keeping-the-same-foundation).
- **A new foundation,** when the redesign changes the code. Copy the foundation's source too, and give it a name of its own. It is then a foundation of its own, with its own versions, and nothing it releases reaches the original site, which keeps the foundation it has.

Don't keep a second copy of a foundation's source under the same name. Both copies would release into one line of versions, and a push from whichever is behind would stop on the other's newer version.

The steps below make a new site with a new foundation. They copy a project `marketing` to `marketing-v2` inside its workspace, in the layout `uniweb add project` makes.

**1. Bring the original up to date.** Run `uniweb pull` in its site, so the copy starts from what the site holds, edits made in Uniweb App included.

**2. Copy the project, and forget the original's site.**

```bash
cp -R marketing marketing-v2
cd marketing-v2/site
uniweb forget --all
```

`-R` copies the links in `node_modules` as links. On macOS, `-r` follows them instead, and copies every package they reach.

`forget --all` deletes `sync.json`, `deploy.yml` and the local cache, everything that names the original's site and where it ships. Until you run it, push and publish are refused in both projects, since both name the same site.

**3. Give the copy names of its own.**

- **The foundation's name,** `name` in `marketing-v2/src/main.js`: `'@acme/marketing'` becomes `'@acme/marketing-v2'`, which makes it a new foundation.
- **The package names,** so that each command that names a package reaches one project: pnpm accepts two packages with the same name, and `pnpm --filter marketing-site` then runs in both. `marketing-src` becomes `marketing-v2-src` in `src/package.json`, and `marketing-site` becomes `marketing-v2-site` in `site/package.json`. In the site, point at the renamed foundation: the dependency `"marketing-v2-src": "file:../src"` in `package.json`, and `foundation: marketing-v2-src` in `site.yml`. If the root `package.json` has scripts for the original, such as `dev:marketing`, give the copy its own.

Then run `pnpm install` at the workspace root. `uniweb doctor` names each site's foundation, so you can check that the new site uses the new foundation.

**4. Push it.** `uniweb push` creates the new site in the Uniweb workspace you work in, with the copy's records as its own, and releases the new foundation.

**5. Set its secrets.** A secret belongs to its site, so the new site has none of the original's. Set each one again from the new site's directory before you publish, `uniweb site secret x token` for an ad platform's token, say.

**6. Publish it.** `uniweb publish` takes it live at an address of its own. Like any new site's first go-live, it opens a browser to settle payment. Try it, show it, have it edited in Uniweb App: the original is untouched.

**7. Keep its routes.** A link to any of the original's pages should still work once the domain moves. Give the new site a page at each route the original has, and for a page you renamed or removed, one at its old route that [redirects](./redirects-and-subsites.md#redirects).

**8. Switch.** In Uniweb App, move your domain from the original site to the new one. A domain serves one site at a time, the move takes effect at once with no DNS change, and moving it back is how you go back. `uniweb status` in the new site then shows the domain as where visitors go.

**What stays with the original:** the edits made to it in Uniweb App after you copied it, and its own address once the domain moves. A site that asks for the `backend` service also keeps its Application Engine, with its members and their data: the new site gets an engine of its own at its first publish. When you no longer need the original, run `uniweb site unpublish` in its site to take it offline, and `uniweb site delete` to remove it.

**What the two still share:** the data schemas their foundations own. A schema is named by its scope, not by the foundation (`@/product` is `@acme/product`), so the new foundation's are the original's. A change it registers is one the original's records meet, and a backend refuses one that would break them. To give the new foundation a different shape, register it under a new name ([Registering schemas](./data-schemas.md#registering-schemas)).

### Keeping the same foundation

To start a new site that keeps the original's foundation, copy only the site's directory, beside the original's:

```bash
cp -R marketing/site marketing/site-2
cd marketing/site-2
uniweb forget --all
```

Its dependency, `"marketing-src": "file:../src"`, and its `foundation: marketing-src` still name the original's foundation. Give its package a name of its own in `package.json`, such as `marketing-site-2`, list its directory in `pnpm-workspace.yaml` if no pattern there covers it, and run `pnpm install`. Then carry on from step 4: the push creates the new site, and releases nothing while the foundation's code is unchanged. [Projects with several sites](./project-structures.md#projects-with-several-sites) is the layout for a foundation that serves several sites.

### A project that is its own workspace

Bring the original up to date as in step 1, then copy the whole workspace without its `.git/`, as a new repository, and run `uniweb forget --all` in its site. Its package names can stay, since the copy is a workspace of its own.

- For a new foundation, change its `name` in `main.js`, then carry on from step 4.
- To keep the same one, release it from the original's project only. The new site names it by its version in `site.yml`, as a site using a registered foundation does ([How a foundation reaches the catalog](./deploying.md#how-a-foundation-reaches-the-catalog)), and the copy of its source can go.

Outside the original's workspace, the CLI can't tell a copy from a teammate's clone, which rightly holds the same site, so nothing refuses the copy's first push until you've run `forget --all`.

---

## On a static host

A site deployed to a static host is built from your files, and the host serves what the build made. Nothing of it is on a backend, so a git branch is all a redesign takes. A host that builds pull requests, such as Cloudflare Pages, Netlify or Vercel set up with [`uniweb add ci`](./deploying.md#other-free-static-hosts--cloudflare-pages-netlify-vercel), shows each one at an address of its own.

A new site from a copy needs a deploy target of its own: the original's `deploy.yml` names where the original ships, and `uniweb forget --all` deletes it. The foundation's name can stay, since nothing registers it. In the same workspace, the package names change as in step 3.

---

## See Also

- **[Deploying](./deploying.md#synced--you-in-files-authors-in-the-app)**: how a synced site's files and Uniweb App stay in step
- **[How a foundation reaches the catalog](./deploying.md#how-a-foundation-reaches-the-catalog)**: a foundation released with its site, or registered for several
- **[`uniweb forget`](../reference/cli-commands.md#uniweb-forget)**: what it deletes, and `--server` for one backend
- **[`uniweb site`](../reference/cli-commands.md#uniweb-site)**: secrets, taking a site offline, deleting it
- **[Project Structures](./project-structures.md)**: how a site finds its foundation, and a foundation that serves several sites
- **[Testing a Web App Locally](../web-apps/testing-locally.md)**: `uniweb dev --published` against a published site's own backend
