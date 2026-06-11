# Méridien — Proposal Knowledge Base

A knowledge base and tooling suite for automating client proposals at [Méridien](https://mrdn.world) — a knowledge design studio (datum / Neuzo Twin Tech Ltd, DIFC, Dubai).

---

## What this repo is

This repo contains three things:

1. **Knowledge base** — five Markdown files that document Méridien's brand, portfolio, design system, and proposal patterns. These are the source of truth for writing and reviewing proposals.
2. **AI assistant config** — a system prompt for a Gemini Gem that the sales team uses to draft, review, and improve proposals.
3. **Proposal templates** — ready-to-deploy HTML proposals built strictly from Méridien's design system tokens.

---

## Pipeline overview

```
mrdn.world (site + Figma + existing proposals)
        │
        ▼
  Knowledge Base (01–05 .md files)
        │
        ├──▶  Gemini Gem  ──▶  proposal text (draft)
        │
        └──▶  proposal.html  ──▶  Vercel (live URL for client)
```

**Stage 1 — Knowledge base**
Source materials (website CSS, past proposals, Figma decks, brand guidelines) are distilled into five structured Markdown files. These files are readable by both humans and AI tools.

**Stage 2 — AI drafting via Gemini Gem**
The sales team uses a configured Gemini Gem (Google AI Studio) loaded with the full knowledge base as its system prompt. The Gem drafts or reviews proposals in Méridien's voice, follows the 11-section template, and adapts tone to the client type (government / museum / corporate).

**Stage 3 — HTML proposal**
Proposal text is assembled into a single-page HTML file built from the design system's CSS tokens and custom fonts. Each client gets their own folder under `proposals/`. The HTML is deployed to Vercel as a shareable preview URL.

---

## File structure

```
meridian/
├── 01-brand.md              # Brand identity, formats (D1–D9), tone of voice, platform capabilities
├── 02-portfolio.md          # Case studies: Ramesses, Pilgrimage, Built Traditions
├── 03-design-system.md      # CSS tokens from mrdn.world: fonts, colours, type scale, spacing, components
├── 04-gemini-gem-prompt.md  # Full system prompt — paste into Gemini Gem "System instructions"
├── 05-proposal-structure.md # Analysis of two real proposals + 11-section template + weak-point checklist
│
├── fonts/                   # woff2 files: Ayer Poster, Struve, Martina Plantijn, Druk, Space Mono
│   └── *.woff2
│
└── proposals/
    └── sce/                 # Saudi Commission for Entertainment proposal (example)
        ├── proposal.html
        └── preview-*.png    # Browser screenshots captured during iterative review
```

---

## Knowledge base files

| File | Contents |
|------|----------|
| `01-brand.md` | Positioning statement, 9 product formats (D1–D9), tone of voice rules with good/bad examples, platform capabilities table by sector, "living vs static" sales argument |
| `02-portfolio.md` | Three published projects with descriptions, outcomes, and URLs; two pipeline cases |
| `03-design-system.md` | Extracted CSS custom properties (colours, type scale, spacing, grid), font face declarations, component patterns with Figma node IDs (cover, nav, portfolio-entry, stats block, end card) |
| `04-gemini-gem-prompt.md` | Complete Gemini Gem system prompt — covers 11-section proposal structure, section-by-section guidance, client-type adaptation table, pre-send checklist, outcome statement pattern |
| `05-proposal-structure.md` | Comparative analysis of two real proposals (Al Ain Museum, PMO UAE), shared structural weaknesses, section-by-section template, patterns from two good Figma decks (RTA, AUH Press Club) |

---

## Using the Gemini Gem

1. Open [Google AI Studio](https://aistudio.google.com) → **Create Gem**
2. Copy the full contents of `04-gemini-gem-prompt.md` into the **System instructions** field
3. The Gem supports three use cases:
   - **Write a proposal** — provide client name, brief, and known constraints
   - **Review a draft** — paste existing text; the Gem flags weak sections and rewrites on request
   - **Presales ideation** — describe the opportunity; the Gem generates angle options and an outcome statement

The Gem knows Méridien's full portfolio, tone rules, and the 11-section template. It will always ask for missing context before writing (client sector, problem, budget, timeline).

---

## Local preview

Fonts are referenced with a relative path `../../fonts/` from each proposal subfolder. Serve from the repo root so paths resolve correctly:

```bash
cd meridian/
python3 -m http.server 8766
# open http://localhost:8766/proposals/sce/proposal.html
```

---

## Adding a new proposal

1. Create a folder `proposals/<client-slug>/`
2. Copy `proposals/sce/proposal.html` as a starting point
3. Replace all client-specific content (cover headline, problem statement, solution options, budget figures)
4. Keep all CSS custom properties from `03-design-system.md` — do not hardcode colours or font sizes
5. Run locally to review, then deploy

---

## Deploying to Vercel

```bash
vercel --prod   # deploys from repo root
```

The project is linked to `gpogrebnyack` account, project `meridian`.

---

## Key facts

| | |
|---|---|
| Brand | Méridien (note: é, not e) |
| Entity | datum (Neuzo Twin Tech Ltd), License CL 10516, DIFC |
| Website | mrdn.world (Astro, dark theme `#1e232d`) |
| Contact | info@mrdn.world |
| Nav pattern | transparent → dark on scroll → red over About/Track Record sections |
| Proposal budget | Typically 270K AED for single-client engagements |
