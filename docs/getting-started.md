# Getting started

This guide takes you from an empty folder to a site on seijaku: install Zola, add the theme, write a config, an
about page, and a first article, then add the parts that make the theme what it is, and deploy.

- [Install Zola](#install-zola)
- [Create a site and add the theme](#create-a-site-and-add-the-theme)
- [The first config](#the-first-config)
- [The first pages](#the-first-pages)
- [Run it](#run-it)
- [Grow the site](#grow-the-site)
- [Deploy](#deploy)
- [Keep the theme up to date](#keep-the-theme-up-to-date)

## Install Zola

seijaku is built and tested with Zola **0.22.1**. Newer releases can change template behaviour, so pin the version.
With [mise](https://mise.jdx.dev):

```sh
mise use zola@0.22.1
```

Or download the 0.22.1 binary from the [Zola releases](https://github.com/getzola/zola/releases/tag/v0.22.1).

## Create a site and add the theme

```sh
zola init my-site        # answer the questions; compile Sass: yes
cd my-site
git init
git submodule add https://github.com/raskell-io/seijaku themes/seijaku
```

A submodule keeps the theme at a known commit, which you move forward on purpose. If you would rather own a copy,
clone the repository into `themes/seijaku` instead and delete its `.git` folder.

## The first config

Replace `config.toml` with this:

```toml
base_url = "https://example.org"
title = "My site"
description = "One sentence about what this site is."
theme = "seijaku"
compile_sass = true
generate_feeds = true
taxonomies = [{ name = "tags", feed = true }]

[markdown]
smart_punctuation = true
highlighting = { enabled = true, theme = "nord" }

[extra.seijaku]
main_section = "articles"        # the section the home page lists
tagline = "(a quiet corner of the web)"
scheme_toggle = true             # System, Light, Dark switch in the footer
code_copy = true                 # a copy button on code blocks
nav = [
  { name = "Articles", url = "@/articles/_index.md" },
  { name = "About", url = "@/about.md" },
]
social = [{ name = "GitHub", url = "https://github.com/you" }]
```

Every option is described in [configuration.md](configuration.md). Each one is optional except `main_section`, which
the home page needs to know what to list.

## The first pages

The home page, a section for articles, an about page, and one article:

```text
content/
├── _index.md
├── about.md
└── articles/
    ├── _index.md
    └── first-light.md
```

`content/_index.md` is the home page. Its body becomes the large introduction under the headline:

```toml
+++
title = "Home"
+++

# Notes from the workshop.

I build things and write down what I learn while building them.
```

`content/articles/_index.md` makes the section and orders it by date:

```toml
+++
title = "Articles"
description = "Everything I have written, newest first."
sort_by = "date"
+++
```

`content/about.md` is an ordinary page. Pages without a date leave out the metadata table:

```toml
+++
title = "About"
description = "Who writes here."
+++

A few paragraphs about you.
```

`content/articles/first-light.md` is the first article:

```toml
+++
title = "First light"
date = 2026-12-11
description = "What this site is for, in one sentence."

[taxonomies]
tags = ["meta"]
+++

The first paragraph is what lists and social cards show, so make it count.

## A heading

Long articles get a contents list on their own once they pass eight minutes and three headings.
```

[front-matter.md](front-matter.md) lists every field a page can set, such as a cover picture, related reading, or a
review of a book.

## Run it

```sh
zola serve
```

Open <http://127.0.0.1:1111>. Zola rebuilds on every change to `content/`, `templates/`, and `sass/`. It does not
watch `data/`, so restart it after you edit a data file.

## Grow the site

Each of these is a page with its own template. Add them when you have something to put in them: the map, the
search page, the reading log, and the gallery are only linked from other pages once their option is set.

| Part | Add | Guide |
|---|---|---|
| Notes, short pieces beside the articles | `content/notes/_index.md` and `graph_sections` | [templates.md](templates.md) |
| A map of the whole site | `content/map.md` with `template = "map.html"`, then `map = "@/map.md"` | [templates.md](templates.md#maphtml) |
| Search over everything | `content/search.md` with `template = "search.html"`, then `search = "@/search.md"` | [templates.md](templates.md#searchhtml) |
| A topic vocabulary | `data/tags.toml` with names, kinds, descriptions, and broader topics | [templates.md](templates.md) |
| A reading log | `data/reading.toml` and `content/reading.md` with `template = "reading.html"` | [templates.md](templates.md#readinghtml) |
| A photo gallery | `data/gallery.toml` and `content/gallery.md` with `template = "gallery.html"` | [templates.md](templates.md#galleryhtml) |
| Projects | `data/projects/<slug>.toml` and `content/projects/_index.md` with `template = "projects.html"` | [templates.md](templates.md#projectshtml) |
| Datasets | `content/data/` with `template = "datasets.html"` and `page_template = "dataset.html"` | [templates.md](templates.md#datasetshtml-and-datasethtml) |
| Another language | a `[languages.<code>]` block and `<page>.<code>.md` files | [translations.md](translations.md) |

The bundled demo site in this repository uses most of them. Run `zola serve` in the theme's own folder to see it.

## Deploy

`zola build` writes the finished site to `public/`. Any static host serves it. On GitHub Actions, a workflow
that installs Zola 0.22.1, runs `zola build`, and publishes `public/` to GitHub Pages, Cloudflare Pages, or
Netlify is enough. Check out submodules in the workflow, or the build will not find the theme:

```yaml
- uses: actions/checkout@v4
  with:
    submodules: true
```

## Keep the theme up to date

```sh
git submodule update --remote themes/seijaku
zola build && zola serve        # look before you commit
git add themes/seijaku && git commit -m "Update seijaku"
```

[CHANGELOG.md](../CHANGELOG.md) lists what changed between versions, including anything that needs a change in
your config.
