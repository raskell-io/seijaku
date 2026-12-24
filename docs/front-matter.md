# Front matter

This page lists every `extra` key the seijaku templates read from a page's or a section's front matter, grouped by
where it applies: any page, articles and notes, datasets, the special pages (reading log, tracks, ventures, the
ontology, translated taxonomy pages), section `_index.md` files, and the home page. Each table gives the type and
the effect; the templates themselves are described in [templates.md](templates.md), and site-wide options in
[configuration.md](configuration.md). A full example for an article closes the page.

## Contents

- [Zola fields the theme uses](#zola-fields-the-theme-uses)
- [Any page](#any-page)
- [Articles and notes](#articles-and-notes)
- [Datasets](#datasets)
- [Special pages](#special-pages)
- [Section _index.md](#section-_indexmd)
- [Home page (content/_index.md)](#home-page-content_indexmd)
- [Keys the theme does not read](#keys-the-theme-does-not-read)
- [Example: an article](#example-an-article)

## Zola fields the theme uses

These are Zola's own fields, not `extra` keys, but the templates depend on them:

| Field | Effect |
|---|---|
| `title`, `description` | The page heading and deck, the `<title>`, the meta description, Open Graph, and list rows. Keep the description to one or two sentences. |
| `date` | Dated pages get the metadata table, the post footer (cite, map, related, neighbours), and `article:published_time`. |
| `updated` | Shown as "Updated" in place of "Published", and as `article:modified_time` and `<lastmod>`. |
| `draft` | Track items and the radar treat a page whose file contains `draft = true` as unpublished. |
| `[taxonomies]` `tags`, `categories`, `series` | Topics, categories (a `reviews` category gets the review icon and the Reviews search chip), and series. A translation carries no taxonomies; the theme reads them from the original. |
| `template`, `page_template`, `sort_by`, `paginate_by` | Pick a template and order and paginate a section; see [templates.md](templates.md#choosing-a-template). |
| `path` | Needed on translated taxonomy pages (`"zh/tags/agents"`). |

## Any page

Read by `page.html` (and, where noted, by `base.html` for every page).

| Key | Type | Effect |
|---|---|---|
| `headline` | string (inline HTML) | Replaces the title in the `<h1>`; the title becomes the eyebrow. |
| `portrait` | path | A round portrait beside the header (it replaces the cover), or under a banner. |
| `portrait_alt` | string | Alt text for `portrait`. |
| `toc` | bool | Forces the contents list on or off. Without it, the list appears with three or more headings and eight or more minutes of reading time. |
| `in_short` | list of strings | The short version of a long page: three to five plain sentences, joined into one paragraph in a closed "In short" box above the text (inline Markdown allowed). |
| `banner` | path (AVIF) | Replaces the header with a wide image card, the headline set over it. |
| `banner_fallback` | path | The `<img>` source for browsers without AVIF (default: `banner`). |
| `banner_alt` | string | Alt text of the banner image. |
| `banner_side` | `"right"` or `"left"` | The darker side of the banner, where the headline sits (default `"right"`). |
| `banner_motion` | path (animated AVIF) | A loop in place of the still, only for visitors without reduced motion. |
| `banner_motion_fallback` | path (animated WebP) | The loop for browsers without AVIF. |
| `og_image` | path | A hand-made social card (`base.html`). It wins over generated cards and `image`. |
| `og_image_alt` | string | Alt text of `og_image`; otherwise the alt text is the title and the description. |
| `og_image_width`, `og_image_height` | integer | Declared size of `og_image` (default 1200 by 630). |
| `image` | path | The social image when `og_cards` is off and `og_image` is unset (`base.html`); on an article, the uncropped picture the cover opens in the overlay. |
| `redirect_to` | URL | Leaves the page out of `sitemap.xml` (for redirect stubs). |
| `project_sections` | list of section names | On `map.html` and `search.html` pages: the sections whose tiers become projects (default `[projects_section]`, else `["projects"]`). On `ontology.html`: the sections counted (default `["projects", "apps"]`). |

## Articles and notes

Pages in the sections listed in `graph_sections`, such as `content/articles/` and `content/notes/`. Notes render with
`note.html`, which shows no cover, contents list, or reading time.

| Key | Type | Effect |
|---|---|---|
| `cover` | path | An image beside the header on wide screens (under the metadata on phones); the thumbnail in post lists and cards with `postlist_covers`; the picture in reading-track cards; the cover in the social card data. |
| `cover_alt` | string | Alt text of `cover`. |
| `cover_grade` | bool | `false` shows the header cover in its own colours (default: the site's `cover_grade`, else `true`). |
| `image` | path | The full picture the cover opens in the overlay; the fallback picture in post lists and post cards when there is no `cover`. |
| `related` | list of slugs | Related reading after the article, in this order (pages of the same section; missing slugs are skipped). Without it: pages sharing two or more topics, then one. Up to three are shown. |
| `review` | work id | Makes the page a review of that work in the reading log: "Review of" and "Rating" rows (a note: "On ..."), a review label in lists, the work's cover when the page has none, review data in the social card, a `reviews` link on the map, and the work's title on the reading page linking here. Pair it with `categories = ["reviews"]` for the Reviews category and search chip. |
| `reads` | list of work ids | Works the page discusses without reviewing them: a "Reading" row in the metadata table, "Discussed in" on the reading page, and `discusses` links on the map. |
| `people` | list of names | People the page is about: each becomes a person node on the map joined to the page with `names`, and to their works with `by` when the name matches the reading log's `author` string. |
| `revisions` | list of tables | A changelog the author writes, `[[extra.revisions]]` with `date` (YYYY-MM-DD) and `note` (one line, inline Markdown): a closed "Revisions" box above "Cite this", newest first, and on a note the header's "updated" links to it. Set `updated` to the newest entry's date. Labels: `Revisions`, `1 revision`, `{n} revisions`, `last`. |
| `event` | string | On a talk (a page in `talks/`): the event's name, shown as the meta line on the map and in search. |

The metadata table, `in_short`, and `toc` from [Any page](#any-page) apply to articles too.

## Datasets

Pages rendered by `dataset.html` (a section with `page_template = "dataset.html"`).

| Key | Type | Effect |
|---|---|---|
| `file` | path under `static/` | The data file, such as `"data/<slug>.json"`: the download button, the raw-file link, and the record counts. |
| `licence` | string | The data's licence (`"CC BY 4.0"`), on the page, the index, the map, search, and the social card data. |
| `licence_url` | URL | Links the licence. |
| `sources` | list of `{ title, author, publisher, year, isbn, url }` | What the data was compiled from; all but `title` optional. |
| `reads` | list of work ids | Works from the reading log the data draws on. |
| `format` | string | The format shown (default: the file's extension in capitals). |
| `counts` | list of strings | The top-level arrays of a JSON object to count (default: all of them). |

The top-level `updated` marks when the data last changed.

## Special pages

### reading.html

| Key | Type | Effect |
|---|---|---|
| `facets` | list | `["form", "topic"]` (any subset): filters above the shelves. |

### tracks.html

| Key | Type | Effect |
|---|---|---|
| `tracks` | list of `{ title, deck, items }` | Numbered tracks of cards (`[[extra.tracks]]`). |
| `quick` | `{ title, deck, items }` | A row of compact cards above the tracks. |
| `gallery` | `{ title, deck, items }` | A row of wide cards showing each page's own artwork. |

An item is `{ path }` (a content path such as `"articles/x.md"`), `{ work }`, `{ project }`, or `{ url, title }`,
with an optional `note` (replaces the description) and, on a page item, `image` (artwork in place of the cover). See
[templates.md](templates.md#trackshtml).

### venture.html

| Key | Type | Effect |
|---|---|---|
| `project` | slug | The project in `data/projects/` whose logo, status, colours, and links the hero uses. |
| `eyebrow` | string | The label above the title (default "Venture"); also added to the `<title>`. |
| `parent` | `{ name, url }` | The page the brief belongs to: linked in the eyebrow and the trail. |
| `contact_anchor` | string | Adds a "Talk about investing" button linking `#<anchor>`. |

### ontology.html

| Key | Type | Effect |
|---|---|---|
| `groups` | list of `{ title, deck, color, kinds }` | Kinds of node, grouped by the map's colours. A kind is `{ key, name, desc, where, icon, color }`. |
| `relations` | list of `{ from, verb, to, desc }` | The relations, drawn with the icons of `from` and `to`. |
| `topic_kinds` | list of `{ key, name, desc }` | The kinds of topic, counted in the vocabulary. |
| `statuses` | list of `{ key, name, desc }` | The reading statuses, counted in the reading log. |
| `headings`, `decks` | `{ kinds, relations, topics, statuses }` | The section headings and the line under each. |
| `project_sections` | list | See [Any page](#any-page). |

### taxonomy_index.html

| Key | Type | Effect |
|---|---|---|
| `taxonomy` | string | `"tags"`, `"series"`, or `"categories"`: the taxonomy this translated page renders. |
| `term` | slug | For one term's page; without it, the taxonomy's index. |

The file must be named `content/taxonomy-<taxonomy>[-<term>].<code>.md` and set `path`; see
[translations.md](translations.md).

## Section _index.md

| Key | Type | Applies to | Effect |
|---|---|---|---|
| `facets` | list | `section.html` | `["topic", "technology", "form", "length", "series"]` (any subset, in that order): filters above the list, and the whole section on one page. |
| `facets_more` | number | `section.html` | `14`: chips a filter row shows before the rest fold behind "n more"; `0` shows all. |
| `facets_find` | bool | `section.html` | `false`: a find field in the filter bar that matches the items' text. |
| `facets_quick` | string | `section.html` | The first of `facets`: the facet whose most used choices stand under the filter bar. |
| `show_kinds` | bool | `section.html` | Labels every row with its kind, articles included. |
| `tiers` | list of tier tables | `projects.html` | `{ key, title, deck, projects, size, cta }`; see [templates.md](templates.md#projectshtml). Also read by the home page strip, the map, and search. |
| `count_label` | string | `projects.html` | The word after the count in the eyebrow (default `"projects"`). |

The section body is shown as an introduction by `section.html`, `projects.html`, and `datasets.html`.

## Home page (content/_index.md)

The body of `content/_index.md` is the hero text (usually an `<h1>` and a paragraph).

| Key | Type | Effect |
|---|---|---|
| `now` | list of `{ name, text, url, reading }` | The now list (`[[extra.now]]`) under the heading `now_title`. `url` is an internal link or URL. A block with `reading = true` shows what the reading log has as being read, in a row of its own above the heading and as one line under the hero's buttons; its `name` defaults to "Reading now" and its `text` follows the books. Read from each language's own `_index.md`. |
| `selected` | list of content paths | "Selected writing" above the latest writing (`"articles/x.md"`), swapped for translations on translated home pages. Read from the default language's `_index.md` only. |
| `latest_notes` | bool | `false` keeps notes out of the latest writing and adds an "All notes" link (default `true`). Read from the default language's `_index.md` only. |

```toml
+++
title = "Home"

[extra]
selected = ["articles/why-i-build.md", "notes/basel.md"]
latest_notes = false

[[extra.now]]
reading = true
text = "Slowly."

[[extra.now]]
name = "Zentinel"
text = "A reverse proxy with a security engine."
url = "@/projects/_index.md"
+++

<h1>Hello.</h1>

I build things and write about them.
```

## Keys the theme does not read

Some sites keep keys in front matter for their own tooling (`author`, or `hero = "bleed"` written by an image task).
The theme's templates do not read them; a site that wants them on the page uses them in its hooks
(`templates/partials/head_extra.html`, `body_end.html`) or its own templates.

## Example: an article

```toml
+++
title = "Why the map has three colours"
date = 2026-12-01
updated = 2026-12-08
description = "How the site's graph groups writing, projects, and topics, and what each line on it means."

[taxonomies]
tags = ["knowledge-graphs", "information-design", "legibility"]

[extra]
cover = "covers/three-colours.avif"
cover_alt = "Three overlapping discs in cream, gold, and teal"
image = "three-colours.avif"
toc = true
in_short = [
  "The map draws every page, topic, project, and book as one graph.",
  "Colour says what kind of thing a node is; a line says how two things relate.",
  "Each line carries a named relation, so agents can read the same graph.",
]
related = ["how-the-search-works", "a-vocabulary-of-topics"]
reads = ["the-visual-display-of-quantitative-information"]
people = ["Edward Tufte"]
+++
```

A review adds `review = "<work id>"` under `[extra]` and `categories = ["reviews"]` under `[taxonomies]`.
