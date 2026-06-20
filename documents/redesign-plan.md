# SV Tech Hub × SK Trainings — Combined Site Redesign Plan

- **Date:** 2026-06-20
- **Deliverable for this phase:** A single static **HTML mockup** for client approval (no backend).
- **Output file:** [`svtechhub-redesign.html`](./svtechhub-redesign.html)

## 1. Goal

Merge the two affiliated training brands — **SV Tech Hub** (`svtechhub.com`) and
**SK Trainings** (`sktrainings.com`) — into **one** modern marketing site that keeps
all of the existing content (courses, stats, services, locations, contact details)
but presents it with a fresh, premium look and an attention-grabbing hero animation.

## 2. Reference Inspiration

| Reference | What we take from it |
|-----------|----------------------|
| [hugostawiarski.fr](https://www.hugostawiarski.fr/) | **Hero interaction.** The big company name scatters like physics balls when hovered — letters burst out, fall under gravity, bounce off the floor/walls, dodge the cursor, then spring back home. Also a "Gravity mode" toggle. |
| [carcompany.ai](https://carcompany.ai/) | **Visual system.** Light / near-white theme, clean modern sans-serif, teal accent, pill-shaped buttons, generous whitespace, restrained & professional. |
| [svtechhub.com](https://svtechhub.com/) + [sktrainings.com](https://sktrainings.com/) | **Content + real images** (logos, course thumbnails, location photos, review badges, stats). |

## 3. Design System (carcompany.ai-inspired)

| Token | Value | Use |
|-------|-------|-----|
| `--bg` | `#FAFAF7` (warm near-white) | Page background |
| `--surface` | `#FFFFFF` | Cards |
| `--ink` | `#0E1413` | Primary text |
| `--muted` | `#5B6664` | Secondary text |
| `--accent` | `#00BFB3` (teal) | Buttons, links, highlights |
| `--accent-ink` | `#02322F` | Text on accent |
| `--line` | `#E7E7E1` | Borders / dividers |
| Display font | **Space Grotesk** | Hero wordmark, headings |
| Body font | **Inter** | Paragraphs, UI |
| Buttons | Pill (`border-radius: 999px`), filled teal + ghost outline variants |
| Corners | Cards `16–20px`, generous padding, soft shadows |

## 4. Hero Scatter Mechanic (the headline feature)

- The combined wordmark **“SVTECHHUB”** is rendered as individual letter elements
  inside a tall “stage” covering the hero.
- A lightweight, **dependency-free** physics loop (`requestAnimationFrame`) tracks
  each letter as a body with position + velocity.
- **On hover** over the wordmark → letters get an upward impulse and scatter; gravity
  pulls them down; they bounce off the stage walls/floor and are repelled by the cursor.
- **On mouse-leave** → each letter springs back to its home position (damped spring).
- **Click / tap** → re-burst (mobile-friendly, since there is no hover on touch).
- **“Gravity mode”** nav toggle keeps them scattered persistently (hugostawiarski nod).
- Honors `prefers-reduced-motion` (animation disabled, name stays static).

## 5. Page Structure (all content merged)

1. **Sticky nav** — SV Tech Hub logo, links (Courses, On-Job Support, Corporate Training, Locations, Contact), “Gravity mode” toggle, **Get Free Demo** pill CTA.
2. **Hero** — scatter wordmark + tagline “One-stop solution for IT course training & placement”, sub-copy, CTAs (Start Learning / Book Free Demo), hover hint.
3. **Stats band** — 50,000+ trainees · 500+ courses · 10K+ students · 95% positive feedback · 50+ hiring partners.
4. **Why choose us** — industry-expert trainers, flexible timing, live projects, dedicated placement cell, on-job support, 24/7 support (SK Trainings key-feature icons).
5. **Trending courses** — image grid (GIS, Guidewire, Python, Pega, MuleSoft, SCCM, AEM, Liferay, Data Science, DevOps…).
6. **Popular courses** — image grid (Salesforce, ServiceNow, Selenium, Tableau, AWS, Java, .NET, Power BI…).
7. **Services** — Online training · Classroom training · Corporate training · On-Job support.
8. **Global presence** — Hyderabad (India), Irving TX (USA), Markham ON (Canada) with photos + addresses.
9. **Trust band** — Google Reviews / Trustpilot badges, testimonial highlights.
10. **Contact / CTA** — phones (IN +91-9441803173, US +1-909-440-6102), emails, demo form (non-functional mock).
11. **Footer** — brand, quick links, both brand names, copyright.

## 6. Image Strategy

For this **approval mock**, images are **hotlinked** directly from the live sites
(all verified reachable, HTTP 200):

- SK Trainings: `https://sktrainings.com/assets/img/…`, `https://sktrainings.com/icons/…`
- SV Tech Hub: `https://svtechhub.com/images/…`

> ⚠️ Hotlinking is only acceptable for the internal client preview. Before production,
> **download and self-host** all assets (and re-license/replace any stock imagery).

## 7. Out of Scope (this phase)

- Backend, real demo-booking form submission, auth/login, CMS.
- Self-hosted/optimized images, SEO metadata, analytics.
- These follow **after** the client approves the look & direction.

## 8. Next Steps After Approval

1. Confirm final combined brand name, logo, and color accent with client.
2. Replace hotlinked images with self-hosted, optimized assets.
3. Convert to a maintainable stack (e.g. Next.js/Astro) or CMS if required.
4. Wire up the demo form + course detail pages.
