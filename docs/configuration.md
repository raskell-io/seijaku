# Configuration

Every option of the seijaku theme lives under `[extra.seijaku]` in the site's `config.toml`. This page lists each key
the templates and scripts read, grouped by area, with its type, the default the template falls back to, and what it
changes. It then shows a minimal and a fuller configuration, the Zola settings the theme expects, and the two hook
files a site can add without overriding a layout. Front matter keys are in [front-matter.md](front-matter.md); the
page templates and the data files they read are in [templates.md](templates.md).

## Contents

- [How to read the tables](#how-to-read-the-tables)
- [Identity and brand](#identity-and-brand)
- [Navigation and footer](#navigation-and-footer)
- [Home page and hero](#home-page-and-hero)
- [Lists and covers](#lists-and-covers)
- [Search](#search)
- [Map and graph](#map-and-graph)
- [Reading log, gallery, data, radar](#reading-log-gallery-data-radar)
- [Translations and i18n](#translations-and-i18n)
- [Social cards and SEO](#social-cards-and-seo)
- [Scripts and behaviour](#scripts-and-behaviour)
- [Outside extra.seijaku](#outside-extraseijaku)
- [Zola settings the theme expects](#zola-settings-the-theme-expects)
- [Site hooks](#site-hooks)
- [Example: minimal config.toml](#example-minimal-configtoml)
- [Example: fuller config.toml](#example-fuller-configtoml)

## How to read the tables

- **Default** is the value the template uses when the key is missing. "unset" means the feature is off (or the
  element is not drawn) until the key is set.
- A **path** is relative to `static/` (`"images/mark.svg"`) unless the row says otherwise.
- An **internal link** is a Zola content path such as `"@/about.md"` or `"@/articles/_index.md"`. Links in the
  navigation, footer, and most templates go through `i18n::url`, so an `@/` path follows its translation on a
  translated page, and a site path such as `"/tags/"` gets the language prefix. See
  [translations.md](translations.md).
- A **link item** is a table `{ name = "...", url = "..." }`. `name` is English interface text and is translated
  through the labels (see [Translations and i18n](#translations-and-i18n)).

## Identity and brand

| Key | Type | Default | What it does |
|---|---|---|---|
| `version` | string | unset | Adds "ver. &lt;version&gt;" to the footer's legal line (a seasonal label such as `"aw26"`). |
| `tagline` | string | `""` | Shown as the footer introduction when `footer_about` is unset. |
| `footer_about` | string (Markdown) | `""` | Introduction under the brand in the footer; paragraphs allowed. |
| `footer_note` | string (inline HTML) | unset | A sign-off in the footer's legal line. |
| `mark` | path to an SVG | unset | Monochrome SVG inlined beside the site title in the nav and the footer, and on blank track cards. It inherits the text colour. Any `__id__` in the file is replaced with a unique id per placement. |
| `logo` | path to an image | unset | A raster mark, used only when `mark` is unset. Without either, the theme draws its own three-dot mark. |
| `portrait` | path | unset | A round portrait above the home page hero text. |
| `hero_portrait` | bool | `true` | `false` keeps `portrait` out of the home hero (for a site that places the face itself). |
| `banner` | string (HTML) | unset | A slim site notice above the navigation. |
| `copyright` | bool | `true` | `false` hides the "© year title" line in the footer. |
| `license` | table | unset | The licence line in the footer: `{ name, page, code_name }`. Reads "Text &lt;name&gt; · code &lt;code_name&gt;", linked to `page` (an internal link) when set. |
| `privacy` | internal link | unset | Adds a "Privacy" link to the licence line (or on its own when `license` is unset). |

## Navigation and footer

| Key | Type | Default | What it does |
|---|---|---|---|
| `main_section` | string | `"articles"` | The section the home page lists and links ("Read the writing"). Its `_index.md` must exist. Also the fallback for `graph_sections`. |
| `nav` | list of link items | unset | The pill navigation. An item is highlighted while the current path starts with its URL. Also the first footer column when `footer_columns` is unset. |
| `cta` | link item | unset | The bevelled button at the end of the nav. Without it the button reads "Start reading" and links to `/<main_section>/`. |
| `explore` | list of link items | unset | A footer column titled "Index". |
| `footer_groups` | list of `{ title, items }` | `[]` | More footer columns, each a title and a list of link items. |
| `social` | list of profile items | unset | The footer column "Elsewhere", the `contact` shortcode, and the `panel(contact=true)` shortcode. See the profile item fields below. |
| `footer_columns` | list of lists of groups | unset | Lays the footer out column by column: each inner list is one column, top to bottom. A group is `{ title, items = [...] }` or `{ title, social = true }` for the social profiles. When set, `nav`, `explore`, `footer_groups`, and `social` no longer flow into the footer on their own. The groups share one grid, so the n-th group of every column starts on the same line. |
| `footer_social` | `"brand"` | unset | Shows the `social` profiles as a row of round icons under the footer's introduction instead of as a link group; leave the `{ social = true }` group out of `footer_columns` then. |
| `footer_fx` | string | `""` | `"aurora"` adds slow blooms in the ring colours along the bottom of the footer, paused while the footer is off screen. |

A **profile item** in `social` takes:

| Field | Type | Default | What it does |
|---|---|---|---|
| `name` | string | required | The label. |
| `url` | string | required | The link. |
| `icon` | string | `name` lowercased | One of `github`, `x` (or `twitter`), `linkedin`, `mastodon`, `bluesky`, `email` (or `mail`), `rss`, `key` (or `pgp`). |
| `handle` | string | the URL | Shown by the `contact` shortcode. |
| `rel` | string | `"me noopener"` | The link's `rel` (a key file can take `"pgpkey"`). |
| `wide` | bool | `false` | A row of its own in the `contact` shortcode. |
| `contact`, `footer`, `panel` | bool | `true` | `false` leaves the profile out of the `contact` shortcode, the footer, or the panels. |

## Home page and hero

The home page body (`content/_index.md`) is the hero text; its front matter keys are in
[front-matter.md](front-matter.md#home-page-content_indexmd).

| Key | Type | Default | What it does |
|---|---|---|---|
| `hero_motion` | path to an animated AVIF | unset | A looping picture over the hero's background, hidden for visitors who prefer reduced motion. The stylesheet drifts it sideways and passes two soft bands of light over it; `--hero-light` on `.hero-home` sets its brightness (1.25, and 1 up to 64rem, where the text lies over it). |
| `hero_poster` | path | unset | A still picture behind the hero. It shows before the loop decodes, for visitors who prefer reduced motion, and in browsers without AVIF; it is also the hero's background when there is no `hero_motion`. |

Without either, the hero is dark with a quiet glow in the theme's palette.
| `map` | internal link | unset | On the home page, adds an "Explore the map" button (otherwise an "Explore the index" button links `/tags/`). See also [Map and graph](#map-and-graph). |
| `now_title` | string | `"What I am working on"` | The heading of the home page's now list. |
| `projects_section` | string | unset | Enables the home page strip of up to four `featured` projects from that section's tiers. Also the default project section for the map and search (`"projects"` when unset there). |

## Lists and covers

| Key | Type | Default | What it does |
|---|---|---|---|
| `postlist_covers` | bool | `false` | Article rows in post lists show a small graded thumbnail (see [templates.md](templates.md#covers-in-post-lists)); the home page's selected writing becomes a row of cards. |
| `postlist_max_tags` | integer | `4` | At most this many topics per row in post lists; the page itself lists them all. |
| `cover_grade` | bool | `true` | `false` turns off the tritone grade on article header covers site-wide; a page can override it with `extra.cover_grade`. |

## Search

The search dialog exists when the site builds Zola's search index (`build_search_index = true`). The search page is
described in [templates.md](templates.md#searchhtml).

| Key | Type | Default | What it does |
|---|---|---|---|
| `search` | internal link | `""` | The page that uses `search.html`. With it, the dialog searches the same index as that page (fetched on first open) and links "Open the full search"; without it, the dialog searches the writing through Zola's full-text index only. On a translated page it also switches the dialog on. Person nodes on the map link a search for the name on this page. The page reads `?q=`, and also a shared link (`?url=`, or a link inside `q`), which it searches as host and path, so a site whose web manifest has a `share_target` pointing here shows the pages that cite a link shared to it. |
| `search_sections` | list of section names | `graph_sections` | The sections whose pages the search index lists. |
| `search_links` | list of `{ name, url, icon }` | `nav` followed by `explore` | The "Go to" links shown in the dialog before anything is typed. `icon` is a kind icon name such as `"article"` or `"book"`. |
| `offline` | bool | `false` | A service worker at the site root (`seijaku-sw.js`, registered by `seijaku-offline.js`). The search index and the map's graph come from the device at once and are refreshed in the background, so the dialog opens instantly and searches offline; the last 50 pages read stay readable without a connection, and any other page shows a short list of them. Pages always load from the network when there is one. Its four labels ("You are offline", "Try again", and two sentences) translate like the others. Setting it back to `false` removes the worker from readers' browsers on their next visit. See [javascript-and-privacy.md](javascript-and-privacy.md#what-is-stored-in-the-browser). |

## Map and graph

| Key | Type | Default | What it does |
|---|---|---|---|
| `map` | internal link | unset (`"@/map.md"` in the search page's fallback text) | The map page (`map.html`). With it, articles, notes, datasets, and topic pages end with an "On the map" box that loads its graph from that page, the home page gets an "Explore the map" button, the topics index links the map, and tracks offer "explore the map". Without it, none of these are drawn. |
| `graph_sections` | list of section names | `[main_section]` | The sections whose pages become nodes. Pages in a section named `notes` become note nodes, `talks` talk nodes, `data` dataset nodes, and all others article nodes. The map's legend shows the Talks and Datasets chips only when `"talks"` or `"data"` is listed here. |
| `tag_data` | path from the site root | `"data/tags.toml"` | The topic vocabulary (see [templates.md](templates.md#datatagstoml)). Read by the map, topic pages, facets, post lists, and search. |
| `ontology` | internal link | unset | Adds a "How to read the map" card under the map, linking the page that uses `ontology.html`. |
| `mcp_url` | URL | unset | Adds an MCP server to the "For agents" list under the map. |
| `portraits` | path (folder) | unset | A folder holding `<slug of a name>.avif`; a person node on the map with a matching file carries it as its picture. |
| `categories_descriptions` | table `{ slug = "..." }` | unset | One line per category, used on category pages, their social card data, and category nodes on the map. |
| `categories_images` | table `{ slug = "path" }` | unset | A picture for a category's node on the map, a path under `static/` (square, about 80x80), drawn round in the tritone like a portrait: a self-portrait category can carry the author's face. |
| `map_nodes` | array of `{ id, label, role, url, meta, desc, image, aliases }` | unset | Extra people on the map, such as the site's author or a mascot: each becomes a person node `u:<id>` that the map's search finds by its label or one of its `aliases` (other names it goes by, such as the site's name), with `role` on its card (a label, translated like the others), `url` (an `@/` path or a URL) to open, and `image` (a path under `static/`) drawn round. Skipped when a person of the same name is already on the map. |
| `map_links` | array of `[subject, object, relation]` | unset | Links for those nodes, by node id (`c:self-portrait`, `u:<id>`, `a:<page path>`); the relation should be one the map's data documents. |
| `<taxonomy>_descriptions` | table `{ slug = "..." }` | unset | The same for any other taxonomy, such as `series_descriptions`. |
| `<taxonomy>_deck` | string | "Everything on the site, filed by subject. Pick a topic to follow the thread." | The deck of a taxonomy index without a vocabulary, such as `series_deck`. |

## Reading log, gallery, data, radar

| Key | Type | Default | What it does |
|---|---|---|---|
| `reading_data` | path from the site root | `"data/reading.toml"` | The reading log (see [templates.md](templates.md#datareadingtoml)). |
| `reading` | internal link | `""` | The page that uses `reading.html`. Work references, map nodes, search results, and the home page's "Reading now" link to `<page>#<work id>`; without it they link the work's own `url`. Track cards fall back to `"@/reading.md"`. |
| `gallery_data` | path from the site root | `"data/gallery.toml"` | The photographs (see [templates.md](templates.md#datagallerytoml)). |
| `image_sizes` | path from the site root | none | A JSON list of smaller copies of covers and photos, offered in `srcset`; the format is at the top of `templates/macros/img.html`. Without it every screen loads the whole picture. |
| `memes_data` | path from the site root | `"data/memes.toml"` | The memes (see [templates.md](templates.md#memeshtml)). |
| `memes` | internal link | `""` | The page that uses `memes.html`. Required for memes in search. |
| `gallery` | internal link | `""` | The page that uses `gallery.html`. Required for photo strips on topic pages, photo nodes on the map, and photos in search. |
| `radar_data` | path from the site root | `"data/radar.toml"` | The technology radar (see [templates.md](templates.md#dataradartoml)). |
| `radar` | internal link | `""` | The page that uses `radar.html`. While that page's file contains `draft = true`, the map and search leave the radar out. |
| `peers_data` | path from the site root | `"data/peers.toml"` | People with a site of their own (see [templates.md](templates.md#peershtml)). |
| `peers` | internal link | `""` | The page that uses `peers.html`. Brings the peers onto the map as person nodes; while the page's file contains `draft = true`, they stay off the map except under `zola serve`. |
| `peers_opml` | path from the site root | `""` | An OPML file of the peers' feeds, linked from the page's eyebrow when set (the site writes it). |
| `bookmarks_data` | path from the site root | `"data/bookmarks.toml"` | Sites read without knowing the people behind them, shown by `peers.html` with `list = "bookmarks"`. |
| `bookmarks` | internal link | `""` | The bookmarks page. Brings the bookmarks onto the map, under the same draft rules as `peers`. |
| `bookmarks_opml` | path from the site root | `""` | An OPML file of the bookmarks' feeds, linked from that page's eyebrow when set. |

Datasets need no key of their own: a section named `data` in `graph_sections` is enough (see
[templates.md](templates.md#datasetshtml-and-datasethtml)).

## Translations and i18n

See [translations.md](translations.md) for the whole workflow.

| Key | Type | Default | What it does |
|---|---|---|---|
| `languages` | list of language items | `[]` | Every language the site exists in, the default first. With two or more, the nav and the footer get a language switch, pages get `hreflang` alternates and `og:locale:alternate`, lists show language squares, and the sitemap lists alternates. |
| `i18n.<code>.labels` | table | unset | English interface text mapped to its translation, one line per string. `{name}` marks a placeholder; `%`-codes are date formats (`"%b %d"`). |
| `i18n.<code>.tagline` | string | unset | Replaces `tagline` in that language. |
| `i18n.<code>.footer_about` | string (Markdown) | unset | Replaces `footer_about` in that language. |
| `og_locale` | string | `""` | The `og:locale` of a single-language site; with `languages`, each language's `og_locale` is used instead. |

A **language item** takes:

| Field | Type | Default | What it does |
|---|---|---|---|
| `code` | string | required | Zola's language code (`"zh"`). |
| `name` | string | required | Its own name, shown in the switch (`"简体中文"`). |
| `mark` | string | `code` in capitals | The short label in the language squares (`"中"`). |
| `hreflang` | string | `code` | The BCP 47 tag for `lang`, `hreflang`, and card data (`"zh-Hans"`). |
| `og_locale` | string | unset | Its `og:locale` (`"zh_CN"`). |

Scripts (search, map, facets, gallery and reading filters, image overlay) read the labels as `window.SEIJAKU_I18N`.
`base.html` writes that object on every page in a translated language.

## Social cards and SEO

| Key | Type | Default | What it does |
|---|---|---|---|
| `og_image` | path | unset | The social image for pages that have none of their own. |
| `og_image_width`, `og_image_height` | integer | `1200`, `630` | The declared size of `og_image` and of generated cards. |
| `og_cards` | bool | unset | Points every page's `og:image` at `og/<path>.png` (`og/index.png` for the home page) and writes the card's data into the page as `<script type="application/json" id="og-card">` (kind, eyebrow, title, description, meta, cover, work, author, rating, lang). The theme does not draw the PNG files: a renderer run after `zola build` has to. A page's `extra.og_image` still wins. |
| `og_cards_translated` | bool | `false` | With `og_cards`, a translated page points at its own card, `og/<code>/<path>.png`, instead of sharing the default language's. |
| `og_home_title` | string | `config.title` | The home page card's title. |
| `og_home_meta` | string | `""` | The home page card's meta line. |
| `site_verification` | table | unset | `{ google, bing, yandex }`: the ownership meta tags of Google Search Console, Bing Webmaster Tools, and Yandex Webmaster. |
| `sitemap_files` | list of paths from the site root | unset | Files that are not pages (llms.txt, JSON data) listed at the end of `sitemap.xml`. The map's "For agents" list links `map.json`, `map.schema.json`, and `llms.txt` when they are in it. |

The order in which a page's `og:image` is chosen: the page's `extra.og_image`; else the generated card when
`og_cards` is on; else the page's `extra.image`; else `og_image`.

## Scripts and behaviour

| Key | Type | Default | What it does |
|---|---|---|---|
| `scheme_toggle` | bool | unset | A System / Light / Dark control in the footer, remembered in `localStorage` (`seijaku-scheme`). Without it the footer shows "No third-party requests · local type · open web" in that place. |
| `code_copy` | bool | unset | A copy button on every code block in `.prose`. |
| `mark_play` | bool | unset | With `mark`, loads `static/seijaku-mark.js`: the mark blinks, glances, follows the pointer, reacts to pokes and to the page, and the eighth quick poke dispatches `seijaku:mark-egg` on `document`. The SVG needs the expression groups the script switches between. |

What the theme loads on every page regardless of these keys, and why, is in
[javascript-and-privacy.md](javascript-and-privacy.md).

## Outside extra.seijaku

| Key | Type | Default | What it does |
|---|---|---|---|
| `extra.author_full` | string | `extra.author`, else `config.title` | The author's full name in the "Cite this" box at the end of articles, notes, and datasets (APA, MLA, plain, BibTeX). |
| `extra.author` | string | unset | Fallback for `extra.author_full`. |

## Zola settings the theme expects

```toml
theme = "seijaku"
compile_sass = true            # the theme's sass/seijaku.scss becomes seijaku.css, which base.html links
default_language = "en"
build_search_index = true      # the search dialog and the nav's search button
generate_feeds = true          # each name in feed_filenames is announced in <head> (Atom or RSS by its name)
feed_filenames = ["rss.xml"]

taxonomies = [
  { name = "tags", feed = true },        # topics: topic pages, the map, facets
  { name = "categories", feed = true },  # optional: forms of writing such as reviews
  { name = "series", feed = true },      # optional: multi-part reading orders
]

[languages.zh]                 # one block per further language
build_search_index = false     # translated pages search the default language's index
taxonomies = []                # topic, series, and category pages come from taxonomy_index.html instead
```

- **`compile_sass`** must be on: the stylesheet is the theme's Sass, compiled by Zola.
- **`tags`** is the taxonomy most templates work with. `categories` and `series` are read when they exist.
- **`build_search_index`** switches on the dialog. The search page works without it on translated pages, where it
  loads the default language's index.
- **`sitemap.xml`** reads the site's `config.toml` from disk (Zola does not pass `config` to it), so the file must
  be named `config.toml` and sit at the site root.
- **Pages the templates link to.** `index.html` needs the `main_section` section. The search page's text for readers
  without JavaScript links the `main_section`, and the reading log and the map only when `reading` and `map` are
  set. The map's "For agents" list links `/map.json`, `/map.schema.json`, and `/llms.txt` only when they are listed
  in `sitemap_files`, since the theme does not write them; a build step of the site has to.

## Site hooks

Two optional files in the site's own `templates/partials/` are included by `base.html` on every page (with
`ignore missing`, so neither has to exist):

| File | Where it goes | Use it for |
|---|---|---|
| `templates/partials/head_extra.html` | In `<head>`, after the theme's stylesheet and before the `extra_head` block | Favicons, structured data (JSON-LD), extra stylesheets, alternate links. |
| `templates/partials/body_end.html` | At the end of `<body>`, after the theme's scripts and before the mark script | Small scripts that belong to the site, not the theme. |

Both see the template context of the page being rendered (`page` or `section`, `config`, `lang`, `current_path`) and
the variables `base.html` sets first, such as `here_lang` (the page's language code) and `here_tag` (its `hreflang`).

```html
{#- templates/partials/head_extra.html in the site -#}
<link rel="icon" href="{{ get_url(path='favicon.svg') | safe }}" type="image/svg+xml">
{%- if page is defined and page.date %}
<script type="application/ld+json">{"@context": "https://schema.org", "@type": "BlogPosting", "headline": {{ page.title | json_encode | safe }}}</script>
{%- endif %}
```

A site template that extends `base.html` can also fill the blocks `title`, `description`, `body_class`,
`extra_head`, `content`, and `crumbs` (the "You are here" trail in the footer).

## Example: minimal config.toml

```toml
base_url = "https://example.org"
title = "Example"
description = "Notes on building things."
theme = "seijaku"
compile_sass = true
build_search_index = true
generate_feeds = true
feed_filenames = ["rss.xml"]
taxonomies = [{ name = "tags", feed = true }]

[extra]
author = "Ada Example"

[extra.seijaku]
main_section = "articles"
nav = [
  { name = "Articles", url = "@/articles/_index.md" },
  { name = "About", url = "@/about.md" },
]
explore = [{ name = "Topics", url = "/tags/" }, { name = "RSS", url = "/rss.xml" }]
social = [{ name = "GitHub", url = "https://github.com/example" }]
```

With this, the site needs `content/articles/_index.md` and `content/about.md`; see
[getting-started.md](getting-started.md). Add `map = "@/map.md"` and `search = "@/search.md"` (with those pages)
to switch on the map and the full search.

## Example: fuller config.toml

```toml
base_url = "https://example.org"
title = "Example"
description = "Notes on building things."
theme = "seijaku"
default_language = "en"
compile_sass = true
build_search_index = true
generate_feeds = true
feed_filenames = ["rss.xml", "atom.xml"]
taxonomies = [
  { name = "tags", feed = true },
  { name = "categories", feed = true },
  { name = "series", feed = true },
]

[languages.zh]
build_search_index = false
taxonomies = []

[extra]
author = "Ada"
author_full = "Ada Example"

[extra.seijaku]
# Identity and brand
version = "aw26"
banner = "A quiet announcement."
tagline = "(a personal site)"
footer_about = """
What this site is, in a sentence or two.
"""
footer_note = "made with care"
mark = "images/mark.svg"
mark_play = true
portrait = "images/me.webp"
hero_motion = "images/hero.avif"
hero_poster = "images/hero.webp"
copyright = false
license = { name = "CC BY 4.0", page = "@/license.md", code_name = "MIT" }
privacy = "@/privacy.md"

# Navigation and footer
main_section = "articles"
projects_section = "projects"
cta = { name = "Start here", url = "@/start-here.md" }
nav = [
  { name = "Articles", url = "@/articles/_index.md" },
  { name = "Notes", url = "@/notes/_index.md" },
  { name = "Projects", url = "@/projects/_index.md" },
  { name = "About", url = "@/about.md" },
]
social = [
  { name = "GitHub", url = "https://github.com/example", handle = "example" },
  { name = "Email", url = "mailto:ada@example.org", icon = "email", footer = false },
]
footer_columns = [
  [{ title = "Explore", items = [{ name = "Articles", url = "@/articles/_index.md" }, { name = "Map", url = "@/map.md" }] }],
  [{ title = "Index", items = [{ name = "Topics", url = "/tags/" }, { name = "Reading", url = "@/reading.md" }] }],
  [{ title = "Elsewhere", social = true }],
]
footer_fx = "aurora"
scheme_toggle = true
code_copy = true

# Home page and lists
now_title = "Currently working on"
postlist_covers = true
postlist_max_tags = 3

# Map, search, and data
map = "@/map.md"
ontology = "@/ontology.md"
search = "@/search.md"
reading = "@/reading.md"
gallery = "@/gallery.md"
radar = "@/radar.md"
graph_sections = ["articles", "notes", "talks", "data"]
search_links = [
  { name = "Articles", url = "@/articles/_index.md", icon = "article" },
  { name = "Reading", url = "@/reading.md", icon = "book" },
]
portraits = "images/people"
mcp_url = "https://mcp.example.org/mcp"
categories_descriptions = { reviews = "Reviews of works from the reading log." }
series_descriptions = { handbook = "A handbook in parts, read in order." }

# Social cards and SEO
og_image = "images/og.png"
og_cards = true
og_home_title = "Notes on building things."
og_home_meta = "Ada Example · Basel"
site_verification = { google = "token" }
sitemap_files = ["llms.txt", "map.json"]

# Translations
languages = [
  { code = "en", name = "English", mark = "EN", hreflang = "en", og_locale = "en_US" },
  { code = "zh", name = "简体中文", mark = "中", hreflang = "zh-Hans", og_locale = "zh_CN" },
]

[extra.seijaku.i18n.zh]
tagline = "（个人网站）"

[extra.seijaku.i18n.zh.labels]
"Articles" = "文章"
"{n} of {total}" = "{n} / {total}"
"%b %d" = "%-m月%-d日"
```

The README's feature list is in [../README.md](../README.md).
