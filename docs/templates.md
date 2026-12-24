# Templates

This page describes every page template seijaku ships in `templates/`: what it renders, how a page or section picks
it, which front matter and data files it reads, and where it links. It ends with the shapes of the data files the
templates read (projects, the reading log, the gallery, the topic vocabulary, the radar) as short TOML examples.
Configuration keys are in [configuration.md](configuration.md); every `extra` key of the front matter is in
[front-matter.md](front-matter.md); shortcodes are in [shortcodes.md](shortcodes.md).

## Contents

- [Choosing a template](#choosing-a-template)
- [base.html](#basehtml)
- [index.html](#indexhtml)
- [section.html](#sectionhtml)
- [page.html](#pagehtml)
- [note.html](#notehtml)
- [map.html](#maphtml)
- [search.html](#searchhtml)
- [reading.html](#readinghtml)
- [gallery.html](#galleryhtml)
- [memes.html](#memeshtml)
- [datasets.html and dataset.html](#datasetshtml-and-datasethtml)
- [projects.html](#projectshtml)
- [venture.html](#venturehtml)
- [tracks.html](#trackshtml)
- [radar.html](#radarhtml)
- [peers.html](#peershtml)
- [ontology.html](#ontologyhtml)
- [taxonomy_list.html, taxonomy_single.html, taxonomy_index.html](#taxonomy_listhtml-taxonomy_singlehtml-taxonomy_indexhtml)
- [404.html](#404html)
- [sitemap.xml](#sitemapxml)
- [Shared parts](#shared-parts)
- [Data files](#data-files)

## Choosing a template

Zola picks `index.html` for the home page, `section.html` for sections, `page.html` for pages, the taxonomy
templates for taxonomies, `404.html`, and `sitemap.xml` on its own. Every other template is chosen in front matter:

| Template | Set in | How |
|---|---|---|
| `note.html` | `content/notes/_index.md` | `page_template = "note.html"` |
| `map.html`, `search.html`, `reading.html`, `gallery.html`, `tracks.html`, `radar.html`, `peers.html`, `ontology.html`, `venture.html`, `taxonomy_index.html` | a page | `template = "..."` |
| `projects.html` | a section `_index.md` | `template = "projects.html"` |
| `datasets.html` and `dataset.html` | a section `_index.md` | `template = "datasets.html"` and `page_template = "dataset.html"` |

## base.html

The frame every template extends. It renders:

- **The head:** title and description, Open Graph and Twitter tags, `og:locale` and its alternates, the canonical
  link, `hreflang` alternates with `x-default`, `article:published_time`, `article:modified_time`, and
  `article:tag` for dated pages, a link per feed in `feed_filenames`, search console tags
  (`site_verification`), the stylesheet `seijaku.css`, and the site hook `partials/head_extra.html`.
- **The body:** the kind icon sprite and the grade filter (once per page), a skip link, the optional `banner`, the
  navigation (`partials/nav.html`), the page, and the footer: brand and introduction, the "You are here" trail,
  the link columns, the legal line (copyright, `footer_note`, `version`, licence and privacy), the language switch,
  and the colour-scheme control.
- **The search dialog** when the site builds its search index (see [search.html](#searchhtml)), then the scripts:
  the image overlay (`seijaku-lightbox.js`), the code copy button (`code_copy`), the site hook
  `partials/body_end.html`, the mark script (`mark_play`), the collapsing navigation, and a small fix that loads
  lazy images when a closed `<details>` opens.

Blocks a template can fill: `title`, `description`, `body_class`, `extra_head`, `content`, `crumbs`.

## index.html

The home page, rendered from `content/_index.md`. In order:

1. **The hero.** The page body is the hero text, over `hero_motion` when it is set, with the optional `portrait`.
   Two buttons: "Read the writing" (the `main_section`), and "Explore the map" when `map` is set, else "Explore the
   index" (`/tags/`). With a `reading = true` item in the now list and works with `status = "reading"`, one quiet
   line under the buttons names what is being read.
2. **Selected writing.** `extra.selected` in the default language's `content/_index.md`: a list of content paths
   (`"articles/x.md"`). On a translated home page each is swapped for its translation where one exists. Shown as a
   post list, or as cards with `postlist_covers = true` (`partials/post_cards.html`). Selected pages are left out
   of the latest writing below.
3. **Latest writing.** The eight newest pages of `main_section`, with notes from `content/notes/` mixed in unless
   `extra.latest_notes = false`, in which case the heading gets an "All notes" link. Rows carry kind labels. A
   translated home page adds a line saying most of the writing is in English.
4. **The now list.** `[[extra.now]]` blocks (`name`, `text`, `url`) under the heading `now_title`. A block with
   `reading = true` becomes a row of its own above the heading: the cover, title, author, and (in the default
   language) the one-line `take` of every work being read, linked to its row on the `reading` page, then the
   block's `text`; `name` defaults to "Reading now". The row is left out while nothing is being read.
5. **Projects.** With `projects_section` set, up to four projects marked `featured = true`, in tier order, under the
   projects section's title, with a link to the whole section.

## section.html

Any section without its own template. The header shows the entry count (with language squares), the title, and the
description; the section body becomes an introduction. Pages are listed as dense dated rows grouped by year
(`partials/post_list.html`).

| Front matter | Effect |
|---|---|
| `paginate_by` (Zola) | Paginated, with Newer and Older links. |
| `extra.show_kinds = true` | Labels every row with its kind, articles included. |
| `extra.facets = [...]` | Filters above the list; the whole section is listed on one page. See [Facet filters](#facet-filters). |

A translated section (`_index.<code>.md`) lists the default language's pages, each replaced by its translation
where one exists, so a section with few translations still lists everything.

### Kind labels and language squares

Post lists label notes and talks in front of the title, and a page with `extra.review` as a review. Lists that mix
kinds (the home page, topic pages, a section with `show_kinds = true`) label articles too. Each row gets one label;
a review is labelled a review only.

When a page exists in more than one language, a row of small squares after its title (in lists, and in its page
eyebrow) shows every language it exists in, in the order of `languages`, each with its `mark` (EN, 中, 한; else the
code). The language shown is filled; the others link to their version (`partials/lang_squares.html`).

### Covers in post lists

With `postlist_covers = true`, each article row shows a small 3:1 thumbnail, graded until the row is hovered. The
picture is `extra.cover`, else `extra.image`; a review without either uses its review card as an AVIF beside
`extra.og_image` (`review-x.png` becomes `review-x.avif`, when that file exists), else the cover of the work it
reviews, upright. Without the setting, an article row with a cover or chapters opens a small panel with the reading
time, the cover, and links to its chapters.

### Facet filters

`extra.facets` in a section's `_index.md` puts filters above its list, in the order given:

| Facet | Chips |
|---|---|
| `topic` | The `domain` topics of the vocabulary; each page's topics are rolled up through `broader` (up to three levels) to their domains. Technology topics are not rolled up. |
| `technology` | The `technology` topics, matched directly or through a page topic's `broader`. |
| `form` | Reviews (pages with `extra.review`). On topic pages also articles, notes, and talks. |
| `length` | Under 10, 10 to 20, and over 20 minutes of reading time. |
| `series` | The terms of the `series` taxonomy. |
| `kind` | Garden, blog, website: the `kind` of a peer or bookmark. |
| `relation` | The XFN relation of a peer: friend, colleague, acquaintance, met in person. |

The bar holds a find field (`extra.facets_find = true`), a Filter button that opens the rows, and the order (newest or
oldest first). Under it stand the six most used choices of one facet (`extra.facets_quick`, by default the first in
`facets`), and what is chosen, each a click away from being taken back.

Every list uses this one bar (`partials/facets.html`): sections, topic pages, the topics index, the reading log, peers and
bookmarks, the gallery, and the memes. A template sets variables before the include:

| Variable | Effect |
|---|---|
| `facet_list` | The rows, from the table above. |
| `facet_html` | More rows as markup, in a `{% set facet_html %}` block, for a page with facets of its own (`gallery.html` and `memes.html` do this). |
| `facet_items` | The CSS selector of the items, each carrying `data-<facet>`, and `data-search` for words beyond its text. Default `.postlist__item`. |
| `facet_search`, `facet_hint` | The find field and its placeholder. All words must match; case and accents do not matter. |
| `facet_sort` | The orders on offer, from `"new"`, `"old"`, `"shuffle"`. |
| `facet_quick`, `facet_quick_n` | The facet whose most used choices stand under the bar, and how many (6). |
| `facet_min` | The fewest items for which the bar shows: 5 on topic pages, 6 on peers and bookmarks (`extra.facets_min`) and the gallery. |
| `facet_more` | How many chips a row shows before the rest fold behind "n more": 14 on sections (`extra.facets_more`), 8 on peers. |

Peers and bookmarks have topic, kind, and (peers) relation; `extra.facets` overrides them. Their toolbar sorts newest first
or A to Z (`?sort=name`) and opens a random site among those shown.

One choice per facet, all combined. Counts show what each choice would leave; chips nothing uses are dropped. Everything is
kept in the URL (`?topic=agents&length=long&find=rust&sort=old`), and without JavaScript the bar stays hidden and the list is
complete. The script dispatches `facets:update` on `document` after every change (`{ active, shown }`), and listens for
`facets:set` (`{ facet: value }`), with which a page chooses for the reader.

## page.html

Any page without its own template: articles, and pages such as About.

- **Eyebrow:** the section (with its kind icon) and the page's categories, a review category with the review icon,
  then the language squares. A page at the site root shows its title as the eyebrow only when it has a `headline`.
- **Header:** the title (or `extra.headline`, inline HTML allowed), the description, and the metadata table
  (`partials/meta_table.html`) when the page has a date, an update date, or topics: duration, published or
  updated, series, "Review of" and "Rating" for a review, "Reading" for `extra.reads`, and topics.
- **Cover:** `extra.cover` beside the header on wide screens (under the metadata on phones), graded unless
  `cover_grade` is off. A click opens `extra.image` (the uncropped hero) in the image overlay. A review without a
  cover shows the reviewed work's cover in a narrower column. `extra.portrait` replaces the cover with a round
  portrait.
- **Banner:** `extra.banner` replaces the whole header with a wide image card, the headline set over its darker
  side, and the portrait overlapping its lower edge.
- **Contents:** a contents list when the page has three or more headings and eight or more minutes of reading time;
  `extra.toc` overrides. A sticky column on wide screens, a list above the text on phones,
  where a Contents button also comes back on scrolling up and opens the list as a sheet.
- **In short:** `extra.in_short`, a closed box above the text.
- **Footer** (dated pages inside a section): "Cite this" (APA, MLA, plain, BibTeX), "On the map" (with `map` set), related reading
  (up to three: `extra.related`, else pages of the same section sharing two or more topics, then one), and the
  older and newer page.

## note.html

A short page: eyebrow ("Note", or "Reading note" with `extra.review`), date and update date, title, "On" the
reviewed work, the topics as a row of links, then the text. No cover, no reading time, no contents list. The footer
has "Cite this", "On the map", and the older and newer note.

## map.html

`template = "map.html"` draws the whole site as one graph (`partials/graph_data.html`, `static/seijaku-map.js`),
with the same index as plain lists underneath for readers without JavaScript.

**Nodes.** Pages from `graph_sections` (articles, notes, talks, datasets), every topic in the vocabulary (topics
nothing is filed under too), series, categories, projects and their tier groups (from `project_sections`), works
from the reading log, people (anyone with two or more works in the log, and anyone a page names in `extra.people`),
photos (with `gallery` set), and radar entries (with `radar` set and its page published).

**Links.** Each is written as `[subject, object, relation]`:

| Relation | From, to |
|---|---|
| `about` | a page, project, work, photo, or radar entry to a topic |
| `broader` | a topic to its broader topic |
| `part_of` | a page to its series |
| `in_category` | a page to its category |
| `links_to` | a page whose body links another graph page |
| `mentions` | a page whose body links a project's URL or names it (names of five letters or more) |
| `in_group` | a project to its tier |
| `related` | a project to the projects in its `related` list |
| `names` | a page to a person in its `extra.people` |
| `by` | a work to its author |
| `reviews` | a page with `extra.review` to that work |
| `discusses` | a page with the work in `extra.reads` |
| `cites` | a page whose body links the work's `url` |
| `illustrates` | a photo to its `page` |
| `depicts` | a photo to its `work` |
| `evidence` | a radar entry to its `evidence` pages |

**On the page.** A legend of kinds (a stack of chips that fans out on hover, focus, or a first tap), zoom and full
screen buttons, a field that finds a node by name, "Start with" (the busiest concept topics), and a card for the
selected node listing its neighbours by relation. The selection is kept in the URL (`#<node id>`). By default the
map shows only the works some page reviews, discusses, or links to; a "Whole reading log" chip brings in the rest.
Under the map: export as PNG, AVIF, or SVG; a "For agents" list linking `/map.json`, `/map.schema.json`, and
`/llms.txt` when `sitemap_files` lists them, and the MCP server when `mcp_url` is set; and, with `ontology` set, a card linking the key to the map.

**Front matter:** `extra.project_sections` (default `[projects_section]`, else `["projects"]`). Set
`map = "@/map.md"` to point the rest of the site at the page: articles, notes, datasets, and topic pages then end
with a small "On the map" view of their own neighbourhood (`partials/local_map.html`) that loads the graph from it.
Without `map` those boxes are not drawn. Person nodes link a search for the name on the `search` page.

## search.html

`template = "search.html"` makes a search page over everything the site has (`partials/garden_data.html`, inline on
the page; `static/seijaku-search.js`):

- pages from `search_sections` (default `graph_sections`), with their topics, categories, and a meta line (the
  event of a talk, the format and licence of a dataset, the reading time of an article);
- works from the reading log (opening their review when there is one);
- projects from the tiers of `extra.project_sections`;
- photos (with `gallery` set) and radar entries (with `radar` set and its page published);
- topics from the vocabulary;
- every external link cited in the pages, merged by URL with the pages that cite it, and marked when it sits under
  an `<h2>` with the anchor `references` (a Markdown `## References`).

A chip per kind filters the results with live counts; `?q=` and `?type=` keep the state in the URL. The types are
`article`, `review` (pages in the `reviews` category), `note`, `talk`, `dataset`, `work`, `project`, `radar`,
`photo`, `topic`, and `link`. Zola's full-text index adds matches from page bodies; it is large, so results from the
garden index show first and its matches join them when it has loaded.

A query over every kind comes back grouped, the kind with the best match first, a few results each and "See all" for
the rest. Before anything is typed, and when nothing is found, the page offers the topics used most. Enter moves to the
first result (in the dialog it opens it) and, on a touch screen, puts the keyboard away. The page shows its title but not
its description, which stays in the metadata. On phones the field and one row of kinds stay at the top while the results
scroll, and the dialog fills the screen. In a translated language the topics carry their translated names
(`data/tags.<lang>.toml`).

Point `search = "@/search.md"` at the page and the dialog (the nav button, or the `/` key) searches the same index,
fetched on first open (a page in another language uses the search page in that language). Without it the dialog searches the writing only.

**Front matter:** `extra.project_sections`.

## reading.html

`template = "reading.html"` lists the works in the reading log (`reading_data`) on shelves
(`partials/shelf.html`, `partials/work_row.html`):

| Shelf | Works | Shown |
|---|---|---|
| Reading now | `status = "reading"` | always open |
| On hold | `"on-hold"` | always open |
| Up next | `"next"` | always open |
| Backlog | `"backlog"` | folded |
| Set aside | `"set-aside"` | folded |
| Read in &lt;year&gt; | `"read"`, by the year of `finished` | the two most recent years open, older years folded |

A folded shelf shows its count and a strip of up to seven covers. A button opens or folds every shelf.

Each row shows the cover (graded, except works being read; a typographic tile with the kind's icon when there is no
cover), the title (linking the review when there is one, labelled "reviewed"), and the author. The row opens for the
kind and year, the edition or publisher, the date line ("Started", "Finished", or "Set aside" with the month), the
rating, subtitle, `about`, `take`, who suggested it, links to reviews, pages that discuss it, and the work itself,
and its topics. A cover opens in the image overlay. `/reading/#<id>` opens that shelf and row.

**Front matter:** `extra.facets = ["form", "topic"]` adds filters (form: books, novels, papers, and so on). Filters
open every shelf with a match and hide the rest. The page body is an introduction.

Point `reading = "@/reading.md"` at the page so work references, map nodes, and search results link to it.

A **review** is any article or note with `extra.review = "<id>"`: it gets the "Review of" and "Rating" rows (a
note: an "On ..." line), a review label in lists, and the work's title on the reading page opens it. Pages that
discuss a work without reviewing it name it in `extra.reads`.

## gallery.html

`template = "gallery.html"` shows the photographs in `gallery_data` as one stream, newest first. Each photo shows
its caption, place, and month, the page it illustrates ("From ..."), and its topics; a click opens it in the image
overlay. A photo without `graded = true` gets the tritone grade laid over it, fading on hover or focus.

Chips filter by topic, place, and year (each row appears when there are two or more values). The choice is kept in
the URL (`?topic=basel&year=2026`), and `/gallery/#<id>` scrolls to a photo. Place names are interface labels, so a
translated page can name them in its language.

Set `gallery = "@/gallery.md"` and topic pages show a strip of their photos (`partials/photo_strip.html`), the map
draws photo nodes, and search lists photos.

## memes.html

`template = "memes.html"` hangs every meme in `memes_data` on one wall, newest first, as plain pictures in the theme's
tritone, which lifts on hover. A click opens the picture in its own colours, with its details under it: who made it, the page
it hangs on, where it is from, and its topics, each a filter. The filter bar is the shared one
([facets](#sectionhtml)). Set `memes = "@/memes.md"` and the memes are in search too.

```toml
[[memes]]
id = "context-is-the-product"             # the anchor on the page
file = "covers/context-is-the-product.avif"   # path under static/
page = "articles/context-is-the-product"  # the page it hangs on, as a content path
by = "raskell"                            # raskell (made or edited here) or found
hero = true                               # the picture at the top of its article; optional
date = "2026-06-01"
kind = "film"                             # film, tv, game, painting, web; optional
from = "The Matrix"                       # optional
with = ["pixel crab"]                     # optional
alt = "The picture and every word on it."
```

## datasets.html and dataset.html

A section with `template = "datasets.html"` and `page_template = "dataset.html"` publishes data files. Each page
describes one file under `static/`.

**dataset.html** shows the eyebrow (Dataset, date, update date), the title and description, a download button and a
link to the raw file, and a spec sheet: file, format, record counts (JSON only), licence, published or updated,
sources, reading, and topics. Then the body, then "Cite this" and "On the map".

**datasets.html** lists every dataset with its description, record counts, format, licence, date, and links to the
page and the raw file. The section body is the introduction. A translated index lists the default language's
datasets in its own chrome.

Record counts (`partials/dataset_facts.html`) are read from the JSON at build time: the length of a top-level array,
or of each top-level array in an object, or of the keys in `extra.counts`.

**Front matter:** `extra.file`, `licence`, `licence_url`, `sources`, `reads`, `format`, `counts`, and the top-level
`updated`; see [front-matter.md](front-matter.md#datasets). Put the section in `graph_sections` and its pages become
dataset nodes on the map and Data results in search.

## projects.html

`template = "projects.html"` on a section lists projects in tiers. Projects have no pages of their own; cards link
out. Each project is a TOML file at `data/projects/<slug>.toml` (see [below](#dataprojectsslugtoml)).

```toml
+++
title = "Projects"
template = "projects.html"

[extra]
count_label = "projects"     # the word after the count in the eyebrow
tiers = [
  { key = "venture", title = "Ventures", deck = "One line.", projects = ["raskell-01"],
    cta = { eyebrow = "Open to investment", title = "Back a venture early.", text = "One paragraph.",
            links = [{ name = "Investor briefs", url = "@/invest.md" }] } },
  { key = "lab", title = "Labs", size = "compact", projects = ["hx", "bhc"] },
]
+++
```

| Tier field | Effect |
|---|---|
| `key` | The tier's anchor (`#tier-<key>`) and class. |
| `title`, `deck` | The tier's heading and one line under it. |
| `projects` | Slugs, in display order. A tier with none is not drawn. |
| `size` | An extra class on the card list (`projects--<size>`). |
| `cta` | `{ eyebrow, title, text, links = [{ name, url }] }`: a call to action under the cards. |

The section body is shown under the header. A card (`partials/project_card.html`) shows the status in a notch, the
product visual (`image`), the brand (logo and wordmark, or a wide logo; else the logo above a text title; else a
monogram), the description, an `evidence` link, and the links: the first is the main action, `GitHub` and `Docs`
become round icon buttons. `accents` give the card a glow in the project's colours; `stack` adds a bar at the
bottom. `[i18n.<code>]` in the data file translates the title and description.

The home page strip, the map (project nodes and tier groups), and search read the same tiers.

## venture.html

`template = "venture.html"` renders a venture or investor brief for one project: a hero card in the project's
colours (`accents`) with its logo, status, eyebrow, title, description, and links, then the page's headings as a
contents list (when it has two or more) and the prose with its building blocks.

**Front matter:** `extra.project` (a slug in `data/projects/`), `eyebrow` (default "Venture"), `parent = { name, url }`
(the page it belongs to, also in the trail), and `contact_anchor` (adds a "Talk about investing" button linking
`#<anchor>`). A project's `pitch = "@/..."` names such a page; `project_cards(pitch=true)` makes it the card's main
action, in the reader's language when the translation exists.

## tracks.html

`template = "tracks.html"` lists curated reading tracks: numbered chapters of cards.

```toml
+++
title = "Start here"
template = "tracks.html"

[extra.quick]
title = "The short way in"
items = [{ path = "articles/why.md" }, { project = "hx" }]

[extra.gallery]
title = "Pictures"
items = [{ path = "articles/review-x.md", image = "review-x.png" }]

[[extra.tracks]]
title = "Platforms"
deck = "One line."
items = [
  { path = "articles/x.md", note = "Replaces the description." },
  { work = "the-mythical-man-month" },
  { project = "zentinel" },
  { url = "https://example.org/essay", title = "An essay elsewhere" },
]
+++
```

An item is a page (`path`), a work from the reading log (`work`: its cover upright, author and year, linking its
row on the reading page), a project (`project`: its logo on its brand colour, linking its first link), or a link
(`url` and `title`, showing the host). `note` replaces the description. A page card shows its cover, date, and
reading time; a review without a cover borrows the work's cover; `image` on a page item shows that artwork instead.
Every card shows its kind with its icon.

- `[extra.quick]` (title, deck, items): a row of compact cards without covers, above the tracks.
- `[extra.gallery]` (title, deck, items of pages): a row of wide cards showing each page's own artwork (the item's
  `image`, else the page's `og_image`), with a review's rating.
- `[[extra.tracks]]` (title, deck, items): with two or more, a contents list (and, with `map` set, a link to the map).

Items whose page file contains `draft = true` are left out, and the step count ("2 of 4") counts only what is shown.
The page body sits between the rows above and the tracks.

## radar.html

`template = "radar.html"` draws a technology radar from `radar_data` (see [below](#dataradartoml)): a static SVG of
four sectors and five rings with a numbered dot per entry, each linking its entry in the lists beside or under it.
The eyebrow shows the `edition` and the number of entries. A quarter, a sector chip, or `#<sector id>` opens one
sector enlarged with its own list. Chips filter by who an entry fits (`sizes`), by security (entries with a topic in
`security_topics`), and by "I wrote about it" (three or more `evidence` pages, also marked with a small dot).

Each entry opens for its `take`, who it fits, `security`, evidence (links to the pages), topics, `disclosure`, and
`reviewed`. `confirm` is shown only while the page is a draft. The page body is an introduction. Set
`radar = "@/radar.md"` to bring the entries into the map and search once the page is published.

## peers.html

`template = "peers.html"` lists people with a site of their own from `peers_data`, one `[[peers]]` block each: `id`,
`name`, `url`, `feed`, `kind` (`garden`, `blog`, or `site`), `topics`, `note` (one line, inline Markdown), `xfn`
(the [XFN](https://gmpg.org/xfn/11) relation, written into the link's `rel`), `since` (a year), and `draft`. Each card
has a portrait from `portraits` (else initials, in the grade filter), the name linked to the site, what kind of site
it is (the kind `site` is labelled Website, since a site's own "Site" label often means this site), the host, the feed, the note, and the topics. An entry with `draft = true` appears only under `zola serve`,
marked as a draft. The eyebrow counts the peers and links `peers_opml` when it is set. With `list = "bookmarks"` under
`[extra]`, the same template lists the bookmarks from `bookmarks_data` (`[[bookmarks]]`, the same fields without `xfn`):
sites read without knowing the people behind them, drawn as bookmarks rather than profiles: a ribbon, the site's own
icon in a round badge (`icon`, a path under `static/`; else the first letter), and the name and address as one link.
Their eyebrow links `bookmarks_opml`, and with `bookmarks` set they
are nodes on the map like peers, with `"bookmark": true` (the card says Bookmark). The page body is an
introduction. With `peers` set, each peer is also a person node on the map (`kind` "author", `"peer": true`, opening
their site) joined to their topics with `about`.

## ontology.html

`template = "ontology.html"` explains the map: every kind of node with its icon and a count from the site, the
relations, the kinds of topic, and the reading statuses. The words come from the page, so each language translates
its own; the counts come from the site at build time.

```toml
[extra]
project_sections = ["projects", "apps"]      # the default
headings = { kinds = "Kinds", relations = "Relations", topics = "Topics", statuses = "Statuses" }
decks = { kinds = "One line under the heading." }
groups = [
  { title = "Writing", deck = "...", color = "#f4f0df", kinds = [
      { key = "article", name = "Article", desc = "...", where = "/articles/" },
      { key = "shelf", name = "Shelf", desc = "...", icon = "journal" },
  ] },
]
relations = [{ from = "article", verb = "is about", to = "topic", desc = "..." }]
topic_kinds = [{ key = "concept", name = "Concept", desc = "..." }]
statuses = [{ key = "reading", name = "Reading now", desc = "..." }]
```

Counted keys: article, review, note, talk, dataset, topic, series, category, project, group, shelf, author, and the
work kinds (book, novel, paper, report, essay, journal). `icon` picks another icon than the key's. Set
`ontology = "@/ontology.md"` to link it from the map.

## taxonomy_list.html, taxonomy_single.html, taxonomy_index.html

**taxonomy_list.html** is the index of a taxonomy (`/tags/`, `/series/`). For `tags` with a vocabulary, topics are
grouped by kind (Domains, Concepts, Technologies, This site), each with its definition, page count, and broader
topics; topics nothing is filed under are listed without a link. Links jump to each kind, and a find field matches names
and definitions. Other taxonomies list their terms with counts and their lines from `<taxonomy>_descriptions` under the
deck `<taxonomy>_deck`; without descriptions the terms are a row of pills.

**taxonomy_single.html** is one term. A topic shows its kind, name, and definition from the vocabulary, "Within"
(broader) and "Includes" (narrower) topics, "On the map", and a photo strip. Series and categories take their
description from `<taxonomy>_descriptions`. Then filters (form, topic, technology, length) and every page filed
under the term, grouped by year, with kind labels.

**taxonomy_index.html** renders a taxonomy page in a language that has no terms of its own (Zola builds taxonomies
per language). A page named `content/taxonomy-<taxonomy>[-<term>].<code>.md` sets `template = "taxonomy_index.html"`,
`path` (`"zh/tags"`, `"zh/tags/agents"`), `extra.taxonomy`, and for one term `extra.term`. It renders the default
language's taxonomy in that page's language; a topic with no pages shows its title and description. The file name
is how the language switch and `hreflang` find the same taxonomy page in another language. See
[translations.md](translations.md).

## 404.html

A fixed "Signal lost in the fog" page with a link back to the home page and, when the site builds a search index, a
search field filled with the last part of the address that failed. It reads no front matter or data, and its text is
English.

## sitemap.xml

Zola's sitemap with `hreflang` alternates (`xhtml:link`, `x-default` the default language) for every URL that
exists in more than one language, found by swapping the language prefix. Pages with `extra.redirect_to` are left
out, and `sitemap_files` are added at the end. It reads `config.toml` from disk, since Zola passes it no `config`.

## Shared parts

### Resource-type icons

Every label that names a kind of resource carries its icon: kind labels in lists, the section and category in a
page's eyebrow, the form filters, the kind of each work, search chips, the map's legend and nodes. The icons are
[Phosphor](https://phosphoricons.com) duotone (MIT), kept as one sprite in `partials/kind_icons.html` that
`base.html` includes once per page, and drawn with `icons::kind(k=...)` from `macros/icons.html`:

article, note, talk, dataset, project, series, review (also `reviewed`), book, novel, paper, report, essay,
journal, topic, link, category, group, author, photo, radar.

They take the size and colour of the text around them. A new kind needs a `<symbol id="kicon-<kind>">` in the
sprite and its name in the macro's list; import the macro (`{% import "macros/icons.html" as icons %}`) in any
template that includes a partial using it.

### Image overlay

Any element with `data-lightbox="<image url>"` (and `data-lightbox-alt`) opens the image in an overlay
(`static/seijaku-lightbox.js`): article covers (showing `extra.image`), review and reading-log covers, and gallery
photos. It zooms with a button or a double-click, pans by dragging, and closes with Escape, the close button, or a
click outside. `data-lightbox-detail="<id>"` shows
the content of that element under the image, as the meme wall does.

### Partials a site may reuse

| Partial | Needs | Draws |
|---|---|---|
| `post_list.html` | `pages`; optional `group_years`, `show_kinds`, `with_facets`, `form_kinds` | Dense dated rows. |
| `post_cards.html` | `pages` | Cards with the picture on top. |
| `facets.html` | `section.extra.facets` or `facet_list` | The filter bar. |
| `project_card.html` | `p` (a project's data); optional `show_pitch` | One project card. |
| `work_ref.html` | `wid` (a work id) | A work inline: title (linked), author, year. |
| `local_map.html` | `page`, or `focus_tag` (a term) | The "On the map" box. |
| `lang_squares.html` | `lp` (a page or section), `lhere` (a language code) | The language squares. |

## Data files

### data/projects/&lt;slug&gt;.toml

```toml
title = "Zentinel"
description = "One or two sentences."
status = "live"              # live, shipping, stable, dev, early, progress; anything else is shown as written
status_label = "Beta"        # optional: replaces the badge text
featured = true              # in the home page strip (up to four)
logo = "brands/zentinel.svg" # the brand icon (path under static/)
logo_dark = "brands/zentinel-dark.svg"   # optional dark-mode variant
logo_mono = true             # optional: a monochrome logo
logo_wide = false            # true: the logo already holds the name, so it is the card's title
wordmark = "brands/zentinel-word.svg"    # optional brandtype beside the logo; the card's title
wordmark_dark = "brands/zentinel-word-dark.svg"
image = "images/zentinel.webp"           # optional product visual above the card body
accents = ["#72d7dc", "#efd093"]         # optional glow colours (first and last are used)
stack = ["Rust", "WebAssembly"]          # the bar at the bottom of the card
links = [
  { name = "Website", url = "https://zentinel.example" },   # the first link is the main action
  { name = "GitHub", url = "https://github.com/example/zentinel" },
  { name = "Docs", url = "https://docs.zentinel.example" },
]
evidence = { name = "Live benchmark", url = "https://bench.zentinel.example" }
topics = ["web-security"]    # topic slugs: map links "about"
related = ["cyanea"]         # project slugs: map links "related"
pitch = "@/invest/zentinel.md"           # a venture.html page, for project_cards(pitch=true)
tagline = "One line."                    # for the support_cards shortcode
support = [{ name = "GitHub Sponsors", url = "https://github.com/sponsors/example" }]
support_note = "One line."               # for the support_cards shortcode

[i18n.zh]
title = "..."
description = "..."
tagline = "..."
```

### data/reading.toml

```toml
[[works]]
id = "the-mythical-man-month"   # the anchor on the reading page and the value of extra.review and extra.reads
title = "The Mythical Man-Month"
subtitle = "Essays on Software Engineering"
author = "Frederick P. Brooks Jr."   # several people: "A, B and C"
kind = "book"                   # book, novel, paper, report, article, essay, journal
year = 1975
edition = "Anniversary edition" # or publisher = "..."
url = "https://example.org/mmm" # the work itself; pages linking it get a "cites" link on the map
status = "read"                 # reading, on-hold, next, backlog, read, set-aside
started = "2026-09"             # a month "YYYY-MM", or a year "YYYY"
finished = "2026-10"            # needed for read works (and for the date of set-aside ones)
rating = 8                      # 1 to 10, half steps allowed
topics = ["software-engineering"]
about = "What the work is about, in a few sentences."
take = "One line of opinion."
cover = "covers/reading/the-mythical-man-month.avif"   # path under static/
suggested_by = "A reader"
suggested_url = "https://example.org/reader"
suggested_note = "Why they suggested it."
```

### data/gallery.toml

```toml
[[photos]]
id = "rhine-from-the-bridge"    # the anchor on the gallery page
file = "gallery/rhine.avif"     # path under static/
width = 2400
height = 1600
alt = "The Rhine seen from a bridge at dusk"
caption = "One or two sentences."
taken = "2026-11"               # "YYYY-MM" or "YYYY"
place = "Basel"                 # optional; also an interface label for translations
topics = ["basel"]
page = "notes/basel"            # optional: the page it illustrates (a content path without .md)
work = "the-mythical-man-month" # optional: a work in the reading log
graded = true                   # optional: the file already carries the tritone
```

### data/tags.toml

The topic vocabulary: one table per tag slug. `kind` is one of `domain`, `concept`, `technology`, `site`; `broader`
lists parent slugs, which become `broader` links on the map, "Within" and "Includes" on topic pages, and the
roll-up of the topic facet.

```toml
[observability]
name = "Observability"
kind = "domain"
description = "One sentence: what the topic means here."

[legibility]
name = "Legibility"
kind = "concept"
description = "One sentence."
broader = ["observability", "metrics"]
```

`data/tags.<code>.toml` gives each slug a `name` and `description` in another language, with the same keys.

### data/radar.toml

```toml
edition = "2026-Q4"
security_topics = ["applied-security", "privacy"]   # topics that put an entry under the Security filter

[[sectors]]                     # exactly four, in the order top left, top right, bottom left, bottom right
id = "agents"
name = "Agents and Models"
description = "One line."

[[rings]]                       # five, the innermost first
id = "rely-on"
name = "Rely on"
description = "One line."

[[sizes]]                       # who an entry can fit
id = "solo"
label = "Solo"                  # the filter chip
name = "One person"             # the "Fits" line of an entry

[[blips]]
id = "model-context-protocol"   # the anchor on the radar page
name = "Model Context Protocol"
sector = "agents"
ring = "rely-on"
fits = ["solo"]
take = "One or two sentences, in the first person."
security = "What it protects, exposes, and asks you to trust."
topics = ["agents"]
evidence = ["articles/mcp-in-practice"]   # content paths without .md; three or more mark "written about"
reviewed = "2026-12"
disclosure = "A conflict of interest, if any."
confirm = "Why it is not settled yet."    # shown only while the radar page is a draft
```
