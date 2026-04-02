# Project Structure

Overview of the zer0-mistakes directory layout and key files.

---

## Root Directory

```
zer0-mistakes/
├── _config.yml           # Production Jekyll configuration
├── _config_dev.yml       # Development overrides (local URLs, no analytics)
├── Gemfile               # Ruby dependencies
├── Gemfile.lock          # Locked dependency versions
├── docker-compose.yml    # Docker development environment
├── Makefile              # Build shortcuts
├── README.md             # Project overview
├── CONTRIBUTING.md       # Contribution guidelines
├── CHANGELOG.md          # Version history
├── LICENSE               # MIT license
├── install.sh            # AI-powered one-line installer
├── jekyll-theme-zer0.gemspec  # Gem specification
└── index.html            # Site homepage
```

---

## Core Theme Directories

### `_layouts/`

Page templates that define page structure:

| File | Purpose |
|------|---------|
| `root.html` | Base HTML (doctype, `<html>`, `<head>`, `<body>`) |
| `default.html` | Main wrapper with header, sidebars, footer |
| `home.html` | Homepage layout |
| `journals.html` | Blog post layout |
| `landing.html` | Full-width landing pages |
| `collection.html` | Collection index pages |
| `category.html` | Category archive |
| `tag.html` | Tag archive |
| `stats.html` | Statistics dashboard |

**Layout hierarchy:** `root.html` → `default.html` → specialized layouts

### `_includes/`

Reusable HTML components:

```
_includes/
├── core/               # Essential page structure
│   ├── head.html       # <head>: meta, CSS links, scripts
│   ├── header.html     # Site header + main navbar
│   ├── footer.html     # Site footer
│   └── scripts.html    # JS includes
├── content/            # Content enhancement
│   ├── giscus.html     # Comments (GitHub Discussions)
│   ├── toc.html        # Table of contents
│   ├── seo.html        # SEO meta tags
│   └── intro.html      # Page intro with Copilot Agent button
├── analytics/          # Tracking
│   ├── posthog.html    # PostHog (privacy-first)
│   └── google.html     # Google Analytics (optional)
├── navigation/         # Nav components
│   ├── sidebar.html    # Sidebar navigation
│   ├── breadcrumbs.html
│   └── pagination.html
└── components/         # Feature components
    ├── mermaid.html    # Mermaid diagram support
    ├── mathjax.html    # Math rendering
    └── cookie-consent.html  # GDPR/CCPA consent modal
```

### `_sass/`

SCSS stylesheets:

```
_sass/
├── core/
│   ├── _variables.scss     # Bootstrap variable overrides
│   ├── _base.scss          # Base styles
│   └── _docs-layout.scss   # Docs page layout
├── theme/
│   ├── _color-modes.scss   # Dark/light mode
│   └── _css-variables.scss # CSS custom properties
├── custom.scss             # User customizations entry point
└── notebooks.scss          # Jupyter notebook styles
```

### `assets/`

Static files served directly:

```
assets/
├── css/
│   └── main.scss           # Main entry (imports _sass/)
├── js/
│   └── main.js             # Theme JavaScript
├── images/                 # Site images
└── vendor/                 # Committed third-party assets
    ├── bootstrap/          # Bootstrap 5.3.3 CSS + JS
    ├── bootstrap-icons/    # Bootstrap Icons font
    ├── mermaid/            # Mermaid.js
    ├── mathjax/            # MathJax
    └── ...
```

> **Note:** Vendor assets are committed (not CDN-loaded) for GitHub Pages compatibility. Refresh with `npm run vendor:install`.

---

## Content Directories

### `pages/`

Content organized as Jekyll collections:

```
pages/
├── _posts/         # Blog posts (YYYY-MM-DD-title.md)
├── _docs/          # User-facing documentation
├── _quickstart/    # Quick start guides
├── _about/         # About pages and features
├── _notebooks/     # Jupyter notebook conversions
├── blog.md         # Blog listing page
├── categories.md   # Category archive
└── tags.md         # Tag archive
```

### `_data/`

YAML data files consumed by Liquid templates:

| File | Purpose |
|------|---------|
| `navigation/` | Menu definitions |
| `authors.yml` | Author profiles |
| `features.yml` | Theme feature registry |
| `glossary.yml` | Site glossary |
| `prompts.yml` | Copilot Agent prompt templates |
| `content_statistics.yml` | Auto-generated content stats |

---

## Developer Directories

### `docs/`

**Developer documentation** (not published to the site):

```
docs/
├── architecture/       # Codebase design decisions
├── systems/            # CI/CD, release automation
├── implementation/     # Feature implementation details
├── development/        # Local setup, testing, code style
├── releases/           # Per-release notes
├── configuration/      # Config guides
└── archive/            # Historical docs
```

> For **user-facing** documentation, see `pages/_docs/` instead.

### `scripts/`

Build and release automation:

```
scripts/
├── release             # Complete release workflow (semantic versioning)
├── build               # Gem building only
├── vendor-install.sh   # Refresh assets/vendor/
├── lib/                # Shared Bash libraries
│   ├── common.sh       # Logging, error handling
│   ├── version.sh      # Version management
│   ├── changelog.sh    # Changelog generation
│   ├── git.sh          # Git operations
│   ├── validation.sh   # Environment validation
│   └── gem.sh          # Gem build/publish
└── bin/
    └── build           # Low-level build entry
```

### `test/`

Test suite:

```
test/
├── test_runner.sh      # Main test orchestrator
├── test_core.sh        # Core functionality
├── test_deployment.sh  # GitHub Pages compatibility
├── test_quality.sh     # Code quality, links, HTML
└── test_styling.sh     # CSS/layout (Playwright)
```

### `lib/`

Ruby gem source:

```
lib/
└── jekyll-theme-zer0/
    └── version.rb      # Single source of truth for gem version
```

---

## Configuration Files

| File | Purpose |
|------|---------|
| `_config.yml` | Production: remote_theme, URL, plugins, collections |
| `_config_dev.yml` | Development: local URL, analytics off, drafts on |
| `docker-compose.yml` | Dev container (port 4000, live reload) |
| `docker-compose.prod.yml` | Production container |
| `docker-compose.publish.yml` | Gem publishing workflow |
| `Makefile` | Shortcut commands |
| `package.json` | npm scripts for vendor assets and styling tests |
| `frontmatter.json` | Front Matter CMS schema |
| `vendor-manifest.json` | Vendor asset source URLs and versions |

---

## See Also

- [[Development-Setup]] — Set up the dev environment
- [[Configuration]] — Configure `_config.yml`
- [[Features]] — What the theme supports
- [docs/architecture/](https://github.com/bamr87/zer0-mistakes/tree/main/docs/architecture) — Deep-dive architecture docs
