# Resume

A markdown-based resume with HTML and PDF publishing, plus an agentic workflow for maintaining tailored variants across roles and job applications.

## Quick Start

Edit `resume.md`, then run `./_publish` to generate `index.html` and `resume.pdf`.

Live version (one role archetype, not main): [jacksenechal.com/resume](https://jacksenechal.com/resume/)

## Forking This Repo

This repo is designed to be forked and adapted. If you do:

1. Replace `resume.md` with your own content.
2. Keep [AGENTS.md](AGENTS.md) as-is — it contains the operational SOPs for the agentic workflow (branching, publishing, ATS formatting).

## Agentic Workflow

This repo uses AI coding agents (Claude Code, Copilot, Cursor, etc.) to tailor resumes for specific roles and job applications. The workflow is organized around branches:

- **`main`**: The master record: every fact, bullet, skill and recommendation any variant uses. Longer than any single résumé.
- **`role/<target>`**: Role archetypes cut from main (e.g., `role/engineering-lead`, `role/ai-engineer`). Main is merged into them to carry corrections forward.
- Per-application variants are tailored outside this repo, so the list of applications stays private.

The live version at jacksenechal.com/resume is one archetype, chosen in the website repo, not main.

Key files for agents:

| File | Purpose |
|------|---------|
| [AGENTS.md](AGENTS.md) | Operational SOPs: branching, workflow, publishing, ATS formatting |
| `resume.md` | Résumé content (on main, the master record) |
| `_publish` | Generates `index.html` and `resume.pdf` from `resume.md` |

## Requirements

- pandoc or md2html
- google-chrome-stable or chromium

