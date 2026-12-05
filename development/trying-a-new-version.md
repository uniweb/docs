---
description: "Work on the next version of a published site in a git branch, or start a new site from it with a copy: what each keeps, the steps for each, and how your domain moves to the new site."
---

# Trying a New Version of a Site

Your site is live on Uniweb hosting, and you want to try something bigger than an edit: new section types, a new layout, a different home page. Visitors should see none of it until it's ready, and you may decide against it. There are two ways to work on it, a git branch of your project or a copy of it, and what picks one is whether the result is the same site or a new one.

For a site you deploy to a static host and don't sync with Uniweb App, a branch is all it takes, and a host that [builds pull requests](./deploying.md#path-1--you-manage-the-content) shows each one at an address of its own. The rest of this page is about a site on Uniweb hosting.

---

## The same site, or a new one

A published site is more than the files in your project. On the backend it is the content Uniweb App edits, the records its pages show, the address it is served at and any domain connected to it, the visits and form submissions its host collected, and the secrets its services use. Your project is synced with that one site (its `sync.json` names it), so whatever you push from the project changes that site.

| | A branch | A copy |
|---|---|---|
| **What it makes** | the next version of the same site | a new site, started from this one |
| **What carries on** | everything the site holds: its address and domain, records, visits, form submissions, secrets and services | nothing of the old site's: the new one starts its own |
| **Edits made in Uniweb App meanwhile** | merge in through git | stay with the old site |
| **Where you see your work** | `uniweb dev`, on your machine | its own address on Uniweb hosting, and in Uniweb App |
| **Going live** | merge, then `uniweb publish` | move your domain to the new site, in Uniweb App |
| **Going back** | revert the merge, then `uniweb publish` | move the domain back |

When you're making the site's next version, a branch keeps everything the site has gathered. A copy is for when you want the new version at an address of its own first, to try on phones, show to others or have edited in Uniweb App before it takes the old one's place. It is also how you start a different site from one you have.

---

## A branch

Work on a branch as in any project:

```bash
git switch -c redesign
uniweb dev
```

`uniweb dev` shows the branch with the records in your files. `uniweb dev --published` shows it against the records and services of the published site instead. They are the live site's, so what you do there acts on its real data.

**Don't push, publish or sync from the branch.** The backend holds one version of the site's content, the one Uniweb App edits, and a push from the branch makes it the branch's:

- A foundation whose code changed is released as its next version, and Uniweb App shows the site with it.
- Records the branch added, changed or removed are live at once, since a published site reads its records as the backend holds them.
- The next publish, yours or an author's in Uniweb App, takes the rest live.

Nothing in the CLI knows the branch isn't meant to go live, so tell any agent that works on it.

**Edits made in Uniweb App meanwhile** come in as usual: run `uniweb pull` on your main branch, then merge it into yours.

**When it's ready,** merge the branch, check with `uniweb status`, and run `uniweb publish`. To go back, revert the merge and publish again. A released foundation version never changes, so the earlier code goes out under a new version.

---

## A copy

A copied project is still synced with the original's site, and its foundation still has the original's name, until you change both. Do it before the copy's first push.

The steps copy a project inside its workspace, `marketing` to `marketing-v2`, in the layout `uniweb add project` makes.

**1. Bring the original up to date.** Run `uniweb pull` in its site, so the copy starts from what the site holds, edits made in Uniweb App included.

**2. Copy it, and forget the original's site.**

```bash
cp -R marketing marketing-v2
cd marketing-v2/site
uniweb forget --all
```

`-R` copies the links in `node_modules` as links. On macOS, `-r` follows them instead, and copies every package they reach.

`forget --all` deletes `sync.json`, `deploy.yml` and the local cache, everything that names the original's site and where it ships. Until you run it, push and publish are refused in both projects, since both name the same site.

**3. Give the copy names of its own.**

- **The foundation's name,** `name` in `marketing-v2/src/main.js`: `'@acme/marketing'` becomes `'@acme/marketing-v2'`. A publish releases a foundation's changed code under its name, as its next version, and a released version never changes. A copy that kept the name would release into the original's versions, and the original's next publish would stop on a version newer than its own.
- **The package names,** so that each command that names a package reaches one project: pnpm accepts two packages with the same name, and `pnpm --filter marketing-site` then runs in both. `marketing-src` becomes `marketing-v2-src` in `src/package.json`, and `marketing-site` becomes `marketing-v2-site` in `site/package.json`. In the site, point at the renamed foundation: the dependency `"marketing-v2-src": "file:../src"` in `package.json`, and `foundation: marketing-v2-src` in `site.yml`. If the root `package.json` has scripts for the original, such as `dev:marketing`, give the copy its own.

Then run `pnpm install` at the workspace root. `uniweb doctor` names each site's foundation, so you can check that the copy's site uses the copy's.

**4. Push it.** `uniweb push` creates the new site, in the Uniweb workspace you work in, with the copy's records as its own, and releases its foundation under the new name.

**5. Set its secrets.** A secret belongs to its site, so the new site has none of the original's. Set each one again from the copy's site before you publish, `uniweb site secret x token` for an ad platform's token, say.

**6. Publish it.** `uniweb publish` takes it live at an address of its own. Like any new site's first go-live, it opens a browser to settle payment. Try it, show it, have it edited in Uniweb App: the original is untouched.

**7. Keep its addresses.** Every address the original answers should answer on the new site too, so links, bookmarks and search results keep working. For a page you renamed or removed, add one that [redirects](./redirects-and-subsites.md#redirects).

**8. Switch.** In Uniweb App, move your domain from the original site to the new one. It takes effect at once, with no DNS change, and moving it back is how you go back. `uniweb status` in the copy then names the domain as where visitors go.

**What stays with the original:** the visits and form submissions its host collected, and edits made to it in Uniweb App after you copied it. It also keeps its own address after the domain moves. When you no longer need it, run `uniweb site unpublish` in its site to take it offline, and `uniweb site delete` to remove it.

**What the two still share:** the data schemas their foundations own. A schema is named by its scope, not by the foundation (`@/product` is `@acme/product`), so the copy's are the original's. A change the copy registers is one the original's records meet, and a backend refuses one that would break them. To give the copy a different shape, register it under a new name ([Registering schemas](./data-schemas.md#registering-schemas)).

### A project that is its own workspace

Bring the original up to date as in step 1, then copy the whole workspace without its `.git/`, as a new repository. Its package names can stay, since the copy is a workspace of its own: run `uniweb forget --all` in its site, change the foundation's `name` in `main.js`, and carry on from step 4. Outside the original's workspace, the CLI can't tell a copy from a teammate's clone, which rightly holds the same site, so nothing refuses the copy's first push until you've run `forget --all`.

---

## See Also

- **[Deploying](./deploying.md#synced--you-in-files-authors-in-the-app)**: how a synced site's files and Uniweb App stay in step
- **[`uniweb forget`](../reference/cli-commands.md#uniweb-forget)**: what it deletes, and `--server` for one backend
- **[`uniweb site`](../reference/cli-commands.md#uniweb-site)**: secrets, taking a site offline, deleting it
- **[Project Structures](./project-structures.md)**: how a site finds its foundation, and moving one
- **[Testing a Web App Locally](../web-apps/testing-locally.md)**: `uniweb dev --published` against a published site's own backend
