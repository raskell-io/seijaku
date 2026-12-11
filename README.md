# seijaku 静寂

A cinematic, hand-made [Zola](https://www.getzola.org) theme. Oversized modern
typography, a cinematic homepage hero, dense dated post indexes, and quiet
technical detail. Dark and light palettes follow the system preference, with an optional
System / Light / Dark control in the footer. No external requests, and no
JavaScript unless you enable that control (about twenty inline lines).

Inspired by premium biological-computing campaigns, translated for a personal
technical publication rather than a product company.

## Features

- **Optional announcement** — a slim site notice above the navigation, hidden
  when unset
- **Versioned brand** — seasonal `title · ver. aw26` treating the site like a
  fashion collection
- **Pill navigation** — floating translucent nav with a bevelled active state,
  and a CSS-only hamburger sheet on phones
- **Dense post index** — archive, tag, and homepage listings are dated rows
  (title, one-line deck, tags, read time); archive and tag pages group by year
- **Projects** — a tiered projects page (ventures, flagship, labs) driven by
  small TOML files, with status pills, product visuals, and a homepage strip
- **Metadata table** — a spec-sheet header on every article (duration /
  updated / topics)
- **Contents list** — automatic on long reads (8+ minutes, 3+ headings): a
  sticky rail beside the text on wide screens, a short list above it on phones;
  `extra.toc = true/false` in front matter overrides
- **Structured footer** — a brand column with a short introduction, small-type
  link groups, and a legal line; light on paper, charcoal in dark mode,
  ring-gradient rule on top. `extra.seijaku.footer_columns` lays the groups out
  column by column (`[[{ title, items = [{ name, url }] }, …], …]`, or
  `{ title, social = true }` for the social profiles) so the columns stay
  balanced; `footer_fx = "aurora"` adds slow blooms in the ring colours
- **Article covers** — `extra.cover` (and `extra.cover_alt`) shows an image beside the
  title on wide screens and under the metadata on phones. Covers get a tritone grade in the
  theme palette, film grain, and a ring border, so mixed imagery reads as one series; hover or
  focus fades back to the original. Opt out per page with `extra.cover_grade = false` or
  site-wide with `cover_grade = false` under `[extra.seijaku]`
- **Image overlay** — a click (or Enter) on an article cover opens the whole hero image (`extra.image`,
  uncropped) in an overlay; review covers and the covers on the reading page open the same way. The overlay
  zooms with a button or a double-click, pans by dragging, and closes with Escape, the close button or a click
  outside. Any element with `data-lightbox="<image url>"` (and `data-lightbox-alt`) opens it
  (`static/seijaku-lightbox.js`).
- **After the article** — related reading (`extra.related = ["slug", ...]`, otherwise posts
  that share tags) and links to the older and newer post
- **Now list** — optional `[[extra.now]]` blocks (`name`, `text`, `url`) in
  `content/_index.md` render a "What I am working on" section on the homepage
- **Search** — with `build_search_index = true`, a nav button (and the `/` key) opens a
  search dialog; the index and the elasticlunr library load on first open. Before anything is typed it shows
  doors into the site (`search_links = [{ name, url, icon }]`, default the navigation and explore lists) and the
  latest writing; typing replaces them with results
- **Code blocks** — language label (or diagram title) as a quiet first line;
  `code_copy = true` adds a copy button (a few lines of inline JS)
- **Site hooks** — create `templates/partials/head_extra.html` or
  `templates/partials/body_end.html` in your site to add tags without overriding layouts
- **"You are here"** — breadcrumb trail in the footer of every page
- **Local type** — compact Geist and IBM Plex Mono subsets, with system-stack
  fallbacks and license notes in `static/fonts/`
- **Original hero imagery** — project-local, compressed AVIF/WebP assets;
  no third-party imagery or network requests
- **Colour-scheme control** — optional System / Light / Dark toggle in the
  footer, remembered per browser; the only script the theme can emit
- Sections with optional pagination, tag taxonomy, RSS, a distinctive 404,
  print styles, reduced-motion support, and visible keyboard focus states

## Usage

```toml
theme = "seijaku"

taxonomies = [{ name = "tags", feed = true }]

[extra.seijaku]
version = "aw26"                 # optional seasonal version label
banner = "A quiet announcement." # optional; omit to hide
tagline = "(a personal site)"    # optional, next to the brand
footer_note = "made with care"   # optional footer sign-off
footer_about = "What this site is."  # optional introduction under the footer brand (markdown)
scheme_toggle = true             # optional System / Light / Dark control in the footer
mark = "images/mark.svg"         # optional monochrome SVG mark, inlined (nav + cards)
mark_play = true                 # optional: the mark blinks, follows the pointer, reacts to pokes and to the page (static/seijaku-mark.js); the eighth quick poke sends seijaku:mark-egg
portrait = "images/me.webp"      # optional circular portrait above the hero deck
hero_motion = "images/hero.avif"   # optional animated AVIF loop behind the hero
hero_poster = "images/hero.webp" # optional poster / reduced-motion fallback (defaults to images/raskell-hero.webp)
og_image = "images/og.png"       # optional default social image
main_section = "articles"        # section listed on the homepage
projects_section = "projects"    # optional; enables the homepage projects strip
cta = { name = "Start here", url = "@/start-here.md" }   # optional nav button
nav = [
  { name = "Articles", url = "@/articles/_index.md" },
  { name = "Projects", url = "@/projects/_index.md" },
  { name = "About", url = "@/about.md" },
]
explore = [ { name = "Tags", url = "/tags" }, { name = "RSS", url = "/rss.xml" } ]
social = [ { name = "GitHub", url = "https://github.com/you" } ]
```

### Projects

`content/projects/_index.md` uses `template = "projects.html"` and lists tiers,
each naming the project slugs to show in order. Every project is a small TOML
file at `data/projects/<slug>.toml` with `title`, `description`, `status`,
optional `logo` or `image`, `stack`, `links`, and `featured`. See `theme.toml`
for the full shape. Projects have no pages of their own; cards link out.
A tier can carry a call to action between its head and its cards:
`cta = { eyebrow = "...", title = "...", text = "...", links = [{ name = "...", url = "@/invest.md" }] }`.
A project with a brandtype shows it as the card title: `wordmark` (and `wordmark_dark`) sit beside the
`logo`, or `logo_wide = true` marks a logo that already holds the name. The description then opens
with the name in bold. `pitch = "@/..."` names an investor brief, linked from `project_cards(pitch=true)`.
Pages with `template = "venture.html"` and `extra.project = "<slug>"` render such a brief: a hero in the
project's colours, section links from the headings, and the page's building blocks.
Cards can carry `support = [{ name, url }]` (GitHub Sponsors, Open Collective, Ko-fi, ...) and
`tagline` for the `support_cards` shortcode.

### Reading tracks

A page with `template = "tracks.html"` lists `[[extra.tracks]]` (title, deck, items), drawn as numbered rows of
cards, an optional `[extra.quick]` (title, deck, items) as a row of compact cards above them, and an optional
`[extra.gallery]` (title, deck, items of pages) as a row of wide cards showing each page's own artwork (`image`, else its
`og_image`), with a review's rating. An item is a page
(`path = "articles/x.md"`), a work from the reading log (`work = "<id>"`, its cover upright, linking to its row on
the reading page), a project (`project = "<slug>"`, its logo on its brand colour, linking to its first link), or a
link (`url`, `title`); `note` replaces the description. Every card shows its kind with its icon; a review without
a cover of its own shows the cover of the work it reviews. Items whose page is still a draft are left out until
the page is published, and the step count ("2 of 4") counts only what is shown. Four cards sit in one row of four.

### Kind labels and language squares

Post lists label notes, talks and reviews in front of the title; lists that mix kinds (the home page's latest
writing, topic pages) label articles too (`show_kinds = true` before including `partials/post_list.html`), and so
does a section with `show_kinds = true` under `[extra]` in its `_index.md`. Each row gets one label; a review is
labelled a review.
When a page exists in more than one language, a row of small squares after its title in lists and in its page
eyebrow shows every language it exists in, each in its own script (`mark`, such as EN, 中, 한; the code
otherwise), in the same order on every version: the language shown is filled, the others link to their
version and fill on hover (`partials/lang_squares.html`, from `extra.seijaku.languages`). A `reading = true` block in the home page's `[[extra.now]]` list shows what the reading log has as being read, in a row of its own above the list's heading ("Reading now", with the cover) and as one quiet line under the hero's buttons; both disappear while nothing is being read. The home page's now list takes its heading from `extra.seijaku.now_title`
(default "What I am working on"), and the reading item spans the full width.

### Covers in post lists

Set `postlist_covers = true` under `[extra.seijaku]` to show pictures in the lists (`partials/post_list.html`):
each article row gets a small 3:1 thumbnail between its text and its toggle, toned with the site grade until the
row is hovered, and leaves its opened panel to the reading time and the chapters. The picture is `extra.cover`,
else `extra.image`; a review without either uses its review card as an AVIF beside `extra.og_image`
(`review-x.png` becomes `review-x.avif`, when that file exists), else the work's cover from the reading log,
upright. Phones leave the thumbnails out. With the same setting the home page's selected writing
(`selected` under `[extra]` in `content/_index.md`) becomes a row of cards with the picture on top
(`partials/post_cards.html`). Off by default.

### Facet filters on a post list

Set `facets = ["topic", "technology", "form", "length", "series"]` under `[extra]` in a section's `_index.md`
to put filters above its list (any subset, in that order). Topics are the `domain` tags of the tag
vocabulary, each post's tags rolled up through `broader`; technologies are the `technology` tags;
form picks out reviews; length comes from the reading time. The whole section is listed on one page,
the choice is kept in the URL, and without JavaScript the list shows in full. Topic pages (one term of the
`tags` taxonomy, and series and category pages) carry the same filters over everything filed under the term,
with form extended to articles, notes and talks.

### The map

`template = "map.html"` draws the whole site as one graph (`partials/graph_data.html`,
`static/seijaku-map.js`): pages from `graph_sections` (a section named `data` gives dataset nodes), topics and their `broader` links, series,
categories, works from the reading log, their authors (anyone with two or more works in the log, and anyone a page names in `extra.people`, joined to it with "names"), and projects. Every link is written as `[subject, object, relation]`
(about, broader, links_to, part_of, in_category, mentions, in_group, related, reviews, discusses, cites, by), so consumers
of the graph know what a line means and which way it points. Every node is the same disc, ringed in its kind's colour
and carrying its kind's icon from `partials/kind_icons.html` (reviews, and the kind of each work, have their own),
sized by its links; the legend shows the same icons. The kinds legend rests as a stack of chips and fans
out into labelled pills on hover, keyboard focus, or a first tap; a Full screen button uses the Fullscreen
API and covers the page where that is missing (iPhone). A field finds any node by name; a selected node's card lists
its neighbours grouped by relation (broader topics, links to, linked from, reviews, ...), each one a step further; the
selection is kept in the URL (`#<node id>`), so a view can be shared and back and forward move through it. While
nothing is selected, "Start with" offers the most connected concept topics. Nodes are pulled towards an anchor for
their root topic, so related fields gather, and the many filing lines stay faint while topic-to-topic and page-to-page
lines carry the picture. By default the map shows only the works some page reviews, discusses, or links to, and the
topics the writing or a project is filed under; a "Whole reading log" chip in the legend brings in the rest (a link
to a hidden work switches it on). Under the map, Export saves the graph as a PNG, an AVIF, or
an SVG (AVIF uses the browser's encoder or, where there is none, the WebAssembly codec of `@jsquash/avif` in
`static/vendor/avif/`, loaded only when asked for; the SVG embeds the site's font), and "For agents" links `/map.json`, its schema, the site index, and an MCP server
when `extra.seijaku.mcp_url` is set. Articles, notes, and topics end with a small
"On the map" view of their own neighbourhood (`partials/local_map.html`).

### Search

`template = "search.html"` makes a search page over everything the site has: pages from
`extra.seijaku.search_sections` (default `graph_sections`), works from the reading data, projects,
topics, and every external link the pages cite (merged by URL, with the citing pages, and marked when
they sit under a "References" heading). Point `extra.seijaku.search = "@/search.md"` at it and the nav
dialog (press `/`) searches the same index, fetched from that page on first use. Filters are a chip per
kind with live counts; Zola's elasticlunr index adds matches from page bodies. `?q=` and `?type=`
(article, review, note, talk, dataset, work, project, topic, link) keep the state in the URL.

### Datasets

A section with `template = "datasets.html"` and `page_template = "dataset.html"` publishes data files. Each page
describes one file under `static/` and takes, under `[extra]`: `file = "data/<slug>.json"` (the path under
`static/`, so it is served at `/data/<slug>.json` beside the page at `/data/<slug>/`), `licence` and `licence_url`,
`sources = [{ title, author, publisher, year, isbn, url }]`, `reads` (works from the reading log), `format`
(default: the file's extension in capitals), and `counts` (the top-level arrays to count; default all of them).
The page shows a download button and a spec sheet (file, format, record counts, licence, date, sources, reading,
topics), then the body, which may embed a figure drawn from the file. The index lists every dataset with its
description, record counts (`partials/dataset_facts.html`, read from the JSON at build time), format, licence,
and links to the page and the raw file; a translated index lists the same datasets in its own chrome. Put the
section in `graph_sections` and its pages become dataset nodes on the map and Data results in search
(`?type=dataset`; the garden row carries the file's URL and licence).

### Reading log

A page with `template = "reading.html"` lists the works in `data/reading.toml` (config
`reading_data`): `[[works]]` with `id`, `title`, `subtitle`, `author`, `kind` (book, novel, paper,
report, article, essay, journal), `year`, `edition` or `publisher`, `url`, `status` (reading, on-hold, next, backlog,
read, set-aside), `started` / `finished` (a month, "YYYY-MM", shown as "October 2026", or a
year, "YYYY", when that is all that is known; read works need `finished`),
`topics` (tag slugs), a one-line `take`, `cover` (a path under `static/`), `rating` (1 to 10, shown on the row and in
the review's details), and `suggested_by` / `suggested_url` / `suggested_note` to credit a reader who
suggested the work. Each row shows the
cover, graded with the theme's tritone until hovered or opened (works without one get a typographic
tile), with title and author; the rest opens below them, and `/reading/#<id>` opens that row.
Shelves are Reading now, On hold, Up next, Backlog, Read (by year), and Set aside
(`partials/shelf.html`): Reading now, On hold, and Up next always show; the backlog, set-aside works, and all but the two most
recent years fold into `<details>` that show a count and a strip of covers while closed. Filters open the shelves
with matches and hide the rest; facets announce changes with a `facets:update` event; `facets = ["form", "topic"]` under the page's `[extra]` adds filters. Point
`extra.seijaku.reading = "@/reading.md"` at the page so map nodes and references link to it.

Taxonomies other than tags (series, categories) take a one-line description per term from
`extra.seijaku.<taxonomy>_descriptions = { <slug> = "..." }` and an index deck from
`extra.seijaku.<taxonomy>_deck`. Categories appear in the article eyebrow, on the map as hollow squares,
and get their own social card.

A review is any article or note with `review = "<id>"` under `[extra]`: it gets a "Review of" row
(notes: an "On ..." line), a review label in post lists, and the work's title on the reading page
opens it. Pages that discuss a work without reviewing it name it in `reads = ["<id>", ...]`. On the
map, works are nodes with their kind's icon (book, paper, report, ...) joined to their topics, their reviews and mentions,
and any page that links to the work's `url`.

### Gallery

A page with `template = "gallery.html"` shows the photographs in `data/gallery.toml` (config
`extra.seijaku.gallery_data`) as one stream, newest first: `[[photos]]` with `id`, `file` (a path under
`static/`), `width`, `height`, `alt`, `caption`, `taken` (`"YYYY-MM"` or `"YYYY"`), `topics`, and optionally
`place`, `page` (the page it illustrates, `"articles/<slug>"`), `work` (a work in the reading log), and
`graded = true` for a file that already carries the theme's tritone. Other photos get the grade laid over
them, fading away on hover or focus. Chips filter by topic, place, and year, and a click opens the photo in
the image overlay.

Set `gallery = "@/gallery.md"` under `[extra.seijaku]` to connect it: topic pages then show a strip of
their photos (`partials/photo_strip.html`), the map draws photo nodes linked to their topics, page, and work,
and search lists them under Photos.

### Resource-type icons

Every label that names a kind of resource carries its icon: the note, talk, and review badges in post
lists, the section and category in a page's eyebrow, the form filters, and the kind of each work in the
reading log (on its row and on the tile shown when a work has no cover). The icons are
[Phosphor](https://phosphoricons.com) duotone (MIT), kept as one sprite in `partials/kind_icons.html` that
`base.html` includes once per page, and drawn with `icons::kind(k)` from `macros/icons.html`: article,
note, talk, dataset, project, series, review, book, novel, paper, report, essay, journal, and topic and link for the search results and chips (`static/seijaku-search.js` draws the same sprite). They take the size and
colour of the text around them. A new kind gets a `<symbol id="kicon-<kind>">` in the sprite and its name
in the macro's list. Import the macro beside `i18n` in any template that includes a partial using it.

### Translations

The theme works with Zola's multilingual sites. Translate a page by adding `<name>.<code>.md` next to it
(`about.zh.md`, `_index.ko.md`); its URL keeps the original name under a language prefix (`/zh/about/`).

```toml
[languages.zh]
build_search_index = false   # translated pages search the default language's index
taxonomies = []

[extra.seijaku]
languages = [
  { code = "en", name = "English", mark = "EN", hreflang = "en", og_locale = "en_US" },
  { code = "zh", name = "简体中文", mark = "中", hreflang = "zh-Hans", og_locale = "zh_CN" },
]

[extra.seijaku.i18n.zh]
tagline = "..."              # replaces the footer tagline
footer_about = "..."         # replaces the footer introduction

[extra.seijaku.i18n.zh.labels]   # English interface text = translation; {name} is a placeholder
"Articles" = "文章"
"{n} of {total}" = "{n} / {total}"
"%b %d" = "%-m月%-d日"        # date formats are labels too
```

With `languages` set, the footer gets a language switch, and every translated page gets `lang`,
hreflang alternates with `x-default`, and `og:locale` with its alternates. Links in the navigation, footer,
and templates go through `i18n::url(path, lang, base)`: an `@/` path follows its translation, and a site
path such as `/tags/` gets the language prefix, so every page they point to must exist in every language.
Translated section indexes with no pages of their own list the default language's pages. For tags, series,
and categories, which Zola builds per language, add a page per language with
`template = "taxonomy_index.html"`, a `path` such as `"zh/tags"`, and `extra.taxonomy` (plus `extra.term` for
one term); it renders the default language's taxonomy in that language. Labels reach the theme's scripts as
`window.SEIJAKU_I18N`. In templates, use `{% import "macros/i18n.html" as i18n %}`, then `i18n::t(text=...,
lang=lang, config=config)`, `i18n::url(path="@/about.md", lang=lang, base=config.default_language)`, and
`i18n::status(p=..., lang=lang, config=config)` for project badges. Chinese and Korean get CJK font stacks.
Social cards (`og_cards = true`) carry their data in the page's language: labels, dates, and counts go
through the i18n labels. A translated page shares the default language's card unless
`og_cards_translated = true`, which points it at its own card, `og/<lang>/<path>.png`.
`extra.seijaku.sitemap_files` (paths under the site root) adds files that are not pages, such as llms.txt and JSON data, to the end of the sitemap. The sitemap lists the same hreflang alternates (`xhtml:link`, x-default the default language) for every URL that
exists in more than one language, and leaves out redirect stubs (`extra.redirect_to`).

Topics can be translated too: `data/tags.<lang>.toml` gives each slug of the vocabulary a `name` and
`description` in that language, and `i18n::topic(slug, field, fallback, lang, base)` and
`i18n::topic_url(slug, lang, base, used)` show and link them; the topic lists, filters, tags under posts, the
map, and topic pages use these. A topic page in another language is a page named
`content/taxonomy-tags-<slug>.<lang>.md` with `template = "taxonomy_index.html"`, `path = "<lang>/tags/<slug>"`
and `extra.term`; generate them rather than writing them by hand. Pages named
`content/taxonomy-<taxonomy>[-<term>].<lang>.md` are also how the language switch and hreflang find the same
taxonomy page in another language (`i18n::tax_url`).

### Search consoles

`extra.seijaku.site_verification = { google = "...", bing = "...", yandex = "..." }` puts the ownership tags of
Google Search Console, Bing Webmaster Tools, and Yandex Webmaster in every page head; leave it out when the site is
verified through DNS. Feeds in `feed_filenames` are announced with their own type (Atom or RSS), and a social card's
alt text is the title and the description, or `extra.og_image_alt` on a page with a hand-made card.

### Building blocks for pages

Shortcodes that set parts of a page apart from the running text:

- `{{ project_cards(slugs=["a", "b"]) }}`: the projects page cards, inside any page
- `{{ support_cards(slugs=["a"]) }}`: ways to fund an open-source project, from its `support` list
- `{% tiles(cols=3) %} - **Title**: text {% end %}`: a list set as a grid of tiles; numbered lists count up
- `{% card(title, url, eyebrow, meta, links=["Name|url"]) %} markdown {% end %}`: a card around a block of prose
- `{% panel(eyebrow, title, links=["Name|url"], contact=true) %} markdown {% end %}`: a call to action in a gradient frame
- `{{ copy(text="name [at] example.org") }}`: inline text with a small raised copy button; `value` is what it copies,
  " [at] " and " [dot] " turn into "@" and "." only in the browser, `code = true` sets the text as inline code
- `{{ contact() }}`: the `extra.seijaku.social` profiles as buttons (per item: `icon` (github, x, linkedin, mastodon, bluesky, email, rss, key), `handle`, `rel` in place of "me noopener", `wide = true` for a row of its own, and `contact`, `footer`, `panel = false` to leave it out of the contact buttons, the footer, or the panels)
- `{% quote(source, url) %} markdown {% end %}`: a quotation set apart, in italics, with its source under it after a dash (drawn by the stylesheet); Markdown copies turn it into a block quote
- `{% x_post(name, handle, url, date, views, avatar, more) %} markdown {% end %}`: a post on X, laid out as X shows one, with nothing loaded from X; `date` is ISO, `avatar` a picture under `static/` (else the first letter), `more = true` adds "Show more" for a post quoted in part; Markdown copies turn it into a block quote with the author, date, and link

`zola serve` does not watch `data/`, so restart it after editing project files.

Develop the theme in isolation with `zola serve` in this directory — the
bundled `config.toml`, `content/`, and `data/` are a self-contained demo that
currently mirrors raskell.io's real content.

## License

MIT
