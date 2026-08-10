<div align="center">

# GitHub README Guide

### The Practical Playbook for Crafting Professional Open-Source READMEs

[![Version](https://img.shields.io/github/v/release/Amengclass/github-readme-guide?color=blue&label=version)](https://github.com/Amengclass/github-readme-guide/releases)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Built with Markdown](https://img.shields.io/badge/built%20with-Markdown-orange.svg)](https://www.markdownguide.org/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/Amengclass/github-readme-guide/pulls)

English | [中文](github-readme-guide-zh.md) | [Changelog](CHANGELOG.md)

</div>

**GitHub README Guide** is a practical, battle-tested playbook for writing professional open-source READMEs. It was distilled from two sources of truth: a deep dissection of the [cc-switch](https://github.com/farion1231/cc-switch) README (a phenomenon-grade open-source project) and the full open-sourcing journey of [vision-mcp](https://github.com/Amengclass/vision-mcp) — every rule in this guide was applied and verified in real production.

The guide ships in **two forms**: a human-readable document and an installable AI skill (playbook) so you can use it both for learning and for instant invocation when writing your next README.

## ✨ Highlights

- **📐 Structure template** — The 9-section skeleton from top-grade repos: centered header → highlights → architecture → quick start → config → FAQ → dev guide → structure → license
- **🛡️ shields.io badge engineering** — Static vs. dynamic badges, color semantics, URL encoding traps, linking, and the three taboos
- **🌐 Multi-language support** — `README_ZH/JA/DE` conventions, cross-linking, and translation principles
- **📋 Pre-release checklist** — Verify commands, badges, license, dead links, and releases before publishing
- **🤖 Dual form** — Human-readable guide + installable AI skill for instant use

## 📦 Contents

| File | What it is |
|---|---|
| `github-readme-guide-zh.md` | The full 9-chapter guide (Chinese) |
| `github-readme-guide-en.md` | The full 9-chapter guide (English) |
| `skill/SKILL.md` | The AI playbook — install it into Reasonix / Claude-style skill directories |

## 🚀 Quick Start

### Read the guide

Open [`github-readme-guide-zh.md`](github-readme-guide-zh.md) — 9 chapters covering everything from the one-line positioning statement to the badge URL cheat sheet.

### Install the skill

Copy `skill/SKILL.md` into your AI tool's skill directory (e.g. Reasonix: `E:\ReasonixData\skills\github-readme\SKILL.md`, or register the folder in `config.toml` under `[skills] paths`). Then just say:

```text
/github-readme          # or: "帮我写 README"
```

The playbook loads automatically and walks you through structure, badges, and the pre-release checklist.

## ❓ FAQ

<details>
<summary><strong>Is this guide really "professional"?</strong></summary>

Every rule was applied live while open-sourcing <a href="https://github.com/Amengclass/vision-mcp">vision-mcp</a>: 4-language READMEs, 6 badges (2 dynamic), a v1.1.0 release with a downloadable exe, and verified live badge data. What survives in the guide is what actually worked.

</details>

<details>
<summary><strong>Why is the guide in Chinese?</strong></summary>

The source material (cc-switch dissection and the vision-mcp journey) was produced in Chinese. English speakers can still follow the structure, badges, and checklists — they are language-agnostic.

</details>

<details>
<summary><strong>Can I contribute a translated version?</strong></summary>

Absolutely! PRs for an English full translation or other languages are welcome.

</details>

## 📁 Project Structure

```text
├── README.md                      # This page (self-demonstrating the guide)
├── github-readme-guide-zh.md      # The full 9-chapter guide
├── skill/
│   └── SKILL.md                   # Installable AI playbook
├── CHANGELOG.md                   # Version history
└── LICENSE                        # MIT
```

## 🤝 Contributing

Issues and PRs are welcome! For new features, please open an issue first to discuss.

## 📄 License

MIT © Ameng
