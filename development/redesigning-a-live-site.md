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

- A push makes the branch's content the site's: Uniweb App shows it, and the next publish, yours or an author's, takes it live. Records the branch added, changed or removed don't wait for that publish on a site that serves them, since a published site reads its records as the backend holds them. They go live with the push, and [a page already rendered shows them from its second visit](./deploying.md#synced--you-in-files-authors-in-the-app).
- A push also releases the branch's foundation code as the foundation's next version, the one the app shows the site with and the next publish takes live.
- A version the branch registers with `uniweb register` stays registered. A release of the major the site names reaches every site on that major at its next publish, and the first release of a new major is what every later release of it must keep.

Nothing in the CLI knows the branch isn't meant to go live, so tell any agent that works on it.

**Edits made in Uniweb App meanwhile** come in as usual: run `uniweb pull` on your main branch, then merge it into the redesign.

**Release the redesign as the foundation's next major.** Set it in the foundation's `package.json` on the branch, as `2.0.0` after `1.x`. Every release of a major reaches every site that names that major at its next publish, an author's in the app included, and a redesign is a change a site's owner should choose. So this site moves to `2.0.0` when you publish the merged branch, and any other site that uses the foundation stays on `1.x`, which you can go on fixing, until it names `2.x` and publishes ([How a published site gets new code](./deploying.md#how-a-published-site-gets-new-code)). Or give the redesigned site a foundation of its own, as [a new site](#a-new-site) can have.

**When it's ready,** merge the branch, check with `uniweb status`, and run `uniweb publish`. It releases the foundation's next version and takes the content live with it.

**To go back,** revert the merge and publish again. The revert puts the earlier major back in `package.json`, so the site names it again and goes live with its newest release, and `2.0.0` stays registered for when you merge the redesign again.

---

## A new site

A new site starts from a copy of this one's content. The copy must not name the original's site, as the original's `sync.json` does, and its foundation depends on what you're trying:

- **The same foundation,** when the new site uses the vocabulary as it is. A foundation can serve several sites: each gets the newest release of the major it names at its next publish, and another major when it names that one and publishes ([How a published site gets new code](./deploying.md#how-a-published-site-gets-new-code)). Copy only the site's directory: see [Keeping the same foundation](#keeping-the-same-foundation).
- **A new foundation,** when the redesign changes the code. Copy the foundation's source too, and give it a name of its own. It is then a foundation of its own, with its own versions, and nothing it releases reaches the original site, which keeps the foundation it has.

Don't keep a second copy of a foundation's source under the same name. Both copies would release into one line of versions, and a push from whichever is behind would stop on the other's newer version.

The steps below make a new site with a new foundation. They copy a project `marketing` to `marketing-v2` inside its workspace, in the layout `uniweb add project` makes.

**1. Bring the original up to date.** Run `uniweb pull` in its site, so the copy starts from what the site holds, edits made in Uniweb App included.

**2. Copy the project, as a new site and a new foundation.** From the workspace root:

```bash
uniweb add project marketing-v2 --from ./marketing
```

The copy is `marketing-v2/src/` and `marketing-v2/site/`, and it is a project of its own:

- It holds nothing that names the original's site or where it ships. `sync.json`, `deploy.yml` and the local cache stay behind, as [`uniweb forget --all`](../reference/cli-commands.md#uniweb-forget) would remove them, so its first push creates a new site.
- Its foundation is named for it, in the original's scope: `'@acme/marketing'` becomes `'@acme/marketing-v2'` in `main.js`, which makes it a new foundation with versions of its own.
- Its packages are `marketing-v2-src` and `marketing-v2-site`, so each command that names a package reaches one project, and the site's dependency and `foundation:` name the copy's foundation. The site gets root scripts of its own, such as `dev:marketing-v2`.

Add `--dry-run` to see all of this before anything is written.

**3. Install, and check it.** Run `pnpm install` at the workspace root. `uniweb doctor` names each site's foundation, so you can check that the new site uses the new foundation.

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

A new site from a copy needs a deploy target of its own, since the original's `deploy.yml` names where the original ships. `uniweb add project <name> --from <path>` leaves it out, as in step 2, and `uniweb forget --all` removes it from a copy made by hand.

---

## See Also

- **[Deploying](./deploying.md#synced--you-in-files-authors-in-the-app)**: how a synced site's files and Uniweb App stay in step
- **[How a foundation reaches the catalog](./deploying.md#how-a-foundation-reaches-the-catalog)**: a foundation released with its site, or registered for several
- **[`uniweb forget`](../reference/cli-commands.md#uniweb-forget)**: what it deletes, and `--server` for one backend
- **[`uniweb site`](../reference/cli-commands.md#uniweb-site)**: secrets, taking a site offline, deleting it
- **[Project Structures](./project-structures.md)**: how a site finds its foundation, and a foundation that serves several sites
- **[Testing a Web App Locally](../web-apps/testing-locally.md)**: `uniweb dev --published` against a published site's own backend
