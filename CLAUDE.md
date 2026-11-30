# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Site Is

A Jekyll-based personal portfolio site (venelin.github.io) for Venelin Mitov, built on Trevor Bedford's lab website template. It hosts publications (papers and theses), R software projects (pulled from GitHub), and a bio. Deployed via GitHub Pages.

## Commands

```bash
# Install Ruby dependencies (first time or after Gemfile changes)
bundle install

# Build the site
bundle exec jekyll build

# Serve locally at http://localhost:4000
bundle exec jekyll serve

# Update project data from GitHub (pulls repos, preprocesses markdown, fetches GitHub API metadata)
bundle exec ruby _scripts/update-and-preprocess.rb
```

`update-and-preprocess.rb` requires a `GITHUB_TOKEN` environment variable (used by the `octokit` gem to fetch repo metadata). It clones/pulls each project repo listed in `_config.yml`, renames `README.md` → `index.md`, injects Jekyll front matter, rewrites `.md` links to `.html`, rewrites source-code links to GitHub URLs, then writes `_data/projects.yml`.

## Content Structure

- **Publications**: `publications/papers/_posts/` and `publications/theses/_posts/` — each is a Markdown file with YAML front matter (`layout: paper`, `title`, `authors`, `year`, `journal`, `pdf`, `doi`, etc.).
- **Projects**: `projects/<RepoName>/` — populated by `update-and-preprocess.rb` from cloned GitHub repos. Do not manually edit files here; they are overwritten on the next run.
- **Static assets**: `css/` (LESS compiled to CSS), `js/`, `images/`, `pdfs/`.
- **Layouts**: `_layouts/` — `paper.html` for publications, `project.html` for project pages (reads sidebar metadata from `_data/projects.yml`), `default.html` as the base.
- **Plugins**: `_plugins/` — custom Liquid filters (`breadcrumb-array-filter.rb`) and LESS compilation (`less-converter.rb`).

## Adding a New Publication

Create a file in `publications/papers/_posts/` named `YYYY-MM-DD-<slug>.md` with front matter:

```yaml
---
layout: paper
title: "Paper title"
image: /images/papers/YYYY-slug.png
authors: Last F, Last F
year: YYYY
ref: Last et al. YYYY. Journal.
journal: Full Journal Name
pdf: /pdfs/papers/YYYY-slug.pdf
doi: 10.xxxx/xxxxx
---
```

Place the paper image in `images/papers/` and the PDF in `pdfs/papers/`.

## Adding a New Project

Add the GitHub repo slug (e.g., `venelin/NewRepo`) to the `projects:` list in `_config.yml`, then run `update-and-preprocess.rb`. The script clones the repo and generates the project page automatically.

## CSS

Styles are written in LESS (`css/style.less`, `css/katex.less`, etc.) and compiled to `css/style.css` by the `less-converter.rb` plugin during `jekyll build`. Edit the `.less` files, not `style.css` directly.
