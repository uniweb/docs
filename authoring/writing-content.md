---
description: "Write a site's content in Markdown: how headings, images, links, icons, items and data blocks become the structure section types draw."
---

# Writing Content for Your Uniweb Site

This guide walks you through writing content for a Uniweb site. No coding experience required — if you can write a text file, you can author content.

Your content lives in the `site/pages/` folder. Each page is a folder, and each section on a page is a `.md` (markdown) file.

---

## How Content Works

When you write content in Uniweb, you provide the **ingredients** — titles, paragraphs, images, links, icons. The section type (`type:` in frontmatter) decides how those ingredients are presented.

You don't need to tell the site where to place things, how big to make them, or what colors to use. You provide the content, choose a type, and the site handles the rest.

---

## Your First Section

Open any `.md` file in your site and you'll see two parts:

```markdown
---
type: Hero
---

# Welcome to Our Site

We build things that matter.

[Get Started](/signup)
```

The part between `---` lines is called **frontmatter** — it's settings for this section. The `type:` tells the site how to display this section (as a hero banner, a feature grid, an FAQ, etc.). Everything below the frontmatter is your content.

That's the whole pattern: **settings on top, content below.**

The available types depend on the template your site uses. Look at the existing `.md` files in your site to see which types are available, and check your template's documentation for details on each one.

---

## Headings Become Structure

This is the most important concept in Uniweb content. Your headings aren't just visual sizes — they create meaning that determines how the section is built.

```markdown
# Welcome to Acme          ← becomes the title
## Build faster with us    ← becomes the subtitle

We help teams ship.        ← becomes a paragraph
```

Here's how headings map to what appears on screen:

| What you write | What it becomes |
|---------------|-----------------|
| First heading | The main title |
| Next heading one level deeper | The subtitle |
| Body text | Paragraphs |

You can also add a **pretitle** — a small label above the title, sometimes called an "eyebrow." Write it as a **label line**: a `#` (or `##`, or `###`) followed by `>`.

```
What you write:              What visitors see:

#> V1.0.0 IS OUT             V1.0.0 IS OUT          ← small label
# Build the system.          Build the system.       ← big title
## Not every page.            Not every page.         ← subtitle
```

The number of `#`s before the `>` doesn't matter — `#>`, `##>` and `###>` all mean the same thing. Use whichever matches the heading you're labelling, so the file reads naturally.

A label line says "this is a label" wherever you put it, which is why it's the form to reach for. You can also label an item, or a block with no title at all:

```markdown
#> Now shipping
```

> **Writing older content?** A smaller ordinary heading placed directly above a bigger one (`### V1.0.0 IS OUT` above `# Build the system.`) is also read as a pretitle, so existing files keep working. Prefer `#>` in anything new: it doesn't depend on what comes after it.

**Heading levels are relative, not absolute.** Whether you use `#` or `##` for your title, the result is the same — the visual size is determined by the section type, not by your heading level. Use headings to create the right *structure* (title, subtitle, items), not to control font size.

**Subtitle requires adjacent levels.** A `##` after a `#` becomes the subtitle (one level deeper). But a `###` after a `#` skips a level — it won't become a subtitle; it starts items instead. Use the next level down for subtitles.

---

## Adding Images

Use standard markdown image syntax:

```markdown
![Team photo](./team.jpg)
```

### Path options

```markdown
![Photo](./photo.jpg)              <!-- Same folder as this .md file -->
![Logo](../shared/logo.svg)        <!-- Relative path -->
![Hero](/images/hero.jpg)          <!-- From the public/ folder -->
![External](https://example.com/photo.jpg)  <!-- External URL -->
```

That's all you need. The section type decides how to size, position, and display your images.

### Clickable images

Make an image link to somewhere:

```markdown
![Product](./screenshot.jpg){href=/products/details}
```

### Image size

Before an image is stored or shipped, it's made ready for the web. `uniweb publish` and `uniweb push` do it when they upload it, and a static build (`uniweb build`, `uniweb export`) when it copies it: a PNG, JPEG or GIF becomes a WebP when that is at least 10% smaller, turned upright and without its location and camera data. A WebP stays a WebP, without that data. The favicon and the social images other software reads keep their format: an upload drops only their location and camera data, and a static build serves them from `public/` as they are. SVG passes through unchanged. A static build copies `public/` as it is too, so keep a phone's photos beside their page. An image keeps its pixels, so add a photo no wider than its page shows it.

---

## Adding Links

Links work like standard markdown:

```markdown
[Learn more](/about)
```

### Links on their own line

When a link is the only thing on a line, it's one of the section's links, separate from its text:

```markdown
[Get Started](/signup)
[Learn More](/docs)
```

How it looks is up to the section type, which might draw it as a button, a menu item or a plain link. Just provide the label and destination.

### Links inside text stay inline

When a link is part of a sentence, it shows as a normal text link:

```markdown
Visit our [about page](/about) to learn more.
```

### Opening links in a new tab

Use `{target=_blank}` when you want a link to open in a new tab (typically for external sites):

```markdown
[Visit GitHub](https://github.com/example){target=_blank}
```

### Download links

Mark a link as a download:

```markdown
[Download Report](/report.pdf){download}
```

> **Quoting rule:** When an attribute value contains spaces, wrap it in quotes: `{title="My Page Title"}`. Unquoted values end at the first space, so `{title=My Page Title}` would only set title to "My".

### Stable internal links

Use the `page:` protocol for links that survive reorganization:

```markdown
[Installation Guide](page:installation)
[Contact Section](page:about#contact)
```

These resolve to the correct URL even if pages get moved around. See the [Linking guide](./linking.md) for details.

---

## Adding Footnotes

Write a mark where the note belongs, and the note anywhere in the same file:

```markdown
The first proof came much later.[^1]

[^1]: Smith, 1987. A bare URL works too.
```

The mark becomes a number that links to the note, and the notes are listed at the end of the section. The section type draws them, and any built on kit's `<Prose>` does it for you. A book template sets them at the foot of the page in a PDF.

A mark with no note stays as written, and so does a note with no mark, so a typo shows on the page.

## Adding Icons

Icons use the image syntax with a special name format:

```markdown
![](lu-house)
```

That's it — the short code (`lu`) plus a dash plus the icon name (`house`).

### Alternative formats

These all work and are equivalent:

```markdown
![](lu-house)            <!-- Recommended: short code + dash -->
![](lu:house)            <!-- Short code + colon -->
![](lucide:house)        <!-- Full library name + colon -->
```

### Icons next to links

When an icon appears right next to a link, they're treated as a single concept — a link with an icon:

```markdown
![](lu-arrow-right) [Get Started](/signup)
```

This is one of the few cases where position matters in Uniweb content.

### Browsing available icons

The easiest way to find icon names is to browse them visually at [react-icons.github.io/react-icons](https://react-icons.github.io/react-icons/). An icon's name there is its component name: drop the family's prefix and write the rest in lowercase with dashes, after the short code. `LuBuilding2` is `lu-building2`, and `LuGrid2X2` is `lu-grid2-x2`.

For Lucide, Heroicons and Feather, the name as the family's own site spells it works too. `lu-building-2` and `lu-grid-2x2` are the same icons, written as [lucide.dev](https://lucide.dev) writes them. If the build can't find an icon, its warning names it.

### Supported icon families

| Code | Library |
|------|---------|
| `lu` | Lucide |
| `hi` / `hi2` | Heroicons v1 / v2 |
| `fi` | Feather |
| `pi` | Phosphor |
| `tb` | Tabler |
| `bs` | Bootstrap Icons |
| `md` | Material Design |
| `ai` | Ant Design Icons |
| `ri` | Remix Icon |
| `si` | Simple Icons |
| `io5` | Ionicons 5 |
| `bi` | Boxicons |
| `vsc` | VS Code Codicons |
| `wi` | Weather Icons |
| `gi` | Game Icons |
| `fa` / `fa6` | Font Awesome 5 / 6 |

### Using your own SVG icons

If you have custom SVG files, use them directly:

```markdown
![Logo](./logo.svg){role=icon}
```

---

## Creating Repeating Content (Items)

Items are how you create cards, features, team members, FAQ entries — anything that repeats. The pattern is simple: **headings after body content start new items.**

```markdown
# Our Features

We built this for you.

### Fast

Lightning quick response times.

### Secure

Enterprise-grade security.

### Simple

No configuration required.
```

This produces a section with the title "Our Features", an intro paragraph, and three items — each with their own title and description. The section type determines how items look: as cards, accordion panels, grid cells, etc.

### Items can have everything

Each item can have its own paragraphs, images, links, and icons — just like the main content:

```markdown
# Our Team

### Sarah Chen

![Sarah](./sarah.jpg)

Lead Engineer at Acme Corp.

[LinkedIn](https://linkedin.com/in/sarah){target=_blank}

### Alex Rivera

![Alex](./alex.jpg)

Senior Designer.

[Portfolio](https://alex.design){target=_blank}
```

The order of elements within an item (image, text, link) doesn't matter — the section type decides how to arrange them. What matters is that each item contains the right pieces of content.

### Items without headings (divider pattern)

You can also create items using horizontal rules (`---`) instead of headings:

```markdown
# Testimonials

---

> "Absolutely transformed our workflow."

**Jane Smith**, CEO at TechCo

---

> "Best tool we've adopted this year."

**Mike Johnson**, CTO at StartupX
```

### The key rule

**A new item starts when a heading appears after other content (paragraphs, images, etc.).** The heading at the top becomes the title, content follows, then each subsequent heading creates a new item.

---

## Structured Data Blocks

Some section types need structured data that doesn't fit naturally into headings and paragraphs — like form fields, pricing configuration, or navigation menus. Use tagged data blocks:

````markdown
```yaml:form
fields:
  - name: email
    type: email
    required: true
  - name: message
    type: textarea
submitLabel: Send Message
```
````

The tag after the colon (`form`) identifies the data. What tags are supported depends on the section type — check your template's documentation or existing examples for patterns.

### Supported formats

Both YAML and JSON work:

````markdown
```yaml:pricing
tiers:
  - name: Free
    price: 0
  - name: Pro
    price: 29
```
````

### Code snippets

Code blocks without a tag (just `` ```js `` or `` ```python ``) are code snippets. A section that shows code draws them with syntax highlighting, and a section built to run code, such as a site's own Loom functions, runs them. They don't get parsed as data.

After the language, a code block can take a title (a file's name, or words such as "Terminal") and the lines to highlight, counted from 1:

````markdown
```js title="src/app.js" highlight="2,4-6"
import { start } from './start.js'
const app = start()

app.use(router)
app.use(store)
app.use(i18n)
app.mount('#app')
```
````

Docs you bring from Docusaurus, Starlight or similar tools keep their titles and highlighted lines, since the lines written their way are read the same:

````markdown
```js title="src/app.js" {2,4-6}
```
````

A `filename="…"` is read the same way, for the file the code comes from, and a block with no language starts with its title (` ``` title="Terminal output" `). Anything else after the language, such as `showLineNumbers`, is left out, and the build says so: how a block is drawn, line numbers included, is the foundation's choice, as is how a title and highlighted lines look. GitHub and code editors read only the first word, the language, so the block still shows as code there.

### Diagrams

A code block in the `mermaid` language holds a diagram, in [Mermaid](https://mermaid.js.org/intro/)'s text syntax, the same text GitHub draws:

````markdown
```mermaid
flowchart LR
  write[Write the page] --> preview[Preview it]
  preview --> publish[Publish]
```
````

Whether the page draws it depends on the site's foundation. Where it doesn't, readers see the text as a code block. A diagram with a mistake in its syntax also stays text, which is how you'll notice one.

Leave colors out of a diagram and it takes the site's, in light and dark. A color you set stays that color in both, so a pale `fill` makes its labels hard to read on a dark page.

---

## Styling Text

Standard markdown formatting works:

```markdown
This is **bold text** and this is *italic text*.

This is `inline code` for technical terms.

> This is a blockquote for testimonials or callouts.
```

### Lists

```markdown
- First item
- Second item with **bold**
- Third item with a [link](/path)

1. Step one
2. Step two
3. Step three
```

### Inline text styling

You can style a piece of text using brackets and curly braces:

```markdown
Get [real-time data]{accent} from our [secure API]{muted}.
```

The syntax is `[your text]{stylename}`. What style names are available depends on your template — common ones include `accent`, `muted`, `subtle`, `callout`, and `highlight`.

You can also set colors directly when needed:

```markdown
This word is [red]{color=red} and this has a [yellow background]{bg=#ffe0e0}.
```

The `color` and `bg` attributes accept any CSS color value. Use the named styles when possible — they adapt to your site's theme automatically.

### Underline, superscript and subscript

The same brackets write three kinds of formatting that mean the same wherever the text is read, on the page and in a printed document:

```markdown
[Read the terms]{underline} before you start.
Water is H[2]{sub}O, and the room is 20 m[2]{sup}.
```

They are not style names, so a theme doesn't change them, and they combine with one: `[note]{underline accent}`. The HTML tags `<u>`, `<sup>` and `<sub>` are text, like every tag (below).

### HTML tags are text

Write content in markdown. An HTML tag you type — `<b>`, `<span>`, `<div>` — is not formatting: it appears on the page exactly as you typed it, and the build tells you which file. Use markdown's own forms instead (`**bold**`, `[text]{accent}`, a link).

The one exception is `<br/>`, a line break inside a heading, where markdown has no other way to write one:

```markdown
# Launch a platform<br/>that's entirely yours
```

In a paragraph, end the line with a backslash (`\`) instead. A line break is always written on purpose like that: a plain newline inside a paragraph is a space, so you can wrap your lines however you like, and re-wrapping a paragraph changes nothing.

---

## Pages and Folders

Your site's page structure lives in the `pages/` folder. **Each folder is a page, and each page is a route.** The folder hierarchy maps directly to URLs:

```
pages/
├── home/               → / (homepage, set via index: in site.yml)
├── about/              → /about
├── docs/               → /docs
│   ├── getting-started/  → /docs/getting-started
│   └── api/              → /docs/api
└── pricing/            → /pricing
```

You can add a `page.yml` file to set the page title, description, and other settings. If you don't, the title defaults to the folder name.

```yaml
title: About Us
description: Learn about our company
```

## Sections on a Page

Each `.md` file in a page folder is a section on that page:

```
pages/home/
├── page.yml            ← page settings (optional)
├── 1-hero.md           ← first section
├── 2-features.md       ← second section
└── 3-cta.md            ← third section
```

When a page has multiple sections, the number before the dash sets the display order. Sections appear top to bottom. If a page has only one section, no prefix is needed — just `hero.md` is fine.

Need to add a section between existing ones? Use decimals — `2.5-testimonials.md` goes between `2-features.md` and `3-cta.md` without renaming anything.

The number prefix doesn't appear anywhere on your site. It's only for ordering. A number counts as one only with a dash after it, or as the whole name: `3d-printing.md` is a section called `3d-printing`, and `404/` is the page `404`.

## Pages with Child Pages

A folder can have both its own content (`.md` files) *and* child pages (subfolders):

```
pages/docs/
├── page.yml            ← the /docs page settings
├── intro.md            ← section on /docs
├── getting-started/    ← child page at /docs/getting-started
│   └── guide.md
└── api/                ← child page at /docs/api
    └── reference.md
```

Both `/docs` and `/docs/getting-started` exist as independent pages — they don't conflict.

## Container Pages (No Content)

A page folder doesn't need any `.md` files. A folder without `.md` files acts as a container — it groups child pages without having its own content:

```
pages/docs/
├── page.yml
├── getting-started/
│   └── guide.md
└── api/
    └── reference.md
```

When someone visits `/docs`, the site shows one of the child pages (by default, the first one). You can choose which one by setting `index:` in `page.yml`:

```yaml
# pages/docs/page.yml
title: Documentation
index: getting-started
```

> **Documentation-style sites:** If you want each `.md` file to be its own page (instead of sections of one page), use **folder mode** by placing a `folder.yml` instead of `page.yml`. This is ideal for docs, blogs, and article-based sites. See [Documentation-Style Pages](./site-setup.md#documentation-style-pages) for details.

---

## Section Settings (Frontmatter)

The frontmatter at the top of each `.md` file controls how that section is displayed:

```yaml
---
type: Features
theme: dark
---
```

### Common settings

| Setting | What it does |
|---------|-------------|
| `type:` | How this section is displayed (required) |
| `theme:` | Visual variant (e.g., `dark`, `light`) |
| `id:` | Override the section's anchor ID |
| `hidden:` | `true` hides the section: left out of the published site and of `uniweb dev`; `uniweb dev --hidden` shows it, marked |

### Type-specific settings

Each section type can accept its own settings. For example:

```yaml
---
type: Hero
theme: gradient
---
```

What settings are available depends entirely on the section type. The best way to find out:

1. **Look at the template examples** — the `.md` files that came with your site use the most common settings
2. **Check your template's documentation** — it describes what each type supports
3. **Ask your developer** — they know what settings are available
4. **Experiment** — try different values and see what changes in the preview

### Background settings

Any section can have a background image or video. The simplest way is to provide a URL:

```yaml
---
type: Hero
theme: dark
background: /images/hero.jpg
---
```

The site automatically detects whether the URL is an image or video (by file extension).

For more control, use the full syntax with an overlay to keep text readable:

```yaml
---
type: Hero
theme: dark
background:
  image:
    src: /images/hero.jpg
    position: center top
  overlay:
    enabled: true
    type: dark
    opacity: 0.5
---
```

**Video backgrounds** work the same way:

```yaml
---
type: Hero
theme: dark
background:
  video:
    src: /videos/hero.mp4
    poster: /images/hero-poster.jpg
  overlay:
    enabled: true
    type: dark
    opacity: 0.5
---
```

- Video backgrounds automatically show a still image for users who prefer reduced motion.
- The poster image shows while the video loads.

**Overlays** add a semi-transparent layer between the background and your content, making text easier to read over busy images. Use `type: dark` for light text on dark overlay, or `type: light` for dark text on light overlay. Adjust `opacity` (0 to 1) to control how strong the overlay is.

An overlay can also fade, dark where the text is and clear where the picture should show:

```yaml
---
type: Hero
theme: dark
background:
  image: /images/team.jpg
  overlay:
    enabled: true
    opacity: 1                     # draw the colors as written
    gradient:
      angle: 90                    # direction in degrees: 90 runs left to right, 180 top to bottom
      start: neutral-950/80        # the color where it starts: a palette shade at 80%
      startPosition: 0             # where that color is, in percent
      end: transparent             # the color where it ends
      endPosition: 60
---
```

Every field of `gradient` is optional: without them it runs top to bottom, from 70% black to transparent. `opacity` applies to the whole gradient too, and is 0.5 when left out, so give `opacity: 1` to draw the colors as written. An overlay is drawn only with `enabled: true`.

> **Note:** A few section types may render their own background (for example, sections with special visual effects). In those cases, the section type's built-in background takes priority. Your template's documentation will mention this if it applies.

---

## Tips and Common Mistakes

### Content is ingredients, not layout

You provide the content — titles, paragraphs, images, links, icons. The section type decides how to arrange and style them. You don't need to control sizes, positions, or colors. Just focus on *what* you want to say.

### Items come from headings after content, not heading level

```markdown
<!-- WRONG assumption: "H3 always creates items" -->
### This is actually the title (it's the first heading)

<!-- CORRECT understanding: items start when a heading appears after content -->
# Title

Some content here.

### This starts an item (heading after content)
### This starts another item
```

### Heading levels are semantic, not visual

Don't choose heading levels for size. `#` vs `##` vs `###` — the visual size is controlled by the section type. Use headings to create the right *structure* (title, subtitle, items).

### You don't need to fill everything

If your section doesn't have images, that's fine. If it doesn't have links, that's fine too. Sections gracefully handle whatever you provide — a section with just a title is perfectly valid.

---

## What's Next?

- **[Recipes](./recipes.md)** — Copy-paste solutions for common content patterns
- **[Working with Records](./collections.md)** — Manage repeating content like blog posts or team members
- **[Translating Your Site](./translating.md)** — Add multiple languages
- **[Linking](./linking.md)** — Stable internal links with the `page:` protocol
- **[Search](./search.md)** — Adding search to your site
