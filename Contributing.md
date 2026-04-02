# Contributing

Thank you for your interest in contributing to zer0-mistakes! This guide covers everything you need to submit code, docs, and fixes.

---

## Ways to Contribute

| Type | Description |
|------|-------------|
| 🐛 Bug Reports | Open a GitHub issue with reproduction steps |
| 💡 Feature Requests | Open a discussion or issue with use case details |
| 📝 Documentation | Fix typos, improve clarity, add examples |
| 🔧 Code Contributions | Bug fixes, features, performance improvements |
| 🧪 Testing | Add test coverage, report test failures |

---

## Before You Start

1. **Read this guide** — all the way through
2. **Check existing issues/PRs** — avoid duplicate work
3. **Set up your dev environment** — see [[Development-Setup]]
4. **Run the test suite** — make sure baseline passes

```bash
./test/test_runner.sh
```

---

## Development Workflow

### 1. Fork & Clone

```bash
# Fork on GitHub, then clone your fork
git clone https://github.com/YOUR-USERNAME/zer0-mistakes.git
cd zer0-mistakes

# Add upstream remote
git remote add upstream https://github.com/bamr87/zer0-mistakes.git
```

### 2. Create a Branch

Use a descriptive name following these conventions:

| Branch Type | Prefix | Example |
|------------|--------|---------|
| New feature | `feature/` | `feature/responsive-sidebar` |
| Bug fix | `bugfix/` | `bugfix/search-modal-zindex` |
| Documentation | `docs/` | `docs/update-install-guide` |
| Refactor | `refactor/` | `refactor/sass-variables` |
| Chore/deps | `chore/` | `chore/update-bootstrap` |

```bash
git switch -c feature/your-feature-name
```

### 3. Make Changes

- Follow [[Development-Setup]] to run the dev server
- Match the existing **code style** (see [Code Style Guide](https://github.com/bamr87/zer0-mistakes/blob/main/docs/development/code-style.md))
- Keep changes **focused** — one issue or feature per PR

### 4. Write Tests

Run the test suite and add tests for new functionality:

```bash
./test/test_runner.sh --verbose
```

Test suites live in `test/`. Add assertions to the appropriate suite file.

### 5. Commit with Conventional Commits

All commits must follow [Conventional Commits](https://www.conventionalcommits.org/) format — this is required for proper changelog generation:

```
<type>(<scope>): <subject>

[optional body]
```

| Type | Use for |
|------|---------|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation only |
| `refactor` | Code refactor (no behavior change) |
| `style` | Formatting, whitespace |
| `test` | Adding or updating tests |
| `chore` | Dependencies, build process, CI |
| `perf` | Performance improvement |

**Examples:**

```bash
git commit -m "feat(nav): add keyboard navigation shortcuts"
git commit -m "fix(search): resolve modal overflow on mobile"
git commit -m "docs: improve installation guide for Windows"
git commit -m "chore(deps): upgrade Bootstrap to 5.3.3"
```

### 6. Keep Your Branch Up to Date

```bash
git fetch upstream
git rebase upstream/main
```

### 7. Push and Open a Pull Request

```bash
git push origin feature/your-feature-name
```

Open a PR on GitHub targeting the `main` branch. Fill in the template with:
- What changed and why
- Screenshots (for UI changes)
- Testing steps
- Related issues (`Closes #123`)

---

## Code Style Guidelines

### HTML / Liquid

- Indent with **2 spaces** (not tabs)
- Use semantic HTML elements
- Add `aria-*` attributes for accessibility
- Use whitespace control `{%- -%}` to avoid unwanted whitespace

```html
<!-- Good -->
<nav class="sidebar" aria-label="Site navigation">
  {% for item in site.data.navigation.sidebar %}
    <a href="{{ item.url | relative_url }}">{{ item.title }}</a>
  {% endfor %}
</nav>
```

### SCSS

- Follow BEM-ish naming for custom classes
- Use Bootstrap CSS variables (`--bs-*`) rather than hardcoded colors
- Add overrides to `_sass/custom.scss`, not Bootstrap source files

### Bash Scripts

- Use `set -euo pipefail` at the top of every script
- Use `log_info`, `log_error` functions from `scripts/lib/common.sh`
- Quote all variables: `"$var"` not `$var`
- Test on macOS (Bash 3.2 default) and Linux

---

## Documentation Standards

- **All new features** must include documentation in `pages/_docs/` (user docs) and/or `docs/` (developer docs)
- **README-First, README-Last**: review and update relevant READMEs before and after changes
- Use Markdown with clear H2/H3 headings
- Include code blocks with language specifiers (` ```yaml `, ` ```bash `, etc.)
- Test all code examples before submitting

---

## Pull Request Checklist

Before requesting a review, verify:

- [ ] Tests pass: `./test/test_runner.sh`
- [ ] Jekyll build succeeds: `docker-compose exec jekyll jekyll build`
- [ ] Commit messages follow Conventional Commits format
- [ ] Documentation updated for any new/changed behavior
- [ ] No hardcoded secrets or credentials
- [ ] CHANGELOG.md not manually edited (auto-generated during release)

---

## Code Review Process

1. A maintainer will review your PR within a few days
2. Automated CI must pass (Jekyll build, tests, link check)
3. Address review feedback with new commits (don't force-push)
4. Once approved, a maintainer will merge

---

## Reporting Bugs

Open a [GitHub Issue](https://github.com/bamr87/zer0-mistakes/issues/new) with:

1. **Environment**: OS, Docker version, Ruby version
2. **Reproduction steps**: minimal, clear steps
3. **Expected behavior**: what should happen
4. **Actual behavior**: what does happen
5. **Logs/screenshots**: docker logs, browser console, build output

---

## Feature Requests

Open a [GitHub Discussion](https://github.com/bamr87/zer0-mistakes/discussions/new) with:

1. The problem you're trying to solve
2. Your proposed solution
3. Alternatives you considered
4. Any implementation ideas

---

## Getting Help

- **[GitHub Discussions](https://github.com/bamr87/zer0-mistakes/discussions)** — Questions and ideas
- **[GitHub Issues](https://github.com/bamr87/zer0-mistakes/issues)** — Bugs and feature requests
- **[Copilot-instructions.md](https://github.com/bamr87/zer0-mistakes/blob/main/.github/copilot-instructions.md)** — AI assistant context

---

## License

By contributing, you agree that your contributions will be licensed under the [MIT License](https://github.com/bamr87/zer0-mistakes/blob/main/LICENSE).

---

## See Also

- [[Development-Setup]] — Set up your local environment
- [[Release-Process]] — How releases are published
- [CONTRIBUTING.md](https://github.com/bamr87/zer0-mistakes/blob/main/CONTRIBUTING.md) — Full contributing guide in the repo
- [CODE_OF_CONDUCT.md](https://github.com/bamr87/zer0-mistakes/blob/main/CODE_OF_CONDUCT.md) — Community standards
