# Shortcodes

Shortcodes set parts of a page apart from the running text. Write them in any Markdown file under `content/`.
Those with a body use `{% name(...) %} ... {% end %}`; those without use `{{ name(...) }}`.

- [Quotation](#quotation)
- [Post on X](#post-on-x)
- [Diagram](#diagram)
- [Card](#card)
- [Panel](#panel)
- [Tiles](#tiles)
- [Copy](#copy)
- [Contact](#contact)
- [Project cards](#project-cards)
- [Support cards](#support-cards)

## Quotation

A longer quotation set apart from the text, in italics, with its source under it after a dash that the stylesheet
draws, so your own prose never has to hold one.

```markdown
{% quote(source="Sebastian Mallaby, *The Infinity Machine*, chapter 13") %}
StarCraft is less like a board game than like the human experience of life.
{% end %}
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
{% x_post(name="Display name", handle="handle", url="https://x.com/handle/status/1",
          date="2026-12-11T02:51:00", views="1.5M", more=true) %}
The text of the post, copied exactly.
{% end %}
```

| Argument | Meaning |
|---|---|
| `name`, `handle` | The display name, and the handle without `@`. |
| `url` | The post's address. The X mark, the time, and "Show more" link to it. |
| `date` | The post's time as X showed it, ISO without a time zone. |
| `views` | Optional view count, as X writes it. |
| `avatar` | Optional small square picture under `static/`. Without one, the circle carries the first letter of the name. |
| `more` | `true` for a post quoted in part: the text ends with "Show more". |

Quoting a post is not vouching for it. Say in your own words what it is: a claim, a rumour, an announcement.

## Diagram

An ASCII or box-drawing diagram in a code block with a title, set in JetBrains Mono, whose line characters join up
from one row to the next.

```markdown
{% diagram(title="Request path") %}
┌────────┐     ┌─────────┐     ┌─────────┐
│ client │ ──▶ │  proxy  │ ──▶ │ service │
└────────┘     └─────────┘     └─────────┘
{% end %}
```

Use box-drawing characters (`─ │ ┌ ┐ └ ┘ ├ ┤ ┬ ┴ ┼`) and arrows (`▼ ▲ ▶ ◀ →`) rather than `+`, `-`, and `|`:
they meet without gaps. A fenced code block without a language gets the same font.

## Card

A card around a block of prose, with an optional label, title, line of detail, and buttons.

```markdown
{% card(eyebrow="Talk", title="Agents in production", url="/talks/agents/", meta="Zurich, 2026",
        links=["Slides|/talks/agents/", "Video|https://example.org/video"]) %}
What changes when an agent holds a production credential.
{% end %}
```

`links` are `"Name|url"` strings; the first becomes a filled button.

## Panel

A call to action in a gradient frame, the same look as a tier's call to action on the projects page.

```markdown
{% panel(eyebrow="Get in touch", title="Working on something similar?", contact=true) %}
I answer every message, usually within a week.
{% end %}
```

`links = ["Name|url"]` adds buttons (an `@/` path is resolved); `contact = true` ends the panel with the buttons
from `extra.seijaku.social`.

## Tiles

A Markdown list set as a grid. A leading bold phrase becomes the tile's title; a numbered list counts up in large
figures.

```markdown
{% tiles(cols=3) %}
- **Fast**: built at deploy time, served as files.
- **Quiet**: no trackers and no third parties.
- **Yours**: plain Markdown in a git repository.
{% end %}
```

`cols` is 2 or 3 (default: as many as fit). `variant = "figures"` sets the bold phrase as a large number.

## Copy

Inline text with a small raised button that copies it.

```markdown
Write to {{ copy(text="hello [at] example [dot] org") }}.
```

`value` is what the button copies (default: the text). ` [at] ` and ` [dot] ` turn into `@` and `.` only in the
browser, so a masked address never appears whole in the HTML. `code = true` sets the text as inline code.

## Contact

The profiles from `extra.seijaku.social` as buttons with icons and handles.

```markdown
{{ contact() }}
```

Per profile: `icon` (github, x, linkedin, mastodon, bluesky, email, rss, key), `handle`, `rel` in place of
`"me noopener"` (a key file takes `rel = "pgpkey"`), `wide = true` for a row of its own, and `contact = false`,
`footer = false`, or `panel = false` to leave it out of these buttons, the footer, or the panels.

## Project cards

The cards of the projects page, inside any page, from `data/projects/<slug>.toml`.

```markdown
{{ project_cards(slugs=["zentinel", "cyanea"]) }}
```

`size = "large"` or `"compact"` picks the card size; `pitch = true` makes a project's investor brief (`pitch`) the
main action. The project file format is in [templates.md](templates.md#dataprojectsslugtoml).

## Support cards

Ways to fund open-source projects, from the `support = [{ name, url }]` list in each project file. GitHub Sponsors,
Open Collective, and Ko-fi get their icons.

```markdown
{{ support_cards(slugs=["zentinel"]) }}
```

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

## Your own shortcodes

A file in your site's `templates/shortcodes/` adds a shortcode or replaces one of the theme's with the same name.
raskell.io adds its own this way, for example a passage in another language with its translation, and a small
portrait in front of a person's name.
