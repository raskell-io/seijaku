# Contributing to seijaku

Thank you for wanting to help. seijaku is the working theme of [raskell.io](https://raskell.io), shared so other
sites can use it. Bug reports, fixes, documentation, and ideas are all welcome.

## Before you start

- **Bugs:** open an issue with the Zola version, the relevant part of your `config.toml`, and what you expected.
  A screenshot helps for anything visual.
- **Features:** open an issue first and describe the site you want to build. seijaku is opinionated; a feature is
  a good fit when a second site could use it and it keeps the [principles](docs/philosophy.md).
- **Security issues:** do not open a public issue. See [SECURITY.md](SECURITY.md).

## Working on the theme

[docs/development.md](docs/development.md) explains how to run the demo, how the repository is laid out, and how to
check a change. In short:

```sh
git clone https://github.com/raskell-io/seijaku
cd seijaku
zola serve        # Zola 0.22.1
```

## What a pull request needs

- It builds: `zola build` in this repository finishes without errors.
- It keeps the promises: no request to another domain, pages that read in full without JavaScript, visible focus,
  and motion that stops for reduced motion.
- Optional parts stay optional: a site without a map, search page, reading log, or notes still builds.
- New interface text goes through `i18n::t(...)`, and new options are documented in
  [docs/configuration.md](docs/configuration.md).
- It looks right in light and dark and at phone width. Before and after screenshots in the pull request help.
- The commit message says what changed in the present tense: "Map: find a node by name".

## Writing style

Documentation and interface text are plain and concrete: say what a thing does. No em or en dashes and no
contractions. Prefer a short sentence to a clever one.

## Licence

By contributing, you agree that your contribution is licensed under the [MIT licence](LICENSE) of this repository.
