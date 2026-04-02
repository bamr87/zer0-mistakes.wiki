# Installation

Four methods to install zer0-mistakes. **Docker (Method 1 or 2) is recommended** for the most reliable cross-platform experience.

---

## Method 1: AI-Powered One-Line Install (Recommended)

The `install.sh` script auto-detects your platform, checks prerequisites, and configures Docker for you.

```bash
mkdir my-site && cd my-site
curl -fsSL https://raw.githubusercontent.com/bamr87/zer0-mistakes/main/install.sh | bash
```

**What it does:**
- Detects macOS / Linux / Windows WSL
- Checks Docker is running
- Downloads and configures `docker-compose.yml` and `_config.yml`
- Builds and launches the Jekyll development server
- ~95% first-run success rate with self-healing error recovery

After installation:

```bash
docker-compose up
# Open http://localhost:4000
```

---

## Method 2: Remote Theme (GitHub Pages)

Use zer0-mistakes directly from GitHub Pages without cloning — ideal for content-only sites.

### Step 1 — Create `_config.yml`

```yaml
remote_theme: bamr87/zer0-mistakes
title: My Site
description: Built with zer0-mistakes
url: https://yourusername.github.io
baseurl: /your-repo-name
```

### Step 2 — Create `Gemfile`

```ruby
source "https://rubygems.org"
gem "github-pages", group: :jekyll_plugins
gem "jekyll-remote-theme"
```

### Step 3 — Push and Enable GitHub Pages

```bash
git init && git add . && git commit -m "Initial commit"
git push origin main
```

Enable GitHub Pages in **Settings → Pages → Source: `main` branch**.

> **Note:** GitHub Pages rebuilds your site automatically on every push. No local Ruby installation required.

---

## Method 3: Ruby Gem

Install as a standard Jekyll theme gem for local development.

### Step 1 — Add to `Gemfile`

```ruby
source "https://rubygems.org"
gem "jekyll-theme-zer0"
```

### Step 2 — Update `_config.yml`

```yaml
theme: jekyll-theme-zer0
```

### Step 3 — Install and Serve

```bash
bundle install
bundle exec jekyll serve
```

### Latest Version

Check [RubyGems](https://rubygems.org/gems/jekyll-theme-zer0) for the latest release, or pin a specific version:

```ruby
gem "jekyll-theme-zer0", "~> 0.22"
```

---

## Method 4: Fork & Customize

Full control — clone the repository and modify source files directly.

```bash
# Fork on GitHub, then:
git clone https://github.com/YOUR-USERNAME/zer0-mistakes.git my-site
cd my-site
docker-compose up
```

**Use this when:**
- You need deep theme customization
- You want to contribute improvements back upstream
- You're building a derived theme

---

## Prerequisites

| Tool | Minimum | Notes |
|------|---------|-------|
| Docker Desktop | 20.10+ | [Download](https://www.docker.com/products/docker-desktop) |
| Git | 2.30+ | [Download](https://git-scm.com/) |
| Ruby | 3.0+ | Only needed for native (non-Docker) development |
| Bundler | 2.0+ | Installed automatically via `gem install bundler` |

---

## Post-Installation Checklist

- [ ] Site loads at `http://localhost:4000`
- [ ] Live reload works (edit a file and browser refreshes)
- [ ] `_config.yml` has your `title`, `url`, and `baseurl`
- [ ] `_config_dev.yml` overrides are applied in development

---

## Upgrading

### Gem upgrade

```bash
bundle update jekyll-theme-zer0
```

### Remote theme upgrade

The `remote_theme` always pulls the latest `main` branch. To pin a version:

```yaml
remote_theme: bamr87/zer0-mistakes@v0.22.1
```

---

## See Also

- [[Quick-Start]] — First steps after installation
- [[Configuration]] — Configure your site
- [[Troubleshooting]] — Fix common installation issues
