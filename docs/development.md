# Development

How to work on the theme itself: run the demo site, find your way around the repository, and keep the theme's
promises while you change it.

- [Run the demo](#run-the-demo)
- [Repository layout](#repository-layout)
- [What belongs in the theme](#what-belongs-in-the-theme)
- [Conventions](#conventions)
- [Checking a change](#checking-a-change)
- [The hero loop](#the-hero-loop)

## Run the demo

The repository is a complete Zola site as well as a theme: `config.toml`, `content/`, and `data/` are a demo with
sample writing from raskell.io.

```sh
git clone https://github.com/raskell-io/seijaku
cd seijaku
zola serve            # Zola 0.22.1; with mise: mise exec zola@0.22.1 -- zola serve
```

The demo is deliberately smaller than raskell.io: it has no notes, map, search page, reading log, or gallery. That
keeps it honest about the theme's other promise, that a site without those parts builds and links nothing that
does not exist. To work on those parts, run the theme inside a site that has them (see below).

## Repository layout

```text
seijaku/
├── templates/
│   ├── base.html              the frame: head, navigation, footer, search dialog, scripts
│   ├── index.html             the home page
│   ├── page.html, note.html   articles and notes
│   ├── section.html           post lists
│   ├── map.html, search.html, reading.html, gallery.html, datasets.html, dataset.html,
│   │   projects.html, venture.html, tracks.html, radar.html, peers.html, ontology.html
│   ├── taxonomy_*.html        topics, series, categories, and their translated pages
│   ├── macros/                i18n (labels, links, topics) and icons
│   ├── partials/              nav, footer pieces, post lists, cards, graph and search data, social card data
│   └── shortcodes/
├── sass/
│   ├── seijaku.scss           the entry point, importing everything below
│   ├── base/                  variables (palette, fonts), reset, scaffolding
│   └── components/            one file per part of the interface
├── static/
│   ├── seijaku-*.js           map, search, lightbox, mark
│   ├── fonts/                 subset WOFF2 files and their licences
│   └── vendor/avif/           the AVIF encoder used by map exports
├── tools/hero.py              renders the procedural hero loop
├── docs/                      these guides and the screenshots
├── content/, data/, config.toml   the demo site
└── theme.toml
```

## What belongs in the theme

seijaku grew out of raskell.io, and the line between the two is the rule that keeps it reusable:

- **In the theme:** anything a second site could use. Templates, styles, scripts, interface strings, icons, and
  options under `[extra.seijaku]`.
- **In the site:** anything only that site needs. Its own shortcodes, its structured data
  (`templates/partials/head_extra.html`), its build tasks, its content and pictures.

When a feature starts in a site and turns out to be general, move it here, give it an option, and document the
option in [configuration.md](configuration.md).

## Conventions

- **No third-party requests.** A new font, library, or icon is copied into `static/` with its licence. Nothing
  loads from another domain.
- **HTML first.** A page must read in full without JavaScript. A script enhances what is already there, exits at
  once when its element is missing, and loads only on the pages that use it.
- **Optional parts stay optional.** Link to the map, search, reading log, gallery, or notes only when the site
  has them. In Zola 0.22.1, `get_section` fails on a missing section even with `required = false`; look the
  section up in the root section's `subsections` first, as the templates do.
- **Every string is a label.** Text a reader sees goes through `i18n::t(...)`, so a translated site can replace
  it. Add new strings to the label tables of the sites you maintain.
- **Every kind has an icon.** A new kind of resource gets a Phosphor duotone `<symbol id="kicon-<kind>">` in
  `partials/kind_icons.html` and its name in `macros/icons.html`.
- **Respect the reader's settings.** Motion stops under `prefers-reduced-motion`; focus is always visible; colours
  pass WCAG AA against their background in both schemes.
- **Comments explain why.** Templates carry a comment at the top saying what they render and which options they
  read. Keep it current when you change the template.
- **Writing.** Documentation and interface text use no em or en dashes and no contractions, and say plainly what
  things do.

## Checking a change

1. Build the demo: `zola build` in this repository must finish without errors.
2. Build a full site on the changed theme. raskell.io keeps the theme as a submodule in `themes/seijaku`; point it
   at your working copy and build there too.
3. Look at the result in a browser, in light and dark, and at phone width. Screenshots with headless Chrome
   through playwright-core work well for this.
4. Check the pages you touched without JavaScript.

## The hero loop

The home page's moving backdrop is rendered, not filmed. `tools/hero.py` draws soft columns of light in the
theme's palette, drifting on whole-cycle sines so the loop is seamless by construction, and writes 168 frames
(seven seconds at 24 frames a second). The commands at the top of the script turn them into an animated AVIF of
about 50 KB and a WebP poster for readers who ask for reduced motion.
