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
- Hugo version: 0.173.1 extended, set via the `HUGO_VERSION` environment variable in Cloudflare Pages (Production and Preview)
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

## Updating Hugo and the theme

Hugo and the theme are pinned separately: Hugo in the Cloudflare Pages dashboard (`HUGO_VERSION`),
the theme as a git submodule. A theme release may need a newer Hugo, so change the Hugo pin before
pushing a theme update, never after.

1. Check the Hugo range the theme declares in `themes/blowfish/config.toml`.
2. Pick a version inside that range. If the theme's range and the latest Hugo do not overlap,
   stay inside the theme's range and wait for the theme to catch up.
3. In Cloudflare Pages, Settings, Variables and secrets, set `HUGO_VERSION` to the new version
   for both Production and Preview.
4. Update the theme: `git submodule update --remote themes/blowfish`.
5. Build locally with `hugo --minify` and read the warnings; a "Module ... is not compatible"
   warning means the Hugo pin and the theme range do not overlap.
6. Commit, push, then check the build log for the Hugo version line and the live page's
   generator meta tag.
