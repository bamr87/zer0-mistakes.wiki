# Configuration

Reference guide for `_config.yml` settings in zer0-mistakes.

---

## Minimal Configuration

The minimum required to get a working site:

```yaml
# _config.yml
remote_theme: "bamr87/zer0-mistakes"
title: My Site
description: "A site built with zer0-mistakes"
url: https://yourusername.github.io
baseurl: /my-repo-name

plugins:
  - jekyll-remote-theme
  - jekyll-feed
  - jekyll-sitemap
```

---

## Site Settings

```yaml
# Site identity
title: "zer0-mistakes"
subtitle: ""
description: "Your site description for SEO"
url: https://zer0-mistakes.com       # Production URL (no trailing slash)
baseurl: ""                          # Subpath, e.g. /blog (empty for root)
domain: "zer0-mistakes"

# Theme
remote_theme: "bamr87/zer0-mistakes"
# OR for local gem install:
# theme: "jekyll-theme-zer0"

# GitHub info (used in navigation and links)
github_user: "yourusername"
repository_name: "your-repo"
branch: "main"
```

---

## Author & Owner

```yaml
name: "Your Name"
email: "you@example.com"

author:
  name: "Your Name"
  avatar: "/assets/images/avatar.png"
  bio: "Short bio for display"
  location: "City, State"
  twitter_username: "yourhandle"
  github_username: "yourusername"
```

---

## Analytics

### PostHog (Privacy-First, Recommended)

```yaml
posthog:
  enabled: true
  api_key: 'phc_your_key_here'
  api_host: 'https://us.i.posthog.com'
  custom_events:
    track_downloads: true
    track_external_links: true
    track_scroll_depth: true
```

PostHog analytics **only activate after the user accepts the cookie consent modal**. They are automatically disabled in development (`_config_dev.yml` sets `posthog.enabled: false`).

### Google Analytics (Optional)

```yaml
google_analytics: 'G-XXXXXXXXXX'
```

---

## Comments (Giscus)

```yaml
giscus:
  repo: username/repo-name
  repo_id: "R_XXXXXXXX"
  category: "General"
  category_id: "DIC_XXXXXXXX"
  mapping: "pathname"
  reactions_enabled: "1"
  emit_metadata: "0"
  theme: "preferred_color_scheme"
  lang: "en"
```

Enable per-page:

```yaml
---
comments: true
---
```

---

## Navigation

Navigation menus are defined in `_data/navigation/`. Example for main nav:

```yaml
# _data/navigation/main.yml
- title: Home
  url: /
- title: Blog
  url: /blog/
- title: Docs
  url: /docs/
  children:
    - title: Getting Started
      url: /docs/getting-started/
```

---

## Collections

```yaml
collections:
  posts:
    output: true
    permalink: /:categories/:year/:month/:day/:title/
  docs:
    output: true
    permalink: /docs/:path/
  notebooks:
    output: true
    permalink: /notebooks/:path/

defaults:
  - scope:
      path: ""
      type: posts
    values:
      layout: journals
      comments: true
  - scope:
      path: ""
      type: docs
    values:
      layout: default
```

---

## Plugins

```yaml
plugins:
  - jekyll-feed
  - jekyll-sitemap
  - jekyll-seo-tag
  - jekyll-remote-theme    # Required for remote_theme
  - jekyll-paginate
```

> **GitHub Pages safe plugins**: The list above is all whitelisted by GitHub Pages. Check [GitHub Pages docs](https://pages.github.com/versions/) for the current list.

---

## Markdown & Syntax Highlighting

```yaml
markdown: kramdown
kramdown:
  input: GFM
  syntax_highlighter: rouge
  syntax_highlighter_opts:
    guess_lang: true
    span:
      line_numbers: false
    block:
      line_numbers: true
```

---

## Build Settings

```yaml
timezone: America/New_York   # IANA timezone

# Control what is built
exclude:
  - node_modules/
  - vendor/
  - Gemfile
  - Gemfile.lock
  - scripts/
  - test/
  - docs/

include:
  - _pages
```

---

## Feature Flags

Per-feature configuration (all optional):

```yaml
# Mermaid diagrams (enable globally or per-page)
# Per-page: add `mermaid: true` to front matter

# MathJax
# Per-page: add `mathjax: true` to front matter

# Breadcrumbs
breadcrumbs: true

# Words per minute for reading time estimate
words_per_minute: 200

# Search (generated automatically from search.json)

# Copilot Agent prompt button
# Prompts are in _data/prompts.yml
```

---

## Development Overrides (`_config_dev.yml`)

Always use `_config_dev.yml` for local development to override production settings:

```yaml
# _config_dev.yml
url: "http://localhost:4000"
baseurl: ""

# Use local theme instead of remote
remote_theme: false

# Disable analytics
posthog:
  enabled: false
google_analytics: ""

# Show unpublished content
show_drafts: true
future: true
```

Serve with both configs:

```bash
bundle exec jekyll serve --config "_config.yml,_config_dev.yml"
# or with Docker:
docker-compose up  # docker-compose.yml already specifies both configs
```

---

## Preview Image Generation

AI-generated preview images (requires `OPENAI_API_KEY`):

```yaml
preview_images:
  enabled: true
  provider: openai
  model: dall-e-3
  size: "1792x1024"
  quality: "standard"
  style: "retro pixel art, 8-bit video game aesthetic"
  output_dir: "assets/images/previews"
```

Generate:

```bash
./scripts/generate-preview-images.sh --collection all
```

---

## See Also

- [[Installation]] — Install and set up the theme
- [[Features]] — Features you can configure
- [[Troubleshooting]] — Common configuration mistakes
- [Jekyll Configuration Docs](https://jekyllrb.com/docs/configuration/) — Upstream reference
