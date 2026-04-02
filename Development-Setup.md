# Development Setup

Everything you need to set up a local development environment for zer0-mistakes.

---

## Prerequisites

| Tool | Minimum | Notes |
|------|---------|-------|
| Docker Desktop | 20.10+ | [Download](https://www.docker.com/products/docker-desktop) — recommended |
| Git | 2.30+ | [Download](https://git-scm.com/) |
| Ruby | 3.0+ | Only for native dev (without Docker) |
| Bundler | 2.0+ | `gem install bundler` |
| Node.js | 16+ | Only needed to refresh vendor assets (`npm run vendor:install`) |

---

## Method 1: Docker (Recommended)

Docker provides a fully isolated, consistent environment — no Ruby installation needed.

### Initial Setup

```bash
# Clone the repository
git clone https://github.com/bamr87/zer0-mistakes.git
cd zer0-mistakes

# Launch development server
docker-compose up
# 🌐 http://localhost:4000
```

### Common Docker Commands

```bash
# Start in background
docker-compose up -d

# View live logs
docker-compose logs -f jekyll

# Rebuild after Gemfile changes
docker-compose up --build

# Open a shell in the container
docker-compose exec jekyll bash

# Run Jekyll commands inside container
docker-compose exec jekyll jekyll build --verbose
docker-compose exec jekyll jekyll clean

# Stop containers
docker-compose down
```

### Platform Notes

- **Apple Silicon (M1/M2/M3):** The `docker-compose.yml` sets `platform: linux/amd64` — this is intentional for compatibility
- **Windows:** Use WSL2 with Docker Desktop; run all commands from the WSL terminal

---

## Method 2: Native Ruby

Faster rebuild times, but requires Ruby installed locally.

### macOS

```bash
brew install ruby
# Add Ruby to PATH (follow Homebrew output instructions)
gem install bundler
```

### Ubuntu / Debian

```bash
sudo apt-get install ruby-full build-essential zlib1g-dev
echo '# Install Ruby Gems to ~/gems' >> ~/.bashrc
echo 'export GEM_HOME="$HOME/gems"' >> ~/.bashrc
echo 'export PATH="$HOME/gems/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
gem install bundler
```

### Run the Server

```bash
bundle install
bundle exec jekyll serve --config "_config.yml,_config_dev.yml"
# 🌐 http://localhost:4000
```

---

## Development Configuration

The `_config_dev.yml` file overrides production settings for local work:

```yaml
# _config_dev.yml
url: "http://localhost:4000"
baseurl: ""

# Use local theme files instead of remote_theme
remote_theme: false

# Disable analytics in development
posthog:
  enabled: false

# Show drafts and future posts
show_drafts: true
future: true
```

Always serve with **both configs** so dev overrides apply:

```bash
bundle exec jekyll serve --config "_config.yml,_config_dev.yml"
```

---

## VS Code Integration

### Recommended Extensions

- **Liquid** — Syntax highlighting for Liquid templates
- **SCSS IntelliSense** — Autocomplete for Sass
- **Docker** — Manage containers from VS Code
- **EditorConfig** — Consistent formatting (`.editorconfig` is included)
- **YAML** — Schema validation for `_config.yml`

### VS Code Tasks

Press `Cmd+Shift+P` → **"Tasks: Run Task"**:

| Task | Description |
|------|-------------|
| Docker: Compose Up (Detached) | Start containers in the background |
| Docker: Logs (Follow) | Stream Jekyll container logs |
| Docker: Compose Down | Stop and remove containers |
| Docker: Rebuild (Force) | Force-recreate all containers |
| Jekyll: Build Site | Run `jekyll build` inside Docker |

---

## Testing

Run the test suite before submitting a pull request:

```bash
# All tests
./test/test_runner.sh

# Specific suites
./test/test_runner.sh --suites core
./test/test_runner.sh --suites deployment
./test/test_runner.sh --suites quality

# Verbose output
./test/test_runner.sh --verbose

# Skip Docker-dependent tests
./test/test_runner.sh --skip-docker
```

### Test Categories

| Suite | What it checks |
|-------|---------------|
| `core` | Config validation, required files, Jekyll build |
| `deployment` | GitHub Pages compatibility, remote theme |
| `quality` | Broken links, HTML validation, accessibility |
| `styling` | CSS architecture, Bootstrap variables, layout chrome (Playwright) |

---

## Vendor Assets

Third-party CSS/JS (Bootstrap, Mermaid, MathJax, etc.) are committed under `assets/vendor/` for GitHub Pages compatibility.

To refresh vendor files:

```bash
npm install
npm run vendor:install
```

---

## File Watching & Rebuilds

Jekyll watches for file changes automatically. Exceptions:

- `_config.yml` changes **require a server restart**
- Full clean rebuild:

```bash
docker-compose exec jekyll jekyll clean
docker-compose down && docker-compose up
```

---

## Port Conflicts

Default port is `4000`. To change it:

```yaml
# docker-compose.yml
ports:
  - "4001:4000"
```

Or with native Jekyll:

```bash
bundle exec jekyll serve --port 4001
```

---

## Code Style

| File type | Convention | Example |
|-----------|------------|---------|
| Layouts | `lowercase.html` | `journals.html` |
| Includes | `kebab-case.html` | `table-of-contents.html` |
| Sass partials | `_kebab-case.scss` | `_variables.scss` |
| Data files | `kebab-case.yml` | `main-nav.yml` |
| Scripts | `kebab-case` (no extension) | `release`, `build` |
| Docs | `kebab-case.md` | `quick-start.md` |

Key principles: **consistency**, **readability**, **simplicity**. Match existing code style; avoid over-engineering.

---

## See Also

- [[Installation]] — Install the theme
- [[Project-Structure]] — Understand the codebase
- [[Contributing]] — Submit a pull request
- [[Troubleshooting]] — Fix common dev issues
