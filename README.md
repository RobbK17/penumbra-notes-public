# Penumbra Notes

**Private by default. Markdown at heart. Yours alone.**

Penumbra Notes is a native desktop app for macOS and Windows. Your notes live in a local database on your machine—optionally encrypted—with rich markdown editing, tags, tasks, wiki links, and an optional right-hand inspector (outline, statistics, version history, and more).

> **Beta software** — These builds are for beta testing. Expect rough edges, and back up your vault before upgrading. Releases here are installable builds for testers, not a promise of production stability.

## Download

Get the latest build from **[Releases](https://github.com/RobbK17/penumbra-notes-public/releases)**.

| Platform | File |
|----------|------|
| **macOS** (Apple Silicon) | `.dmg` from the latest release |
| **Windows** | `.msi` or setup `.exe` from the latest release |

The app can notify you when a newer version is published here (**Help → About Penumbra Notes → Check for updates**).

## Highlights

- **Local-first** — SQLite vault on disk; optional passphrase encryption. No account required for core use.
- **Markdown editor** — WYSIWYG writing with tasks, tables, images, Mermaid diagrams, callouts, `[[wiki links]]`, and `@` mentions.
- **Organization** — Tags, sidebar filters (Todos, Types, Archive, Trash), search, and optional tabs.
- **Inspector** — Outline, statistics, version history, reminders, journal, and optional **Assistant** (local **Ollama** or **Claude** with your Anthropic API key).
- **Optional sync** — **Penumbra Cloud** (sign-in, E2E) or **self-hosted** backup and shared collections. Cloud mobile editing via the **Cloud Reader** in a browser (not WebDAV).

## First run

1. Install from the release asset for your platform.
2. **File → Create database…** (or open an existing vault).
3. Start writing. Notes autosave as you type.

## Privacy

Notes and vault data stay on your computer unless you explicitly enable sync, Cloud Reader, or export. Assistant **Ollama** keeps note text on-device; **Claude** sends note text to Anthropic when that provider is selected. This repository distributes **binaries only**—no application source code and no telemetry bundled with downloads.

## Beta feedback

You are welcome to test these builds and report issues. This downloads repo is for releases; detailed feedback is handled through the beta program channels you were given when invited to test.
