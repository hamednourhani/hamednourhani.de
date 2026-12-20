# hamednourhani.de

Source for [hamednourhani.de](https://hamednourhani.de) - personal engineering log covering distributed systems, reliability, software architecture, and AI coding workflows. Built with [Hugo](https://gohugo.io/) and [PaperMod](https://github.com/adityatelange/hugo-PaperMod), deployed to GitHub Pages via GitHub Actions.

## Structure

- `hugo.yaml` - Site configuration (Home-Info mode, `auto` light/dark theme, `daily` main section, Fuse.js search)
- `content/daily/` - Daily engineering notes organized by `YYYY/MM/DD-slug.md` (or `DD-slug/index.md` page bundles for media)
- `content/cv.md` - Curriculum Vitae page
- `content/archives.md`, `content/search.md` - Archive and client-side search pages
- `archetypes/daily.md` - Default frontmatter template for new daily notes
- `layouts/` - Conditional Mermaid diagram render hook, footer loader, and Giscus comments partial
- `themes/PaperMod/` - PaperMod theme (git submodule)
- `.github/workflows/hugo.yaml` - Automated build and deploy to GitHub Pages on push to `main`

## Comments

Comments on daily notes are powered by [Giscus](https://giscus.app/) backed by GitHub Discussions (`Comments` category, mapped by `pathname`). Static pages like `/cv` opt out via `comments: false`.

## Local Development

Clone with submodules:

```bash
git clone --recurse-submodules git@github.com:hamednourhani/hamednourhani.de.git
cd hamednourhani.de
```

Run the local dev server:

```bash
hugo server -D
```

Verify a production build:

```bash
hugo --gc --minify
```

## Adding a Daily Note

```bash
hugo new content/daily/2026/12/20-topic.md
```

For notes with local images or video clips, create a page bundle directory (`content/daily/2026/12/20-topic/index.md`) and reference media with relative paths.

## Deployment

Pushing to `main` triggers `.github/workflows/hugo.yaml` to build with Hugo Extended and deploy to GitHub Pages.

## License

© Hamed Nourhani - all rights reserved for written content.
