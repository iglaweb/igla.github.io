# Agent Guide for `igla.github.io`

This repository powers [igla.su](https://igla.su/), Igor Lashkov's personal
academic homepage: a single static page (`index.html` + `stylesheet.css`) with
no build step. It is based on Jon Barron's
[template](https://github.com/jonbarron/jonbarron.github.io), which is tracked
as the `upstream` git remote.

## Core Principles

1.  **Keep it simple and readable**: Keep HTML, CSS, and minimal vanilla JS
    clean and human-readable — no build bundlers, CSS frameworks, or giant
    inlined base64 blobs in `stylesheet.css`.
2.  **Single source of truth (`stylesheet.css`)**: `stylesheet.css` defines all
    `@font-face` rules (`Lato` + `Source Code Pro`, `font-display: block`),
    shared CSS custom properties (`:root` colors & font stacks), and antialiased
    font rendering. Use its classes and variables rather than inline styles or
    extra Google Fonts stylesheets. The one exception is the `background-color`
    of each `.colored-box`.
3.  **Personal content is off limits unless asked**: Do not reword, reorder, or
    remove the bio, contact links, papers, authors, venues, or descriptions as a
    side effect of a design or template change. Never invent publication details
    or links; ask instead.

## Do Not Break

*   **Yandex.Metrika**: Keep the counter block at the top of `<body>` exactly as
    it is.
*   **Email link**: It is assembled by a small inline script to deter scrapers.
    Do not replace it with a plain `mailto:` link or write the address out in
    the HTML.
*   **`CNAME`**: Must contain `igla.su`; GitHub Pages uses it for the custom
    domain.
*   **Footer**: Keep the template credit.

## Page Structure

*   `header.bio`: name, bio, links, and photo.
*   `section.papers`: one `<article class="paper">` per paper, newest first.
*   `section.misc`: one `.misc-row` per category (e.g., Recorded Talks).

To add a paper, copy this block and put its thumbnail in `images/`:

```html
<article class="paper">
  <div class="paper-media">
    <img src="images/paper_name.png" alt="Paper title" width="160" height="90">
  </div>
  <div class="paper-info">
    <a href="https://example.com/paper" class="papertitle">Paper title</a>
    <div class="paper-authors"><strong>Igor Lashkov</strong>, <span class="author">Coauthor Name</span></div>
    <div class="paper-venue"><em>Venue</em>, 2026</div>
    <div class="paper-links"><a href="https://example.com/paper">project page</a></div>
    <p class="paper-desc">One-sentence description.</p>
  </div>
</article>
```

*   Add `highlighted` to the `article` class for a highlighted paper.
*   Set `height` to match the image's aspect ratio at a width of `160`.
*   Wrap coauthors without a link in `<span class="author">` so that names do
    not break across lines.
*   Mark awards and presentation types with `<strong class="award">` after the
    year.
*   For a thumbnail that changes on hover, use the template's `.one` / `.two`
    markup; the script at the end of `index.html` plays videos in `.two`.

## Color Policy

*   `#000000` (`--text`): All primary content and metadata (prose, headings,
    authors, and venues).
*   `#555555` (`--text-muted`): **Chrome only** — `/` separators and the footer.
*   `#1772d0` (`--accent`) / `#f09228` (`--accent-hover`): **Clickable links
    only**.
*   `#ffffd0` (`--highlight-bg`): Highlighted paper rows and the matching word
    in the Research introduction.
*   `#d40000` (`.award`) / `#c64848` (`.award-highlight`): Award and
    presentation labels.

## Typography Policy

*   `32px` title (`h1`; `28px` on mobile `<= 640px`), `22px` section headings
    (`h2`), **`14px` body** with Lato's default `normal` (`~1.20`) line-height,
    and `13px` footer.

## Updating from the Template

1.  Run `git fetch upstream` and work on a separate branch.
2.  Bring over only layout and style changes to `index.html` and
    `stylesheet.css`. Keep the `#email` rules at the end of `stylesheet.css`;
    they are not part of the template.
3.  Do not add Jon Barron's own content: his papers, `images/`, `data/`,
    `softmaxfix/`, and `tex_to_html/`. Keep this repository's versions of
    `CNAME`, `README.md`, and `AGENTS.md`.

## Before Committing

*   Open `index.html` in a browser and check it at desktop and phone widths.
*   Use LF line endings, so that diffs show only real changes.
