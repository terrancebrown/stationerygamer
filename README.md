# stationerygamer

The source for [stationerygamer.com](https://stationerygamer.com): stationery, pens and inks, journaling, and board and video games.

## What this is

A Hugo static site using the Blowfish theme. Early stage, with these content sections:

- `content/stationery/` — stationery and everyday-carry pieces
- `content/board-games/` — board game coverage
- `content/video-games/` — video game coverage, including a monthly "What I'm playing right now" series
- `content/about/` — about pages

## Build and deploy

The site is served by Cloudflare Pages, which builds and deploys on every push to `main`.

- Build command: `hugo --minify`
- Hugo version: 0.161.1 extended, set via the `HUGO_VERSION` environment variable in Cloudflare Pages
- Theme: Blowfish, included as a git submodule under `themes/`

To build locally, clone with submodules and run Hugo:

```bash
git clone --recurse-submodules git@github.com:terrancebrown/stationerygamer.git
cd stationerygamer
hugo --minify
hugo server
```

## Adding a post

Posts are flat `.md` files with no date prefix on the slug:

```bash
hugo new content/stationery/slug.md
hugo new content/board-games/slug.md
hugo new content/video-games/slug.md
```

Front matter is YAML:

```yaml
date: 'YYYY-MM-DDTHH:MM:SS+02:00'
draft: true
title: Post Title
tags: ["tag"]
```
