# AI Explore

Personal technology journal hosted on GitHub Pages at [https://danielmatuk.github.io/](https://danielmatuk.github.io/).

Built with standard, GitHub Pages-compatible **Jekyll**—plain Markdown posts, clean editorial typography, no external JavaScript frameworks, and no unsupported plugins.

---

## Project Structure

```text
.
├── _config.yml                 # Site title, URL, permalinks, and GitHub Pages plugins
├── _data/
│   └── navigation.yml          # Top navigation links (Articles, Categories, About)
├── _includes/
│   ├── footer.html             # Site footer with archive, category, and RSS links
│   ├── head.html               # Metadata, favicon, CSS, SEO, and RSS feed tags
│   └── header.html             # Site wordmark and navigation bar
├── _layouts/
│   ├── default.html            # Base HTML5 shell
│   ├── home.html               # Homepage intro + recent articles list
│   ├── page.html               # Standard page layout (About, Archives, 404)
│   └── post.html               # Individual article layout
├── _posts/                     # Published Markdown articles (YYYY-MM-DD-title.md)
├── _sass/
│   ├── _article.scss           # Article typography, code blocks, tags, prev/next nav
│   ├── _base.scss              # Reset, links, container, accessibility defaults
│   ├── _layout.scss            # Header, homepage, archives, categories, footer
│   ├── _syntax.scss            # Warm-paper Rouge syntax highlighting
│   └── _variables.scss         # Editorial palette and font stacks
├── _templates/
│   └── article-template.md     # Reusable Markdown template for new articles
├── articles/
│   └── index.html              # All articles archive (/articles/)
├── assets/
│   ├── css/main.scss           # Main SCSS entry point
│   └── images/
│       ├── favicon.svg         # Editorial AE monogram favicon
│       └── posts/              # Folder for article images
├── categories/
│   └── index.html              # Dynamic category archive (/categories/)
├── 404.html                    # Custom 404 page
├── about.md                    # About page (/about/)
├── Gemfile                     # GitHub Pages gem dependencies
├── .gitignore                  # Excludes _site/, caches, and local artifacts
└── index.md                    # Homepage entry point
```

---

## How to Add Articles

1. Copy `_templates/article-template.md` into `_posts/`.
2. Name the file using Jekyll's required date-slug convention:
   ```text
   _posts/YYYY-MM-DD-article-title.md
   ```
   Example: `_posts/2026-12-15-testing-local-models.md`
3. Update the YAML front matter and write the article body in Markdown.
4. Commit and push to GitHub. No HTML editing is required—the homepage, `/articles/`, `/categories/`, RSS feed (`/feed.xml`), and `sitemap.xml` all update automatically.

### Future Automation (Gemini Publishing Workflow)

Because every article is a self-contained Markdown file in `_posts/` with standard YAML front matter, an external Gemini-powered content generation app can publish directly by committing a new `YYYY-MM-DD-article-title.md` file to `_posts/` (and any accompanying images to `assets/images/posts/`).

---

## Article Front Matter

Every post in `_posts/` uses YAML front matter at the top of the file:

```yaml
---
layout: post
title: "Article Title"
date: 2026-12-09
categories: [AI, Technology]
description: "Short article description"
tags: [experiments, tools]
image: "/assets/images/posts/example.jpg"
image_alt: "Concise description of the image"
image_caption: "Optional caption displayed beneath the image."
---
```

- **Required:** `layout: post`, `title`, `date`
- **Recommended:** `categories`, `description` (used in article lists and SEO meta description)
- **Optional:** `tags`, `image`, `image_alt`, `image_caption`

---

## Image Handling

1. Save images inside `assets/images/posts/` (for example, `assets/images/posts/terminal-setup.png`).
2. **Featured image:** Add `image: "/assets/images/posts/terminal-setup.png"` (plus `image_alt` and optional `image_caption`) to the article's front matter.
3. **Inline images:** Reference them in Markdown using standard syntax:
   ```markdown
   ![Description of image](/assets/images/posts/terminal-setup.png)
   ```

---

## Categories

Categories are defined in each article's front matter as a YAML list:

```yaml
categories: [AI, Technology]
```

- Multiple categories are supported per article.
- `/categories/` (`categories/index.html`) automatically groups and links every category used across `_posts/` using anchor links (e.g., `/categories/#ai`), so adding a new category never requires editing HTML or installing unsupported plugins.

---

## Publishing Through GitHub

1. Extract this archive and copy its contents into the root of your `danielmatuk.github.io` repository.
2. In your GitHub repository, open **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, select your `main` branch and `/ (root)` folder, and save.
4. Push new commits to `main` whenever you add or edit articles.

### Local Preview (Optional)

To preview changes locally before pushing:

```bash
bundle install
bundle exec jekyll serve --livereload
```

Then open `http://localhost:4000`.

---

## How GitHub Pages Builds the Site

When you push to `main`, GitHub Pages runs Jekyll in safe mode using the `github-pages` gem environment:
- Converts Markdown posts in `_posts/` with `kramdown` and highlights code blocks with `rouge`.
- Compiles `assets/css/main.scss` from `_sass/`.
- Runs the natively supported plugins configured in `_config.yml` (`jekyll-feed` for `/feed.xml`, `jekyll-sitemap` for `/sitemap.xml`, and `jekyll-seo-tag` for Open Graph and meta tags).
- Publishes the generated static output to `https://danielmatuk.github.io/`.
