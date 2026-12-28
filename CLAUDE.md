# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

The public marketing website for BIADA Group, a construction company working in Iraq and Türkiye. It is four hand-written static HTML pages plus `images/`. There is no build step, package manager, linter, test suite or backend, and the folder is not a git repository, so overwritten work can't be recovered from history.

Preview it from the project root:

```bash
python3 -m http.server 8000
```

## Pages

- `index.html`: home
- `about.html`: about
- `projects.html`: project list
- `project.details.html?id=N`: one project (dot in the name, not a hyphen)

`project.txt` is an older copy of `projects.html`, from before the "View details" button and popup were added. Don't edit it or copy from it.

## Architecture

Each page is self-contained, with its own `<style>` and `<script>`. Nothing is shared, so a change to the header, mobile menu, footer, WhatsApp button, contact details or information-form drawer has to be repeated on every page that has it. The implementations differ:

- **`index.html`** is a single-page layout. Its nav uses in-page anchors (`#about`, `#services`, `#biadago`, `#projects`, `#process`, `#contact`), and other pages link to these as `index.html#…`, so renaming a section id breaks them. It doesn't link to the about, project list or details pages. The hero slideshow needs the `.slide` elements, the `#dots` buttons and the `slideNames` array to stay the same length and order.
- **`about.html`** has only the burger menu, with no desktop nav, WhatsApp button or drawer.
- **`projects.html`** and **`project.details.html`** share the same header, footer and drawer markup, copied into each.

The navy (`#0B1F4B`) and lime (`#D7F113`) brand colours are the same everywhere, but the other CSS variables and the fonts vary by page. Scroll-reveal also differs: `.reveal` elements become visible with `.in` on the home page and `.visible` on `projects.html`.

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

They already disagree on some facts, such as the client for projects 2, 5, 6, 13 and 14. The home page also marks Al Rawan and Abasly as "In Progress" and Qaiwan Heights as "Completed", while the arrays have the first two as completed and Qaiwan Heights Zone C as in progress. Ask which is right rather than picking one.

The company stats (12+ years, 17 completed projects, 2,600+ units, 5 offices) are hardcoded separately in `index.html` and `about.html`.

### Images and videos

- Project media follows the project number: `images/project-NN.jpg` (main image), `images/project-NN-2.jpg` to `-4.jpg` (gallery) and `videos/project-NN.mp4` (details page hero).
- `images/project-12.jpg`, all gallery images and the whole `videos/` folder are missing. The details page hides missing gallery images and shows the main image in place of a video. The project list has no fallback, so project 12 shows a broken image.
- The home page uses a separate set of images, named `project-a-…` to `project-e-…`.

### Forms and unused code

- No form sends anything. The home page forms (`data-form`) show a success message and discard the input. The drawers on the other two pages post to `#`.
- The details popup in `projects.html` (`openModal`, `#modal`) is never opened; "View details" links to the details page instead.

## Copy

`Website Texts.docx` holds the supplied text for the About page and a "What We Deliver" services section. `about.html` uses the About text; the services section isn't on the site in that form. Read it with:

```bash
textutil -convert txt -stdout "Website Texts.docx"
```
