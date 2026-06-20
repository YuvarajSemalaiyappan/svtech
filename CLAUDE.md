# CLAUDE.md — SV Tech Hub × SK Trainings Combined Site

Project guidance for Claude Code working in this repo.

## What this project is

A redesign that **merges two affiliated IT-training brands into one website**:

- **SV Tech Hub** — https://svtechhub.com/ (online IT course training portal)
- **SK Trainings** — https://sktrainings.com/ (IT training institute, online + classroom, placement)

The two sites share identical phone numbers (IN +91-9441803173, US +1-909-440-6102)
and overlapping course catalogs — they are run by the same organization. We are
combining **all of their content** into a single modern marketing site.

Current phase: **static HTML mockup for client approval** (no backend yet).

## Requirements (locked by the client)

1. **Hero interaction** must mimic https://www.hugostawiarski.fr/ — hovering the
   company name makes the letters **scatter like balls** with physics (gravity,
   bounce, cursor repulsion) and spring back. Include a "Gravity mode" toggle.
2. **Theme / visual system** must mimic https://carcompany.ai/ — light near-white
   background, teal accent, clean modern sans-serif, pill buttons, generous
   whitespace, professional/minimal.
3. **Images & content** come from the two real sites (svtechhub.com, sktrainings.com).
   For the mock they are **hotlinked**; self-host before production.
4. Deliver as **plain HTML** (single self-contained file) for client presentation.

## Key files

| File | Purpose |
|------|---------|
| `documents/redesign-plan.md` | The approved plan / design system / page structure |
| `documents/svtechhub-redesign.html` | **The deliverable** — the combined site mockup |
| `documents/svtechhub-analysis.md` | Content analysis of SV Tech Hub |
| `documents/sktrainings-analysis.md` | Content analysis of SK Trainings |
| `documents/comparison.md` | How the two brands relate |
| `documents/website-sample.html`, `website-book.html` | Earlier alternative concepts (superseded by redesign) |

## Design tokens (keep consistent)

- `--bg #FAFAF7` · `--surface #FFFFFF` · `--ink #0E1413` · `--muted #5B6664`
- `--accent #00BFB3` (teal) · `--accent-ink #02322F` · `--line #E7E7E1`
- Display font **Space Grotesk**; body font **Inter** (Google Fonts)
- Buttons: pill (`border-radius: 999px`), filled teal + ghost outline

## Conventions / guardrails

- The mockup must stay a **single self-contained `.html` file** with **no external
  JS dependencies** (physics is hand-rolled). Google Fonts via `<link>` is allowed.
- Keep **all** existing brand content (stats, course names, locations, contact info)
  accurate — do not invent numbers; source them from the analysis docs.
- Always honor `prefers-reduced-motion` for the scatter animation.
- Hotlinked images are temporary; flag any production work that still hotlinks.
- Do not commit or push unless explicitly asked.

## Source-of-truth numbers (from analysis docs)

- 50,000+ trainees · 500+ courses · 10K+ students · 95% positive feedback · 50+ hiring partners
- Locations: Hyderabad (India), Irving TX (USA), Markham ON (Canada)
- Phones: IN +91-9441803173 · US +1-909-440-6102 · Emails: info@sktrainings.com, support@svtechhub.com
