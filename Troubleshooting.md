# Troubleshooting

Common issues and solutions for installation, development, and releases.

---

## Quick Reference

| Issue | Section |
|-------|---------|
| Docker container won't start | [Docker Issues](#docker-issues) |
| Jekyll build fails | [Jekyll Build Issues](#jekyll-build-issues) |
| Port 4000 already in use | [Port Conflicts](#port-conflicts) |
| `_config.yml` changes not picked up | [Config Changes](#config-changes-not-applied) |
| Release fails — Bash version error | [Release: Bash Version](#bash-version-error) |
| Release fails — working directory not clean | [Release: Git Issues](#git-working-directory-not-clean) |
| RubyGems authentication failed | [Release: RubyGems Auth](#rubygems-authentication-failed) |
| Broken links in build | [Content Issues](#broken-links) |

---

## Docker Issues

### Docker daemon not running

**Symptom:** `Cannot connect to the Docker daemon`

**Fix:** Start Docker Desktop, then retry.

### Container fails to build

```bash
# Force clean rebuild
docker-compose down
docker-compose up --build
```

### Apple Silicon (M1/M2/M3) issues

If you see platform-related errors, the `docker-compose.yml` already sets `platform: linux/amd64`. If you're still seeing issues:

```bash
# Check platform setting
grep platform docker-compose.yml

# Force amd64 explicitly
DOCKER_DEFAULT_PLATFORM=linux/amd64 docker-compose up
```

### Container exits immediately

Check logs for the error:

```bash
docker-compose logs jekyll
```

Common causes: corrupted `Gemfile.lock`, missing dependencies. Fix:

```bash
docker-compose down
docker-compose up --build
```

---

## Jekyll Build Issues

### Missing layout

**Symptom:** `Build Warning: Layout 'journals' requested in post.md does not exist.`

**Fix:** Confirm you're using the correct theme. Check `_config.yml`:

```yaml
remote_theme: "bamr87/zer0-mistakes"
# NOT: theme: bamr87/zer0-mistakes
```

For local development, also set in `_config_dev.yml`:

```yaml
remote_theme: false
# Make sure jekyll-theme-zer0 gem is in your Gemfile
```

### Liquid syntax error

**Symptom:** `Liquid Exception: ...`

Check the file and line number cited in the error. Common causes:
- Unclosed `{% %}` or `{{ }}` tags
- Unquoted special characters in front matter
- Invalid YAML front matter (check indentation)

### Build very slow

Try incremental builds:

```bash
bundle exec jekyll serve --incremental
```

Or clean old cache:

```bash
docker-compose exec jekyll jekyll clean
```

---

## Port Conflicts

**Symptom:** `Address already in use - bind(2) for 0.0.0.0:4000`

**Fix — change the port:**

```yaml
# docker-compose.yml
ports:
  - "4001:4000"
```

Or kill the process on 4000:

```bash
# Find what's using port 4000
lsof -i :4000

# Kill it (replace PID)
kill -9 <PID>
```

---

## Config Changes Not Applied

`_config.yml` is only read at **server startup** — changes require a restart:

```bash
# Stop server (Ctrl+C or)
docker-compose down

# Restart
docker-compose up
```

For `_config_dev.yml`, the same applies.

---

## Vendor Assets Not Loading

If CSS/JS isn't loading (blank page, no styles):

```bash
# Refresh vendor assets
npm install
npm run vendor:install
```

Check that `assets/vendor/` is committed and not in `.gitignore`:

```bash
git ls-files assets/vendor/ | head -5
```

---

## Release: Bash Version Error

**Symptom:**

```
[ERROR] This script requires Bash 4.0 or higher (current: 3.2.57)
[INFO] On macOS, install via: brew install bash
```

macOS ships with Bash 3.2 due to GPL licensing. The release scripts need Bash 4.0+.

**Fix (macOS):**

```bash
# Install Bash 5 via Homebrew
brew install bash

# Run release with Bash 5
/opt/homebrew/bin/bash scripts/release patch --dry-run

# Optional: add to PATH permanently in ~/.zshrc
export PATH="/opt/homebrew/bin:$PATH"
```

---

## Git: Working Directory Not Clean

**Symptom:**

```
[ERROR] Working directory is not clean. Please commit or stash changes first.
```

**Fix:**

```bash
# Option 1: commit your changes
git add . && git commit -m "chore: prepare for release"

# Option 2: stash temporarily
git stash
bash scripts/release patch
git stash pop
```

---

## RubyGems Authentication Failed

**Symptom:** `ERROR:  While executing gem ... (Gem::CommandLineError)`

**Fix:** Set your RubyGems API key:

```bash
# Get your API key from https://rubygems.org/profile/edit
# Add to .env file (never commit this file)
echo "RUBY_API_KEY=your_api_key_here" >> .env
```

Or configure credentials directly:

```bash
gem signin
# Enter your RubyGems credentials
```

---

## Broken Links

**Symptom:** Link check CI fails, or `jekyll-link-checker` reports errors.

**Fix:** Run the link checker locally and fix reported URLs:

```bash
# After a build
bundle exec jekyll build
bundle exec htmlproofer _site \
  --disable-external \
  --ignore-missing-alt true
```

---

## Giscus Comments Not Showing

1. Ensure the GitHub repository is **public**
2. Install the [Giscus app](https://github.com/apps/giscus) on the repo
3. Enable **Discussions** in the repo settings
4. Verify `giscus.repo_id` and `giscus.category_id` in `_config.yml` (get from [giscus.app](https://giscus.app))

---

## Mermaid Diagrams Not Rendering

1. Add `mermaid: true` to the page's front matter
2. Confirm `assets/vendor/mermaid/mermaid.min.js` exists
3. If missing, run `npm run vendor:install`

---

## PostHog Analytics Not Working

1. Check `posthog.enabled: true` in `_config.yml`
2. Confirm `JEKYLL_ENV=production` is set when building
3. Ensure the user has accepted the cookie consent modal
4. Analytics are intentionally disabled in development (`_config_dev.yml`)

---

## Still Stuck?

- **[GitHub Issues](https://github.com/bamr87/zer0-mistakes/issues)** — Search existing issues or open a new one
- **[GitHub Discussions](https://github.com/bamr87/zer0-mistakes/discussions)** — Ask questions, share ideas
- **[docs/TROUBLESHOOTING.md](https://github.com/bamr87/zer0-mistakes/blob/main/docs/TROUBLESHOOTING.md)** — Extended release troubleshooting

---

## See Also

- [[Installation]] — Installation methods
- [[Development-Setup]] — Dev environment setup
- [[Release-Process]] — Release workflow details
