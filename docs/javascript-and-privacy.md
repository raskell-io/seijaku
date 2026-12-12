# JavaScript and privacy

seijaku makes no request to anyone but your own site. Reading a page never depends on JavaScript: the scripts it
ships are small, served from your domain, and loaded only where they are used. This page lists every one of them,
so you can check that claim for yourself.

- [What the theme never does](#what-the-theme-never-does)
- [Scripts on every page](#scripts-on-every-page)
- [Scripts you switch on](#scripts-you-switch-on)
- [Scripts on particular pages](#scripts-on-particular-pages)
- [What is stored in the browser](#what-is-stored-in-the-browser)
- [Without JavaScript](#without-javascript)
- [Your own scripts](#your-own-scripts)

## What the theme never does

- No third-party requests: no CDN, no web fonts from elsewhere, no analytics, no embeds, no tracking pixels. Fonts,
  icons, the search library, and the AVIF encoder for map exports are files in `static/`, served by your site.
- No cookies.
- No embedded posts or videos from other services. The [`x_post`](shortcodes.md#post-on-x) shortcode draws a post
  on X from text you copied, so a reader's browser never contacts X.

## Scripts on every page

A few lines of inline script, each of which exits at once when its element is missing:

| Script | What it does |
|---|---|
| Collapsing navigation | Tucks the links away while you scroll down and brings them back when you scroll up. |
| Lazy images in folds | Loads the pictures inside a `<details>` element when it opens. |
| `seijaku-lightbox.js` | Opens covers and photos marked `data-lightbox` in a zoomable overlay. It stops at once on pages without any. |

On a page in a translated language, the interface labels are added as `window.SEIJAKU_I18N` for the scripts below.

## Scripts you switch on

| Option under `[extra.seijaku]` | Script |
|---|---|
| `scheme_toggle = true` | The System, Light, Dark control in the footer, and a line in the head that applies a saved choice before the page paints (both inline). |
| `code_copy = true` | A copy button on code blocks (inline). |
| `mark` and `mark_play = true` | `seijaku-mark.js`: the brand mark blinks, follows the pointer, and reacts to pokes. |
| `footer_fx = "aurora"` | Pauses the footer's slow colour blooms while they are off screen (inline). |
| `build_search_index = true` in Zola | `seijaku-search.js` and the search dialog behind the `/` key. The index and `elasticlunr.min.js` load the first time the dialog opens. |
| `offline = true` | `seijaku-offline.js` registers the service worker `seijaku-sw.js` after the page has loaded, and once the page is idle asks for the search page's index so the dialog opens at once (not on a connection marked Save-Data or 2G). The worker only ever talks to your own site. |

## Scripts on particular pages

| Page | Script |
|---|---|
| Map (`map.html`) | `seijaku-map.js` draws the graph from data inlined in the page. Exporting as AVIF loads the WebAssembly encoder in `static/vendor/avif/` only if the browser cannot encode AVIF itself. |
| "On the map" box on articles, notes, and topics | Loads `seijaku-map.js` and the map page's data only when a reader opens the box. |
| Search page (`search.html`) | `seijaku-search.js` over the index inlined in the page. |
| Reading log, gallery, radar, facet filters | Small inline filters over lists that are already complete in the HTML. |
| Contents list | Marks the heading you are reading in the rail beside long articles. |
| Pages with a hero or banner | Pauses the hero's motion while it is off screen. |

## What is stored in the browser

One value, and only when the reader picks a colour scheme: `seijaku-scheme` in `localStorage`, holding `light` or
`dark`. Choosing System removes it.

With `offline = true`, the service worker also keeps copies of your own site's files in the browser's Cache Storage,
in caches whose names start with `seijaku-`: the last 50 pages read, the pages and files that scripts fetched (the
search index, the map's graph), styles, scripts and fonts, and up to 250 pictures. Nothing in them leaves the reader's
device, and the browser may clear them at any time. Readers remove them like any site data; turning the option off
removes the worker.

## Without JavaScript

- Every page reads in full: text, pictures, navigation (a CSS-only menu on phones), and footer.
- Lists with filters show everything, unfiltered.
- The links to and from a page in its "On the map" box are plain HTML.
- The map itself and the search dialog need JavaScript, and the search page falls back to its links.

## Your own scripts

Put them in `templates/partials/body_end.html` in your site, which the theme includes at the end of every page. If
you care about the promise above, keep them on your own domain too.
