---
description: "Reference for theme.yml: color palettes, section contexts, typography, light and dark appearance, foundation variables and Tailwind."
---

# Site Theming

Customize your site's colors, typography, and appearance through a `theme.yml` file. The theming system generates CSS custom properties at build time, enabling consistent branding across all components.

## Quick Start

Create `site/theme.yml`:

```yaml
colors:
  primary: "#3b82f6"
  secondary: "#64748b"
```

That's it. Your site now has a complete color palette with 11 shades for each color, semantic tokens that adapt per-section, and Tailwind utility classes like `bg-primary-500` and `text-heading` ready to use.

## How It Works

1. **You define colors** in `theme.yml` (one hex value per palette)
2. **Build generates CSS** — 11 perceptually-uniform shades per color (OKLCH), semantic tokens for light/medium/dark contexts, font variables
3. **CSS is injected** into `<head>` at runtime (works with SSG — zero FOUC)
4. **Content authors control sections** — `theme: dark` in frontmatter applies a context class, and all semantic tokens resolve accordingly

The key insight: **components don't manage their own colors**. They use semantic tokens (`text-heading`, `bg-section`, `border-border`) that resolve differently depending on the section's context. A content author writes `theme: dark` on a hero section, and every component inside it automatically gets light text on a dark background — no conditional logic in the component.

## What You Author vs What the Build Derives

`theme.yml` holds only **authored** values — your inputs. Everything else (the 11-shade
palettes, the full semantic-token set per context, the generated CSS) is **derived** by the
build from those inputs. You never write shade ramps or CSS variables by hand, and you never
need to store them anywhere — they're recomputed on every build.

This distinction matters if you ever read or generate a theme programmatically (a theme editor,
a migration script, a preview tool): **persist only the authored keys; recompute the rest.**
Storing derived shades or CSS variables alongside the authored values is redundant and drifts
the moment a color changes.

### Authored keys (what lives in `theme.yml`)

Every key is optional — an empty `theme.yml` (or none) yields an all-defaults theme.

| Key | Shape | Notes |
|-----|-------|-------|
| `colors` | **Flat** — `{ primary, secondary, accent, neutral }` | **One set for the whole site**, not per-context. A hex string, a `{ base, mode }` object, a full shade object, or (for `neutral`) a preset name. |
| `contexts` | **Sparse** — `{ light?, medium?, dark? }` | Semantic-**token** overrides only (e.g. `link: primary-500`), never base colors. Omit entirely to accept all defaults; list only the tokens you change. |
| `fonts` | `{ body?, heading?, code?, import?, faces? }` | Font-family strings by role + optional `import`/`faces`. Also takes foundation-declared roles by name. |
| `appearance` | string or `{ default, allowToggle, respectSystemPreference, schemes? }` | Site-wide light/dark scheme. |
| `inline` | `{ accent?, callout?, muted?, … }` | Inline text-style definitions; merged over framework defaults property by property. |
| `vars` | `{ <name>: value \| { light, dark } }` | **Foundation** variable overrides (e.g. `header-height`) — a separate concept from color palettes. |
| `code` | `{ background, foreground, keyword, … }` | Syntax-highlighting colors. |
| `background` | a color in the theme's words, a CSS value, or `{ light, dark }` | The page behind the sections; `section` when unset. |

### Derived at build time (never authored, never stored)

| Derived output | Computed from | Where it appears |
|----------------|---------------|------------------|
| **Palette shades** — `--primary-50 … --primary-950` (× every color) | `colors` (11-shade OKLCH generation) | CSS variables + Tailwind classes |
| **Full context token set** — every semantic token per `light`/`medium`/`dark` | framework defaults ⊕ your sparse `contexts` overrides | `.context-*` CSS classes |
| **The theme CSS string** | all of the above | injected into `<head>` at runtime |

So base `colors` are **flat and global**; `contexts` sit **on top** as token overrides that
reference the palettes (`link: primary-600` → `var(--primary-600)`). There is no per-context
base-color layer, and the palette/CSS variables are outputs, not inputs.

> **Reading a theme in code?** Import the same derivation the build uses from `@uniweb/theming`
> (`generatePalettes(colors)` for shade ramps, `buildTheme(themeYml)` for the fully-merged
> config + CSS) rather than re-implementing shade math. That keeps any tool you build in lockstep
> with what the site actually renders.

## Color Palettes

Define brand colors with a single hex value — shades are auto-generated:

```yaml
colors:
  primary: "#3b82f6"      # Main brand color
  secondary: "#64748b"    # Supporting color
  accent: "#8b5cf6"       # Highlight color
  neutral: "#78716c"      # Text, backgrounds, borders
```

### Generated Shades

Each color generates 11 shades as CSS variables (`--primary-50` through `--primary-950`):

| Shade | Lightness | Use Case |
|-------|-----------|----------|
| 50 | 97% | Subtle backgrounds |
| 100 | 93% | Hover backgrounds |
| 200 | 87% | Active backgrounds |
| 300 | 78% | Borders |
| 400 | 68% | Placeholder text |
| 500 | (input) | **Your exact color** (shades redistribute around it) |
| 600 | 48% | **Primary buttons, links** (light context default) |
| 700 | 40% | Pressed states |
| 800 | 32% | Dark accents |
| 900 | 24% | Near-black |
| 950 | 14% | Darkest |

### Generation Modes

Control how shades are generated with the `mode` option:

```yaml
colors:
  primary:
    base: "#3b82f6"
    mode: natural     # 'fixed', 'natural', or 'vivid'
```

| Mode | Hue | Chroma | Best For |
|------|-----|--------|----------|
| `fixed` | Constant | Linear scaling | Design systems, accessibility |
| `natural` | Temperature-aware shifts | Bézier curve (1.1x boost) | Organic, artistic palettes |
| `vivid` | Subtle shifts | High boost (1.4x) | Bold marketing, gaming |

**Fixed (default)**: Predictable results with constant hue across all shades. Best for design systems where consistent contrast ratios matter.

**Natural**: Warmer colors (reds, oranges) shift cooler in light shades and warmer in dark shades. Cool colors do the opposite. Creates more organic-feeling palettes.

**Vivid**: Maximum saturation with dramatic chroma curves. Colors stay vibrant even at light and dark extremes.

### Exact Brand Color Matching

By default, shade 500 **is** your exact input color. The build redistributes surrounding shades proportionally to maintain a smooth, monotonic lightness scale.

To opt out and use fixed lightness values instead (shade 500 will be adjusted to lightness 55%, which may differ from your input):

```yaml
colors:
  primary:
    base: "#E35D25"
    exactMatch: false   # Use fixed lightness scale
```

### Using Your Brand Color on Buttons

Buttons and links in light contexts start from shade **600** (not 500), which reads with white text for most brand colors, and the theme adjusts any text color that wouldn't read on what it sits on ([Readable text](#readable-text)). To use your exact brand color on buttons, override the primary token:

```yaml
colors:
  primary: "#E35D25"

contexts:
  light:
    primary: primary-500         # Your exact color on buttons
    primary-hover: primary-600   # Darker shade on hover
```

On a bright brand color (orange, yellow, light green) white text doesn't reach WCAG's 4.5:1, so the theme gives these buttons near-black text. To choose the text yourself, set `primary-foreground` too: a token you set is drawn as you set it.

### Using Colors

Palette colors are available as both CSS variables and Tailwind classes.

**CSS variables** (short names, set by the build):
```css
.my-button {
  background: var(--primary-600);
  color: white;
}
.my-button:hover {
  background: var(--primary-700);
}
```

**Tailwind classes** (via `theme-tokens.css` bridge):
```jsx
<button className="bg-primary-600 hover:bg-primary-700 text-white">
  Click me
</button>
```

### Pre-defined Shade Objects

For precise control, provide your own shade values:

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

This is also how to match a design written in Tailwind's palette. A `neutral` preset (`slate`, `stone`, `zinc`, `gray`, `neutral`) is that family's shade 500, and its other shades are derived from it the way any color's are, so they are not Tailwind's: `slate`'s 900 comes out lighter and greyer than Tailwind's `slate-900`. To reproduce a Tailwind scale shade for shade, give its shades as above.

## Color Contexts

Contexts define semantic color tokens for different section backgrounds. Content authors apply them via the `theme` frontmatter parameter:

```markdown
---
type: Hero
theme: dark
---
```

### Default Contexts

Three contexts are available by default:

| Context | Background | Text | Use Case |
|---------|------------|------|----------|
| `light` | White | Dark gray | Default sections |
| `medium` | Light gray | Dark gray | Alternating sections |
| `dark` | Dark gray | White | Hero sections, footers |

### Semantic Tokens

Each context defines CSS variables that components use instead of hardcoded colors. Components using these tokens adapt automatically when a content author changes the section's `theme:` in frontmatter — no conditional logic needed.

**Text:**

| Token | Purpose | Tailwind Class |
|-------|---------|---------------|
| `--heading` | Heading text | `text-heading` |
| `--body` | Body text | `text-body` |
| `--subtle` | Secondary/hint text | `text-subtle` |

**Surfaces:**

| Token | Purpose | Tailwind Class |
|-------|---------|---------------|
| `--section` | Section background | `bg-section` |
| `--card` | Card/well background | `bg-card` |
| `--muted` | Hover/zebra background | `bg-muted` |

**Borders:**

| Token | Purpose | Tailwind Class |
|-------|---------|---------------|
| `--border` | Primary borders | `border-border` |
| `--border` + opacity | Subtle borders | `border-border/50` |
| `--ring` | Focus rings | `ring-ring` |

**Links:**

| Token | Purpose | Tailwind Class |
|-------|---------|---------------|
| `--link` | Link text | `text-link` |
| `--link-hover` | Link hover | `hover:text-link-hover` |

**Buttons:**

| Token | Purpose | Tailwind Class |
|-------|---------|---------------|
| `--primary` | Primary button background | `bg-primary` |
| `--primary-foreground` | Primary button text | `text-primary-foreground` |
| `--primary-hover` | Primary button hover | `hover:bg-primary-hover` |
| `--primary-border` | Primary button border | `border-primary-border` |
| `--secondary` | Secondary button background | `bg-secondary` |
| `--secondary-foreground` | Secondary button text | `text-secondary-foreground` |
| `--secondary-hover` | Secondary button hover | `hover:bg-secondary-hover` |
| `--secondary-border` | Secondary button border | `border-secondary-border` |

### Customizing Contexts

`light` and `dark` are the scheme's own two: a section pinning one keeps it in either scheme. `medium` follows the scheme: under a dark scheme it takes a version of its own, one step off the dark page (section neutral-900, card neutral-800, muted and border neutral-700), with the dark context's text and links.

Override semantic tokens per context:

```yaml
contexts:
  light:
    section: white
    link: primary-600
    border: neutral-200

  dark:
    section: primary-900           # Use primary color instead of neutral
    link: accent-300               # Use accent for links in dark sections
```

Palette references like `primary-600` resolve to `var(--primary-600)` automatically. Plain CSS values (`white`, `#hex`, `rgb(...)`, `var(...)`) pass through as-is.

`dark:` inside `medium` sets its version under a dark scheme:

```yaml
contexts:
  medium:
    section: neutral-100
    dark: { section: neutral-800 }
```

### Contexts of your own

A name under `contexts:` other than `light`, `medium` and `dark` is a context of the site's own, which a section picks by name (`theme: brand`). It is built on the site's `light` context, so it sets only what differs; `dark:` gives its version under a dark scheme, built on the site's `dark` context. Without `dark:` it keeps its light version in both schemes, as a section pinned to `light` does.

```yaml
contexts:
  brand:
    section: primary-50
    card: white
    border: primary-100
    dark: { section: primary-950, card: primary-900, border: primary-800 }
```

A context's name is lowercase letters, digits and dashes, starting with a letter; it becomes the section's class, `context-brand`. A component reads it with `useColorContext(block)`, which answers `'dark'` under the dark scheme for a context that has a dark version (and for `medium` there), and `'light'` otherwise.

### Context Value Mappings

The following table shows where each semantic token starts in each context. These defaults derive from the neutral and primary palettes set in `theme.yml`, and a text token that wouldn't read on its context's surfaces is moved until it does ([Readable text](#readable-text)):

| Token | `context-light` | `context-medium` | `context-dark` |
|-------|-----------------|-------------------|----------------|
| `--section` | neutral-50 | neutral-100 | neutral-950 |
| `--card` | neutral-100 | neutral-200 | neutral-800 |
| `--muted` | neutral-200 | neutral-300 | neutral-700 |
| `--body` | neutral-950 | neutral-950 | neutral-50 |
| `--subtle` | neutral-600 | neutral-700 | neutral-400 |
| `--heading` | neutral-900 | neutral-900 | white |
| `--link` | primary-600 | primary-600 | primary-400 |
| `--border` | neutral-200 | neutral-300 | neutral-700 |
| `--primary` | primary-600 | primary-600 | primary-500 |
| `--primary-foreground` | white | white | white |
| `--primary-hover` | primary-700 | primary-700 | primary-400 |
| `--primary-border` | transparent | transparent | transparent |
| `--secondary` | white | white | neutral-800 |
| `--secondary-foreground` | neutral-900 | neutral-900 | neutral-100 |
| `--secondary-hover` | neutral-100 | neutral-100 | neutral-700 |
| `--secondary-border` | neutral-300 | neutral-300 | neutral-600 |

Sites can override any of these mappings under the `contexts:` key (see above).

### Readable text

A palette places your color at shade 500 and spreads the other shades around it, so how light shade 600 is depends on the color you chose: a sky blue's 600 is much lighter than a navy's. No shade fixed in advance reads on every surface for every color, so the theme measures instead. Each text token of each context — `body`, `heading`, `subtle`, `link`, `link-hover` and the status colors — is checked against the surfaces it sits on, `section`, `card` and `muted` (and a status color against its own tint too), and where it doesn't reach the contrast WCAG AA asks of text, 4.5:1, it is mixed toward black or white by the least that reads, keeping its hue:

```css
/* The dark context's captions, with the default colors: neutral-400 reads at 3.2:1 on `muted` */
.context-dark {
  --subtle: color-mix(in oklch, var(--neutral-400) 69%, white);
}
```

The token still names its palette shade, so a section with a palette of its own (`theme: { colors }`) takes it along. A button's text is white or near-black, whichever reads on its fill and on its hover, and a fill moves only as far as its text needs. The accent is your exact color wherever it reads at 3:1 on the section, the contrast emphasis at display size needs.

A token that already reads is left as it is, and a token you set under `contexts:` is drawn as you set it. The theme is made when the site is built, and as a page renders on a host, so a site gets the adjustment at its next build or publish.

### A Section's Theme

A section's `theme:` is `theme.yml` for that one section — the same keys, scoped to it — plus the one thing only a section has: `mode`, the color context it pins.

```yaml
---
type: CTA
theme: dark          # the common case: pin the dark context
---
```

`theme: dark` is the shorthand for `theme: { mode: dark }`. Left out, the section follows the site: light under a light scheme, dark under a dark one.

The object form takes `theme.yml`'s keys:

```yaml
---
type: Hero
theme:
  mode: dark                  # light | medium | dark — leave it out to follow the site
  colors:                     # like theme.yml `colors` — a palette for this section
    primary: '#0a6'
  contexts:                   # like theme.yml `contexts` — token overrides per context
    dark: { link: primary-300 }
    light: { link: primary-700 }
  vars:                       # like theme.yml `vars` — the foundation's variables
    header-height: 5rem
  heading: neutral-100        # a token beside `mode` — this section's, in any context
---
```

| Key | Like `theme.yml`'s | What it does for the section |
|-----|--------------------|------------------------------|
| `mode` | — (a section's own) | Pins its color context |
| `colors` | `colors` | A palette, with shades generated as for the site (`--primary-500`, …) |
| `contexts` | `contexts` | Token overrides per context. A section pinned to `light` or `dark` uses its own context's; one that follows the site uses `light` under a light scheme and `dark` under a dark one; one pinned to a context that follows the scheme (`medium`, a site's own with `dark:`) uses its context's map under a light scheme and the `dark:` inside it under a dark one |
| `vars` | `vars` | The foundation's variables; a `{ light, dark }` value follows the context |
| any other key | — | A token in any context — the short form for a section with one context |

A context's own token beats one written beside `mode`. Framework applies all of it, scoped to the section — the tokens in effect in the section's context inline on the section, the palette, the per-context values and the variables in the page's stylesheet — and components don't need to know: they use `bg-primary`, `text-heading` and the other tokens and get the section's values.

A component's own CSS variables — the ones its `meta.js` declares in `vars:` — are set with the section's `vars:` key, beside `theme:`.

### Page Background

The page behind your sections. It defaults to `section`, the token the sections use, so the canvas matches what sits on it and follows the visitor's light/dark choice without you doing anything.

Set it when you want the page to differ from its sections. It takes what a section's background color takes:

```yaml
# theme.yml — one of:
background: muted          # a token: follows light and dark, as it does in a section
background: primary-50     # a palette shade, or neutral-900/40 with an opacity
background: linear-gradient(180deg, var(--section), var(--muted))   # any CSS value, an image's url() included
```

A token follows the scheme. A palette shade or a CSS color is the same in light and dark, so on a site with a dark scheme give the page one for each, as `vars` take one:

```yaml
background:
  light: primary-50
  dark: primary-950
```

The dark one is used only on a site with a dark scheme (*Appearance*, below).

**Why this exists as its own setting.** Sections paint themselves, so a page whose sections run the full width has no visible canvas at all. A layout with columns does: a documentation shell paints its rails and its article, and the space between them is the page.

### Section Backgrounds

A band of another color is a context, not a background: `theme: medium`, or a context of the site's own ([Contexts of your own](#contexts-of-your-own)), changes the section's color and the tokens of what sits on it, and follows the scheme. A background is media or art drawn behind the content, declared in frontmatter:

```yaml
---
type: CTA
theme: dark
background: primary-600
---
```

This gives the section a branded background with all the dark context's text and link colors. The runtime renders the background behind the component — the component doesn't need to know about it.

Its colors are written in the theme's words: a palette shade (`primary-600`, `neutral-900/40` with an opacity) or a semantic token (`section`, `card`, `muted`, `primary`…). A token follows the section's context and the scheme; a palette shade is the same in either scheme. A CSS value (`var(--…)`, a hex color, a CSS gradient) is drawn as written.

Background accepts several formats:

```yaml
# Solid color
background: primary-600            # or { color: primary-600 }

# Gradient: the ends in the theme's words, the angle in degrees
background:
  gradient: { start: primary-600, end: primary-800, angle: 135 }

# Image (shorthand — a path or URL is treated as an image)
background: /images/hero.jpg

# Image with overlay
background:
  image: /images/hero.jpg
  overlay: 0.5

# Video (autoplays muted, loops)
background:
  video: /videos/hero.mp4
```

Video backgrounds autoplay muted and loop. If you provide an `.mp4`, the runtime also tries `.webm` for better compression where supported.

### Named Backgrounds

A background used on many sections is defined once, in `theme.yml`, and picked by its name:

```yaml
# theme.yml
backgrounds:
  night:
    gradient: { start: primary-900, end: neutral-950, angle: 160 }
    theme: dark                    # the theme a section reads in, when it names none
  team: { image: /images/team.jpg, overlay: 0.4, theme: dark }
```

```yaml
---
type: Hero
background: night
---
```

A definition takes what `background:` takes, in the theme's words, so a rebrand changes every section that uses it; its `theme` saves writing `theme: dark` beside it. A section's own `theme:` wins over the surface. A name is lowercase letters, digits and dashes, and never a token or a palette shade, so it can't shadow a color. A foundation may offer backgrounds by name too, its own CSS art included ([foundation configuration](./foundation-config.md#named-backgrounds)); the site's definition of the same name wins. The visual editor can list both.

## Typography

Configure font families and imports:

```yaml
fonts:
  body: "Inter, system-ui, sans-serif"
  heading: "Poppins, system-ui, sans-serif"
  code: "Fira Code, monospace"

  import:
    - url: "https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700"
    - url: "https://fonts.googleapis.com/css2?family=Poppins:wght@600;700"
```

The framework wires these three roles onto elements for you: `body` → `body`, `heading` → `h1, h2, h3`, `code` → `code, pre, kbd, samp`. (`code` was formerly named `mono`; rename any `fonts.mono` to `fonts.code` — it is no longer an alias.)

When font imports are present, each page's `<head>` links the stylesheet for each import, preceded by a `<link rel="preconnect">` for its origin so the DNS/TLS handshake overlaps the stylesheet request rather than following it. Multiple Google Fonts imports are merged into a single `css2` request, and Google gets a second preconnect for `fonts.gstatic.com` (where the font files themselves are served, separate from the CSS endpoint).

From a Google Fonts import, only the families your font roles use are requested: a family no role names is left out of the request, and an import left with none is dropped. Another provider's stylesheet is linked as written.

An import is the quick way to try fonts, since a family takes one line. Once you've chosen, serving the files from your site gets text into its font sooner on a first visit: see [Self-hosted fonts](#self-hosted-fonts).

Generated CSS variables:

```css
:root {
  --font-body: Inter, system-ui, sans-serif;
  --font-heading: Poppins, system-ui, sans-serif;
  --font-code: Fira Code, monospace;
}
```

Foundations may also expose additional typefaces of their own (an editorial `font-serif`, a display face) as font variables. Set those under `vars:` and load the family with `import` / `faces` exactly as above — see the foundation's theme settings for the names it offers.

### Self-hosted fonts

Once you've chosen your fonts, serve their files from your own site: place them under `site/public/fonts/` and declare a face for each, in place of the import. The browser then asks for each file as soon as it reads a page, where an import makes it fetch the font service's stylesheet first, which names the files only once it arrives. Visitors' browsers don't contact a font service, and a font no service offers, such as one you licensed, loads the same way:

```yaml
fonts:
  heading: "Söhne, sans-serif"

  faces:
    - { family: "Söhne", src: /fonts/soehne-bold.woff2, weight: 700, style: normal }
    - { family: "Söhne", src: /fonts/soehne-regular.woff2, weight: 400, style: normal }
```

| Field | Required | Notes |
|---|---|---|
| `family` | yes | Must match the name referenced by a font role (`body`/`heading`/`code`, or a foundation font var) |
| `src` | yes | Path from the site root (`public/fonts/x.woff2` → `/fonts/x.woff2`) |
| `weight` | no | Defaults to `400` |
| `style` | no | Defaults to `normal` |
| `format` | no | Inferred from the file extension (`.woff2` → `woff2`) |

Each face becomes an `@font-face` rule in the theme's CSS and a `<link rel="preload">` hint in each page's `<head>`, and **any face whose family no font role references is left out** — an unused face costs nothing. Consequently a `faces:` block with no matching role (`body`/`heading`/`code`, or a foundation font var) produces no CSS at all.

Write `src` as a path from the site root even when the site is deployed under a subdirectory (`base: /docs/`, a GitHub Pages project site). The base is prefixed for you, so the same `theme.yml` works at the root and under a prefix. A `src` that is already absolute (`https://…`, `//…`) is left alone.

A site you publish with Uniweb gets the same fonts: `uniweb push` uploads each face's file with the site's other media, and the published pages load it from wherever the host serves that media.

#### What a face's file decides

- **The letters it draws.** A face has no `unicode-range`, so its one file serves every character in its family, and a letter the file lacks is drawn in the next font of the role's stack. Choose a file that holds every letter your site's languages use. When Google Fonts splits those across its files (Polish or Czech need `latin-ext` as well as `latin`, Russian needs `cyrillic`), use a WOFF2 file from the font's own release, which holds them all in a larger file, or keep that family in `import:`.
- **When it downloads.** Every face is preloaded on every page, so each is a download on a first visit, whether the page draws it or not: a code font on pages with no code, an italic on pages with none. With an import, a page downloads only what it draws. List the faces your pages use, and leave a family that only a few pages use in `import:`.

#### Taking the files from Google Fonts

The files Google Fonts serves are the ones an import loads, so a family moved to `faces:` is drawn from the same files:

1. **Read Google's stylesheet as a browser does.** Open the import's URL in a browser, or fetch it with a browser's `User-Agent` (other clients are sent TrueType files rather than WOFF2). For a variable family, ask for its weights as a range:

   ```bash
   curl -A "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/142.0.0.0 Safari/537.36" \
     "https://fonts.googleapis.com/css2?family=Inter:wght@400..700&display=swap"
   ```

2. **Pick the files for your languages.** The stylesheet has an `@font-face` block for each subset of the family, named in a comment (`/* latin */`, `/* latin-ext */`, `/* cyrillic */` …), with the characters it covers in its `unicode-range`. `latin` holds English and most Western European languages, such as French, Spanish, German, Italian and Portuguese. Download the `.woff2` of the subset that holds your languages' letters into `public/fonts/`; when they need more than one, see *The letters it draws* above.
3. **Write a face for each file,** with the `weight` its block gives: `400 700` for a variable family, which draws every weight in that range from one file, or one weight for a family with a file per weight, such as Poppins. An italic is a file of its own, with `style: italic`.
4. **Keep each family's licence beside its files.** The family's page on Google Fonts names it; most are the SIL Open Font License.
5. **Take the family out of `import:`,** then check your pages: the browser's developer tools show which font each element is drawn in.

### Fonts beyond the three roles

A design sometimes needs a typeface beyond `body`/`heading`/`code` — an editorial serif for pull-quotes, a display face for a hero. A foundation declares these as **font roles** of its own (a `type: 'font'` variable; see [Foundation Variables](#foundation-variables)). You set them exactly like the built-in roles — by name in the `fonts:` block:

```yaml
# site/theme.yml
fonts:
  serif: "Fraunces, Georgia, serif"   # a foundation-declared role, set by name
  import:
    - url: "https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,400;9..144,600"
```

The family loads and applies wherever the foundation wired it. (`vars: { font-serif: … }` sets the same role — `serif` and `font-serif` are one font var; the `font-` spelling is the one Tailwind's `font-serif` utility reads. A custom name like `font-display` with no built-in utility is referenced by the foundation with `var(--font-display)`.)

The three built-in roles are themselves just **defaults** — a foundation can retarget which elements a role paints (its `applyTo`) or add roles — so the fonts a given foundation exposes are part of its theme surface. Set whatever roles it offers in `fonts:` by name.

### Long-form text

Articles, documentation and other long-form text read their size and rhythm from `vars:`, when the foundation styles them with kit's prose stylesheet:

```yaml
# site/theme.yml
vars:
  prose-size: 1.0625rem   # the reading size (1rem); larger and smaller text scale from it
  prose-leading: 1.7      # line height
  prose-measure: 70ch     # line length (65ch)
  prose-flow: 1.4em       # space between paragraphs and lists
  prose-h2: 1.6em         # a heading's size, relative to the text — prose-h1 … prose-h4
```

Leave one out and the foundation's design decides it: each text size a component uses keeps its own line height, spacing and heading sizes until you set them. Colors need no setting here — long-form text takes the section's colors from your theme, light and dark alike.

Write each with its unit, as above — `prose-flow: 1.5` is not a length, and a value the browser cannot read is dropped without a word: the spacing goes to nothing. `prose-measure` reaches text the foundation leaves at a line length; a component that fills its column sets its own width, and there it changes nothing.

## Code Block Syntax Highlighting

Code blocks in markdown are syntax-highlighted with [Shiki](https://shiki.style). Sixty-five themes ship in the box, so the usual answer is to name one:

```yaml
code: dracula
```

That is the whole setting. Some of what is available: `github-light`, `github-dark`, `dracula`, `nord`, `catppuccin-latte`, `catppuccin-mocha`, `tokyo-night`, `one-dark-pro`, `ayu-dark`, `vitesse-light`, `vitesse-dark`, `solarized-light`, `solarized-dark`, `monokai`, `min-light`, `min-dark`. The full list is [Shiki's theme catalogue](https://shiki.style/themes).

### Following light and dark

Name a theme per scheme and listings switch with the visitor's choice:

```yaml
code:
  light: github-light
  dark: github-dark
```

Give only one side and both use it — which is what you want when code should stay dark on a light page, the way a terminal does.

### Adjusting a theme

Any of the colours below, set alongside `theme:`, override that part of it. "That theme, on my own surface" is the common case:

```yaml
code:
  theme: github-dark
  background: '#0D0D0D'    # the site's own terminal surface
```

Omit `theme:` and the overrides apply to the default (`github-dark`). The default draws its comments lighter than github-dark does (`#8b949e`), so they read against its ground: 4.7:1, where github-dark's own grey is 3:1, under the 4.5:1 that WCAG AA asks of text. Set `comment` to choose another.

Each side of a pair takes the same adjustments:

```yaml
code:
  light: { theme: github-light, background: '#FFFDF9' }
  dark: { theme: github-dark, background: '#0D0D0D' }
```

### Naming every colour

The full set, for a site that wants to hand-pick. Anything left out keeps the base theme's value — you never have to specify all of them:

```yaml
code:
  theme: github-dark        # optional base; omit for the default
  background: '#1e1e2e'     # the block's surface
  foreground: '#cdd6f4'     # text with no more specific colour

  comment: '#6c7086'
  string: '#a6e3a1'
  keyword: '#cba6f7'        # if, else, function, return
  operator: '#89dceb'
  function: '#89b4fa'
  variable: '#f5e0dc'
  number: '#fab387'
  constant: '#f38ba8'       # true, null, named constants
  type: '#f9e2af'
  property: '#94e2d5'       # object keys
  tag: '#89b4fa'            # HTML/JSX element names
  attribute: '#f9e2af'
  punctuation: '#9399b2'
```

Reach for this last. Picking a dozen syntax colours that stay legible together is a real design job, and the bundled themes have already done it.

The build names anything in `code:` it can't use — a misspelled key, a theme name that isn't one, a colour that isn't one — and carries on without it. A colour may be any CSS colour: a hex value, `rgb()`, `oklch()`, a named colour or `var(--…)`.

Shiki is lazy-loaded — nothing is downloaded until a page actually contains a code block. Until it arrives, a block shows its code as plain text in the same box, so nothing on the page moves when the colors come in. The box already has its theme's background and text color when they are known without loading the theme: the default theme's, or the `background` and `foreground` you declare. A theme named without them, or a light/dark pair, shows a muted surface until it loads, so declare both beside a named theme to paint them from the start.

## Appearance (Light/Dark Mode)

Control site-wide color scheme preferences:

```yaml
appearance:
  default: light              # 'light', 'dark', or 'system'
  allowToggle: true           # Let visitors switch modes
  respectSystemPreference: true
  schemes: [light, dark]      # Available schemes
```

### Simple Shorthand

For simple cases, use a string:

```yaml
appearance: light    # Fixed light mode, no toggle
appearance: dark     # Fixed dark mode, no toggle
appearance: system   # Follow system preference
```

### Which scheme a visitor gets

A site **has a dark scheme** whenever it offers a toggle, defaults to `dark` or `system`, or lists `dark` in `schemes:` — any one is sufficient. The dark CSS is generated on the same condition, so a scheme is never applied without matching rules.

Resolution order, on every page load:

1. A scheme the visitor chose previously with the site's toggle (persisted in `localStorage`). Only a site with `allowToggle: true` reads one: on a site without a toggle, a stored choice belongs to another site at the same address — the storage is per origin — so it is ignored.
2. A dark OS preference, unless `respectSystemPreference: false`. The OS can only choose dark: a light one leaves the default.
3. `default:`.

`respectSystemPreference` defaults to **true**. That makes `default: light` a fallback rather than a guarantee: a dark-OS visitor gets dark on first visit. `default: dark` is dark on any OS. Set `respectSystemPreference: false` to pin a light default.

A page prints in its light scheme, whichever one the visitor reads it in: browsers print without backgrounds unless asked to, so the dark scheme's light text would be faint on white paper. The runtime switches the page to light while it prints and back afterwards, and stores nothing. Anything you key to `.scheme-dark`, such as a picture's dark version, prints as it shows in light.

### Rendering a toggle

The runtime resolves the scheme and writes `scheme-dark` / `scheme-light` onto `<html>` **before the page paints**. There is no flash of the wrong scheme, and no work for you to do:

- Where every first visit gets the same scheme (a `dark` default, or `respectSystemPreference: false`), the page's HTML already carries the class, so it's right even where no script runs.
- Where the browser decides (a scheme the visitor chose with the toggle, or their OS preference), a small inline script in `<head>` applies it before the first paint. A site with a fixed scheme and no toggle carries no script.

A component only renders the button:

```jsx
import { useAppearance } from '@uniweb/kit'

function DarkModeToggle() {
  const { scheme, toggle, canToggle } = useAppearance()
  if (!canToggle) return null           // hidden unless the site enables toggling
  return <button onClick={toggle}>{scheme === 'dark' ? 'Light' : 'Dark'}</button>
}
```

**Don't write the scheme class or read `localStorage` yourself.** `useAppearance()` already reads the applied scheme and persists the visitor's choice. A component that also writes to `document.documentElement` becomes a second writer racing the runtime's — which is exactly the class of bug that produces a toggle needing two clicks, or a site stuck in one scheme. If a toggle isn't behaving, the cause is in the theme config (usually the site has no dark scheme, so `canToggle` is false), not something to patch around in the component.

## Foundation Variables

Foundations can define customizable CSS variables that sites override:

### Foundation Definition

In `src/main.js`:

```js
export const vars = {
  'header-height': {
    default: '4rem',
    description: 'Fixed header height',
  },
  'max-content-width': {
    default: '80rem',
    description: 'Maximum content width',
  },
}
```

### Site Override

In `site/theme.yml`:

```yaml
vars:
  header-height: 5rem
  max-content-width: 72rem
```

### Standard look variables

Many foundations offer the same few settings, under names Uniweb standardizes: `shape` for how round corners are, `depth` for how strong shadows are, `space` for the room sections leave, and `type-headings`, `type-weight` and `type-letters` for the size, weight and letter-spacing of headings, with `type-lines` for the space between lines. A foundation that follows them reads each the same way, so the same line moves any of them:

```yaml
# site/theme.yml
vars:
  shape: 2      # round corners (0 square, 0.5 sharp, 1 soft)
  depth: 0.6    # light shadows
  space: 1.33   # spacious sections
```

Which of them a foundation offers is in its own variables, beside any of its own. Every step, and what each changes: [Standard look variables](./foundation-config.md#standard-look-variables).

## Tailwind Integration

Foundations using Tailwind CSS v4 import a bridge file that maps theme variables to Tailwind's namespace:

```css
@import "tailwindcss";
@import "@uniweb/kit/theme-tokens.css";
```

This single import registers both semantic tokens and palette shades as Tailwind utilities. The build system generates short CSS variable names (`--primary-600`, `--heading`, `--section`), and `theme-tokens.css` bridges them to Tailwind's `--color-*` namespace so that classes like `bg-primary-600`, `text-heading`, and `bg-section` work.

**Why is this bridge needed?** Tailwind v4 builds at compile time, but theme values arrive at runtime (from `theme.yml`). The bridge file registers variable names with fallback defaults so Tailwind can generate the utility classes. At runtime, the real values from the theme CSS override the fallbacks.

Foundations that want different Tailwind names can skip the import and declare their own `@theme inline` block.

## Programmatic Access

Kit provides hooks for rare cases where components need runtime access to theme data — color pickers, theme previews, or dynamic style computation:

```jsx
import { useThemeData, useThemeColor, useThemeColorVar, useColorContext, useAppearance } from '@uniweb/kit'

const theme = useThemeData()                    // Full Theme object
const primaryColor = useThemeColor('primary', 600) // Actual oklch value
const primaryVar = useThemeColorVar('primary', 500) // 'var(--primary-500)'
const context = useColorContext(block)             // 'light', 'medium', or 'dark'
```

Most components don't need these hooks. Semantic tokens and Tailwind classes cover the common cases.

## Complete Example

```yaml
# site/theme.yml

# Brand colors
colors:
  primary: "#0066cc"
  secondary: "#475569"
  accent: "#dc2626"
  neutral: "#78716c"

# Section contexts
contexts:
  light:
    section: white
    link: primary-600
  dark:
    section: primary-900
    link: primary-300

# Typography
fonts:
  body: "Inter, sans-serif"
  heading: "Inter, sans-serif"
  import:
    - url: "https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700"

# Dark mode support
appearance:
  default: light
  allowToggle: true
  respectSystemPreference: true
  schemes: [light, dark]

# Foundation overrides
vars:
  header-height: 4.5rem
  max-content-width: 76rem
```

## Section Wrapper

The runtime wraps each component in a `<section>` element with context classes. Components don't render their own `<section>` — they render the inner content:

```html
<!-- Runtime output -->
<section class="context-dark py-16 md:py-24" id="section-cta">
  <!-- Your component renders here -->
  <div class="max-w-6xl mx-auto px-6">
    <h2 class="text-heading">...</h2>
  </div>
</section>
```

Section-level styles — vertical padding, borders — go on the wrapper via `Component.className`. The component's JSX only needs a content-constraint div:

```jsx
function CTA({ content }) {
  return (
    <div className="max-w-6xl mx-auto px-6 text-center">
      <h2 className="text-heading text-3xl font-bold">{content.title}</h2>
      <p className="text-subtle mt-4">{content.paragraphs[0]}</p>
    </div>
  )
}

CTA.className = 'py-16 md:py-24 border-b border-border'

export default CTA
```

You can also change the wrapper element with `Component.as`:

```jsx
Header.as = 'nav'      // <nav> instead of <section>
```

If your component also renders `<section>`, you get nested sections — semantically wrong and potentially competing for background/padding control.

## Advanced Patterns

Most components should use semantic tokens exclusively. Two patterns legitimately need to step outside the context system.

### Floating overlays

A Header doesn't live *inside* a context — it floats *across* them. When it's transparent over a dark hero, the text must be white. When the user scrolls and it gets a white background, the text must be dark. When a dropdown opens, the panel is always light. Its type says `background: 'self'`, so the header's section is left unpainted and the bar's own classes decide what shows behind it ([Component Metadata](./component-metadata.md#under-the-header)).

These are absolute visual requirements, not contextual ones:

```jsx
// Floating header — defines its own visual context
const getHeaderStyles = () => {
  if (isFloating && !scrolled && isDarkBackground) {
    return 'bg-transparent text-white'
  }
  return 'bg-white shadow-sm text-gray-900'
}

// Dropdown — always its own light panel
<div className="bg-white rounded-lg shadow-lg border border-gray-100">
```

Even in the Header, normal-state nav links can use semantic tokens:

```jsx
// Non-floating nav links — these DO live in a context
return 'text-subtle hover:text-body'
```

The principle: use semantic tokens for elements that inherit from their surroundings. Use hardcoded colors for elements that *define* their surroundings.

### Self-contexting components

A component that renders its own background — like a Hero with a gradient variant — creates a dark visual context that the runtime doesn't know about. The solution is to set the context directly:

```jsx
const isGradient = variant === 'gradient' && !block.hasBackground

return (
  <div className={cn(
    'relative py-20 px-6',
    isGradient && 'bg-gradient-to-br from-primary-700 via-primary-800 to-primary-950 context-dark'
  )}>
    <h1 className="text-heading">{title}</h1>
    <p className="text-subtle">{description}</p>
  </div>
)
```

Adding `context-dark` on the component's own root element overrides the wrapper's context class via CSS proximity. This is justified but exceptional — most components should never set their own context. When the content author sets a background via frontmatter, `block.hasBackground` is true and the runtime handles it normally.

## Developing with Semantic Tokens

Components use tokens like `text-heading` and `bg-card`, and those tokens need a site to activate the theming pipeline:

```
site/theme.yml  →  build generates palette + context CSS  →  tokens resolve  →  components have colors
```

No site, no `theme.yml`, no colors. This is why even the simplest project starts with two packages — a site and a foundation. The site might be purely a testbed — throwaway content, a quick `theme.yml` with a single primary color. Its job during development is to give the build system something to generate CSS from.

To verify your components truly adapt, change the primary color in `theme.yml` and rebuild. Everything branded — buttons, links, accents, badges — should shift without touching any component code. If something doesn't change, you've found a hardcoded color that should be a token.

## Best Practices

1. **Start with primary**: Define at least a `primary` color — it's the foundation of your palette

2. **Use semantic tokens**: Reference context tokens (`text-heading`, `bg-section`, `border-border`) in components instead of hardcoded colors. They adapt automatically to section themes and site-wide appearance.

3. **Leverage frontmatter**: Section appearance is controlled by content authors through `theme:` and `background:` in frontmatter, not by component params. Components render; the runtime applies context.

4. **Keep fonts minimal**: Load only weights you actually use to optimize performance

## See Also

- [Site Configuration](./site-configuration.md) — Full site.yml reference
- [Page Configuration](./page-configuration.md) — Section theme parameter
- [Thinking in Contexts](../development/thinking-in-contexts.md) — How section contexts and site schemes work together
- [Component Metadata](./component-metadata.md) — Full meta.js schema
