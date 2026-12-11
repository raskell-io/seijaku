# Translations

seijaku works with Zola's multilingual sites. A translated page gets translated chrome, translated topics,
hreflang alternates, and its own place in every list, so a reader never falls back into another language by
accident. raskell.io runs in English, Simplified Chinese, and Korean on this setup.

- [Languages](#languages)
- [Translating a page](#translating-a-page)
- [Interface labels](#interface-labels)
- [Links](#links)
- [Topics, series, and categories](#topics-series-and-categories)
- [Projects](#projects)
- [Social cards and the sitemap](#social-cards-and-the-sitemap)
- [Fonts](#fonts)

## Languages

Declare each extra language to Zola, and list every language for the theme:

```toml
default_language = "en"

[languages.zh]
build_search_index = false   # translated pages search the default language's index
taxonomies = []

[extra.seijaku]
languages = [
  { code = "en", name = "English", mark = "EN", hreflang = "en", og_locale = "en_US" },
  { code = "zh", name = "简体中文", mark = "中", hreflang = "zh-Hans", og_locale = "zh_CN" },
]
```

With `languages` set, the footer gets a language switch, and every page gets `lang`, hreflang alternates with
`x-default`, and `og:locale` with its alternates. `mark` is how the language appears in the small squares after
a title in lists, each in its own script.

## Translating a page

Add `<name>.<code>.md` beside the original: `about.zh.md`, `_index.ko.md`, `articles/first-light.zh.md`. The URL
keeps the original name under a language prefix (`/zh/about/`); do not set a translated `slug`.

- A page with an explicit `path` needs the language in front of it in the translation (`path = "zh/invest/x"`),
  because Zola does not prefix an explicit path.
- Give every heading its original anchor, so links into the page keep working: `## 联系 {#contact}`.
- A translated article carries the same `[extra]` as the original but no `[taxonomies]` table: the theme takes
  topics, series, and categories from the original.
- A translated section index with no pages of its own lists the default language's pages, in the translated
  chrome.

## Interface labels

Every string the templates and scripts print goes through a label table. Map the English text to its
translation:

```toml
[extra.seijaku.i18n.zh]
tagline = "..."              # replaces the tagline
footer_about = "..."         # replaces the footer introduction

[extra.seijaku.i18n.zh.labels]
"Articles" = "文章"
"Latest writing" = "最新文章"
"{n} of {total}" = "{n} / {total}"   # {name} marks a placeholder
"%b %d" = "%-m月%-d日"              # date formats are labels too
```

A string without a label shows in English. The same labels reach the search, map, and filter scripts as
`window.SEIJAKU_I18N`.

In your own templates, import the macros and use them for text and links:

```html
{% import "macros/i18n.html" as i18n %}
{{ i18n::t(text="Articles", lang=lang, config=config) }}
<a href="{{ i18n::url(path="@/about.md", lang=lang, base=config.default_language) }}">…</a>
```

## Links

`i18n::url(path, lang, base)` sends an `@/` path to its translation when one exists, and gives a site path such as
`/tags/` the language prefix. Navigation, footer, and theme links all go through it, so every page they point to
should exist in every language. Links to writing that exists only in the default language stay in that language.

## Topics, series, and categories

Zola builds taxonomies per language, so a translated taxonomy would be empty. The theme renders the default
language's taxonomy in the translated chrome instead:

- **Topic names and definitions:** `data/tags.<code>.toml` gives each slug of the vocabulary a `name` and a
  `description` in that language. Topic lists, filters, the tags under posts, the map, and topic pages use them.
- **Taxonomy pages:** add a page per language with `template = "taxonomy_index.html"`, a `path` such as
  `"zh/tags"`, and `extra.taxonomy` (plus `extra.term` for a single term). Name the file
  `content/taxonomy-<taxonomy>[-<term>].<code>.md`: the language switch and hreflang find the same taxonomy page
  in another language by that name.
- **Per-topic pages:** one page per topic and language, `content/taxonomy-tags-<slug>.<code>.md` with
  `path = "<code>/tags/<slug>"` and `extra.term`. Generate these from the vocabulary rather than writing them by
  hand.

## Projects

A project file ends with one table per language, used wherever its card appears:

```toml
[i18n.zh]
description = "..."
tagline = "..."     # optional
title = "..."       # optional
```

## Social cards and the sitemap

Social card data (`og_cards = true`) is written in the page's language: labels, dates, and counts go through the
label table. A translated page shares the default language's card unless `og_cards_translated = true`, which points
it at its own card, `og/<code>/<path>.png`.

The sitemap lists the same hreflang alternates (`xhtml:link`, `x-default` for the default language) for every URL
that exists in more than one language, and leaves out redirect stubs.

## Fonts

Chinese and Korean get CJK font stacks. Quotations in those scripts stand upright, because a slanted CJK face is a
fake italic.
