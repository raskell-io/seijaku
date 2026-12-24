# Changelog

seijaku has no numbered releases yet: sites follow it as a git submodule at a commit of their choice. This file
summarises what changed month by month, and calls out anything that needs a change in a site's config. The commit
history has the detail.

## Unreleased

- Documentation: a new README, guides in `docs/` (getting started, configuration, templates, front matter,
  shortcodes, translations, JavaScript and privacy, development, philosophy), screenshots, and community files.
- The theme builds for sites without a map, search page, reading log, notes, or projects: optional sections are
  looked up before they are read, and the "On the map" box appears only when `map` is set.
- The citation box falls back to the site title when no author is configured.
- Interface labels reach the scripts (`window.SEIJAKU_I18N`) on translated pages even when the scheme toggle is off.
- The home hero no longer falls back to raskell.io's picture: `hero_poster` sets the still, and without one the
  hero shows a quiet glow in the theme's palette.
- The map's "For agents" list links `map.json`, its schema, and `llms.txt` only when `sitemap_files` lists them, and
  the search page's text for readers without JavaScript links the map only when `map` is set.
- Photos taller than wide: `<figure class="tall">` keeps them to a narrower column in a post.
- The footer line reads "No third-party requests" in place of "No JavaScript", which was no longer true.
- **Charts from a data file:** the `tier_list` and `quadrant` shortcodes draw a tier list and a chart on two axes
  in HTML and CSS, each with the same entries in a table under it (`docs/shortcodes.md`).
- **Drawn figures:** the `figure` shortcode sets a diagram or chart from an SVG file into the page. The file names
  roles and the stylesheet gives them their colours, in light and dark (`docs/shortcodes.md`).

## December 2026

- **Radar:** a technology radar from `data/radar.toml`, with sector views, size filters, and a phone layout;
  entries are nodes on the map and results in search.
- **Quotations:** the `quote` shortcode, set in italics with its source after a dash drawn by the stylesheet;
  quotations in Chinese, Japanese, and Korean stand upright.
- **Posts on X:** the `x_post` shortcode draws a post as X shows it, with nothing loaded from X.
- **Search:** the dialog opens on doors into the site (`search_links`) and the latest writing.
- **Map:** people named in a page's `extra.people` become nodes, joined to the page and to their works; a person
  with a portrait (`portraits`) shows it on their node.

## November 2026

- **Datasets:** a new kind, with a page and an index template, map nodes, a Data chip in search, and a citation.
- **Gallery:** a stream of photographs from `data/gallery.toml` with topic, place, and year filters, and a photo
  strip on topic pages.
- **Map:** typed, directed links; find, neighbours by relation, and shareable views; authors as nodes.
- **Reading log:** an on-hold status with its own shelf.
- **Tracks:** an optional gallery row of wide cards with each page's own artwork.
- **Social cards** in the page's language; translated pages can get their own card (`og_cards_translated`).
- **Sitemap:** `sitemap_files` lists files for machines after the pages.

## October 2026

- **Long reads:** a contents rail that follows the reading position, and an unframed article body.
- **The map:** articles, topics, series, and projects as one graph, exportable as an image or JSON.
- **Reading log:** a reading page with shelves, reviews, covers, and works on the map.
- **Search** across everything, with a chip per kind.
- **Translations:** a language switch, translated labels and topics, hreflang, `og:locale`, CJK fonts, and every
  chrome link kept in the reader's language.
- **Tracks, projects, and investor briefs**, all translatable; an ontology page.
- **Social card data** for every page (`og_cards`).

## September 2026

- First version, made for raskell.io: oversized grotesk type, a looping procedural hero with a poster fallback,
  pill navigation, and editorial cards.
