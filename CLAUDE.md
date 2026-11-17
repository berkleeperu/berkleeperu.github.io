# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A Jekyll site published with GitHub Pages (`berkleeperu.github.io`). It is now the personal site of the musician **Dany Zare**: a dark one-page home with a separate white "About me" page. The repo name and some leftover copy still say "Berklee Peru".

## Commands

- `bundle exec jekyll serve`: dev server at http://localhost:4000. Restart it after editing `_config.yml`, because that file is not reloaded.
- `bundle exec jekyll build`: builds into `_site/`. That folder is gitignored, so never edit it.

There are no tests or linter. To check a change, build the site and look at the page. On Windows, headless Edge can take screenshots (`msedge --headless=new --screenshot=… --window-size=W,H <url>`). Things to know before testing that way:
- Serve the built `_site/` over HTTP. Opening the files directly fails because asset paths are root-relative.
- `jekyll serve --detach` does not work on Windows. Run the server in the background instead.
- Headless Edge won't render narrower than about 500px. To test phone widths, load the page inside an `<iframe>` that is 400px wide.
- Scroll the page inside an iframe, not the main window. Use `scrollTo({top, behavior: 'instant'})`, because `html { scroll-behavior: smooth }` keeps a programmatic scroll from finishing before the screenshot.
- Hover effects can't be triggered headlessly. Inject CSS that applies the hover styles to a copy of the page.

The Gemfile pins Jekyll 4.4. The default GitHub Pages build uses its own Jekyll 3.x, unless an Actions workflow is added. So keep Liquid and plugins to what both versions support.

## Architecture

There are two separate style systems:

1. **Custom pages** use standalone layouts that do not inherit from minima:
   - `_layouts/landing.html` is the home page (`index.markdown`).
   - `_layouts/aboutme.html` is `/aboutme/` (`aboutme.md`).

   Both use `assets/css/landing.css`, which is plain CSS with no Sass. Its design tokens are custom properties on `:root`: `--bg`, `--text`, `--accent` (the red `#d81118`) and the display/mono fonts (Barlow Condensed and IBM Plex Mono, from Google Fonts). `body.light` switches the same tokens to a white theme; the About me page uses it.
2. **Everything else** uses the **minima** theme: `about.markdown` (legacy, no longer linked), posts, and `404.html`. These pages get `_includes/header.html`, an override of minima's header that adds the red banner image, plus `assets/main.scss`.

**Content is data-driven.** All text, image file names and crop positions on the home page live in `_data/home.yml`, so edits to the copy don't need template changes. Images are referenced by bare filename, which the templates resolve under `assets/images/`. An optional `position` field sets `object-position`. The About me page keeps its bio in the Markdown body of `aboutme.md` and its photo settings in front matter. The footer text (`home.footer`) is shared by both custom layouts.

**Title letter-hover effect.** `_includes/letters.html` wraps each letter in `<span class="ch">` and each word in `<span class="w">` (no-wrap). Headings pass an array of lines, `{% for line in … %}<span aria-hidden="true">{% include letters.html text=line %}</span>`, and the `<h*>` carries an `aria-label` with the full text. CSS rules for heading line spans must use the child selector (`h1 > span`, `.display > span`). A descendant selector would also catch the letter spans. The spaces between words are emitted with `{{ " " }}` on purpose, because whitespace-trimmed tags would otherwise remove them.

**JavaScript is inline at the bottom of `landing.html`** (no build step):
- *Window-blind hero.* The script adds `html.blind-on`. That makes `.hero` `position: fixed` and clips it from the bottom as you scroll, at twice the scroll speed. `.hero-spacer` (half the hero's height) keeps the document flow, and `.blind-edge` draws the roller bar. The script skips itself when `prefers-reduced-motion` is set, and with no JS the hero stays in normal flow. Anchor links such as `#work` land where the blind is fully rolled up.
- *Work-card tilt.* It sets `--rx`, `--ry`, `--mx` and `--my` on `.work-card` from the pointer position. It only runs on devices with hover and no reduced-motion setting.

**Animation convention.** Hover-in transitions are short (about 0.06–0.15s, set on the `:hover` rule). Hover-out transitions are slower (about 0.25–0.45s, set on the base rule). Keep this pattern when adding interactions. Every hover reveal has a `@media (hover: none)` or under-800px fallback that shows the content permanently.
