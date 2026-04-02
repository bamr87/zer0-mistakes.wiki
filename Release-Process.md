# Release Process

How zer0-mistakes manages versioning, changelog generation, and gem publishing.

---

## Semantic Versioning

zer0-mistakes uses [Semantic Versioning](https://semver.org/) — `MAJOR.MINOR.PATCH`:

| Bump | When | Example |
|------|------|---------|
| `PATCH` | Bug fixes, docs, chores | `0.22.0` → `0.22.1` |
| `MINOR` | New features (backwards-compatible) | `0.22.0` → `0.23.0` |
| `MAJOR` | Breaking changes | `0.22.0` → `1.0.0` |

The single source of version truth is `lib/jekyll-theme-zer0/version.rb`.

---

## Prerequisites

| Tool | Notes |
|------|-------|
| Bash 3.2+ | macOS default is fine |
| Docker 20.10+ | For running tests |
| Git 2.30+ | |
| RubyGems account | For publishing — [rubygems.org](https://rubygems.org) |
| `RUBY_API_KEY` env var | RubyGems API key in `.env` |

---

## Quick Release Commands

```bash
# Preview — shows what would change, no modifications made
bash scripts/release patch --dry-run

# Build & test only — no publish, no GitHub release
bash scripts/release patch --skip-publish --no-github-release

# Full patch release
bash scripts/release patch

# Full minor release
bash scripts/release minor

# Full major release
bash scripts/release major
```

### VS Code Tasks

Press `Cmd+Shift+P` → **Tasks: Run Task**:

| Task | Description |
|------|-------------|
| 🚀 Release: Patch | Full patch release |
| 🚀 Release: Minor | Full minor release |
| 🚀 Release: Major | Full major release |
| 🔍 Release: Dry Run Preview | Preview without changes |
| ⚡ Release: Quick Build & Test | Build + test, skip publish |

---

## Release Workflow (10 Steps)

When you run `bash scripts/release patch`, the script:

1. **Validate Environment** — Clean git status, required tools, credentials
2. **Calculate New Version** — Bump from current `version.rb`
3. **Generate Changelog** — Parse conventional commits since last tag
4. **Update Version Files** — `lib/.../version.rb`, `package.json`
5. **Run Test Suite** — `./test/test_runner.sh`
6. **Build Gem** — `gem build jekyll-theme-zer0.gemspec`
7. **Commit and Tag** — `chore: bump version to X.Y.Z` + git tag `vX.Y.Z`
8. **Publish to RubyGems** — `gem push jekyll-theme-zer0-X.Y.Z.gem`
9. **Create GitHub Release** — With auto-generated release notes
10. **Push Changes** — Tags and commits to `origin main`

---

## Conventional Commits

Changelog entries are generated automatically from commit messages. Follow this format:

```
<type>(<scope>): <subject>
```

### Supported Types

| Type | Changelog Section |
|------|-------------------|
| `feat:` | **Added** |
| `fix:` | **Fixed** |
| `refactor:` | **Changed** |
| `docs:` | **Changed** |
| `perf:` | **Changed** |
| `test:` | **Other** |
| `chore:` | **Other** |
| `BREAKING CHANGE:` | **Breaking Changes** |

### Examples

```bash
git commit -m "feat(nav): add responsive offcanvas sidebar"
git commit -m "fix(search): resolve modal z-index conflict"
git commit -m "docs: update installation instructions"
git commit -m "chore(deps): upgrade Bootstrap to 5.3.3"
```

Merge commits, version-bump commits, and automated release commits are **automatically excluded** from the changelog.

---

## Command Options Reference

```bash
bash scripts/release <patch|minor|major> [options]

Options:
  --dry-run             Preview all steps; make no changes
  --skip-tests          Skip test execution (faster, riskier)
  --skip-publish        Skip RubyGems gem push
  --no-github-release   Skip creating a GitHub release
  --non-interactive     Run without confirmation prompts (CI mode)
  --help                Show usage
```

---

## Build Only (No Release)

To build the gem without going through the full release workflow:

```bash
./scripts/build           # Build gem to pkg/
./scripts/build --dry-run # Preview build steps
```

---

## Script Architecture

The release system is modular — 6 focused Bash libraries:

```
scripts/lib/
├── common.sh      # Logging, error handling, utilities
├── validation.sh  # Environment checks
├── version.sh     # Version calculation and file updates
├── git.sh         # Git operations (tag, commit, push)
├── changelog.sh   # Changelog generation from commits
└── gem.sh         # Gem build and publish
```

---

## Checking the Published Gem

```bash
# Verify on RubyGems
curl -s "https://rubygems.org/api/v1/gems/jekyll-theme-zer0.json" \
  | python3 -c "import json,sys; d=json.load(sys.stdin); print(f'Version: {d[\"version\"]}')"
```

Or visit [rubygems.org/gems/jekyll-theme-zer0](https://rubygems.org/gems/jekyll-theme-zer0).

---

## Troubleshooting Releases

| Issue | Solution |
|-------|----------|
| "Working directory not clean" | `git stash` or commit your changes |
| "Bash 4.0 required" | `brew install bash` on macOS |
| "RubyGems authentication failed" | Set `RUBY_API_KEY` in `.env` |
| "Changelog generation fails" | Check commits follow conventional format |
| "Docker container error" | Run `docker-compose down && docker-compose up --build` |

For detailed troubleshooting, see [docs/TROUBLESHOOTING.md](https://github.com/bamr87/zer0-mistakes/blob/main/docs/TROUBLESHOOTING.md).

---

## See Also

- [[Contributing]] — How to submit changes
- [[Development-Setup]] — Set up the dev environment
- [CHANGELOG.md](https://github.com/bamr87/zer0-mistakes/blob/main/CHANGELOG.md) — Full version history
- [RubyGems: jekyll-theme-zer0](https://rubygems.org/gems/jekyll-theme-zer0)
