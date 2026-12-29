# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

The public marketing website for BIADA Group, a construction company working in Iraq and Türkiye. It is four hand-written static HTML pages plus `images/`. There is no build step, package manager, linter, test suite or backend. The folder is a git repository, but only committed work can be recovered from history.

Preview it from the project root:

```bash
python3 -m http.server 8000
```

The `main` branch is published as a preview at https://ashkan4ever.github.io/BiadaGroup-Website/ by GitHub Pages, so every push to `main` goes online. All four pages have a `noindex` robots tag to keep the preview out of search results. **Remove it from every page when the real site launches.**

## Pages

- `index.html`: home
- `about.html`: about
- `projects.html`: project list
- `project.details.html?id=N`: one project (dot in the name, not a hyphen)

## Architecture

Each page is self-contained, with its own `<style>` and `<script>`. Nothing is shared, so a change to the header, mobile menu, footer, WhatsApp button, contact details or information-form drawer has to be repeated on every page that has it. The implementations differ:

- **`index.html`** is a single-page layout. Its nav uses in-page anchors (`#about`, `#services`, `#biadago`, `#projects`, `#contact`), and other pages link to these as `index.html#…`, so renaming a section id breaks them. The button in its About section links to `about.html` and "View all projects" links to `projects.html`; it doesn't link to the details page, and its project cards only point to `#projects`. The hero slideshow needs the `.slide` elements, the `#dots` buttons and the `slideNames` array to stay the same length and order.
- **Header and footer:** all four pages use the same ones, copied into each (`.header-bar`, `#navLinks`, `.foot-grid`), so change all four together. On the other pages the links go to `about.html`, `projects.html` or `index.html#…` instead of in-page anchors. The header is transparent with a white logo, so it needs a dark area behind it; the "Project not found" view of `project.details.html` has none, so it adds `.no-hero` to the body to give the header a navy background.
- **`about.html`** has no WhatsApp button or drawer.
- **`projects.html`** and **`project.details.html`** share the same drawer markup, copied into each.

All four pages use one theme, and `index.html` is its source. In the other pages' `<style>`, the block under "Shared theme" is copied from `index.html` (colour variables, Georgia headings, system-font body text, `.kicker`, `.rule`, `.section-head`, `.btn`, header, footer, drawer), so change it on all four together. The styles under "This page only" are that page's layout and should use the shared variables, not new colours or fonts. The look is square corners (only the About photos are rounded), lime top borders on cards, and a different background from the section above. `.reveal` elements become visible with `.in`; `project.details.html` doesn't use it.

### Project data is stored in three places

Project facts must be updated in all of these:

1. The `projects` array in `projects.html` renders the cards, filter counts and in-progress/completed counts. The total of 14 in the page header is hardcoded.
2. The `projects` array in `project.details.html` holds the full records (overview, stats, optional table, scope, details).
3. The "Selected Projects" cards in `index.html` are hardcoded HTML.

The two arrays use different values for the same fields:

| | `projects.html` | `project.details.html` |
|---|---|---|
| `status` | `progress` / `done` | `ongoing` / `completed` |
| `cat` | `residential` / `infrastructure` / `public` | `Residential` / `Infrastructure` / `Commercial & Public` |
| unknown client | `—` (row is hidden) | `Not specified` |
| id | none; the link uses array position + 1 | explicit `id` |

Because of that last row, the two arrays must stay in the same order. Inserting or reordering a project in only one of them makes "View details" open the wrong project.

They already disagree on some facts, such as the client for projects 2, 5, 6, 13 and 14. The home page also has one "Qaiwan Heights" card marked "Completed", while the arrays split it into Zone B (completed) and Zone C (in progress). Ask which is right rather than picking one.

The company stats (12+ years, 17 completed projects, 2,600+ units, 5 offices) are hardcoded separately in `index.html` and `about.html`.

### Images and videos

- Project media follows the project number: `images/project-NN.jpg` (main image), then `images/project-NN-2.jpg`, `-3.jpg` and so on (gallery). In the `project.details.html` array, `photos` is the total number of pictures including the main one, so raise it when adding a photo. Videos are optional: add `video:"videos/project-NN.mp4"` to a project to play it (muted, looping) behind the title; without it the main photo shows.
- Clicking a gallery photo on the details page opens it full screen in the `<dialog id="viewer">`. It reads the pictures from the `.gallery` on the page, so new photos work in it without any extra step.
- Project 12 (İzmir Erkoz Bridge) has no photo, so its card and page show plain navy. Only projects 4 and 7 have a video.
- The `projects/` folder, if present, holds the raw material supplied for the site (about 200 MB) and must not be uploaded or committed. Many files in it carry other companies' watermarks, captions or phone numbers, and some videos show children; check the full frame before using one. Web copies are at most 1600 px on the long side, with the metadata removed.
- The home page uses a separate set of images, named `project-a-…` to `project-e-…`.

### Forms and unused code

- No form sends anything. The home page forms (`data-form`) show a success message and discard the input. The drawers on the other two pages post to `#`.
- The details popup in `projects.html` (`openModal`, `#modal`) is never opened; "View details" links to the details page instead.

## Copy

`Website Texts.docx` holds the supplied text for the About page and a "What We Deliver" services section. `about.html` uses the About text; the services section isn't on the site in that form. Read it with:

```bash
textutil -convert txt -stdout "Website Texts.docx"
```
