# zer0-mistakes Wiki

[![Gem Version](https://badge.fury.io/rb/jekyll-theme-zer0.svg)](https://badge.fury.io/rb/jekyll-theme-zer0)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3.3-purple.svg)](https://getbootstrap.com/)

> **GitHub Pages compatible Jekyll theme with Bootstrap 5.3, Docker-first development, and AI-powered installation.**

---

## 🚀 Quick Start

```bash
mkdir my-site && cd my-site
curl -fsSL https://raw.githubusercontent.com/bamr87/zer0-mistakes/main/install.sh | bash
docker-compose up
# 🌐 Open http://localhost:4000
```

---

## 📚 Wiki Pages

### Getting Started
| Page | Description |
|------|-------------|
| [[Installation]] | All installation methods (one-line, remote theme, gem, fork) |
| [[Quick-Start]] | Step-by-step guide from zero to running site |
| [[Configuration]] | `_config.yml` reference and common settings |

### Development
| Page | Description |
|------|-------------|
| [[Development-Setup]] | Local dev environment with Docker or native Ruby |
| [[Project-Structure]] | Directory layout and key files explained |
| [[Features]] | Overview of all 43+ theme features |

### Release & Operations
| Page | Description |
|------|-------------|
| [[Release-Process]] | Semantic versioning, changelog, gem publishing |
| [[Troubleshooting]] | Common issues and solutions |
| [[Contributing]] | How to contribute code, docs, and fixes |

---

## 🏗 Architecture Overview

```
Content (Markdown/YAML)
        ↓
   Jekyll Engine
   + Liquid Templates
   + Bootstrap 5.3
        ↓
  Static HTML/CSS/JS
        ↓
GitHub Pages / Docker / Custom Host
```

**Technology Stack:**

| Layer | Technology |
|-------|-----------|
| Framework | Jekyll 3.9.5 |
| Styling | Bootstrap 5.3.3 + Bootstrap Icons |
| Development | Docker (cross-platform) |
| Templates | Liquid |
| Analytics | PostHog (privacy-first) |
| Diagrams | Mermaid 10+ |
| Search | Client-side JSON |

---

## ⚡ Why zer0-mistakes?

| Challenge | Traditional Jekyll | zer0-mistakes |
|-----------|-------------------|---------------|
| Setup Time | 15–30 minutes | **2–5 minutes** |
| Success Rate | ~60% | **~95%** (self-healing) |
| Platform Support | Limited | **Universal** (macOS, Linux, Windows/WSL) |
| Error Handling | Manual debugging | **Automated** |
| Dependencies | Ruby + Bundler + Jekyll | **Docker only** |

---

## 🔗 External Links

- [GitHub Repository](https://github.com/bamr87/zer0-mistakes)
- [Live Demo Site](https://bamr87.github.io/zer0-mistakes/)
- [RubyGems Package](https://rubygems.org/gems/jekyll-theme-zer0)
- [CHANGELOG](https://github.com/bamr87/zer0-mistakes/blob/main/CHANGELOG.md)
- [Issues](https://github.com/bamr87/zer0-mistakes/issues)
- [Discussions](https://github.com/bamr87/zer0-mistakes/discussions)
