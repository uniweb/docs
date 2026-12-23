---
description: "Build and test a web app on your machine against the engine's Developer Edition or the published site, with no change to your code."
---

# Testing a Web App Locally

You can build and test a web app entirely on your machine. Two things can answer for its Application Engine:

| | what answers | use it |
| --- | --- | --- |
| **[The Developer Edition](#the-developer-edition)** | the full Application Engine and PostgreSQL, on your machine | from the first screen you build, to see exactly what production does before anything is live |
| **[The site as published](#the-site-as-published)** | a published site's own engine, on Uniweb | to run your working copy against real data |

Your foundation doesn't change between them. It talks to whichever one answers through [`@uniweb/sdk`](./the-sdk.md), and never names an address.

---

## The Developer Edition

The Developer Edition is the Application Engine's edition for your machine: the full engine and its PostgreSQL database, licensed for development only and run in a container, with Apple's `container` on macOS 26 and later or with Docker. It is free and doesn't expire. Each project gets an engine of its own, so what you test is what production does: sign-up and its mail, permissions, public queries, compute functions, and payments in Stripe's test mode. It moves no real money, since it refuses a live Stripe key.

There are two steps, and the CLI runs them both:

```bash
uniweb create my-app --template app   # the project, and its engine, started
cd my-app && npm install
uniweb dev                            # registers your data schemas on the engine, and runs the site against it
```

[`app`](./the-app-template.md) is a working web app to start from. `create` sees that the template's site asks for a `backend` service and has a `blueprint.yml`, and gives the project its engine:
1. It picks what runs the engine: Apple's `container` where it runs, otherwise Docker (`--container docker` or `--container apple` on `uniweb engine setup` chooses). Then it signs you in to Uniweb in your browser if you aren't. The engine is made under your handle. If your account hasn't accepted the engine's licence, the CLI shows it to you and asks. Run by an AI agent, the CLI accepts nothing for you: the agent shows you `uniweb engine licence` and, with your yes, runs `uniweb engine licence --accept <version>`. It also gets the engine's check-in from your account: the engine checks in with Uniweb each time it starts and about once a day, and keeps working offline in between for as long as its lease runs. At each check-in it takes your account's organizations on Uniweb, so your foundation's types register on it under the names they will have live, such as `@acme/course`. `uniweb engine status` lists the ones it holds. A foundation registers there under its own scope, as when you publish: your handle, or an organization your account belongs to on Uniweb. An organization you join later reaches the engine at its next check-in, so restart it with `uniweb engine stop` and `uniweb engine start`.
2. It starts the engine. The CLI stays signed in to Uniweb, where you publish. On macOS, your machine reaches an engine in Apple's `container` only once Apple's container is allowed in System Settings → Privacy & Security → Local Network; if the engine never answers, allow it there, then run `container system stop` and `container system start`.
3. It names the engine in your site's `$devBackend` (see below).

The engine prints where its Solution Owner Console is and how to sign in to it as the engine's owner, to set what the owner of a live engine sets. That sign-in holds on your site too, at the `localhost` address `uniweb dev` prints, so it is also how you see the app as the people who run it do. To add the engine to a project you already have, run `uniweb engine setup` in it.

While the engine can't serve, say a licence it needs isn't accepted yet or it has been offline past its lease, it serves nothing, and its data is untouched. `uniweb dev`, `uniweb engine start` and `uniweb engine status` say why and what to do. When a newer engine release is offered, they say so too, and nothing changes until you run `uniweb engine update`. It moves the engine to that release, keeping its data when the new release opens it, and asks before wiping the data when it doesn't.

`uniweb dev` then starts the engine if it is stopped. It registers your data schemas on the engine, with the engine's own key, when they change (`uniweb engine register` does that on its own), sends your `blueprint.yml` the first time, and serves your site against it. The engine takes the blueprint once, as a live engine does. After that, change a setting in the engine's Solution Owner Console, or start the engine over. `uniweb engine status`, `start`, `stop` and `reset` manage it ([CLI reference](../reference/cli-commands.md#uniweb-engine)).

Each time `uniweb dev` registers your foundation on the engine, it raises `uniweb.engine` in the foundation's `package.json` to that engine's release, such as `"1.6"`, and never lowers it. That is the engine your code was last tested against, and so the oldest it should run on. Commit it with your code. `uniweb publish` sends it with the foundation, and a backend on an older engine refuses the foundation and says so, rather than serving code it may not run.

The engine on your machine keeps to it too. A template for a web app names the release it needs, and a teammate's newer engine raises the one you pull. When yours is older, `uniweb dev` names the release the project needs, and `uniweb engine update` moves your engine to the newest one offered.

You never sign in to the engine. The CLI stays signed in to Uniweb, and registering your data schemas on the engine is a registration, not a publish. When the site is ready, `uniweb publish` takes it live on Uniweb, as any site. Before you do, run `uniweb engine reset --yes` and check that the site still works. Your live site starts from `blueprint.yml` and your types, not from your local engine's test data.

### Test data

Test members, their entries and their files go into the engine the way a visitor's do. A script that seeds it, or a flow that tests a journey, talks to it as a page does: at `/_api` on `uniweb dev`'s address, which `uniweb dev --status` names. What the engine answers, such as where a file is uploaded, is a path on that address, so the engine's own address is not where a script writes. Test accounts sign up as anyone does, and the engine keeps the mail it would send: the engine's own guide (`uniweb engine guide`) says where, and how to sign in as an account that exists. That kept mail and that sign-in exist only on the engine on your machine, so a seed script doesn't run against a published site. After `uniweb engine reset --yes`, the engine is empty, and running the script again puts the data back.

### `uniweb dev` against an engine on your machine

`uniweb engine setup` names the engine's addresses in your site's `$devBackend`, and `uniweb dev` serves your site against them:

```yaml
services:
  backend: true                          # in production, your host's
$devBackend:                             # in `uniweb dev`, the engine on your machine answers it
  backend: http://localhost:4100/api
  records: http://localhost:4100/<the engine's records path>/{locale}
```

**The backend.** `uniweb dev` forwards every request for your site's `backend` service to the engine. The page still asks its own dev server, which forwards each request, so the page talks to one origin and sign-in cookies behave as they do in production. It sends your foundation's own types in full, `@/track` as `@acme/track`, as a build does, because the engine holds them under those names. If the engine doesn't answer, the dev server says so with a `502` that names its address.

**Public records.** The engine also serves the entries your `blueprint.yml` opens to visitors (`publicQueries:`). With `records`, `uniweb dev` acts as your site's host. Every query a page asks is answered from your record files and the engine's public entries together, merged the way a published site's records service merges them. Entries members created then show on a page next to the records in your files. If the engine doesn't answer, a page still gets your files' records. Your site's search keeps working from its local index.

**Compute functions.** When an integration calls one of your [compute functions](./compute-functions.md), the engine asks a runner for it, and `uniweb dev` is that runner. The engine was given its address at setup: a port of its own on `127.0.0.1`, which an engine in Docker reaches, or, in Apple's `container`, on its network's gateway address, the only address of your machine a container reaches there. Each call runs the function from your working copy, so an edit answers the next call with nothing registered again. It runs under the same rules as `uniweb compute run`. A call that takes more CPU than the platform allows is refused, as the platform refuses it. The runner checks that each call is signed with the engine's own key, which it reads again after `uniweb engine reset`.

When the project has no engine on your machine, as when you cloned it from someone else's or created it with `--no-engine`, `uniweb dev` says so as it starts, and the site runs without what needs one. `uniweb engine setup` gives the project an engine of its own.

---

## The site as published

Once a site is published, test against it:

```bash
uniweb publish             # once: the site goes live, with its own engine
uniweb dev --published     # your working copy, against the site as published
```

Your foundation and pages are the working copy's, with live reload. The site's services are the published site's: a member signs in to its real engine and may do what it allows, and a page shows the records its visitors see. The dev server reads the addresses from the published page and forwards each request, so the page talks to one origin, and sign-in cookies behave as they do on the published site. `$devBackend` is not used.

Under `--published`, `uniweb dev` sends your foundation's own types in full, `@/track` as `@acme/track`, as a build does, so the engine answers for the types it holds. A type you add reaches it when you publish again. Record files reach the page when you `uniweb push` them.

**Public queries show here.** Entries a `blueprint.yml` opens to visitors who are not signed in (`publicQueries:`) reach a page through the site's records service, with `records: true` under `services:`. `uniweb dev` alone answers every query from your record files, so `--published` is where you see those entries before a visitor does.

⚠️ **It is the published site's real data.** What you do in the working copy reads and changes its members' entries, and `uniweb dev --published` says so when it starts. Against the Developer Edition, that data is your own.

---

## See also

- [The App Template](./the-app-template.md): a web app to try all of this on
- [The Application Engine](./the-application-engine.md): what the engine gives a site
- [The SDK](./the-sdk.md): `@uniweb/sdk`, and the habits a component needs
- [Blueprint](../reference/blueprint.md): how a site's engine starts
- [`uniweb dev`](../reference/cli-commands.md): every option, `--published` included
