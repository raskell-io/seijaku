<p align="center">
  <a href="https://raskell.io">
    <img src="https://raw.githubusercontent.com/raskell-io/seijaku/main/.github/assets/banner.png" alt="seijaku, a Zola theme: A quiet theme for digital gardens." width="100%">
  </a>
</p>

<p align="center">
  <strong>A quiet Zola theme for personal sites that grow into gardens.</strong><br>
  Oversized type, one calm palette, and a site that shows how its ideas connect.
</p>

<p align="center">
  <a href="https://raskell.io">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/raskell-io/seijaku/main/docs/screenshots/home-dark.webp">
      <img src="https://raw.githubusercontent.com/raskell-io/seijaku/main/docs/screenshots/home-light.webp" alt="The raskell.io home page in seijaku: a large two-line headline, a short introduction, and two buttons over a softly lit dark backdrop." width="100%">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://raskell.io">Live site</a> ·
  <a href="https://github.com/raskell-io/seijaku/blob/main/docs/getting-started.md">Getting started</a> ·
  <a href="https://github.com/raskell-io/seijaku/blob/main/docs/README.md">Documentation</a> ·
  <a href="https://github.com/raskell-io/seijaku/blob/main/docs/philosophy.md">Philosophy</a> ·
  <a href="https://github.com/raskell-io/seijaku/blob/main/CHANGELOG.md">Changelog</a>
</p>

<p align="center">
  <a href="https://www.getzola.org"><img alt="Zola 0.23.6" src="https://img.shields.io/badge/zola-0.23.6-1f2a29?style=flat-square"></a>
  <a href="https://github.com/raskell-io/seijaku/blob/main/LICENSE"><img alt="MIT licence" src="https://img.shields.io/badge/licence-MIT-1f2a29?style=flat-square"></a>
  <a href="https://github.com/raskell-io/seijaku/blob/main/docs/javascript-and-privacy.md"><img alt="No third-party requests" src="https://img.shields.io/badge/third--party%20requests-none-1f2a29?style=flat-square"></a>
  <a href="https://github.com/raskell-io/seijaku/blob/main/docs/translations.md"><img alt="Multilingual" src="https://img.shields.io/badge/languages-any-1f2a29?style=flat-square"></a>
</p>

---

## The story

*Seijaku* (静寂) is the Japanese word for stillness and silence: the quiet of a temple garden, where little moves
and everything is placed on purpose.

The theme began on 3 September 2026 as the redesign of [raskell.io](https://raskell.io), the personal site of
Raffael Schneider, where he writes about agent platforms, edge systems, programming languages, and the books he
reads. The first version set a cinematic landing page in oversized grotesk type over a slow loop of light. A month
later the card listings gave way to a dense, dated index, and the site grew a map: every article, note, topic, book,
and project drawn as one graph, joined by the links the writing already makes.

> A blog tells you what I wrote last. The map shows what I keep coming back to.
>
> Raffael Schneider, [*This Site Is Becoming a Map*](https://raskell.io/articles/this-site-is-becoming-a-map/)

From there it kept growing the way a garden does: a reading log with reviews and ratings, a photo gallery,
datasets with their own pages, a technology radar, one search over everything, and translations into Chinese and
Korean. Most of it was built in long working sessions with AI coding agents, one decision at a time. Everything
another site could use lives here, in the theme; what belongs to raskell.io alone stays in that site's repository.

## What it believes

Seven ideas shape every template. They are written out in full in [docs/philosophy.md](https://github.com/raskell-io/seijaku/blob/main/docs/philosophy.md).

1. **Stillness over spectacle.** Large type, generous space, one palette (champagne, pearl, and ice over green
   black), and one tritone grade laid over every picture, so mixed imagery reads as one series. Motion is slow,
   and it stops for readers who ask for reduced motion.
2. **Connections over chronology.** A timeline is good for news and bad for ideas. Topics with broader topics,
   in-text links, series, works, and projects become one graph, and every page shows where it sits on it.
3. **Nothing leaves the site.** Fonts, icons, the search library, and even the AVIF encoder are served from your
   own domain. No CDN, no analytics, no embeds: a quoted post on X is drawn without a single request to X.
4. **HTML first.** Reading never depends on JavaScript. Scripts are small, local, and loaded only on the pages
   that use them; the map and the search dialog are the two places that need them.
5. **Every language at home.** A translated page gets translated chrome, translated topics, hreflang, and its
   own place in every list, so a reader never drops back into another language by accident.
6. **Readable by machines as well as people.** The map and the search index are typed data with explicit
   relations, ready for a build to publish as JSON, so an agent can follow the same connections a reader does.
7. **Made for one site, shared with everyone.** seijaku is opinionated because it serves a real site first.
   What generalises is kept general and documented here.

## A tour

<table>
  <tr>
    <td width="50%" valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/raskell-io/seijaku/main/docs/screenshots/map-dark.webp">
        <img src="https://raw.githubusercontent.com/raskell-io/seijaku/main/docs/screenshots/map-light.webp" alt="The map: hundreds of labelled nodes for articles, notes, topics, books, and projects, joined by thin lines on a dark canvas.">
      </picture>
      <p><strong>The map.</strong> Every page, topic, work, and project as one graph with typed relations. Find a
      node by name, follow its neighbours, share a view by URL, export it as PNG, AVIF, or SVG.</p>
    </td>
    <td width="50%" valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/raskell-io/seijaku/main/docs/screenshots/prose-dark.webp">
        <img src="https://raw.githubusercontent.com/raskell-io/seijaku/main/docs/screenshots/prose-light.webp" alt="An article body: running text, a box-drawing diagram of CPU and GPU architecture in a dark code block, and a contents list in the margin.">
      </picture>
      <p><strong>Long reads.</strong> A contents rail beside long articles, diagrams drawn with box-drawing
      characters that join up, code blocks with a quiet language label and a copy button.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/raskell-io/seijaku/main/docs/screenshots/reading-dark.webp">
        <img src="https://raw.githubusercontent.com/raskell-io/seijaku/main/docs/screenshots/reading-light.webp" alt="The reading log: shelves for reading now, backlog, set aside, and read in 2026, each row with a book cover, a title, an author, and a reviewed badge.">
      </picture>
      <p><strong>A reading log.</strong> Books, papers, and essays on shelves, with covers in the site's tone,
      ratings, and links to the reviews written about them.</p>
    </td>
    <td width="50%" valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/raskell-io/seijaku/main/docs/screenshots/search-dark.webp">
        <img src="https://raw.githubusercontent.com/raskell-io/seijaku/main/docs/screenshots/search-light.webp" alt="The search page with the query agents: filter chips with counts for articles, reviews, notes, talks, data, books and papers, projects, radar, photos, topics, and links, and a list of results.">
      </picture>
      <p><strong>One search over everything.</strong> Articles, notes, talks, works, projects, topics, photos, and
      every link the writing cites, with a chip per kind and the state kept in the URL.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/raskell-io/seijaku/main/docs/screenshots/gallery-dark.webp">
        <img src="https://raw.githubusercontent.com/raskell-io/seijaku/main/docs/screenshots/gallery-light.webp" alt="Two photos in the gallery, each a book held up in a café, toned in the site's tritone, with a date, a caption, the article it belongs to, and its topics.">
      </picture>
      <p><strong>A gallery.</strong> Photos with captions, places, and topics, toned in the site's tritone until
      you hover, each linked to the writing it belongs to.</p>
    </td>
    <td width="50%" valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/raskell-io/seijaku/main/docs/screenshots/article-dark.webp">
        <img src="https://raw.githubusercontent.com/raskell-io/seijaku/main/docs/screenshots/article-light.webp" alt="An article header: the section eyebrow, a large four-line title, a one-paragraph description, and the top of a full-bleed hero picture.">
      </picture>
      <p><strong>Articles with presence.</strong> A large title, a one-line deck, and a cover toned in the
      site's grade, with a spec sheet of reading time, dates, and topics.</p>
    </td>
  </tr>
</table>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/raskell-io/seijaku/main/docs/screenshots/phone-dark.webp">
    <img src="https://raw.githubusercontent.com/raskell-io/seijaku/main/docs/screenshots/phone-light.webp" alt="An article on a phone: the navigation as a compact bar, a large title, and running text." width="260">
  </picture>
  <br><sub>On a phone, the navigation folds into a sheet and every page keeps its rhythm.</sub>
</p>

## Features

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>Writing</h4>
      <ul>
        <li>Articles, notes, and reviews, each with its own label and icon in every list</li>
        <li>Dense post index grouped by year, with optional thumbnails and facet filters</li>
        <li>Contents rail for long reads, related reading, previous and next</li>
        <li>Covers toned in a tritone grade with film grain, opened in a zoomable overlay</li>
        <li>Shortcodes for quotations, cards, tiles, panels, diagrams, and posts on X</li>
      </ul>
      <h4>Discovery</h4>
      <ul>
        <li>The map: a typed site graph, with a small local map on every page; a build step can store its layout in the page (<code>#map-layout</code>, from <code>?map-layout</code> in headless Chrome) so it opens settled</li>
        <li>A topic vocabulary with broader topics, definitions, and a page per topic</li>
        <li>One search over pages, works, projects, topics, photos, and cited links</li>
        <li>Series, categories, and curated reading tracks</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>Collections</h4>
      <ul>
        <li>Reading log with shelves, ratings, reviews, and credited suggestions</li>
        <li>Photo gallery filtered by topic, place, and year</li>
        <li>Datasets with a spec sheet, record counts, sources, and a download</li>
        <li>Projects in tiers, investor briefs, a technology radar</li>
      </ul>
      <h4>Craft</h4>
      <ul>
        <li>Light and dark palettes, with an optional System, Light, Dark switch</li>
        <li>Any number of languages, with hreflang, translated topics, and CJK type</li>
        <li>Local fonts (Geist, IBM Plex Mono, JetBrains Mono for diagrams)</li>
        <li>Visible focus states, reduced motion, print styles, a distinctive 404</li>
        <li>Typed data for the map, the search index, and social cards, ready to publish as JSON</li>
      </ul>
    </td>
  </tr>
</table>

## Quick start

seijaku is built and tested with [Zola](https://www.getzola.org) **0.23.6**.

```sh
cd my-site
git submodule add https://github.com/raskell-io/seijaku themes/seijaku
```

```toml
# config.toml
theme = "seijaku"
taxonomies = [{ name = "tags", feed = true }]

[extra.seijaku]
main_section = "articles"
cta = { name = "Start here", url = "@/start-here.md" }   # optional: the navbar button and the home hero's main button
nav = [
  { name = "Articles", url = "@/articles/_index.md" },
  { name = "About", url = "@/about.md" },
]
```

```sh
zola serve
```

To see every part of the theme at once, run the bundled demo: clone this repository and run `zola serve` in it.
The step-by-step guide, from an empty folder to a deployed site, is [docs/getting-started.md](https://github.com/raskell-io/seijaku/blob/main/docs/getting-started.md).

## Documentation

| Guide | What it covers |
|---|---|
| [Getting started](https://github.com/raskell-io/seijaku/blob/main/docs/getting-started.md) | Install, the first config, the first article, deploying |
| [Configuration](https://github.com/raskell-io/seijaku/blob/main/docs/configuration.md) | Every `[extra.seijaku]` option, with types and defaults |
| [Page templates](https://github.com/raskell-io/seijaku/blob/main/docs/templates.md) | Home, articles, notes, the map, search, reading log, gallery, datasets, projects, and more |
| [Front matter](https://github.com/raskell-io/seijaku/blob/main/docs/front-matter.md) | Every `[extra]` field a page or section can set |
| [Shortcodes](https://github.com/raskell-io/seijaku/blob/main/docs/shortcodes.md) | Quotations, cards, tiles, panels, diagrams, project cards, posts on X |
| [Translations](https://github.com/raskell-io/seijaku/blob/main/docs/translations.md) | Languages, interface labels, translated topics and taxonomies |
| [JavaScript and privacy](https://github.com/raskell-io/seijaku/blob/main/docs/javascript-and-privacy.md) | Every script, when it loads, and what it never does |
| [Development](https://github.com/raskell-io/seijaku/blob/main/docs/development.md) | Working on the theme, the demo site, conventions |
| [Philosophy](https://github.com/raskell-io/seijaku/blob/main/docs/philosophy.md) | Why the theme looks and behaves the way it does |

## Used by

- [raskell.io](https://raskell.io), where it was born. Its repository shows a full site on seijaku, with the
  content registers, generators, and machine-readable copies around it.

Using seijaku for your site? Open a pull request and add it here.

## Contributing

Bug reports, fixes, and ideas are welcome. Read [CONTRIBUTING.md](https://github.com/raskell-io/seijaku/blob/main/CONTRIBUTING.md) first; it explains how to run
the demo, what belongs in the theme, and the writing style the documentation follows. Report security issues as
described in [SECURITY.md](https://github.com/raskell-io/seijaku/blob/main/SECURITY.md). Everyone taking part agrees to the [code of conduct](https://github.com/raskell-io/seijaku/blob/main/CODE_OF_CONDUCT.md).

## Credits

- [Geist](https://vercel.com/font) by Vercel, [IBM Plex Mono](https://www.ibm.com/plex/) by IBM, and
  [JetBrains Mono](https://www.jetbrains.com/lp/mono/) by JetBrains, all under the SIL Open Font License 1.1
  ([static/fonts/LICENSES.md](https://github.com/raskell-io/seijaku/blob/main/static/fonts/LICENSES.md))
- [Phosphor](https://phosphoricons.com) icons, MIT
- [elasticlunr](http://weixsong.github.io/elasticlunr.js/) 0.9.5, MIT
- The AVIF encoder of [@jsquash/avif](https://github.com/jamsinclair/jSquash), Apache 2.0
  ([static/vendor/avif/NOTICE.md](https://github.com/raskell-io/seijaku/blob/main/static/vendor/avif/NOTICE.md))
- Built on [Zola](https://www.getzola.org) and [Tera](https://keats.github.io/tera/)

## Licence

The theme's code (templates, styles, scripts, tools) is [MIT](https://github.com/raskell-io/seijaku/blob/main/LICENSE). The bundled typefaces and the AVIF encoder
keep their own licences, listed above. The demo content in `content/`, `data/`, and `static/` is raskell.io's and
is there to show the theme: the writing is [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), and the
pictures, logos, and marks are not licensed for reuse.

<p align="center"><sub>Made on Earth with 静寂.</sub></p>
