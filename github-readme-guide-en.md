# GitHub README Writing Guide — A Practical Playbook for Open-Source Project Facades

> **About this document**: a reusable playbook that turns "how to write a professional, impressive open-source README" into a set of concrete rules
>
> - Sources: a deep dissection of the [farion1231/cc-switch](https://github.com/farion1231/cc-switch) README (the facade of a phenomenon-grade open-source project) + the full open-sourcing journey of vision-mcp on this machine
> - Applies to: any project to be open-sourced on GitHub (tools, libraries, CLIs, MCP Servers, etc.)
> - Core thesis: the README is the "homepage" of an open-source project — visitors decide in 10 seconds whether to star or leave
> - Recorded: 2026-08-10

## Table of Contents

- [1. First, decide: what is the README really selling](#1-first-decide-what-is-the-readme-really-selling)
- [2. The standard structure template of a professional README (cc-switch dissected)](#2-the-standard-structure-template-of-a-professional-readme-cc-switch-dissected)
- [3. shields.io badge engineering](#3-shieldsio-badge-engineering)
- [4. Multi-language support](#4-multi-language-support)
- [5. Writing details and style](#5-writing-details-and-style)
- [6. Companion files for open source](#6-companion-files-for-open-source)
- [7. Pre-release checklist](#7-pre-release-checklist)
- [8. Real-world case: vision-mcp](#8-real-world-case-vision-mcp)
- [9. Appendix: common badge URL cheat sheet](#9-appendix-common-badge-url-cheat-sheet)

---

## 1. First, decide: what is the README really selling

The README is the first page a visitor sees. It answers exactly 4 questions, in order:

1. **What is this?** (a one-line positioning statement, understood in 10 seconds)
2. **What makes it great?** (core selling points — why you and not the competition)
3. **How do I use it?** (quick start, ideally running within 3 steps)
4. **Is it trustworthy?** (a live version number, License, signs of maintenance)

Ask yourself before writing: if I were a stranger, would I want to hit star within 30 seconds?

## 2. The standard structure template of a professional README (cc-switch dissected)

Using cc-switch as the reference, top to bottom:

```text
┌─────────────────────────────────────────────────┐
│ ① Centered Header: title + one-line positioning  │
│    + badge row + language switcher               │
│ ② Highlights section (✨) — up to 7 selling points │
│ ③ Architecture diagram / screenshots             │
│    (visual trust)                                │
│ ④ Quick Start — 3~4 steps, copy-paste commands    │
│ ⑤ Configuration (tables > paragraphs)            │
│ ⑥ FAQ (collapsible, real questions)              │
│ ⑦ Development guide (build / test / commands)    │
│ ⑧ Project structure (directory tree)             │
│ ⑨ Contributing guide + License                   │
└─────────────────────────────────────────────────┘
```

### ① Header (the facade of the facade)

```markdown
<div align="center">

# Project Name

### One-line positioning statement (The All-in-One ... / The Universal ...)

[badge row — see section 3]

English | [中文](README_ZH.md) | [日本語](README_JA.md) | [Deutsch](README_DE.md) | [Changelog](CHANGELOG.md)

</div>
```

Key points:
- **Wrapped in `<div align="center">`**: title, badges, and language switcher all centered for visual focus
- **One-line positioning statement**: use the "adjective + noun + for whom" pattern, e.g. cc-switch's *"The All-in-One Manager for Claude Code, ..."*, vision-mcp's *"The Universal Vision-Language Model MCP Server"*
- **Language switcher lives inside the Header**: multi-language is the standard (see section 4)

### ② Highlights section

Use emoji + bold title + a one-line explanation; each entry sells the **benefit**, not the feature:

```markdown
## ✨ Highlights

- **🧠 Model-agnostic** — works with any OpenAI-compatible vision model, not tied to a vendor
- **📦 Zero-dependency distribution** — single-file exe; recipients need no runtime at all
- **🔒 Privacy-first** — 100% local inference; data never leaves the machine
```

Key points: 3~7 entries is the sweet spot; each entry = selling point name + em dash + what the user gets.

### ③ Architecture diagram / screenshots

- Prefer screenshots (two side-by-side in a table is best); use an ASCII architecture diagram when you have none:

```text
┌──────────────┐   MCP stdio    ┌────────────────────┐   HTTP   ┌───────────────────────┐
│ 任意 MCP     │ ─────────────→ │  vision-mcp server │ ──────→ │  视觉模型后端          │
│ 客户端        │ ←───────────── │  (Node/TS 或 exe)  │ ←────── │  Ollama | vLLM | ...  │
└──────────────┘   文字结果      └────────────────────┘          └───────────────────────┘
```

### ④ Quick Start

**3~4 steps**, one command block per step, commands copy-pasteable as-is:

```markdown
### 1. Start the backend

```bash
ollama pull qwen2.5vl:3b
ollama serve
```

### 2. Register with the client

```json
{
  "mcpServers": {
    "vision-mcp": { "command": "/path/to/vision-mcp.exe", "args": [] }
  }
}
```

### 3. Use it

```
「Use vision-mcp to look at ./screenshot.png」
```
```

### ⑤ Configuration

**Use tables**, not long paragraphs: `variable | default | description` three columns.

### ⑥ FAQ

Use `<details>` collapsibles, and **only include real questions** (collected from the development process and Issues) — this is the "alive" signal:

```markdown
<details>
<summary><strong>Why does my client show "2 tools"?</strong></summary>

Because the server intentionally exposes exactly two tools: `describe_image` and `ocr_image`. The exe path shown next to the server is the program itself, not a third tool.

</details>
```

### ⑦⑧⑨ Development / Structure / Contributing / License

Standard skeleton; commands must genuinely run (readers will actually try them).

## 3. shields.io badge engineering

### 3.1 What it is

shields.io is a free badge service: `img.shields.io` generates an SVG on the fly from the URL. No registration needed.

### 3.2 The two badge types

| Type | Pattern | Signal |
|---|---|---|
| **Dynamic** (reads a live data source) | `https://img.shields.io/github/v/release/owner/repo` | The project is alive: version, downloads update automatically |
| **Static** (hard-coded) | `https://img.shields.io/badge/license-MIT-blue.svg` | Project attributes: License, Platform, Built with |

**Connoisseur judgment**: a good badge row has at least 1~2 dynamic badges (version / downloads / stars / CI) proving the project is maintained.

### 3.3 Color semantics

| Color | Meaning | Usage |
|---|---|---|
| `brightgreen` | passing / healthy / available | Downloads, CI passing |
| `blue` | information | Version, License |
| `orange` | technology / framework | Built with TypeScript |
| `red` | failure | CI failed (don't put it there on purpose) |
| `lightgrey` | neutral / generic | Platform |

### 3.4 URL encoding (the most common pitfall)

```text
space       → %20
pipe |      → %7C
keep everything else ASCII
```

Example (Windows | macOS | Linux):

```text
https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey.svg
```

### 3.5 Wrap badges in Markdown links

Always wrap a badge in a link so clicking jumps to the relevant page:

```markdown
[![Version](https://img.shields.io/github/v/release/Amengclass/vision-mcp?color=blue&label=version)](https://github.com/Amengclass/vision-mcp/releases)
[![Downloads](https://img.shields.io/github/downloads/Amengclass/vision-mcp/total?color=green)](https://github.com/Amengclass/vision-mcp/releases/latest)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/Amengclass/vision-mcp/pulls)
```

### 3.6 The three taboos

1. **Too many**: cap at 5~8, more becomes noise (cc-switch uses 4 + a trend chart)
2. **Static pretending to be dynamic**: the version badge must use `github/v/release`; hard-coding `v1.0.0` goes stale the moment you release
3. **Badge with no data source**: don't add a CI badge to a repo with no CI — grey/red looks cheap

## 4. Multi-language support

### 4.1 Files and cross-linking

```text
README.md        # English (default main version, rendered automatically by GitHub)
README_ZH.md     # Chinese
README_JA.md     # Japanese
README_DE.md     # German
CHANGELOG.md     # changelog (not a language — an independent doc, listed alongside)
```

The language switcher line at the top of each file links to all the others (cc-switch format):

```markdown
English | [中文](README_ZH.md) | [日本語](README_JA.md) | [Deutsch](README_DE.md) | [Changelog](CHANGELOG.md)
```

### 4.2 Translation principles

- **Full translation**, not a shrunk machine-translated version: every section must be present
- **Technical terms stay untranslated**: MCP, OCR, exe, `VLM_API_MODE`, etc. keep the original
- Code blocks, badge URLs, and JSON config are shared across languages — never re-translated
- Badge-row link anchors (e.g. `#download--installation`) are adjusted per language

## 5. Writing details and style

| Principle | Explanation |
|---|---|
| Start with verbs | "Star it", "run npm install" — direct imperatives |
| Concrete > abstract | "89 MB single file" beats "lightweight" |
| Tables first | config, tool lists, env vars as tables |
| Real FAQ | questions from real usage (slow cold start, antivirus false positives, connection failures) — don't invent them |
| Emoji in headings | `✨` `🚀` `⚙️` `❓` improve skimmability |
| Don't oversell | features must be real; a lying README destroys trust |

## 6. Companion files for open source

| File | Requirement |
|---|---|
| `LICENSE` | mandatory (pick MIT/Apache/GPL), must match the badge |
| `CHANGELOG.md` | record Added/Changed/Fixed per version, `vX.Y.Z` format |
| `.gitignore` | **no build artifacts in the repo** (e.g. `dist/`, `node_modules/`); big files go through Releases |
| `README_*.md` | multi-language versions |
| (optional) `CONTRIBUTING.md`, GitHub Actions | stronger signals |

## 7. Pre-release checklist

- [ ] Can you state in 10 seconds "what this is + why it's great"?
- [ ] Every quick-start command actually run
- [ ] Badges: 1+ dynamic, correct color semantics, correct URL encoding, ≤ 8
- [ ] LICENSE exists and matches the badge
- [ ] Multi-language links correct, no dead links
- [ ] `.gitignore` excludes build artifacts
- [ ] Release published (download links in README are not 404)
- [ ] Screenshot / architecture diagram present (or at least an ASCII diagram)

## 8. Real-world case: vision-mcp

The direct product of this guide: <https://github.com/Amengclass/vision-mcp>

- 4-language README + Changelog + MIT License
- 6 badges (Version dynamic / Downloads dynamic / License / Platform / Built with / PRs Welcome)
- Release v1.1.0 with a direct link to an 89 MB no-install exe
- Everything verified end-to-end before being written up, then distilled back into this guide

## 9. Appendix: common badge URL cheat sheet

```text
# Dynamic (replace owner/repo with yours)
Version:    https://img.shields.io/github/v/release/owner/repo?color=blue&label=version
Downloads:  https://img.shields.io/github/downloads/owner/repo/total?color=green
Stars:      https://img.shields.io/github/stars/owner/repo?style=social
License:    https://img.shields.io/github/license/owner/repo
CI status:  https://img.shields.io/github/actions/workflow/status/owner/repo/workflow-name.yml

# Static (label-value-color three parts)
License:    https://img.shields.io/badge/license-MIT-blue.svg
Platform:   https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey.svg
Built with: https://img.shields.io/badge/built%20with-TypeScript-orange.svg
PRs:        https://img.shields.io/badge/PRs-welcome-brightgreen.svg
Node:       https://img.shields.io/badge/node-%3E%3D18-green.svg
```

---

*This document was distilled from the vision-mcp open-source journey. Companion skill: `github-readme` (a Reasonix skill, invocable directly when writing READMEs).*
