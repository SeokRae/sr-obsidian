# sr-obsidian

> A Claude Code plugin for Obsidian Zettelkasten + project documentation — knowledge management and project docs automated with one consistent pattern.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Plugin-blueviolet)](https://claude.ai/code)
[![Status](https://img.shields.io/badge/Status-Early%20Stage-orange)](.)

> English | [한국어](./README.ko.md)

---

## Why

Managing project documentation in Obsidian involves repetitive patterns:

- Every new project needs the same folder structure (hub, WBS, docs/, diagrams/)
- Hub notes drift out of sync as new files are added
- Architecture decisions scatter across notes with no ADR trail
- HTML visualizations end up in the wrong folder, breaking Obsidian iframes

sr-obsidian encodes a proven documentation pattern (extracted from the PSP project) into a set of skills that enforce consistency across all projects in your vault.

---

## Document Hierarchy

```
docs/reports/{report}.md     ← source of truth (full analysis, open questions)
        ↓ select
diagrams/{report}.html       ← full visualization (sr-obsidian:visualize)
        ↓ curate
diagrams/{report}-delivery.html  ← delivery version (for stakeholders)
```

---

## Skills

| Skill | Invoke | Purpose |
|-------|--------|---------|
| **sr-obsidian** | `/sr-obsidian` | **Workflow entry point** — orchestrates new project setup or existing project management |
| capture | `sr-obsidian:capture` | Fleeting note capture — keyword-only, no structure, saved to 00-inbox/ |
| study | `sr-obsidian:study` | Chapter literature note → permanent note extraction (2-phase: analyze → extract) |
| learn | `sr-obsidian:learn` | Concept or code → how it works internally, checked step by step against primary sources (spec, pinned source file:line, run observation), then flow doc + scenario note + flowcast diagrams + reading order. Research, writing, and source cross-check run as separate agents (`learn-researcher`, `learn-writer`, `learn-verifier`). Logs visualization gaps for flowcast promotion |
| wireframe | `sr-obsidian:wireframe` | React SPA code → screen sitemap + as-is wireframes (Excalidraw), one representative page per layout type. Spec writing and live-screen cross-check run as separate agents (`wireframe-spec-writer`, `wireframe-verifier`). Per-app config and specs live in the vault `_scripts/wireframe/{app}/` |
| wiki | `sr-obsidian:wiki` | LLM Wiki term page creation — scan / create / query / index modes |
| radar | `sr-obsidian:radar` | External web trend collection → wiki accumulation (dated log + wiki-term notes) — scheduler-ready |
| scaffold | `sr-obsidian:scaffold` | Zettelkasten project scaffold — book study, knowledge area, or vault bootstrap |
| iss | `sr-obsidian:iss` | Create full ISS incident/issue structure (hub + WBS + steps/ + comms/). Unsent outbound comms get a built-in wording review (English or Korean), no external plugin. Slack drafts also get a blank-line-after-bullets check |
| hub | `sr-obsidian:hub` | Manage hub note links, KPIs, ISS references |
| wbs | `sr-obsidian:wbs` | WBS phase setup and progress tracking |
| history | `sr-obsidian:history` | ADR creation, decision log, meeting notes |
| transcript | `sr-obsidian:transcript` | English AI meeting transcript (Clova/Caret) → translation+STT correction → structured meeting note pipeline |
| handover | `sr-obsidian:handover` | Handover doc from accumulated history — how requirements settled, what was done, what was debated, what is left |
| visualize | `sr-obsidian:visualize` | MD → HTML via claude-visualize, saved to diagrams/ with paired MD |
| audit | `sr-obsidian:audit` | Validate project structure against the standard |
| migrate | `sr-obsidian:migrate` | Move non-standard files to the correct locations |
| daily | `sr-obsidian:daily` | Create or refresh today's daily note — Issue → branch → write → commit → PR automation |
| weekly | `sr-obsidian:weekly` | Weekly business report (Thu–Wed cycle) — collect daily notes, draft, full PR automation |
| retro | `sr-obsidian:retro` | Weekend retrospective (Mon–Fri cycle) — KPI and open-issue review, full PR automation |
| archive | `sr-obsidian:archive` | Batch-move closed ISS to 40-archives/ (hub `done` or `cancelled`, legacy `closed` accepted, + every step closed: done, cancelled, or not applicable), then rewrite links to the old path |
| search | `sr-obsidian:search` | Natural-language vault search — returns related notes for any query |
| defuddle | `sr-obsidian:defuddle` | Clip a URL into a clean markdown fleeting note in 00-inbox/ |
| lint-wiki | `sr-obsidian:lint-wiki` | LLM Wiki quality checks — structural (orphan, dangling link) + semantic |
| canvas | `sr-obsidian:canvas` | Create/edit Obsidian .canvas files (JSON Canvas) — timelines, dependency maps, mindmaps |
| obsidian-bases | `sr-obsidian:obsidian-bases` | Create/edit Obsidian .base database views — filter, sort, aggregate vault notes |

---

## Standard Folder Structure

The standard is declared in the vault's `CLAUDE.md`, and `sr-obsidian:audit` checks projects against it.

```
{project}/
├── {project-id} 프로젝트 현황.md   ← hub (sr-obsidian:hub)
├── {project-id} WBS.md             ← WBS (sr-obsidian:wbs), lowercase wbs.md also accepted
│
├── docs/                ← standard set of 12 folders
│   ├── overview/        ← overview, API guide, onboarding (single source of truth for flows)
│   ├── kickoff/         ← kickoff report, meeting notes, HTML slides (HTML allowed here)
│   ├── constraints/     ← constraint analysis
│   ├── session-design/  ← session design, scenarios
│   ├── architecture/    ← per-component architecture
│   ├── operations/      ← settlement, issues, test strategy, operating procedures
│   ├── specs/           ← interface specs, API lists
│   ├── config/          ← recorded config values
│   ├── reports/         ← build reports (report source MD)
│   ├── adr/             ← Architecture Decision Records (sr-obsidian:history)
│   ├── components/      ← multi-module services only: per-module PRD, spec, legacy bundle
│   └── _archive/        ← superseded document versions
│
├── diagrams/         ← HTML diagrams + paired MD (sr-obsidian:visualize output)
├── features/         ← FT-xxx feature development folders
├── phases/           ← phase step files
└── meetings/         ← meeting notes (sr-obsidian:history)
```

Operating procedures go in `operations/`. The older `runbook/` folder is not part of the standard.

---

## Installation

```bash
# Add marketplace
claude plugins marketplace add SeokRae/sr-obsidian

# Install
claude plugins install sr-obsidian
```

Restart Claude Code, then verify:

```bash
claude plugins list
#   ❯ sr-obsidian@sr-obsidian
#     Version: 0.25.0
#     Scope: user
#     Status: ✔ enabled
```

---

## Reference Implementation

The PSP project (`20-areas/payment/psp/`) is the reference implementation for this plugin's patterns.

---

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md).

## License

MIT © SeokRae
