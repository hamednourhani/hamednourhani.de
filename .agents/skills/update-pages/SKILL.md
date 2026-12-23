---
name: update-pages
description: Update, create, or edit site pages, daily notes, or the CV in this Hugo + PaperMod repository. Use when adding daily entries, editing content/cv.md, or modifying site pages.
---

Guide for creating and updating pages in this Hugo + PaperMod site.

## Rules & Considerations

- **Dashes:** Always use a single normal dash (`-`) with spaces (` - `) or punctuation (commas, colons) in content. Never use `--` or em-dashes (`—`).
- **Date-based folders for daily notes:** Place daily notes under `content/daily/YYYY/MM/DD-short-slug.md`.
- **Page bundles for media:** When a note includes local images or video clips, use a page bundle (`content/daily/YYYY/MM/DD-short-slug/index.md` + media files) and reference them with relative paths (`![alt](image.png)`).
- **Image & diagram theme (for AI-generated illustrations):** Reuse the editorial hand-sketched technical diagram aesthetic from `content/daily/2026/12/20-the-game-didnt-change-new-players-joined/system-structure-comparison.jpg` (and `2026/12/23-building-the-testbed-for-codebase-decay/*.jpg`):
  - **Format & style:** 16:9 widescreen, clean editorial hand-sketched illustration, dark charcoal ink outlines, soft watercolor/marker fills, generous whitespace.
  - **Background:** Warm cream / off-white textured paper.
  - **Palette:** Soft slate blue and muted sage teal for clean/structured/control elements; warm amber/ochre and terracotta/rust for decay, warning, failure, or retry paths.
  - **Typography:** Bold uppercase sans-serif title/headers with a thin dark underline, crisp sans-serif box labels, and small handwritten-style italic margin notes.
- **Diagrams:** Use fenced `mermaid` code blocks directly in Markdown; `layouts/_default/_markup/render-codeblock-mermaid.html` handles rendering.
- **No dummy content:** Only create or update pages explicitly requested. Keep `content/cv.md` and `content/daily/` free of placeholder entries.
- **Comments:** Giscus comments are enabled globally (`params.comments: true` in `hugo.yaml`) for daily posts. Any new static or non-post page (like `content/cv.md`, `content/archives.md`, `content/search.md`) must set `comments: false` in its frontmatter.
- **Theme overrides:** Never edit `themes/PaperMod/` directly. Place any custom overrides in `layouts/` or `assets/css/extended/`.
- **Pre-push security & hygiene check:** Review every changed file and content before pushing to ensure no credentials, secrets, confidential information, or local development-only files/content are included.

## Instructions

### Adding a Daily Note

1. Create the note using the `daily` archetype:
   ```bash
   hugo new content/daily/YYYY/MM/DD-short-slug.md
   ```
   For a note with local media, create `content/daily/YYYY/MM/DD-short-slug/index.md` instead.
2. Fill in `tags` in frontmatter and write the body following the rules above (normal `-` dash only).
3. Verify the build passes with `hugo --gc --minify` (or preview with `hugo server -D`).

### Updating Existing Pages (e.g. `content/cv.md`)

1. Edit the target Markdown file directly, preserving its frontmatter flags (`ShowToc`, `ShowReadingTime`, `ShowPostNavLinks`, `ShowBreadCrumbs`).
2. Apply the normal `-` dash rule to all edited text.
3. Verify the build passes with `hugo --gc --minify`.

### Publishing

1. Inspect `git status` and `git diff` to verify no credentials, secrets, confidential data, or local development-only files/content are staged.
2. Commit and push changes to `main`. `.github/workflows/hugo.yaml` automatically builds and deploys to GitHub Pages.
