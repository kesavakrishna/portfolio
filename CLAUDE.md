# Portfolio — Kesava Sai Krishna Kondepudi

Personal portfolio site. Single static HTML file, deployed on Vercel via GitHub integration (push to `main` = auto-deploy).

This file is public on GitHub. Anything private goes in `CLAUDE.local.md`, which is gitignored.

## Owner context

- First-year MS in Data Science at CU Boulder (Aug 2026 – Apr 2028). Lives in Boulder, Colorado, open to relocating.
- Looking for a summer 2027 internship. Long-term goal: research engineering. Main interest: working out when AI systems are wrong.
- Before that: Bilvantis Technologies, Hyderabad, Mar 2024 – Jun 2026 (AI/ML intern Mar–Jun 2024, then AI engineer). Past tense for all Bilvantis work.
- B.Tech in Electronics and Computer Engineering, Mahindra University, Hyderabad, 2020–2024.
- No Google Scholar profile yet; add the link to the Research section when he provides it.
- Contact on site: kesavakrishna91@gmail.com · github.com/kesavakrishna · linkedin.com/in/kesava-krishna. The phone number is on the resume only; keep it off the web pages, since spam bots read those.

## Facts to keep straight

Match his current resume and LinkedIn (both rewritten Dec 2026) and each linked repo's README. If a number isn't in one of those, don't add it.

- Tiggo: only AI engineer and main backend engineer, team of 7. Site reports went from 4–5 days to under an hour, 5 pilots, and the client presented one report to a city council for a proposed public library. RFP screening: about 30 listings a week, admins check about 3 in 10, 90+ users.
- RADEX: he built the cross-session memory and noticed the quality drop in monitoring. The team made the fix.
- P2X: a supporting role (testing, connecting LLM APIs).
- scg2ecg: his 2023 paper built on an earlier paper's model, and the repo rebuilds that earlier model. It isn't a rebuild of his paper.
- asean-ml-forecasting: the same question as his 2024 paper, but the repo re-tests a 2006 paper's setup. It isn't a rebuild of his paper.
- Project results come from each repo's final test, including the ones that went badly.

## Repo structure

- `index.html` — the homepage (HTML + CSS inline, no JS deps, no build step).
- `distribution-shift.html` — first entry in the Notes section: a RADEX post-mortem essay reusing the same design system. Same inline-CSS, zero-JS approach.
- `resume.pdf` — linked from the contact section via relative path `resume.pdf`. Keep this filename (lowercase — Vercel's host is case-sensitive) if replacing.
- `og.png` — 1200×630 link-preview image (LinkedIn/Slack/iMessage cards). Drawn with Pillow; regenerate if the headline changes.
- `favicon.svg` — small ECG-beat icon.
- `404.html` — "Signal lost" page; Vercel serves it automatically for missing paths.
- `README.md` — one-liner for GitHub.
- `CLAUDE.md` — this file. `.vercelignore` keeps all `.md` files off the deployed site.

## Design system (do not drift from this without being asked)

Concept: "Noisy signals in, working systems out." The hero's signature element is an SVG waveform that starts as a noisy seismocardiogram and resolves into clean ECG beats — a direct reference to the owner's IEEE ICPEEV 2023 paper (SCG→ECG CycleGAN). Sections are labeled Signal 01–06.

- Colors (CSS vars in `:root`): paper `#F3F5F8`, ink `#101B2D`, muted `#56677D`, cobalt accent `#1F4FE0`, amber `#D98A1F` (on the dark band), amber-ink `#9A5B0B` (amber text on light backgrounds, for readable contrast), line `#D5DDE7`.
- Type: Archivo Black (display, uppercase headings), Source Serif 4 (body), IBM Plex Mono (labels/tags/metrics). Loaded from Google Fonts.
- Layout: max-width 1080px, 1px-line card grids, sticky nav. Responsive breakpoint at 860px. `prefers-reduced-motion` respected on the waveform animation — preserve this.
- Tone of copy: plain, first person, specific. Short sentences that sound like him talking, not resume bullets. No buzzword filler or coined taglines. Nothing he can't back up. The recurring through-line is **working out when AI systems are wrong** (and reporting negative results honestly).

## Page sections (current)

1. Hero + waveform band (eyebrow: MS Data Science · CU Boulder)
2. Work (Signal 01) — 3 cards (Tiggo site reports, Tiggo RFP screening, RADEX memory) + "Smaller things at Bilvantis" list
3. Research (Signal 02) — 2 publications with DOI links, each pointing to its 2026 rebuild repo (scg2ecg, asean-ml-forecasting)
4. Projects (Signal 03) — PDE early warning (bu1ld_labs), reflective_ai, scg2ecg, asean-ml-forecasting; "Earlier" list: risk_analysis, buy_sell_pred. Card copy must honestly match what the linked repo's README says.
5. Notes (Signal 04) — `distribution-shift.html` (RADEX post-mortem, revised Dec 2026 to match what he actually did). When notes exceed ~3, that's the migration trigger from "Decisions" below (prefer Astro over Next.js).
6. Now (Signal 05) — CU Boulder MS, B.Tech line, focus areas
7. Contact band (Signal 06, dark) + footer

## Deployment

- Vercel project connected to this GitHub repo. Push to `main` deploys production; branches/PRs get preview URLs.
- No build command, no framework — output directory is the repo root. Keep it that way.

## Decisions already made (don't relitigate unless the owner asks)

- Stay a single static HTML file for now. Do NOT migrate to Next.js until there's a concrete trigger (e.g., a blog). Zero dependencies = zero maintenance during grad school.
- Custom domain planned (e.g., kesavakondepudi.com) — attach in Vercel settings when purchased.
- No photo on the site by choice.

## Likely next tasks

- `resume.pdf` is his current one-page resume (Dec 24, 2026). Its editable source (docx) is kept outside this repo.
- Owner: create Google Scholar profile → add link to Research section.
- Owner: GitHub repo descriptions (reflective_ai still has the old wording and a typo); this repo's "website" field points to portfolio-kesavakrishna.vercel.app, while the live site is kesava.vercel.app.
- Parked: JSON-LD Person schema, sitemap.
- Custom domain purchase → attach in Vercel, then update the canonical and og:url tags (they point to kesava.vercel.app).
- Ongoing: add new publications/projects/notes as they happen.
