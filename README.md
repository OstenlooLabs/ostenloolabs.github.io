# ostenloolabs.github.io

Static site for **Ostenloo Labs LLC** — a mechanistic interpretability research lab in Dallas, TX.
Live at <https://ostenloolabs.github.io>.

## Stack

Plain HTML + one CSS file. No build step, no JS, no framework, no trackers or analytics.
The only external request is the Newsreader webfont from Google Fonts, with a serif fallback stack.

## Files

```
index.html       Home — mission, current focus, featured post
research.html    Research areas and projects, with status pills
writing.html     Published writing
about.html       The lab, people, compute, contact, open science
404.html         Not found
assets/style.css Single stylesheet (light + dark via prefers-color-scheme)
assets/logo.svg  Wordmark mark — a vector projected onto a principal axis
assets/favicon.svg
```

## Local preview

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

Absolute paths (`/assets/...`) are used throughout, so preview from the repo root.

## Deploy

GitHub Pages, deploying from the `main` branch at root (`/`). Push to `main` and the site
updates in about a minute.

## Editorial rules

Nothing goes on this site that isn't true and checkable: no invented collaborators,
affiliations, or sponsors. Unpublished work is labeled **In progress**, never implied to be
published. Compute sponsors are named only after an award.
