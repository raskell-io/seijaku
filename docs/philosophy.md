# Philosophy

Why seijaku looks and behaves the way it does. Each section names an idea and then the concrete choices it led
to, so the ideas can be checked against the templates.

- [The name](#the-name)
- [Stillness over spectacle](#stillness-over-spectacle)
- [Connections over chronology](#connections-over-chronology)
- [Nothing leaves the site](#nothing-leaves-the-site)
- [HTML first](#html-first)
- [Every language at home](#every-language-at-home)
- [Readable by machines as well as people](#readable-by-machines-as-well-as-people)
- [Made for one site, shared with everyone](#made-for-one-site-shared-with-everyone)

## The name

*Seijaku* (静寂) is the Japanese word for stillness and silence. It is the quality of a place where little moves,
and what does move is noticed: a raked garden, an empty room before a talk, a page with nothing on it that does not
need to be there. raskell.io sets the word in its footer with its reading above it in small type, and a site built on
the theme can do the same.

A personal site is a strange thing to make quiet. The usual pressure runs the other way: more widgets, more
badges, more motion, more reasons to stay. seijaku starts from the opposite question: what is the least a page
needs so that the writing on it can be read, found again, and connected to everything else?

## Stillness over spectacle

The theme has one voice, set large.

- **Type.** Headlines, navigation, and prose share one grotesk, Geist, set large and loose the way a product page
  reads. Only code keeps a monospace (IBM Plex Mono), and diagrams get their own (JetBrains Mono), because its
  box-drawing lines join from one row to the next.
- **Palette.** One gradient of champagne, pearl, ice, and cyan over a green-black graphite, used for rules, focus
  rings, the active navigation row, and the hero. Light and dark are the same palette read two ways.
- **One grade for every picture.** Covers, reading-log covers, and photos are laid under a tritone in the theme's
  colours with a little film grain, so a screenshot, a book cover, and a photo from a phone read as one series.
  Hover or focus fades the grade away and shows the original.
- **Slow motion, or none.** The home page's backdrop is a seven-second loop of soft light, rendered procedurally
  and stored as an animated AVIF of about 50 KB. Motion pauses when it is off screen and stops for readers who
  ask for reduced motion.
- **Density where it helps.** The post index is a dense, dated list grouped by year, not a wall of cards. A reader
  who knows what they want finds it by scanning; a reader who does not can open a row and see more.

## Connections over chronology

A blog is a timeline. That is right for news and wrong for ideas, which come back, branch, and meet each other
years apart. seijaku keeps the timeline and adds a second shape beside it: a graph.

> Every edge comes from a deliberate act, a tag, a series, a link or a named project, and is computed at build
> time, which avoids the meaningless hairball of similarity-based graph views.
>
> Raffael Schneider, [*This Site Is Becoming a Map*](https://raskell.io/articles/this-site-is-becoming-a-map/)

- **Topics are a vocabulary, not labels.** Each topic has a kind, a one-sentence definition, and broader topics, so
  "legibility" can sit under both "observability" and "metrics" and draw two fields together.
- **Every link is an edge, and every edge has a meaning.** The graph records `about`, `broader`, `links_to`,
  `reviews`, `discusses`, `cites`, `by`, and more, each with a direction, so a reader (or a program) knows what a
  line between two things says.
- **Every page shows where it sits.** Articles, notes, and topics end with a small "On the map" view of their
  neighbourhood, and plain lists of what links to them.
- **The things you read belong in it too.** Books and papers from the reading log, their authors, photos, datasets,
  and projects are nodes beside the writing, joined to the topics they share.

## Nothing leaves the site

A reader who opens a page on a seijaku site talks to that site and nobody else.

- Fonts, icons, the search library, and the AVIF encoder for map exports are files in the theme, served from your
  domain. There is no CDN, no analytics, no tracking pixel, and no cookie.
- Posts from other services are quoted, not embedded: the `x_post` shortcode draws a post on X from its copied
  text, with a link to the original.
- The one thing stored in the browser is the reader's own choice of colour scheme.

[javascript-and-privacy.md](javascript-and-privacy.md) lists every script and request, so this is a promise you can
check.

## HTML first

Reading should not depend on a script. Every page arrives complete: the text, the pictures, the navigation (a
CSS-only menu on phones), the lists. Scripts are small, local, and loaded only on the pages that use them, and each
one exits at once when the element it serves is missing. Filters narrow lists that are already whole in the HTML;
without JavaScript, the reader simply sees everything. The map and the search dialog are the two parts that cannot
work without a script, and they say so.

## Every language at home

A translation is not a page in another language dropped into English chrome. A translated page gets translated
navigation, footer, dates, and labels; translated topic names and definitions; hreflang alternates; its own place
in the lists of its language; and a row of language squares that shows, in each language's own script, where else
it exists. Chinese and Korean get type stacks of their own, and quotations in those scripts stand upright, because
a slanted CJK face is a fake italic.

## Readable by machines as well as people

More and more readers arrive through a program: a search engine, a feed reader, an agent working for someone. They
deserve the same structure a person gets. The map and the search index are typed data with explicit relations,
inlined in their pages and ready for a build step to publish as JSON. Social card data, feeds, hreflang, and a
sitemap with language alternates come from the same templates. raskell.io builds on this with Markdown copies of
every page, an `llms.txt`, and an MCP server, all generated from the same sources.

## Made for one site, shared with everyone

seijaku is not a general-purpose theme designed in the abstract. It is the working theme of a real site, and it is
opinionated because every feature exists for a reason that site had. That is also why it is shared: the parts that
generalise are kept general, given options, and documented, and the parts that do not stay in raskell.io's own
repository. If something here does not fit your site, that is a fair reason to open an issue.
