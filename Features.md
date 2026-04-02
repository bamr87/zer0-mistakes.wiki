# Features

zer0-mistakes ships with 43+ documented features organized into categories.

---

## 🤖 AI-Powered Installation

The ~1,100-line `install.sh` provides intelligent, self-healing installation:

- **Platform Detection** — macOS, Linux, Windows/WSL
- **Prerequisite Checking** — Validates Docker, Git, permissions
- **Auto-Configuration** — Generates `_config.yml` and `docker-compose.yml`
- **Error Recovery** — Automatic fallbacks for ~95% first-run success rate
- **Guided Output** — Clear progress indicators and actionable error messages

```bash
curl -fsSL https://raw.githubusercontent.com/bamr87/zer0-mistakes/main/install.sh | bash
```

---

## 🐳 Docker-First Development

Fully containerized development environment:

- **Zero Local Dependencies** — Only Docker Desktop required
- **Cross-Platform Consistency** — Same behavior on macOS, Linux, Windows
- **Apple Silicon Support** — `platform: linux/amd64` for M1/M2/M3
- **Live Reload** — Automatic browser refresh on file changes
- **Multiple Compose Profiles** — `docker-compose.yml` (dev), `.prod.yml`, `.publish.yml`

---

## 🎨 Bootstrap 5.3 Integration

Full Bootstrap 5.3.3 integration with committed vendor assets:

- **Responsive Grid** — 12-column fluid grid system
- **Components** — Navbars, cards, modals, dropdowns, accordion, offcanvas
- **Bootstrap Icons** — 1,900+ SVG icons
- **Dark/Light Mode** — `data-bs-theme` attribute with CSS transitions
- **Committed Vendor Files** — No CDN dependency; works offline and on GitHub Pages
- **Custom SCSS** — Override in `_sass/custom.scss` or `assets/css/user-overrides.css`

---

## 🌗 Dark / Light Mode Toggle

- **Three Modes**: Light, Dark, Auto (follows OS preference)
- **Persistence**: Saved to `localStorage`
- **Smooth Transitions**: CSS-animated theme switches
- **Accessible**: Keyboard-navigable toggle button

---

## 🧭 Navigation System (v0.17.0)

Responsive multi-level navigation:

- **Responsive Sidebar** — Collapses to offcanvas on mobile
- **Breadcrumbs** — Auto-generated from collection hierarchy
- **Pagination** — Previous/Next within collections
- **Keyboard Shortcuts**:

| Key | Action |
|-----|--------|
| `[` | Previous section |
| `]` | Next section |
| `Tab` | Skip to content |
| Swipe | Toggle sidebar (mobile) |

---

## 🔍 Site Search (v0.18.0)

Client-side full-text search — no server required:

- **Keyboard Activation**: `/` or `Cmd/Ctrl+K` opens the search modal
- **Real-Time Results**: Instant filtering across all content
- **JSON Index**: Auto-generated `search.json` for fast queries
- **Bootstrap Modal**: Fully responsive search interface

---

## 📊 Mermaid Diagram Support

Render flowcharts, sequence diagrams, ERDs, and more with Mermaid 10+:

```yaml
# Enable per-page
mermaid: true
```

Supported diagram types: `flowchart`, `sequenceDiagram`, `classDiagram`, `stateDiagram`, `erDiagram`, `gantt`, `pie`, `journey`.

Mermaid is loaded from committed `assets/vendor/mermaid/` (no CDN).

---

## 📓 Jupyter Notebook Support

Render Jupyter notebooks as Jekyll pages:

- **Collection Integration** — Notebooks live in `pages/_notebooks/`
- **nbconvert Compatible** — Convert `.ipynb` to Markdown with preserved outputs
- **Code Highlighting** — Syntax highlighting via Rouge
- **Custom Styles** — `_sass/notebooks.scss` for cell formatting

---

## 🔒 Privacy-First Analytics (PostHog)

GDPR/CCPA compliant analytics:

- **Consent-Driven** — Analytics only activate after user opt-in
- **Environment-Aware** — Disabled in development; enabled in production only
- **Cookie Consent Modal** — Bootstrap modal with granular permission control
- **Custom Events** — Downloads, external links, scroll depth, page views
- **365-Day Consent** — Stored in `localStorage`; no persistent cookies without consent

```yaml
# _config.yml
posthog:
  enabled: true
  api_key: 'phc_your_key_here'
```

---

## 🧮 MathJax Support

Render LaTeX math equations:

```yaml
# Enable per-page
mathjax: true
```

```markdown
Inline: $E = mc^2$

Block:
$$\nabla \cdot \mathbf{E} = \frac{\rho}{\varepsilon_0}$$
```

---

## 💬 Comments (Giscus)

GitHub Discussions-powered comments:

- **No Third-Party Tracking** — Powered entirely by GitHub
- **Reactions** — GitHub emoji reactions on comments
- **Configurable** — Per-page enable/disable via `comments: true/false`

```yaml
# _config.yml
giscus:
  repo: username/repo
  repo_id: XXXXXXX
  category_id: XXXXXXX
```

---

## 📋 Legal & Compliance Pages (v0.15.0)

Built-in legal framework:

- **Privacy Policy** — Data collection transparency, GDPR-ready
- **Terms of Service** — Customizable legal framework
- **Cookie Consent** — Granular GDPR/CCPA cookie management with Bootstrap modal

---

## 🗂 Collections System

Organize content into custom collections beyond posts:

- `pages/_posts/` — Blog posts with date-based organization
- `pages/_docs/` — User documentation with sidebar navigation
- `pages/_quickstart/` — Step-by-step guides
- `pages/_notebooks/` — Jupyter notebook content
- Add custom collections in `_config.yml`

---

## 📈 Statistics Dashboard

Built-in content statistics page:

- Counts posts, docs, quests, and other collection items
- Auto-updated by `_data/generate_statistics.rb`
- Displayed via the `stats` layout

---

## 🤖 Copilot Agent Prompt Button (v0.22.0)

Every page includes a dropdown to open pre-configured GitHub Copilot agent issues:

- **9 Built-in Prompt Templates**: article-review, code-implementation, code-refactoring, debugging, documentation, requirements-analysis, system-design, test-generation, prompt-engineering
- **Data-Driven**: Prompts defined in `_data/prompts.yml`
- **Auto-Populated Issues**: Pre-fills issue title, body, page context, and `ai-agent` label
- **Configurable**: Add custom prompts to the data file

---

## 🚀 GitHub Pages Compatibility

- Works with `remote_theme:` — no gem installation required
- All dependencies either committed to `assets/vendor/` or GitHub Pages-whitelisted
- Automatic deployment on push to `main`

---

## 📦 Ruby Gem Distribution

Distributed as `jekyll-theme-zer0` on [RubyGems](https://rubygems.org/gems/jekyll-theme-zer0):

- Semantic versioning (`MAJOR.MINOR.PATCH`)
- Automated changelog generation from conventional commits
- Published via `scripts/release` with dry-run preview

---

## See Also

- [[Configuration]] — Enable and configure features
- [[Installation]] — Install the theme
- [[Quick-Start]] — Create your first page
- [pages/_docs/features/](https://github.com/bamr87/zer0-mistakes/tree/main/pages/_docs/features) — Per-feature user documentation
