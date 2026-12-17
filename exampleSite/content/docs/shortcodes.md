---
title: "Shortcode Reference"
description: "Every shortcode, with its parameters and the syntax that builds."
keywords: ["shortcodes", "reference", "syntax"]
weight: 60
---

All shortcodes ship with the theme. Carousel and contact use small first-party
scripts; no third-party JavaScript library is bundled.
Parameters marked **required** fail the build when missing (with the source
position in the error).

## figure

Responsive version of Hugo's built-in `figure`. Same parameter surface,
image runs through the responsive pipeline.

| Parameter | Notes |
|---|---|
| `src` | **required** — image reference (see [images.md](/docs/images/)) |
| `alt` | Alt text; empty string marks a decorative image |
| `title`, `caption`, `attr`, `attrlink` | Caption block, same semantics as the built-in |
| `link`, `target`, `rel` | Wrap the image in a link |
| `class` | Extra classes on the `<figure>` (pass-through — not covered by the class-coverage test) |
| `width`, `height` | Intrinsic size attributes |
| `loading` | `lazy` (default) or `eager` |
| `role` | `card` / `illustration` (default) / `hero` — caps the variant width |

## map

Embedded third-party map frame. The theme makes no implicit external
requests — this shortcode is an explicit opt-in: nothing renders unless
the page passes an `https` embed URL.

| Parameter | Notes |
|---|---|
| `src` | **required** — `https` embed URL, e.g. `https://maps.google.com/maps?q=Shanghai&z=13&output=embed`; missing or non-`https` fails the build |
| `title` | Frame label, default `"Location map"` |

The frame loads lazily inside a 16/9 box.

## youtube

Embed a YouTube video using a lightweight, privacy-enhanced player (`lite-youtube`).

Traditional YouTube iframes load third-party scripts and disclose request metadata on initial page load. Strata makes no third-party request until the reader clicks play. Before activation it shows a first-party placeholder or an optional local poster; activation creates an iframe from `https://www.youtube-nocookie.com`. The play control remains a normal YouTube link when JavaScript is unavailable.

```markdown
{{</* youtube id="dQw4w9WgXcQ" title="Example Video Title" */>}}
{{</* youtube "dQw4w9WgXcQ" "Example Video Title" */>}}
{{</* youtube id="dQw4w9WgXcQ" title="Example Video Title" start="30" caption="Starts at 30 seconds" */>}}
{{</* youtube id="dQw4w9WgXcQ" title="Example Video Title" poster="images/local-video-poster.png" */>}}
```

| Parameter | Notes |
|---|---|
| `id` | **required** (or positional `0`) — 11-character YouTube video ID; malformed IDs fail the build |
| `title` | Frame and play button label for screen readers; defaults to `"Play YouTube video <id>"` |
| `caption` | Optional explanatory caption text displayed below the video |
| `start` | Start playback offset in seconds (non-negative integer) |
| `poster` | Optional local page resource, asset or static image; remote posters fail the build so pre-activation remains first-party |

## content/article

Embed another page's card inline.

| Parameter | Notes |
|---|---|
| `link` | Target page path, e.g. `/journal/x/`; empty means the current page. Unknown path: development warning, nothing rendered |
| `showSummary` | `true` / `false`; falls back to the target's front matter, then `site.Params.list.showSummary` |

`compactSummary` is **not supported** — every template silently ignores
it; the fixture smoke gate fails on it so it never sneaks back in.

## content/list

List recent pages as cards inside an article (the current page is excluded).

| Parameter | Notes |
|---|---|
| `limit` | How many pages, default `1` |
| `title` | Heading above the list; default "Recent articles" |
| `where`, `value` | Filter, e.g. `where="Type" value="journal"` |
| `cardView` | `true` for grid cards, `false`/absent for row cards |
| `summary` | Show each page's summary on its card, default `true` |

## content/icon

Inline an SVG from the site's `assets/icons/`.

```
{{</* icon "check" */>}}
```

Positional parameter: icon name. Missing file fails the build (the theme
ships no icon set).

## interactive/carousel

Image carousel with prev/next buttons, indicators and optional autoplay.

| Parameter | Notes |
|---|---|
| `images` | **required** — brace-wrapped list or globs: `"{gallery/a.webp, gallery/b*.webp}"` |
| `captions` | `"{key: caption, ...}"` keyed by file name, base name or path |
| `alts` | Same shape as `captions`; a per-slide description used as the slide's `alt`. A slide without one falls back to its caption, then to a positional label |
| `fit` | `cover` (default) or `contain`. Use `contain` for charts, so axes, ticks and the legend are not cropped to the frame |
| `aspectRatio` | `W-H`, default `16-9` |
| `interval` | Autoplay step in ms, default `2000` |

First slide loads eagerly (possible LCP), the rest lazily. Two carousels on
one page stay independent. Slides fill their frame with `object-fit: cover`,
so keep a photo's subject inside the middle of the frame; a chart inside a
`contain` frame is letterboxed instead of cropped.

## interactive/contact

Contact form posting to a JSON endpoint.

| Parameter | Notes |
|---|---|
| `action` | Endpoint, default `/api/contact` |
| `maxBytes` | Message limit shown by the live counter, default `1000` |
| `cooldown` | Seconds between submit attempts, default `10` |
| `minFill` | Seconds the page must be open before a submit counts, default `3` |

The endpoint is the boundary; everything below belongs to the server, because
a scripted post never runs the page:

- **Per-IP rate limit** — one attempt per minute plus a daily quota for the
  whole endpoint is plenty for a contact form
- **Body cap** — reject over the limit instead of trusting the counter
- **Honeypot** — a filled `hp_name` is a bot; answer with a normal success
  and send nothing — a rejection only tells the operator they were flagged
- **Origin / CSRF** — reject cross-site POSTs via `Origin` or
  `Sec-Fetch-Site`; list every origin the site serves (apex and `www`), and
  issue a CSRF token if the endpoint reads cookies
- **Timestamp window** — when `form_ts` is non-empty, require
  `minFill ≤ now − ts ≤ 2 h`, so a captured request cannot be replayed later;
  sign the value (HMAC) if it must be proof rather than a speed bump
- **Validation** — allow-list the field names and length-check each value

The `cooldown` and `minFill` parameters throttle the browser too — repeat
attempts and load-and-POST scripts never reach the network, failed attempts
included. They shape a patient reader; the list above is the defence.

If the passive layers still leak, escalate before reaching for content
filters: a challenge (Cloudflare Turnstile or hCaptcha are the
privacy-friendly ones), or a one-time token your endpoint issues on `GET`
and checks on `POST`, so a bot that never ran the page has nothing to send.

## content/references

Foldable academic references and citations block.

| Parameter | Notes |
|---|---|
| `title` | Heading label, default `"References & Scientific Citations"` |
| `count` | Optional override; auto-counted from numbered items when omitted |
| `open` | Whether the widget renders expanded, default `false` |

{{< content/references >}}
1. Swanson KS et al. (2020). The International Scientific Association for Probiotics and Prebiotics (ISAPP) consensus statement on the definition and scope of synbiotics. *Nat Rev Gastroenterol Hepatol*.
2. Salminen S et al. (2021). The International Scientific Association of Probiotics and Prebiotics (ISAPP) consensus statement on the definition and scope of postbiotics. *Nat Rev Gastroenterol Hepatol*.
{{< /content/references >}}

## interactive/faq

Semantic question/answer disclosure widget.

| Parameter | Notes |
|---|---|
| `q` (or first positional) | Question heading text |
| `open` | Whether the widget renders expanded, default `false` |

Renders an accessible HTML5 `<details>` accordion with a standalone Schema.org
Question/Answer Microdata item and registers questions into the page store for
an aggregated `FAQPage` JSON-LD graph. Provides semantic, machine-readable
structure for visible question-and-answer pairs without relying on client-side
JavaScript.

## interactive/cta

Call-to-action banner.

| Parameter | Notes |
|---|---|
| `title` | Default "Ready to get started?" |
| `subtitle` | Optional second line |
| `buttonText` | Default "Get Started" |
| `buttonUrl` | Default `/contact/` |
| `buttonTarget` | Target on the button; `"_blank"` adds `rel="noopener"` when `buttonRel` is absent |
| `buttonRel` | `rel` attribute on the button link |
| `icon` | Name under `assets/icons/`; missing file: development warning, bare CTA still renders |

## interactive/email

Obfuscated mailto link (HTML entities, no JavaScript).

```
{{</* email */>}}
```

Both parameters are optional. Without them the shortcode reads
`site.Params.footer.company.email`, so a site states its address once and every
page that shows it stays in sync:

```
{{</* email user="info" domain="example.com" */>}}
```

Explicit parameters win over the configured address; with neither, the build
fails.

## ads

AdSense display unit. With the site's mode set (required — see the
[configuration docs](../configuration/)), `"none"` ships the loader
from `<head>` on pages using this shortcode; `[ads] auto = true`
ships it site-wide with no shortcode placed anywhere. The consent
modes live beside this: `gated` keeps the loader out of `<head>` until
the site's own banner grants it.

```
{{</* ads slot="1234567890" */>}}
```

| Parameter | Notes |
|---|---|
| `slot` | Required ad slot ID |
| `format` | `data-ad-format`, default `auto` |
| `minHeight` | CSS `min-height` on the unit, units included (`"250px"`), so the ad iframe cannot shift layout (CLS) |

Requires site `[ads] client`; `static/ads.txt` must name the ID or the
build fails. The push call ships as external `js/ads.js` — no
`unsafe-inline` — and the build also fails while `static/_headers`
would block the AdSense loader; the [security docs](../security/)
carry the allowlist block the AdSense loader accepts today — Google's
officially supported CSP is the host-managed nonce kind, so treat it as
best-effort. The unit copy marks the site's consent
posture with `data-ads-consent`.

## layout/multi-col + layout/col-left, col-mid, col-right

Multi-column grid. Wrap content in `col-*` shortcodes inside `multi-col`.
Three columns use `col-mid`; `columns="4"` needs a fourth wrapper and no
fourth shortcode exists, so repeat `col-right` — it renders the same `.mcol`.

| Parameter | Notes |
|---|---|
| `columns` | `2` (default) / `3` / `4` |
| `ratio` | `left:right` track weights for 2 columns, default `1:1` |
| `gap` | Grid gap, default `2rem` |
| `margin` | Outer margin, default `3rem 0` |
| `align` | `top` / `center` / `bottom` inside each column |
