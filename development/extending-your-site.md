---
description: "A site is a Vite app: add Vite plugins, with PWA support as a worked example, and choose the right layer for each kind of extension."
---

# Extending Your Site

Your site is a Vite app. That means the entire Vite plugin ecosystem is available to you — PWA support, bundle analysis, and anything else the community has built. You don't need Uniweb to support these features specifically. You install a plugin, register it in your `vite.config.js`, and it works.

This guide covers how to add Vite plugins to a site, walks through PWA as a worked example, and maps out the different extensibility layers so you know which one fits what you're trying to do.

---

## Adding Vite Plugins

Every site has a `vite.config.js` that looks like this:

```js
import { defineSiteConfig } from '@uniweb/build/site'

export default defineSiteConfig()
```

`defineSiteConfig()` returns a full Vite config with everything Uniweb needs — React, Tailwind, reading your pages and records, routing. It also accepts standard Vite options, including a `plugins` array. Your plugins run after the built-in ones:

```js
import { defineSiteConfig } from '@uniweb/build/site'
import myPlugin from 'some-vite-plugin'

export default defineSiteConfig({
  plugins: [myPlugin()],
})
```

To use a Vite plugin, you install it as a dev dependency in your **site** package (not the foundation — the site is the Vite app that builds the final output):

```bash
cd site
pnpm add -D some-vite-plugin
```

Then import and register it in `vite.config.js`. That's the full pattern. The rest of this guide applies it to specific cases.

Two things to know:

- **Uniweb builds with Vite 8**, so a plugin has to support it. The Vite versions a plugin supports are in its `peerDependencies`, which `npm view some-vite-plugin peerDependencies` prints.
- **Your options are merged into Uniweb's the way Vite merges two configs**: a list you name is added to the list already there, and a value you name replaces the one there. So `optimizeDeps: { exclude: ['some-package'] }` adds one package, and `server: { port: 4000 }` sets the port.

---

## Worked Example: PWA Support

A Progressive Web App needs three things: a web app manifest (tells the browser the app's name, icons, colors), a service worker (handles offline caching and updates), and registration code (connects the service worker to the page). The Vite ecosystem has a plugin that handles all three.

### Step 1: Install the plugin

From your site directory:

```bash
cd site
pnpm add -D vite-plugin-pwa
```

This adds `vite-plugin-pwa` to your site's `devDependencies`.

### Step 2: Configure it

Open `site/vite.config.js` and register the plugin:

```js
import { defineSiteConfig } from '@uniweb/build/site'
import { VitePWA } from 'vite-plugin-pwa'

export default defineSiteConfig({
  plugins: [
    VitePWA({
      registerType: 'autoUpdate',
      workbox: {
        navigateFallback: null,  // Required for localized sites (see below)
      },
      manifest: {
        name: 'My Site',
        short_name: 'MySite',
        description: 'A brief description of your site',
        theme_color: '#ffffff',
        icons: [
          {
            src: 'pwa-192x192.png',
            sizes: '192x192',
            type: 'image/png',
          },
          {
            src: 'pwa-512x512.png',
            sizes: '512x512',
            type: 'image/png',
          },
        ],
      },
    }),
  ],
})
```

### Step 3: Add icons

Place your PWA icon files in `site/public/`:

```
site/
├── public/
│   ├── pwa-192x192.png
│   └── pwa-512x512.png
├── vite.config.js
└── ...
```

In a static build, files in `public/` are served at the site root. The manifest references them by filename.

### Step 4: Build and verify

```bash
pnpm build
pnpm preview
```

Open DevTools → Application → Manifest to confirm the manifest loaded. The Service Workers panel shows the registered worker. On a second visit, the site works offline.

### Customizing further

`vite-plugin-pwa` has options for workbox strategies (cache-first vs network-first), custom service worker code, and update prompts. See the [vite-plugin-pwa documentation](https://vite-pwa-org.netlify.app/) for the full API. Everything it supports works inside `defineSiteConfig()` — there's nothing Uniweb-specific to account for.

If your site uses a base path for subdirectory deployment (`base: /docs/` in `site.yml`), the plugin picks it up automatically from the Vite config. No extra configuration needed.

### Localized sites: disable navigateFallback

If your site uses multiple locales (`i18n:` in `site.yml`), you need `navigateFallback: null` in the workbox config — this is already included in the example above.

Without it, the service worker intercepts every navigation request and returns the root `index.html`. That breaks localized routes: `/fr/about`, `/es/contact`, and any direct navigation to a non-default locale will 404 or load the wrong language. The symptom is that language switching stops working after the service worker installs (typically on the second visit).

Setting `navigateFallback: null` tells the service worker to stay out of navigation. Static assets are still cached for offline use — only the navigation interception is disabled.

If you've already deployed without this setting, returning visitors may have a cached service worker. They'll need to clear it: DevTools → Application → Service Workers → Unregister, then hard refresh.

---

## Other Common Plugins

The same install-and-register pattern works for any Vite plugin. A few that site authors commonly reach for:

**A map of what the site's JavaScript holds:**

```bash
cd site
pnpm add -D rollup-plugin-visualizer
```

```js
import { defineSiteConfig } from '@uniweb/build/site'
import { visualizer } from 'rollup-plugin-visualizer'

export default defineSiteConfig({
  plugins: [visualizer()],
})
```

`uniweb build` then writes `site/stats.html`, which shows the size of each package in the bundle.

Each plugin's npm page or GitHub README explains its options. Install it, register it, done.

### Where a plugin's work ends

A plugin works on what Vite builds. Uniweb writes each page's HTML after that, so a plugin that reads the finished pages finds only the home page, before its content is in it. Two common ones need no plugin:

- **A sitemap.** Uniweb writes `sitemap.xml` from the site's pages, every language included: see [where the site lives](../reference/site-configuration.md#where-the-site-lives).
- **Compressed copies** (gzip, Brotli). Most static hosts compress what they serve. Where one doesn't, or on a server of your own, turn compression on there, or compress `dist/` after `uniweb build` is done.

---

## Extensibility Layers

Vite plugins are one of several ways to extend a Uniweb site. Each layer solves a different kind of problem:

### Vite plugins — build-time site features

What you've seen above. Plugins run during the Vite build and can generate files, transform assets, inject HTML, and hook into the dev server. Use this for anything that's a build concern: PWA, bundle analysis, environment variable handling.

**Installed to:** site's `devDependencies`
**Configured in:** `site/vite.config.js`

**Applies when the framework builds your site** (`uniweb export`, `uniweb deploy --host=<adapter>`). Uniweb Cloud (`uniweb publish`) serves a site from its synced content and its foundation, with no build of the site, so nothing a plugin here does reaches it.

### head.html — external scripts and tags

A `head.html` file in your site root injects raw HTML into every page's `<head>`. No bundling, no build step — the content is inserted as-is. Use this for third-party scripts that provide their own loading mechanism: analytics, chat widgets, consent banners, custom fonts. A verification tag, such as Google Search Console's, goes in [`seo.verification`](../reference/site-configuration.md#seo--social-sharing) instead, which works on every host.

```html
<!-- site/head.html -->
<script defer data-domain="example.com" src="https://plausible.io/js/script.js"></script>
```

**Installed to:** nothing — just a file
**Configured in:** `site/head.html`

**Applies when the framework builds your pages** (`uniweb export`, `uniweb deploy --host=<adapter>`). On Uniweb Cloud (`uniweb publish`) the host generates the pages from your synced content, so `head.html` is not applied there — see [Custom Head Injection](../reference/site-configuration.md#custom-head-injection).

### Extensions — additional section types

Extensions are secondary foundations loaded at runtime. They contribute section types that content authors can use in markdown, alongside the primary foundation's types. Use this when you want to add a pack of components (charts, effects, embeds) without modifying the primary foundation.

```yaml
# site/site.yml
extensions:
  - https://cdn.example.com/charts/entry.js
```

Extensions can only add section types. They don't provide layouts, theme variables, or site-level behavior. They're structurally identical to foundations — same build, same output — but loaded as supplements.

An extension declares itself in its `main.js`:

```js
// effects/main.js
export default {
  extension: true
}
```

The build writes `role: "extension"` to the extension's `schema.json` and warns if the extension declares theme variables or layouts (since those belong to the primary foundation).

#### An extension's classes

A page with an extension has two stylesheets, the primary foundation's and then the extension's. When both are made with Tailwind they name the same classes, and of two rules for one property the browser follows the later one. So an extension whose stylesheet has `hidden`, and not `lg:block`, would hide the desktop menu that the primary foundation writes as `hidden lg:block`.

`uniweb add extension effects` writes a stylesheet where that can't happen: Tailwind's classes work only inside an element with the extension's own class.

```css
/* effects/styles.css */
@import "tailwindcss/theme.css" layer(theme);
@import "@uniweb/kit/theme-tokens.css";

@layer utilities {
  .ext-effects {
    @tailwind utilities;
  }
}
```

Each section type gives its outermost element that class, which `uniweb add section` writes for you:

```jsx
// effects/sections/ParticleHero/ParticleHero.jsx
return (
  <div className="ext-effects">
    <section className="relative overflow-hidden py-24 sm:py-32 px-6">
      {/* ... */}
    </section>
  </div>
)
```

The classes work inside that element and not on it, so it takes no others. What a component draws elsewhere on the page, such as a dialog that a portal puts at the end of `<body>`, needs an outer element with the class too.

An extension that imports Tailwind whole, with `@import "tailwindcss"`, still works, and its classes apply to the whole page. Its build says so, with the lines to change.

**Installed to:** nothing — loaded by URL
**Configured in:** `site/site.yml`

### Foundation npm dependencies — libraries used by components

Components in your foundation can use any npm package. Charting libraries, animation frameworks, date utilities — install them in the foundation and import them in your components. They're bundled into `dist/entry.js` by Vite and tree-shaken per foundation.

```bash
cd src
pnpm add framer-motion
```

```jsx
// src/sections/AnimatedHero.jsx
import { motion } from 'framer-motion'

export default function AnimatedHero({ content }) {
  return (
    <motion.h1 initial={{ opacity: 0 }} animate={{ opacity: 1 }}>
      {content.title}
    </motion.h1>
  )
}
```

**Installed to:** foundation's `dependencies`
**Configured in:** nothing — standard imports

---

## Choosing the Right Layer

| You want to...                             | Use                           |
| ------------------------------------------ | ----------------------------- |
| Add offline support, see what the bundle holds | Vite plugin (site) — only where the framework builds your site |
| Optimize images, write a sitemap           | Nothing: Uniweb does both     |
| Report page views and usage events         | `services.tracking` (site.yml) |
| Load a vendor's tracking script (a `<script src>`) | `services.tracking.scripts` (site.yml) — works on every host |
| Run a snippet with inline config, or a chat widget | head.html — only where the framework builds your pages |
| Add a verification meta tag                | `seo.verification` (site.yml) — works on every host |
| Use a third-party component pack           | Extension (site.yml)          |
| Use an animation library in components     | npm package (foundation)      |
| Use a data visualization library           | npm package (foundation)      |

The layers don't overlap much. Build-time features are Vite plugins. External scripts are head.html. Component libraries are foundation dependencies. Additional component packs from a URL are extensions.

---

## See Also

- [Site Configuration](../reference/site-configuration.md) — full reference for `site.yml` and `head.html`
- [Building with Uniweb](./building-with-uniweb.md) — project structure and the site/foundation relationship
- [Foundation Categories](./foundation-categories.md) — how portable a foundation can be
