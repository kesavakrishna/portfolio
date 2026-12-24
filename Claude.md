# Portfolio — Kesava Sai Krishna Kondepudi

Personal portfolio site. Single static HTML file, deployed on Vercel via GitHub integration (push to `main` = auto-deploy).

## Owner context

- First-year MS in Data Science at CU Boulder (Aug 2026 – Apr 2028). Lives in Boulder, Colorado.
- Before that: Bilvantis Technologies, Hyderabad, Mar 2024 – Jun 2026 (AI/ML intern Mar–Jun 2024, then AI engineer). Past tense for all Bilvantis work.
- B.Tech in Electronics and Computer Engineering, Mahindra University, Hyderabad, 2020–2024.
- Long-term goal: research engineering. Main interest: working out when AI systems are wrong.
- **Keep the site's facts in line with his LinkedIn (rewritten Dec 2026, About text in his own words).** Only claim what he did himself:
  - Tiggo: sole AI engineer + main backend engineer (team of 7). Site analysis 4–5 days → under an hour, 5 pilots, client showed a pilot report to a city council (proposed public library). RFP screening: ~30 listings/week, admin-feedback agent, admins check ~3 in 10, 90+ users.
  - RADEX: he built cross-session memory and spotted the quality drop in monitoring (prod questions longer/chattier than test ones). The **team** fixed it (strict partition-key isolation in Milvus); his part in the fix was small. Don't say he built or fixed RADEX.
  - P2X: he only supported it (testing schema conversion, wiring several LLM APIs). Don't use the old 95% / 70% / 60% / 25+ clients figures as his.
  - Don't put the old "96.55% fidelity" SCG number up front; his own rebuild (scg2ecg repo) shows the original protocol was easy to beat with a baseline.
- No Google Scholar profile yet; add the link to the Research section when he provides it.
- Contact on site: kesavakrishna91@gmail.com · github.com/kesavakrishna · linkedin.com/in/kesava-krishna. Phone number is deliberately NOT on the site (spam) — do not add it.

## Repo structure

- `index.html` — the homepage (HTML + CSS inline, no JS deps, no build step).
- `distribution-shift.html` — first entry in the Notes section: a RADEX post-mortem essay reusing the same design system. Same inline-CSS, zero-JS approach.
- `resume.pdf` — linked from the contact section via relative path `resume.pdf`. Keep this filename (lowercase — Vercel's host is case-sensitive) if replacing.
- `og.png` — 1200×630 link-preview image (LinkedIn/Slack/iMessage cards). Drawn with Pillow; regenerate if the headline changes.
- `favicon.svg` — small ECG-beat icon.
- `404.html` — "Signal lost" page; Vercel serves it automatically for missing paths.
- `README.md` — one-liner for GitHub.
- `CLAUDE.md` — this file.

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

- Owner: replace `resume.pdf` with a current resume (the one in the repo is from mid-2025: old numbers, says Bilvantis "Present", no CU Boulder, and has his Indian phone number on it).
- Owner: create Google Scholar profile → add link to Research section.
- Owner: GitHub repo descriptions (reflective_ai still has the old wording and a typo); this repo's "website" field points to portfolio-kesavakrishna.vercel.app, while the live site is kesava.vercel.app.
- Parked: JSON-LD Person schema, sitemap.
- Custom domain purchase → attach in Vercel, then update the canonical and og:url tags (they point to kesava.vercel.app).
- Ongoing: add new publications/projects/notes as they happen.
