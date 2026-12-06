# muddassirbioinformatics.github.io

The personal site of **Mohammed Muddassir Iqbal** — bioinformatician and microbiologist, Chennai, India.

Live at <https://muddassirbioinformatics.github.io>.

Built on the [al-folio](https://github.com/alshedivat/al-folio) Jekyll starter (v1.x), which pulls its
layouts, styles and features from the `al_folio_*` plugin gems listed in the `Gemfile`.

## What is where

| Path                       | What it holds                                                                     |
| -------------------------- | --------------------------------------------------------------------------------- |
| `_pages/`                  | The main pages: about (home), my story, work, lab bench, vision, publications, CV |
| `_projects/`               | One case study per project; they appear as cards on the work page                 |
| `_data/cv.yml`             | The CV page content                                                               |
| `_data/socials.yml`        | Email and social links shown in the footer and on the home page                   |
| `assets/img/lab/`          | Laboratory photographs (my own)                                                   |
| `assets/pdf/`              | The academic CV and the industry résumé, as served to visitors                    |
| `assets/css/portfolio.css` | The custom components used across the pages (every class is prefixed `pf-`)       |
| `_config.yml`              | Site settings, plugin list and feature flags                                      |

## Editing it

Most changes are content, not code: edit a file in `_pages/` or `_projects/`, commit, and push to `main`.
The `Deploy site` GitHub Action rebuilds the site and publishes it to the `gh-pages` branch.

A new project is a new file in `_projects/`. Copy an existing one and change the front matter:

```yaml
---
layout: page
title: Short title for the card
permalink: /projects/your-slug/
description: One or two sentences, shown on the card.
category: clinical # or: research
importance: 8 # cards are ordered by this within their category
icon: fa-solid fa-flask # any Font Awesome icon name
tags: [Tag one, Tag two]
---
```

Add `mermaid: {enabled: true}` to the front matter if the page contains a ` ```mermaid ` diagram.

> **Note on diagrams:** a ` ```mermaid ` block must sit at the top level of the file, not inside a
> raw `<div>`. Kramdown does not process markdown inside block-level HTML, so a fenced block nested in a
> `<div>` is printed as plain text.

## Running it locally

With Docker (no Ruby setup needed):

```bash
docker compose up        # then open http://localhost:8080/
```

Or with Ruby installed:

```bash
bundle install
bundle exec jekyll serve  # then open http://localhost:4000/
```

Before pushing, check the formatting the way CI does:

```bash
npx prettier . --check     # `npx prettier . --write` fixes it
```

## Credits

- Theme: [al-folio](https://github.com/alshedivat/al-folio), MIT licence.
- All laboratory photographs are my own.
