<div align="center">

# ScoreControl

**Git for sheet music.**

Semantic version control, visual & musical diffs, 3-way merging, and AI-assisted collaboration for musicians and arrangers.

[![Live App](https://img.shields.io/badge/Live_App-scorecontrol.vercel.app-1a365d?style=flat-square)](https://scorecontrol.vercel.app)
[![Documentation](https://img.shields.io/badge/Docs-Read_the_Guide-2b6cb0?style=flat-square)](https://scorecontrol.vercel.app/docs)
[![MuseScore 4](https://img.shields.io/badge/MuseScore_Studio-4.x_Plugin-1a7f37?style=flat-square)](https://github.com/ScoreControl/musescore-plugin)
[![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=nextdotjs&logoColor=white)](https://github.com/ScoreControl/scorecontrol-website)
[![Python](https://img.shields.io/badge/Score_Engine-Python_3.12-3776ab?style=flat-square&logo=python&logoColor=white)](https://github.com/ScoreControl/musicdiff)

[Website](https://scorecontrol.vercel.app) •
[Docs](https://scorecontrol.vercel.app/docs) •
[About](https://scorecontrol.vercel.app/about) •
[Repositories](#repositories) •
[Architecture](#architecture) •
[Team](#team)

</div>

---

## Why ScoreControl?

Standard version control treats sheet music as opaque binary archives (`.mscz`) or noisy XML blobs (`.musicxml`). ScoreControl understands music notation—measures, staves, beats, pitches, rhythms, lyrics, articulations, mixer/soundfont settings, and score metadata—so arrangers and ensembles can **commit, branch, diff, review, and merge scores** the way software teams collaborate on code.

---

## Repositories

| Repository | Stack | What It Does |
| --- | --- | --- |
| **[`scorecontrol-website`](https://github.com/ScoreControl/scorecontrol-website)** | Next.js 16, React 19, TypeScript, Tailwind CSS 4, Supabase, Prisma 7, OSMD, Python (Vercel Functions) | User-facing web app, REST API, sheet music viewer & Web Audio playback, pull requests & interactive conflict resolution, Claude AI commit/conflict helpers, and serverless score engine endpoints. |
| **[`musescore-plugin`](https://github.com/ScoreControl/musescore-plugin)** | QML / Qt Quick (MuseScore Studio 4.x) | Native plugin panel inside MuseScore Studio 4 for signing in, browsing projects and branches, committing (`.musicxml` + `.mscx`), pulling versions, viewing history, and managing pull requests without leaving the editor. |
| **[`musicdiff`](https://github.com/ScoreControl/musicdiff)** | Python 3.12, `music21`, `converter21`, NumPy | Extended musical diff & 3-way merge library supporting notation diffs, `.mscz`/`.mscx` audio/soundfont/metadata diffs, and measure-level 3-way score merging with structured conflict detection and per-conflict resolution. |

---

## Architecture

```mermaid
flowchart LR
    MS["MuseScore Studio 4<br/>(musescore-plugin · QML)"] -->|HTTPS / Bearer Token| API
    WEB["Browser Workspace<br/>(OSMD Viewer + Web Audio)"] -->|HttpOnly Cookie Session| API
    subgraph Platform["scorecontrol-website (Next.js + Vercel)"]
        API["Project, Auth & PR API"]
        ENGINE["Python Score Engine<br/>(/api/engine/diff & /merge)"]
        JOBS["Background Jobs<br/>(Summaries, Metadata, Conflict Notes)"]
    end
    API --> ENGINE
    ENGINE -->|Wrapped library| MD["ScoreControl/musicdiff"]
    API --> SB[("Supabase<br/>Postgres + Auth + Storage")]
    JOBS --> SB
    JOBS --> LLM["Claude AI<br/>(Commit Messages & Conflict Notes)"]
```

---

## Key Features

- **Musical Branching & Commit History** — Create branches for alternative arrangements, inspect full snapshot histories, fork from any commit, and download `.musicxml`, `.mxl`, `.mscx`, or `.mscz` files.
- **Measure-Range Visual & Text Diffs** — Compare any commit against its parent or review a pull request with contiguous measure-range summaries, toggleable full-size sheet music previews (Base vs. Source), plain-text unified musical diffs, and `.mscz`/`.mscx` audio/soundfont/metadata diffs.
- **3-Way Score Merging & Interactive Conflict Resolution** — Automatically merge non-overlapping edits across branches via `musicdiff`; when both branches edit the same measures, inspect Ours vs. Theirs visually and resolve each conflict (`Keep Ours`, `Accept Theirs`, or `Keep Base`) directly in the browser.
- **Interactive Sheet Music Viewer & Playback** — Render scores in the browser with OpenSheetMusicDisplay (OSMD), contiguous auto-pagination with background prerendering, and polyphonic Web Audio playback with synchronized measure highlighting.
- **AI-Assisted Workflows** — Draft commit messages, generate commit summaries, and get plain-language musical explanations for merge conflicts via Claude (with built-in rule-based fallbacks and optional Bring-Your-Own-Key support in Account Settings).
- **MuseScore Studio 4 Integration** — Work directly inside MuseScore with the QML plugin, exporting MusicXML + uncompressed `.mscx` snapshots and pulling remote commits straight into your workspace.

---

## Quick Start

1. **Create an account** at **[scorecontrol.vercel.app](https://scorecontrol.vercel.app)** (email/password or Google sign-in with one-time password setup for plugin access).
2. **Install the MuseScore 4 plugin** from **[`ScoreControl/musescore-plugin`](https://github.com/ScoreControl/musescore-plugin)** (or upload `.musicxml` / `.mxl` / `.mscz` / `.mscx` files directly on the website).
3. **Read the walkthrough** at **[scorecontrol.vercel.app/docs](https://scorecontrol.vercel.app/docs)** to start committing, branching, and opening pull requests.

---

## Team

| Track | Members |
| --- | --- |
| **Leadership** | Sharabh Ojha *(Project Lead)* · Vardaan Singhania *(Project Facilitator)* |
| **Backend & LLMs** | Guy Nutman *(Lead)* · Oliver van der Kouwe |
| **Merge & Diff Algorithms** | Michelle Yang *(Lead)* · Claire Saputra · Surya Gedipudi |
| **Plugins** | Andy Ly *(Lead)* · Rachel Ngo |
| **UI / UX** | Ryan Co *(Lead)* · Aimee Azzahra · James Fan |
