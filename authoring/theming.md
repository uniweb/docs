---
description: "Customize a site's colors, fonts, dark mode and section themes in theme.yml, with no code."
---

# Theming Your Uniweb Site

This guide shows you how to customize your site's visual identity — colors, fonts, dark mode, and more. Everything happens in one file: `theme.yml`.

No coding required. You edit a configuration file, and the site generates all the colors and styles automatically.

---

## Where Theming Lives

Your site folder has a `theme.yml` file:

```
site/
├── pages/
├── site.yml
└── theme.yml          ← your site's visual identity
```

This file controls how your site looks. The template you chose provides the structure and layout — `theme.yml` lets you make it yours.

---

## Your Brand Colors

The simplest thing you can do is set your brand color:

```yaml
colors:
  primary: "#3b82f6"
```

That single line generates a complete color palette — eleven shades from very light to very dark — that your entire site uses for buttons, links, accents, and highlights.

> **Keep the quotes.** In YAML a `#` after a space starts a comment, so `primary: #3b82f6` without quotes leaves `primary` empty. The same goes for any value with a color inside it, such as a section's background gradient: quote the whole value. The build warns when it notices one.

You can add more colors:

```yaml
colors:
  primary: "#3b82f6"      # Your main brand color
  secondary: "#64748b"    # A supporting color
  accent: "#8b5cf6"       # For highlights or calls to action
  neutral: "#78716c"      # Grays for text, borders, backgrounds
```

Each color you define generates its own set of shades. You just pick the base color — the site does the rest.

### How to pick colors

You only need to provide one hex color per palette. A good starting point:

- **primary** — your brand's main color (used for buttons, links, key accents)
- **neutral** — a gray tone for text, borders, and backgrounds
- **secondary** or **accent** — optional supporting colors

If you leave **accent** out, it becomes your primary color. Set it only when your brand genuinely has a second voice — a highlight color distinct from the main one.

If you're not sure what hex codes to use, tools like [Coolors](https://coolors.co/) or [Realtime Colors](https://www.realtimecolors.com/) can help you explore palettes.

### How your color becomes a palette

When you set `primary: "#E35D25"`, the build generates 11 shades from that color. **Shade 500 is your exact input color.** Lighter shades (50–400) go above it, darker shades (600–950) go below, distributed proportionally to maintain a smooth scale.

Buttons and links start from shade **600** (not 500), which reads with white text for most colors. If you set a medium-bright color like orange, buttons will be noticeably darker than your brand color. See below for how to control this.

The theme also checks that every text color can be read on what it sits on, and adjusts one that can't, by as little as it takes: a pale link gets a little darker, and white text on a yellow button becomes near-black.

### Matching your brand color on buttons

By default, buttons use shade 600. To use your exact brand color on buttons:

```yaml
colors:
  primary: "#E35D25"

contexts:
  light:
    primary: primary-500         # Your exact color on buttons
    primary-hover: primary-600   # Darker shade on hover
```

On a bright color (orange, yellow, light green), white text can't be read at shade 500, so the theme gives these buttons near-black text. To keep white text anyway, add `primary-foreground: white` under `light:`, and check that your buttons are still readable.

### Fixed lightness mode

If you prefer shades generated at fixed lightness levels (the palette won't include your exact color at shade 500, but the scale is anchored to standardized lightness values):

```yaml
colors:
  primary:
    base: "#E35D25"
    exactMatch: false
```

### Shade generation modes

You can control how shades are generated:

```yaml
colors:
  primary:
    base: "#3b82f6"
    mode: natural
```

| Mode | Effect | Best for |
|------|--------|----------|
| `fixed` | Consistent hue across all shades | Design systems, corporate sites |
| `natural` | Subtle hue shifts that feel organic | Artistic, editorial sites |
| `vivid` | Maximum color intensity | Bold marketing, gaming sites |

The default is `fixed`. Most sites don't need to change this.

### Providing your own shades

If you have a specific palette from a designer, you can provide all the shades yourself:

```yaml
colors:
  brand:
    50: "#fef2f2"
    100: "#fee2e2"
    200: "#fecaca"
    300: "#fca5a5"
    400: "#f87171"
    500: "#ef4444"
    600: "#dc2626"
    700: "#b91c1c"
    800: "#991b1b"
    900: "#7f1d1d"
    950: "#450a0a"
```

---

## Fonts

Set the fonts your site uses:

```yaml
fonts:
  body: "Inter, system-ui, sans-serif"
  heading: "Poppins, system-ui, sans-serif"
  code: "Fira Code, monospace"
```

| Font type | Where it's used |
|-----------|----------------|
| `body` | Paragraphs, general text |
| `heading` | Titles, subtitles, headings |
| `code` | Code blocks, technical text |

> **Foundations can differ.** The `body` / `heading` / `code` settings above work with most foundations. A foundation designed around a richer type system may also expose its **own named font settings** (an editorial `serif`, a display face) — you'll see them among your theme settings, alongside a description of each. Set those by name in the `fonts:` block, the same as the built-in roles, and load the family the same way, shown below. (If you have `mono` from an older setup, rename it to `code`.)

### Loading web fonts

A font loads in one of two ways, and each suits a moment: a font service's stylesheet while you choose your fonts, and the font files served from your own site once you have.

While you choose, name a stylesheet from Google Fonts or another font service. Trying a family takes one line:

```yaml
fonts:
  body: "Inter, system-ui, sans-serif"
  heading: "Poppins, system-ui, sans-serif"

  import:
    - url: "https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700"
    - url: "https://fonts.googleapis.com/css2?family=Poppins:wght@600;700"
```

List the weights your design uses. A page downloads only the ones it draws text in. Your pages also get preconnect hints, so the browser starts connecting to the font service early, and several Google Fonts imports go out as one request.

### Self-hosting the fonts you chose

Once you've chosen, put the font files in your site's `public/fonts/` folder and declare them with `faces:` in place of the import:

```yaml
fonts:
  body: "Inter, system-ui, sans-serif"
  heading: "Poppins, system-ui, sans-serif"

  faces:
    - { family: Inter, src: /fonts/inter-latin.woff2, weight: "400 700" }
    - { family: Poppins, src: /fonts/poppins-600.woff2, weight: 600 }
    - { family: Poppins, src: /fonts/poppins-700.woff2, weight: 700 }
```

The files then come from your site, and the browser asks for them as soon as it reads a page. With an import, it first fetches the font service's stylesheet, which names the files only once it arrives, so on a first visit your text takes its font later. Visitors' browsers don't contact the font service at all, and this is also how you load a font no service offers, such as one you licensed.

Each face needs a `family` (matching the name you use in `body`/`heading`/`code` or any font your foundation offers), a `src` path (from your site root — a file at `public/fonts/x.woff2` is referenced as `/fonts/x.woff2`), and a `weight` (400 if you leave it out). A variable font draws a range of weights from one file, so its face gives the range, as Inter's does above. The `@font-face` rules are written for you, and each file is preloaded. A face whose family none of your fonts use is skipped automatically, so it's fine to keep a shared list.

Every face is preloaded on every page, so list the faces your pages use, and choose files that hold all the letters your languages need. [Site Theming → Self-hosted fonts](../reference/site-theming.md#self-hosted-fonts) says how to take the files Google Fonts serves, and what a face's file decides.

### Using system fonts

If you don't specify fonts, the site uses the visitor's system fonts — which load instantly and look native to each operating system. This is a perfectly good choice:

```yaml
fonts:
  body: "system-ui, sans-serif"
  heading: "system-ui, sans-serif"
```

---

## Section Themes

Individual sections on your pages can use different color schemes. You set this in the section's frontmatter with the `theme:` setting:

```markdown
---
type: Hero
theme: dark
---

# Welcome to Our Site
```

Three themes are available by default:

| Theme | Background | Text | Typical use |
|-------|------------|------|-------------|
| `light` | White | Dark | A light band, in either appearance |
| `medium` | Light gray, and a step off the page in dark mode | Dark, and light in dark mode | Alternating sections for visual rhythm |
| `dark` | Dark | White | Hero banners, footers, calls to action, in either appearance |

You don't need to set `theme:` on every section: one without it follows the site, light or dark. Use `medium` to alternate bands, since it follows the visitor's choice too, and `dark` for contrast. Each theme brings its own card, border and link colors, so what sits on the band stays readable.

### Customizing themes

You can change what colors each theme uses:

```yaml
contexts:
  light:
    section: white
    body: neutral-900
    subtle: neutral-500
    border: neutral-200

  medium:
    section: neutral-100
    body: neutral-900
    subtle: neutral-600
    border: neutral-300

  dark:
    section: neutral-900
    body: white
    subtle: neutral-400
    border: neutral-700
```

The tokens (`section`, `body`, `subtle`, `border`) are semantic — they describe the *role* of the color, not a specific value. When a section uses `theme: dark`, all its colors automatically switch to the dark context values.

| Token | What it controls |
|-------|-----------------|
| `section` | Section background |
| `body` | Main text color |
| `subtle` | Secondary text (subtitles, captions) |
| `link` | Link color |
| `accent` | Accent color (callouts, highlights) |
| `border` | Border color |

The values reference your color palettes. For example, `neutral-900` means shade 900 of your neutral color. You can also use `white`, `black`, or any palette shade you've defined.

`medium` has a second version for dark mode, one step off the dark page. Change it with `dark:` inside `medium`:

```yaml
contexts:
  medium:
    section: neutral-100
    dark: { section: neutral-800 }
```

### Themes of your own

Name a theme of your own under `contexts:`, such as a band in your brand's tint, and give it `dark:` so it follows dark mode too. It starts from your `light` theme, and from your `dark` one for its dark version, so you set only what differs:

```yaml
contexts:
  brand:
    section: primary-50
    card: white
    border: primary-100
    dark: { section: primary-950, card: primary-900, border: primary-800 }
```

A section picks it as it picks any theme: `theme: brand`. Without `dark:`, it keeps its light colors in dark mode too, as a section pinned to `light` does.

---

## Dark Mode

You can let visitors switch between light and dark appearances:

```yaml
appearance:
  default: light
  allowToggle: true
  respectSystemPreference: true
  schemes: [light, dark]
```

| Setting | What it does |
|---------|-------------|
| `default` | The fallback appearance (`light`, `dark`, or `system`) |
| `allowToggle` | Whether visitors can switch between light and dark |
| `respectSystemPreference` | Follow the visitor's operating system setting (defaults to on) |
| `schemes` | Which appearances are available |

### Simple options

For simpler setups, you can use a shorthand:

```yaml
appearance: light     # Always light, no toggle
appearance: dark      # Always dark, no toggle
appearance: system    # Follow the visitor's system setting
```

### Which appearance a visitor actually gets

Your site **has dark mode** whenever it offers a toggle, defaults to `dark` or `system`, or lists `dark` in `schemes:`. Any one of those is enough — you don't have to set all four.

Once it does, the appearance is chosen in this order:

1. **A choice the visitor made before** on your site — remembered across visits.
2. **Their operating system setting** — unless you set `respectSystemPreference: false`.
3. **Your `default:`**.

So `default: light` is a *fallback*, not a guarantee: a visitor whose computer is set to dark still gets dark on their first visit. If you want the site to always open light regardless, say so explicitly:

```yaml
appearance:
  default: light
  allowToggle: true
  respectSystemPreference: false   # ignore the OS; always start light
```

| Goal | `theme.yml` |
|---|---|
| Always light, no switch | `appearance: light` |
| Always dark, no switch | `appearance: dark` |
| Toggle, follow the OS on first visit | `appearance: { default: system, allowToggle: true }` |
| Toggle, but always start light | `appearance: { default: light, allowToggle: true, respectSystemPreference: false }` |

### How dark mode works

When dark mode is active, a section that leaves `theme:` unset turns dark, and a `medium` section, or one on a theme of your own with `dark:`, takes its dark version. You don't need to create separate content for dark mode — the same sections look appropriate in both appearances.

A section that pins `theme: dark` stays dark in either appearance — which is how a light site can carry one dramatic dark band without fighting the toggle — and one that pins `theme: light` stays light.

Your foundation supplies the toggle button itself. Most show a sun/moon button in the header when `allowToggle` is enabled — see [rendering a toggle](../reference/site-theming.md#rendering-a-toggle) if you're building one.

---

## Page Background

By default, the page background is the sections' own color (`var(--section)`), so it follows dark mode. Many designs use a tinted background — a light gray, a warm off-white, or a subtle color wash. Set it in `theme.yml`:

```yaml
background: var(--neutral-100)
```

This accepts any CSS background value:

```yaml
# Solid color
background: "#f8f9fa"

# Theme variable
background: var(--neutral-100)

# Gradient
background: linear-gradient(180deg, white, var(--neutral-50))
```

The page background shows through between sections and behind sections that use the default light theme. Sections with their own `theme:` or `background:` in frontmatter render on top of it.

---

## Inline Text Styles

You can define named styles for inline text — accent colors, highlights, callouts — so content authors can use them without knowing CSS:

```yaml
inline:
  highlight:
    background: var(--primary-100)
    color: var(--primary-900)
  legal:
    font-size: 0.85em
    color: var(--subtle)
```

Content authors use them with bracket syntax:

```markdown
Get [real-time data]{accent} from our [secure API]{muted}.

This is [important]{callout} — please read carefully.

The [key finding]{highlight} was confirmed by three studies.
```

Each name you define becomes available as an inline style. Because the values can reference theme variables (like `var(--accent)`, `var(--link)`), the styles adapt automatically when you change your brand colors or when text appears inside a dark section.

Three inline styles are provided by default: `accent` and `callout` (both accent-colored emphasis) and `muted` (de-emphasized text). You can add your own, or adjust a built-in one.

A style can't take the name `underline`, `sup` or `sub`: `[x]{underline}`, `[2]{sup}` and `[2]{sub}` are formatting of their own, so a style by one of those names is left out, and the build says so.

### Adjusting a built-in style

Overrides merge **property by property**, like everything else in `theme.yml`. Declare only what differs — the rest of the default stays:

```yaml
inline:
  accent:
    font-weight: inherit   # keeps the default accent color
```

To *remove* a property the default sets rather than change it, give it a neutral CSS value — `inherit` to follow the surrounding text, or `initial` / `unset`:

```yaml
inline:
  accent:
    color: var(--code)
    font-weight: initial   # this style is not bold
```

---

## Code Block Colors

If your site displays code examples, you can customize how they look:

```yaml
code:
  background: "#1e1e2e"
  foreground: "#cdd6f4"
  keyword: "#cba6f7"
  string: "#a6e3a1"
  number: "#fab387"
  comment: "#6c7086"
  function: "#89b4fa"
  variable: "#f5e0dc"
  operator: "#89dceb"
  type: "#f9e2af"
  tag: "#89b4fa"
  attribute: "#f9e2af"
```

If you don't customize this, the site uses a dark theme that's easy on the eyes. Most sites don't need to change code colors unless they have specific brand requirements.

---

## Template Settings

Your template may define additional settings you can customize — like header height, content width, or section spacing. These appear under `vars:` in `theme.yml`:

```yaml
vars:
  header-height: 5rem
  max-content-width: 72rem
  section-padding-y: clamp(3rem, 5vw, 5rem)
```

What settings are available depends entirely on your template. Check your template's documentation or look at the comments in the `theme.yml` file that came with your site.

Many templates share some of these settings, with the same names and choices: `shape` sets how round corners are, from `0` (square) to `2` (round); `depth` how strong shadows are; `space` how much room sections leave; `type-headings`, `type-weight` and `type-letters` the size, weight and letter-spacing of headings; and `type-lines` the space between lines. A template that offers them reads them the same way, so what you learn with one carries over to the next. Every choice: [Standard look variables](../reference/foundation-config.md#standard-look-variables).

---

## Component-Specific Settings

Some section types define their own customizable settings — like card spacing or border radius. These work similarly to template settings but apply only to that section.

Override them in the section's frontmatter with `vars:`:

```yaml
---
type: PricingTable
vars:
  card-gap: 2rem
  card-radius: 0.75rem
---
```

These become CSS variables scoped to that section. The component's styles reference them — you just provide the values.

What settings are available depends on the component. Check the component's documentation or look at its `meta.js` file for the `vars` field.

---

## Complete Example

Here's a full `theme.yml` showing all the options together:

```yaml
# Brand colors
colors:
  primary: "#0066cc"
  secondary: "#475569"
  accent: "#dc2626"
  neutral: "#78716c"

# Page background
background: var(--neutral-100)

# Section color contexts
contexts:
  light:
    section: white
    body: neutral-900
    link: primary-600
  dark:
    section: primary-900
    body: white
    link: primary-300

# Typography
fonts:
  body: "Inter, sans-serif"
  heading: "Inter, sans-serif"
  import:
    - url: "https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700"

# Inline text styles
inline:
  accent:
    color: var(--link)
    font-weight: 600
  callout:
    color: var(--accent)
    font-weight: 600
  highlight:
    background: var(--primary-100)
    color: var(--primary-900)

# Dark mode support
appearance:
  default: light
  allowToggle: true
  respectSystemPreference: true
  schemes: [light, dark]

# Template settings
vars:
  header-height: 4.5rem
  max-content-width: 76rem
```

---

## Tips

### Start simple

You don't need to fill in everything. A `theme.yml` with just a primary color is enough:

```yaml
colors:
  primary: "#3b82f6"
```

The site has sensible defaults for everything else. Add more customization as you need it.

### Use the preview

The best way to see how your changes look is to run the site locally with `pnpm dev` and edit `theme.yml`. Changes take effect when you refresh the page.

### Colors affect the whole site

When you change your primary color, every button, link, and accent on the site updates automatically. That's the point — you set the brand once, and the entire site follows.

### Section themes create rhythm

Alternating between `light` and `medium` (or adding a `dark` hero at the top) creates visual variety without changing your content:

```markdown
<!-- 1-hero.md -->
---
type: Hero
theme: dark
---

<!-- 2-features.md -->
---
type: Features
---

<!-- 3-testimonials.md -->
---
type: Testimonials
theme: medium
---

<!-- 4-cta.md -->
---
type: CTA
theme: dark
---
```

### Don't fight the template

If something doesn't look right, it's usually better to adjust your colors and fonts than to try to override the template's design decisions. The template was designed to work well with the theming system — let it do its job.

---

## What's Next?

- **[Writing Content](./writing-content.md)** — How to write content for sections
- **[Translating Your Site](./translating.md)** — Add multiple languages
- **[Recipes](./recipes.md)** — Copy-paste solutions for common patterns
