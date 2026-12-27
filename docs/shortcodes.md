# Shortcodes

Shortcodes set parts of a page apart from the running text. Write them in any Markdown file under `content/`.
Since Zola 0.23 they are Tera components (each one lives in `templates/shortcodes/<name>.html`). Those with a body
use `{% <name a="text"> %} ... {% </name> %}`; those without use `{{ <name a="text" /> }}`. A plain string goes in
quotes; any other value (a number, `true`, a list, an expression) goes in braces: `cols={2}`, `links={["Name|url"]}`.

Zola now reads every page as a template, so a page that shows Tera syntax as text (in a code block, say) wraps it in
`{% raw %}` ... `{% endraw %}`.

- [Quotation](#quotation)
- [Post on X](#post-on-x)
- [Diagram](#diagram)
- [Figure](#figure)
- [Card](#card)
- [Panel](#panel)
- [Tiles](#tiles)
- [Copy](#copy)
- [Contact](#contact)
- [Project cards](#project-cards)
- [Support cards](#support-cards)
- [Tier list](#tier-list)
- [Chart on two axes](#chart-on-two-axes)

## Quotation

A longer quotation set apart from the text, in italics, with its source under it after a dash that the stylesheet
draws, so your own prose never has to hold one.

```markdown
{% <quote source="Sebastian Mallaby, *The Infinity Machine*, chapter 13"> %}
StarCraft is less like a board game than like the human experience of life.
{% </quote> %}
```

| Argument | Meaning |
|---|---|
| `source` | Who said it and where. Markdown is allowed, so titles can be italic. |
| `url` | Optional. Makes the source a link and sets `cite` on the block quote. |

Chinese, Japanese, and Korean quotations stand upright, since those scripts have no true italic.

## Post on X

A post on X, laid out the way X shows one (avatar, name and handle, the text, time and views), without loading
anything from X. The text is the body, copied exactly.

```markdown
{% <x_post name="Display name" handle="handle" url="https://x.com/handle/status/1" date="2026-12-11T02:51:00" views="1.5M" more={true}> %}
The text of the post, copied exactly.
{% </x_post> %}
```

| Argument | Meaning |
|---|---|
| `name`, `handle` | The display name, and the handle without `@`. |
| `url` | The post's address. The X mark, the time, and "Show more" link to it. |
| `date` | The post's time as X showed it, ISO without a time zone. |
| `views` | Optional view count, as X writes it. |
| `avatar` | Optional small square picture under `static/`. Without one, the circle carries the first letter of the name. |
| `verified` | `true` sets the blue checkmark after the name. Only for an account that carries one on X. |
| `more` | `true` for a post quoted in part: the text ends with "Show more". |

Quoting a post is not vouching for it. Say in your own words what it is: a claim, a rumour, an announcement.

## Diagram

An ASCII or box-drawing diagram in a code block with a title, set in JetBrains Mono, whose line characters join up
from one row to the next.

```markdown
{% <diagram title="Request path"> %}
┌────────┐     ┌─────────┐     ┌─────────┐
│ client │ ──▶ │  proxy  │ ──▶ │ service │
└────────┘     └─────────┘     └─────────┘
{% </diagram> %}
```

Use box-drawing characters (`─ │ ┌ ┐ └ ┘ ├ ┤ ┬ ┴ ┼`) and arrows (`▼ ▲ ▶ ◀ →`) rather than `+`, `-`, and `|`:
they meet without gaps. A fenced code block without a language gets the same font.

## Figure

A drawn diagram or chart from an SVG file, in the page's own ink, paper, and font, in light and dark.

```markdown
{{ <figure src="static/figures/sensor-drift.svg" caption="Why yesterday helps." /> }}
```

| Parameter | What it does |
|---|---|
| `src` | The SVG file, as a path from the site's root. It is set into the page, not linked. |
| `caption` | One line under the drawing, Markdown allowed. Captioned figures are numbered. |

The file names roles and holds no colours, so one change in `sass/components/_figures.scss` reaches every drawing:

| Class | For |
|---|---|
| `f-title`, `f-note`, `f-mark-text` | Text: a heading, a quiet label, the highlighted label. Text without a class is ink. |
| `f-line`, `f-quiet` | Lines: boxes, axes, and arrows; grid lines and rules |
| `f-main`, `f-main-line`, `f-main-tint` | The subject: filled, as a line, as a pale area |
| `f-ink`, `f-ink-line` | A second thing beside the subject |
| `f-mark`, `f-mark-line`, `f-mark-tint` | The one thing to notice |
| `f-dim` | Something present and unimportant |
| `f-bold` | Added to a line, makes it heavier |

- `viewBox="0 0 420 <height>"`. A drawing is never wider than 32rem, so its labels stay near the size of the text on a
  desktop and readable on a phone. Do not set a font size.
- A `<title>` and a `<desc>` that says in words what the drawing shows, both named in `aria-labelledby`. Start their
  ids with the file's name, because several drawings can share a page.
- Tell things apart by shape, position, or a label as well as by colour.
- Start from [figure-starter.svg](figure-starter.svg). Its `<style>` applies only when the file is opened on its own.

A photo or a rendering brings its own background: use a [photo with a caption](#photos-with-a-caption).

## Card

A card around a block of prose, with an optional label, title, line of detail, and buttons.

```markdown
{% <card eyebrow="Talk" title="Agents in production" url="/talks/agents/" meta="Zurich, 2026" links={["Slides|/talks/agents/", "Video|https://example.org/video"]}> %}
What changes when an agent holds a production credential.
{% </card> %}
```

`links` are `"Name|url"` strings; the first becomes a filled button.

## Panel

A call to action in a gradient frame, the same look as a tier's call to action on the projects page.

```markdown
{% <panel eyebrow="Get in touch" title="Working on something similar?" contact={true}> %}
I answer every message, usually within a week.
{% </panel> %}
```

`links = ["Name|url"]` adds buttons (an `@/` path is resolved); `contact = true` ends the panel with the buttons
from `extra.seijaku.social`.

## Tiles

A Markdown list set as a grid. A leading bold phrase becomes the tile's title; a numbered list counts up in large
figures.

```markdown
{% <tiles cols={3}> %}
- **Fast**: built at deploy time, served as files.
- **Quiet**: no trackers and no third parties.
- **Yours**: plain Markdown in a git repository.
{% </tiles> %}
```

`cols` is 2 or 3 (default: as many as fit). `variant = "figures"` sets the bold phrase as a large number.

## Copy

Inline text with a small raised button that copies it.

```markdown
Write to {{ <copy text="hello [at] example [dot] org" /> }}.
```

`value` is what the button copies (default: the text). ` [at] ` and ` [dot] ` turn into `@` and `.` only in the
browser, so a masked address never appears whole in the HTML. `code = true` sets the text as inline code.

## Contact

The profiles from `extra.seijaku.social` as buttons with icons and handles.

```markdown
{{ <contact /> }}
```

Per profile: `icon` (github, x, linkedin, mastodon, bluesky, email, rss, key), `handle`, `rel` in place of
`"me noopener"` (a key file takes `rel = "pgpkey"`), `wide = true` for a row of its own, and `contact = false`,
`footer = false`, or `panel = false` to leave it out of these buttons, the footer, or the panels.

## Project cards

The cards of the projects page, inside any page, from `data/projects/<slug>.toml`.

```markdown
{{ <project_cards slugs={["zentinel", "cyanea"]} /> }}
```

`size = "large"` or `"compact"` picks the card size; `pitch = true` makes a project's investor brief (`pitch`) the
main action. The project file format is in [templates.md](templates.md#dataprojectsslugtoml).

## Support cards

Ways to fund open-source projects, from the `support = [{ name, url }]` list in each project file. GitHub Sponsors,
Open Collective, and Ko-fi get their icons.

```markdown
{{ <support_cards slugs={["zentinel"]} /> }}
```

## Tier list

Rows of tiles under a coloured label, the way tier lists are drawn, from a JSON file. No JavaScript: the rows are HTML
and CSS, and under them the same tiles stand in a table, which is what screen readers, text browsers, and agents read.

```markdown
{{ <tier_list data="static/data/agent-breakthroughs.json" /> }}
```

```json
{
  "title": "Agent breakthroughs, ranked",
  "subtitle": "Each tile is a forecast with a year, scored when the year comes.",
  "tiers": [
    { "label": "Every SaaS is cooked", "color": "#e8a497", "tiles": [
      { "title": "Agents that run a week unattended", "year": 2027, "status": "open",
        "note": "Without a human restarting them.", "url": "/articles/agents-in-production/" },
      { "title": "Self-hosted models at frontier level", "image": "images/charts/frontier.avif" }
    ] },
    { "label": "A Gartner slide", "tiles": [ { "title": "AI governance boards", "status": "hit" } ] }
  ]
}
```

- `title` becomes the caption under the chart, `subtitle` (optional) a second line under it.
- A tier has a `label` and its `tiles`. `color` (optional, any CSS colour) paints the label; without one the tiers take
  the theme's ramp from warm to cool, eight colours that repeat.
- A tile needs a `title`. Optional: `image` (a path under `static/`, shown above the title; the build stops when
  the file is missing), `url` (the table row links
  there), `year` (the year a forecast is due), `status` (`open`, `hit`, `miss`, or `partial`, drawn as a small mark so
  a list of forecasts can be scored later; anything else is ignored), and `note` (shown only in the table).
- The table has a column for year, status, and note only when some tile has one.
- Each tile links to its row in the table, `#<file>-<title-slug>`, where `<file>` is the data file's name without
  `.json`; the same address links to an entry from elsewhere.
- The table's headings and the status names are interface labels ("Tier", "Title", "Year", "Status", "Comment",
  "Pending", "Hit", "Miss", "Partly"): translate them under `[extra.seijaku.i18n.<code>.labels]`. A `note` goes in the
  column "Comment" and an `open` forecast reads "Pending", so that neither borrows the translation of the same English
  word in another sense (a note as a kind of page, open as a verb).

## Chart on two axes

Points placed on two crossing axes, a quadrant chart, from a JSON file. Like the tier list it needs no JavaScript and
sets the same points in a table under the chart.

```markdown
{{ <quadrant data="static/data/rumours-viral-vs-checkable.json" /> }}
```

```json
{
  "title": "This month's AI rumours",
  "subtitle": "How far each travelled, and how much of it could be checked.",
  "x": { "label": "Checkable", "low": "Made up", "high": "Primary source",
         "ticks": ["Made up", "Vibes", "Half true", "Sourced", "Primary source"] },
  "y": { "label": "Viral", "low": "Nobody saw it", "high": "Everywhere" },
  "points": [
    { "label": "Model 8 locked on isolated clusters", "x": -0.1, "y": 0.9,
      "note": "Grew out of a real risk report.", "url": "https://example.org/report" },
    { "label": "Opus drops this week", "x": 0.1, "y": -0.7, "image": "images/charts/opus.avif" }
  ]
}
```

- `x` and `y` each have a `label` (the axis name, set beside the plot), `low` and `high` (the words at the two ends of
  the axis line), and optionally `ticks`, words spread evenly from low to high; the plot shows the inner ones.
- A point has a `label`, `x` and `y` from -1 to 1 (0 is where the axes cross). Optional: `url`, `note` (shown only in
  the table), and `image` (a small square picture under `static/`, drawn round in place of the dot; the build stops
  when the file is missing).
- A label sits to the right of its point, and to the left once the point is in the right quarter of the plot. There
  is no other overlap handling: move a point a little, or shorten a label, when two collide. On a narrow screen the
  plot becomes square and the ticks are left out.
- The table names, for each point, the nearest tick on each axis, or the number when an axis has no ticks.
- Each point links to its row, `#<file>-<label-slug>`. The table's headings are interface labels ("Point", "Comment");
  the axis names are the headings of the other two columns.

## Photos with a caption

Not a shortcode, but plain HTML in Markdown: a `<figure>` with an image and a caption. Captioned figures in a post
are numbered ("Fig. 1", "Fig. 2") and open in the image overlay.

```html
<figure>
<img src="/photo.avif" alt="What the photo shows" width="1600" height="800" loading="lazy">
<figcaption>One line on what it shows.</figcaption>
</figure>
```

Give a photo taller than wide `class="tall"`, so it keeps to a narrower column instead of standing a screen high.

## Meme

```
{{ <meme src="name.avif" alt="The picture, and every word on it" text="first line|second line" credit="Where it is from" url="https://..." /> }}
```

A print taped to the page, a little crooked until it is hovered, always in its own colours: photos and figures are
toned and numbered, a meme is neither. `src` is a path under `static/`. `text` is the caption in greentext, its lines
separated by `|`; leave out the `>`, the component adds it. It is optional, and most memes need none. `credit` says whose picture it is, and links to `url` when
there is one. `wide={true}` gives a landscape meme more room. Only `src` and `alt` are needed. The joke is never explained,
in the caption or in the prose around it.

Leave the picture as it was found: a screenshot with its black bars and its JPEG noise is part of the meme. Do not crop,
sharpen, or redraw it.

## Your own shortcodes

A file in your site's `templates/shortcodes/` adds a shortcode or replaces one of the theme's with the same name.
raskell.io adds its own this way, for example a passage in another language with its translation, and a small
portrait in front of a person's name.
