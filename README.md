# yangtx7.github.io

Minimalist static homepage and blog built with plain HTML/CSS and lightweight Jekyll.

## Structure

- `index.html` — Homepage (edit bio, links, and sections directly in HTML)
- `blog.html` — Chronological blog archive (`/blog/`)
- `assets/style.css` — Single minimalist stylesheet
- `_layouts/` — `default.html` and `post.html`
- `_posts/` — English blog posts (`YYYY-MM-DD-slug.md`)
- `_posts_zh/` — Optional Chinese translations matched by filename (paired by `_plugins/post-translations.rb`)
- `.github/workflows/deploy.yml` — Builds and deploys `_site` to the `gh-pages` branch on push to `main`

## Adding a Post

Create `_posts/YYYY-MM-DD-title.md` (and optionally `_posts_zh/YYYY-MM-DD-title.md` with the same filename):

```markdown
---
title: Post Title
date: 2026-12-30 12:00:00+08:00
tags: [note]
---

Post content here. Set `math: true` in front matter if the post uses LaTeX math.
```

## Local Preview

```bash
./bin/preview
```

Starts Jekyll at `http://127.0.0.1:4000`.
