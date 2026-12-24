# Portfolio — Kesava Sai Krishna Kondepudi

Personal portfolio site. Single static HTML file, deployed on Vercel via GitHub integration (push to `main` = auto-deploy).

This file is public on GitHub. Anything private goes in `CLAUDE.local.md`, which is gitignored.

## Owner context

- First-year MS in Data Science at CU Boulder (Aug 2026 – Apr 2028). Lives in Boulder, Colorado, open to relocating.
- Looking for a summer 2027 internship. Long-term goal: research engineering. Main interest: working out when AI systems are wrong.
- Before that: Bilvantis Technologies, Hyderabad, Mar 2024 – Jun 2026 (AI/ML intern Mar–Jun 2024, then AI engineer). Past tense for all Bilvantis work.
- B.Tech in Electronics and Computer Engineering, Mahindra University, Hyderabad, 2020–2024.
- No Google Scholar profile yet; add the link to Writing and papers when he provides it.
- Contact on site: kesavakrishna91@gmail.com · github.com/kesavakrishna · linkedin.com/in/kesava-krishna. The phone number is on the resume only; keep it off the web pages, since spam bots read those.

## Facts to keep straight

Match his current resume and LinkedIn (both rewritten Dec 2026) and each linked repo's README. If a number isn't in one of those, don't add it.

- Tiggo: only AI engineer and main backend engineer, team of 7. Site reports went from 4–5 days to under an hour, 5 pilots, and the client presented one report to a city council for a proposed public library. RFP screening: about 30 listings a week, admins check about 3 in 10, 90+ users.
- RADEX: he built the cross-session memory and noticed the quality drop in monitoring. The team made the fix.
- P2X: a supporting role (testing, connecting LLM APIs).
- scg2ecg: his 2023 paper built on an earlier paper's model, and the repo rebuilds that earlier model. It isn't a rebuild of his paper.
- asean-ml-forecasting: the same question as his 2024 paper, but the repo re-tests a 2006 paper's setup. It isn't a rebuild of his paper.
- Project numbers come straight from each repo, including the results that went badly.

## Repo structure

- `index.html` — the homepage (HTML + CSS inline, no JS deps, no build step).
- `distribution-shift.html` — the essay "Our assistant got worse, and nothing broke" (RADEX). Same design, with its own inline CSS, so a change to the nav or colors goes in both files.
- `resume.pdf` — linked from the contact section via relative path `resume.pdf`. Keep this filename (lowercase — Vercel's host is case-sensitive) if replacing.
- `og.png` — 1200×630 link-preview image. It's the homepage greeting, enlarged; retake it if the greeting changes.
- `favicon.svg` — a white K on blue.
- `404.html` — "Page not found"; Vercel serves it automatically for missing paths.
- `README.md` — one-liner for GitHub.
- `CLAUDE.md` — this file. `.vercelignore` keeps all `.md` files off the deployed site.

## Design system (do not drift from this without being asked)

A simple page that reads like him talking: one column of text, one typeface, one color. No theme and no decoration.

- Colors (CSS vars in `:root`): ink `#101B2D` (text), muted `#56677D` (small print), cobalt `#1F4FE0` (header, contact section, section titles, links, chart bars), gray `#8595AA` (comparison bars). To change the cobalt: `--cobalt` and `theme-color` in both pages, then `404.html` and `favicon.svg`, then retake `og.png`.
- Type: Source Serif 4 for everything, in sentence case. Loaded from Google Fonts.
- Layout: one 660px column, headings above the text. The header and the contact section are solid cobalt across the window, and everything between them is white. The nav scrolls away with the page.
- Project charts: `.bars` tables. Blue (`.mine`) is what he tested, gray is what it's compared with. Every value is printed next to its bar.
- Motion: none.
- Pictures: only of real things he worked on, and only if whoever made the picture is fine with it.
- Keep out: a heartbeat, signal or any other visual theme, background patterns, slogans, uppercase or monospace labels, numbered sections, metric lines, tag pills, card grids.
- Tone of copy: plain, first person, specific. Each project is a question, then the short answer, then what he did. Explain a technical term or move it to the small print. Report negative results. Nothing he can't back up.

## Page sections (current)

1. Greeting, what he's looking for, links
2. About me — now, what he wants to do next, and for fun (Lowlight Island is a joint project, so "helping make")
3. Projects — reflective_ai, bu1ld_labs, scg2ecg, asean-ml-forecasting, each with a small chart. Then risk_analysis and buy_sell_pred in one line. Copy and numbers must match the linked repo.
4. Work — Tiggo site reports, RFP screening, RADEX memory, smaller things
5. Writing and papers — the essay, then 2 papers with DOI links and all authors in published order. When there are more than ~3 essays, that's the migration trigger from "Decisions" below (prefer Astro over Next.js).
6. Say hello

## Deployment

- Vercel project connected to this GitHub repo. Push to `main` deploys production; branches/PRs get preview URLs.
- No build command, no framework — output directory is the repo root. Keep it that way.

## Decisions already made (don't relitigate unless the owner asks)

- Stay a single static HTML file for now. Do NOT migrate to Next.js until there's a concrete trigger (e.g., a blog). Zero dependencies = zero maintenance during grad school.
- Custom domain planned (e.g., kesavakondepudi.com) — attach in Vercel settings when purchased.
- No photo on the site by choice.

## Likely next tasks

- `resume.pdf` is his current one-page resume (Dec 24, 2026). Its editable source (docx) is kept outside this repo.
- Owner: create Google Scholar profile → add link to Writing and papers.
- Owner: GitHub repo descriptions (reflective_ai still has the old wording and a typo); this repo's "website" field points to portfolio-kesavakrishna.vercel.app, while the live site is kesava.vercel.app.
- Parked: JSON-LD Person schema, sitemap.
- Custom domain purchase → attach in Vercel, then update the canonical and og:url tags (they point to kesava.vercel.app).
- Ongoing: add new publications/projects/notes as they happen.
