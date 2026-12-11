# seijaku documentation

seijaku is a Zola theme for personal sites that grow into gardens: writing, a reading log, photos, datasets, and
projects, joined by a map of how they connect. These guides cover everything from a first build to every option.

## Start here

- [Getting started](getting-started.md): install the theme, write the first config and the first article, deploy.
- [Philosophy](philosophy.md): why the theme looks and behaves the way it does.

## Reference

| Guide | What it covers |
|---|---|
| [Configuration](configuration.md) | Every `[extra.seijaku]` option, with types and defaults |
| [Page templates](templates.md) | What each template renders and the data it reads |
| [Front matter](front-matter.md) | Every `[extra]` field a page or section can set |
| [Shortcodes](shortcodes.md) | The building blocks you can place inside Markdown |
| [Translations](translations.md) | Languages, interface labels, translated topics and taxonomies |
| [JavaScript and privacy](javascript-and-privacy.md) | Every script, when it loads, and what it never does |
| [Development](development.md) | Working on the theme itself |

## Conventions in these guides

- Paths such as `templates/partials/nav.html` are relative to the theme's root; paths such as `config.toml` and
  `content/about.md` are relative to your site's root.
- `[extra.seijaku]` is a table in your site's `config.toml`. Page options live under `[extra]` in front matter.
- `@/about.md` is Zola's internal link syntax: a path under `content/`, resolved and checked at build time.
- The guides are written for Zola 0.22.1, the version the theme is built and tested with.
