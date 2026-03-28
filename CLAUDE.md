# CLAUDE.md

This file provides guidance for AI assistants working in this repository.

## Project Overview

A static single-page HTML dashboard called **"Daily Herd Welfare Briefing"** — an editorial-style interface for dairy farm animal welfare monitoring. No build system, no dependencies, no server required.

## Repository Structure

```
/
├── index.html    # Primary file — serve or open directly in browser
├── Index.html    # Legacy/duplicate (uppercase variant, older commit)
└── CLAUDE.md     # This file
```

`index.html` is the canonical file. `Index.html` is an older duplicate from an earlier commit; avoid editing it unless specifically asked.

## Tech Stack

- **HTML/CSS/JS**: Vanilla only — no frameworks, no bundlers, no npm
- **Fonts**: Google Fonts — DM Serif Display (headlines), Inter (body)
- **Icons**: FontAwesome 6.4.0 (CDN)
- **No build step**: edit and open in browser directly

## Running Locally

```bash
# Option 1: open directly
open index.html

# Option 2: serve via Python
python3 -m http.server 8080
# then visit http://localhost:8080
```

## Design System & Conventions

### Color Palette (CSS custom properties in `index.html`)
- `--bg-body`: page background
- `--text-main`: primary text
- `--border-color`: borders throughout
- Earth-tone accent colors for status indicators (greens, oranges, purples, teals)

### Typography
- Headlines: `DM Serif Display` (serif)
- Body/UI: `Inter` (sans-serif)

### Layout
- Main grid: `1.2fr 0.8fr` (left content / right sidebar), collapses to single column at ≤1024px
- Checklist grid: 3 columns
- Summary grid: 2 columns with vertical divider

### Aesthetic Rules
- No border-radius (sharp corners throughout)
- No drop shadows
- Square bullets (not circular dots)
- High contrast borders

### Interactivity
- `contenteditable` attributes on headings and date badge allow in-page editing
- Play buttons on video clip rows log to console (`console.log`)
- Alert cards invert colors on hover

## Key Sections in `index.html`

| Section | Description |
|---|---|
| Header | Title, subtitle, date badge (all contenteditable) |
| Status summary grid | Operation status + peak activity times |
| Morning checklist | 3 action cards (Check Barn 4, Review Clip Pen 7, Confirm Move) |
| System health | Camera/lighting recommendations |
| Focus areas (sidebar) | Peak activity windows and crowding concerns |
| Clip review table | 5 video clip entries with priority and play buttons |

## Development Guidelines

- **Edit `index.html` only** for content or UI changes
- All CSS lives in a `<style>` block in the `<head>` — no external stylesheets
- All JS lives in a `<script>` block at the bottom of `<body>` — no external scripts
- Keep external dependencies to CDN links only (no npm installs)
- Preserve the editorial aesthetic: muted earth tones, sharp corners, no shadows

## Git

- **Main branch**: `main`
- **Active development branch**: `claude/add-claude-documentation-QODCV`
- Commit messages use imperative present tense (e.g. "Add ...", "Update ...")
- Two commits exist from the original author (DPoitrast); no CI/CD is configured
