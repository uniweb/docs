---
description: "Make a site available in several languages: set them up, extract its strings, translate them in JSON files, and keep the translations current."
---

# Translating Your Site

This guide walks you through making your Uniweb site available in multiple languages. You write content once in your main language, then provide translations — the site handles everything else, from URL routing to search indexes.

No coding required. You'll work with a few terminal commands and edit JSON files.

---

## How It Works

You write your content in one language — your default language. When you're ready to translate, you run a command that extracts every translatable string from your site and puts them in a file. Then you (or a translator) provide translations in that file. When you build, the site generates a version for each language with its own URLs.

Visitors see URLs like `/about` for English and `/es/about` for Spanish. Each language gets its own pages, search index, and everything it needs. The default language has no prefix — it's just `/`.

---

## Setting Up Languages

Tell your site which languages you support in `site.yml`:

```yaml
# site.yml
defaultLanguage: en
languages: [en, es, fr]
```

That's it. The `defaultLanguage` is whatever language your content is written in.

### Language names

A language switcher shows each language in its own name — `English`, `Español`, `Français` — from its
code, so you only list codes. Any language gets its name this way; there is nothing to write.

---

## The Translation Workflow

Here's the full process, step by step.

### 1. Extract translatable strings

```bash
uniweb i18n extract
```

This creates a `locales/manifest.json` file listing every piece of text on your site — titles, paragraphs, link labels, everything. Each string gets a short code (a hash) that identifies it. It reads your pages and your records from their files, so there's no need to build first.

### 2. Create translation files

```bash
uniweb i18n init es fr
```

This creates `locales/es.json` and `locales/fr.json`, pre-populated with every string from your site. The values start as your original text so you can see what each entry is:

```json
{
  "a1b2c3d4": "Welcome to Our Company",
  "e5f6g7h8": "Learn More"
}
```

If you prefer blank values (useful if you're sending files to a translation service), use:

```bash
uniweb i18n init --empty
```

### 3. Translate

Open each language file and replace the values with translations:

```json
{
  "a1b2c3d4": "Bienvenido a Nuestra Empresa",
  "e5f6g7h8": "Aprende Más"
}
```

You don't need to translate everything at once. Any string you skip stays in the original language until you provide a translation.

#### Keep the links and formatting

A translation value is **Markdown**, not plain text. If a sentence has a link, bold
text or emphasis, write it the same way in the translation:

```json
{
  "32476724": "That's controlled by your role. See [Roles and permissions](page:docs/roles).",
  "9f1c0ab3": "Cela dépend de votre rôle. Voir [Rôles et permissions](page:docs/roles)."
}
```

Whatever you write becomes the translated paragraph, exactly as written. So a
translation with the link left out produces a paragraph with **no link** — the
original formatting is not put back for you, because only you know where it belongs
in the new wording.

**A button is the exception.** A line that is only a link can be translated by its
label alone, and it keeps its link and its options (`{role=primary}`). Buttons on
consecutive lines are one string; give one label per line:

```json
{
  "12133946": "Créer un groupe",
  "583e9a06": "Soutenez notre travail\nEn savoir plus"
}
```

Write the link out only to send the button somewhere else in this language.

**The same words in two places share one translation.** If a heading says "Faculty of
Science" and a link elsewhere says it too, they are one string. Translate it with the
words alone: the link keeps its link, and the heading stays a heading — which is why
`uniweb i18n init` starts such a string with its plain words. A link you write into it
would go to both places.

Links keep working the same way: `page:` references, `/paths` and full URLs all
behave as they do in your content.

`uniweb i18n status` will tell you when a translation has dropped formatting its
source had:

```
Loses markup: 12  (links/bold in the source, plain in the translation)
```

Note that **coverage cannot catch this** — a translation with the link missing still
counts as translated, so a site can report 100% and render with no links at all.
Read the `Loses markup` line, not just the percentage.

#### Images

An image is translated by its alt text. Words alone give it its alt text in this language,
and the page keeps showing the same file:

```json
{
  "2d093636": "La superposition de publication"
}
```

To show another file in this language — a screenshot of the app in French, say — write the
image, with the file it shows here:

```json
{
  "2d093636": "![La superposition de publication](/docs-media/fr/publishing-progress.png)"
}
```

Name the file with a `/` path, a file in your site's `public/` folder, and a build converts it as it
does the page's own images. A `./` path does not work here, since a translation file is in no page's
folder; the build says which translation holds one. A caption and a video's poster can be given the
same way:
`![Visite guidée](/videos/tour-fr.mp4 "Légende"){poster=/videos/tour-fr.jpg}`. What the
translation leaves out stays as the original has it.

An image with no alt text has nothing to translate, and shows its file in every language. Two images
with the same alt text share one translation. When they are in different sections, an override gives
one of them its own (see
[When the Same String Needs Different Translations](#when-the-same-string-needs-different-translations)).
An override names a page and a section, so two images in one section, such as a picture's light and
dark versions, each need alt text of their own to show a file of their own.

### 4. Build with translations

```bash
uniweb build
```

The site now generates pages for each language:

```
dist/
├── index.html              ← English
├── es/
│   └── index.html          ← Spanish
└── fr/
    └── index.html          ← French
```

That's the whole cycle: **extract → init → translate → build**.

---

## Keeping Translations Up to Date

When you change your content — add a page, edit a title, rewrite a paragraph — you need to update the translations.

### Check what changed

```bash
uniweb i18n sync
```

The sync command compares your current content to the manifest and tells you what's new, what changed, and what was removed.

Use `--dry-run` to see the report without changing anything:

```bash
uniweb i18n sync --dry-run
```

### Add new strings to language files

After syncing, run init again to add any new strings to your language files:

```bash
uniweb i18n init es fr
```

This only adds missing strings — it never overwrites translations you've already done.

### Check translation coverage

```bash
uniweb i18n status
```

Shows how complete each language is — for example, "Spanish: 92% (43/47 strings)". A string still holding your original text, as `init` writes it, is counted apart from the translated ones ("4 the same as the source"), and an empty one as missing. If you keep [free-form translations](#free-form-translations), it also names the ones whose original has changed since.

If part of the site stays in its own language, such as documentation you bring in from another repository, leave it out of translation with `i18n: { exclude: [/docs] }` in `site.yml` (see [Site Configuration](../reference/site-configuration.md#advanced-i18n-options)). `extract` then takes no strings from it, `status` doesn't count them, and its pages show your original text in every language, even where the same words are translated elsewhere on the site.

For more detail:

```bash
uniweb i18n status es              # Just Spanish
uniweb i18n status --missing       # List every untranslated string
uniweb i18n status --missing --by-page   # Group by page
```

---

## Understanding Your Translation Files

After running extract and init, your site folder looks like this:

```
site/
├── pages/              ← your content
├── site.yml
└── locales/
    ├── manifest.json   ← auto-generated: all strings with their hashes
    ├── es.json         ← Spanish translations
    └── fr.json         ← French translations
```

### The manifest

`manifest.json` is auto-generated. You never need to edit it. It maps each hash to the original text and shows where it appears on your site:

```json
{
  "units": {
    "a1b2c3d4": {
      "source": "Welcome to Our Company",
      "field": "title",
      "contexts": [{ "page": "/about", "section": "intro" }]
    }
  }
}
```

This context information is helpful for translators — it tells them that "Welcome to Our Company" is a title on the about page, in the intro section.

### Language files

These are what you actually translate. Each entry maps a hash to a translated string:

```json
{
  "a1b2c3d4": "Bienvenido a Nuestra Empresa"
}
```

The hashes stay the same as long as the original text doesn't change. If you edit a title, it gets a new hash, and the old translation is no longer used.

---

## When the Same String Needs Different Translations

Sometimes the same English word should translate differently depending on where it appears. For example, "Learn More" on a pricing page might become "See Pricing" in Spanish, while on other pages it stays "Aprende Más".

Use the override format:

```json
{
  "e5f6g7h8": {
    "default": "Aprende Más",
    "overrides": {
      "/pricing:cta": "Ver Precios"
    }
  }
}
```

The key `/pricing:cta` matches the context shown in the manifest — page and section.

Most strings won't need this. Use it only when a word genuinely means something different in context.

---

## Cleaning Up Stale Translations

Over time, as you edit content, some translations become stale — the original text changed or was removed, so the translation isn't used anymore. These won't cause problems, but they clutter your files.

```bash
uniweb i18n audit            # See what's stale
uniweb i18n audit --clean    # Remove stale entries
```

---

## Free-Form Translations

Most of the time, the hash-based approach works well — each title, paragraph, and link gets translated individually. But sometimes a section needs a completely different version for another language. Maybe the Spanish "About" page should have different images, a different structure, or be written from scratch rather than translated.

For those cases, use free-form translations. Instead of translating individual strings, you provide a complete replacement markdown file for a section.

### Create a free-form translation

```bash
uniweb i18n init-freeform es pages/about hero
```

This creates `locales/freeform/es/pages/about/hero.md` with a copy of the original content. Edit it however you like — change the structure, swap images, rewrite completely. The file holds the content only: the section's settings, between the `---` lines at the top of the original, stay where they are and apply to both languages.

The text of an article or any other record can be rewritten the same way, with `uniweb i18n init-freeform es records/article getting-started`. Its title and other fields are still translated with the [records' strings](#translating-records).

### Keep it up to date

When the original content changes, the site can tell your free-form translation might be outdated:

```bash
uniweb i18n status --freeform         # Check what's stale
uniweb i18n update-hash es --all-stale   # Mark as reviewed
```

### Reorganize when pages move

If you rename or move pages, update your free-form translations to match:

```bash
uniweb i18n move pages/docs/setup pages/getting-started
uniweb i18n rename pages/about hero welcome
```

### Remove orphaned translations

If the original section no longer exists:

```bash
uniweb i18n prune --freeform --dry-run   # Preview
uniweb i18n prune --freeform             # Delete
```

Most sites won't need free-form translations. They're for the special cases where string-by-string translation isn't enough.

---

## Translating Records

If your site has records (blog posts, team members, product listings), their text is extracted automatically alongside page content:

```bash
uniweb i18n extract
```

Record strings get their own manifest at `locales/records/manifest.json` and follow the same translate-and-build workflow, with `--records-only` on each command: start a file for each language beside that manifest, translate it, and check what is left.

```bash
uniweb i18n init es fr --records-only     # locales/records/es.json and fr.json
uniweb i18n status --records-only
```

To extract only record strings (skipping pages):

```bash
uniweb i18n extract --records-only
```

---

## Tips

### Start with one language

Don't try to add five languages at once. Get one additional language working end-to-end first. Once the workflow is comfortable, adding more languages is just repeating the same steps.

### Translate what matters first

You don't need 100% coverage to launch. Navigation, headings, and calls to action matter most. Long body paragraphs can come later.

### Use `--json` for translation tools

If you're sending strings to a translation service or using an AI tool:

```bash
uniweb i18n status --missing --json > untranslated.json
```

This exports all untranslated strings in a machine-readable format.

### Run `init` after every extract or sync

Make it a habit. The init command is safe to run any time — it only adds new strings and never overwrites existing translations.

### Test with longer text

German and Finnish text is often much longer than English. French and Spanish are moderately longer. Make sure your pages still look good with longer translations.

---

## Quick Reference

| What you want to do | Command |
|---------------------|---------|
| Extract strings from your site | `uniweb i18n extract` |
| Create or update language files | `uniweb i18n init es fr` |
| The same, for your records' strings | `uniweb i18n init es fr --records-only` |
| Check translation progress | `uniweb i18n status` |
| See untranslated strings | `uniweb i18n status --missing` |
| Update manifest after content changes | `uniweb i18n sync` |
| Remove stale translations | `uniweb i18n audit --clean` |
| Create a free-form translation | `uniweb i18n init-freeform es pages/about hero` |

---

## What's Next?

- **[Writing Content](./writing-content.md)** — How to write content for sections
- **[Theming](./theming.md)** — Customize colors, fonts, and dark mode
- **[Recipes](./recipes.md)** — Copy-paste solutions for common patterns
