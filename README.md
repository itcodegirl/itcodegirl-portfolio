# itcodegirl-portfolio

Personal portfolio for Jenna Zawaski, a frontend developer focused on accessible
interfaces and AI-assisted product implementation with hands-on verification.

Live site: https://itcodegirl.com

## What this repo is

A lightweight vanilla HTML/CSS/JS portfolio focused on accessible UI,
product-minded case studies, responsive design, performance-conscious assets,
and recruiter-friendly navigation. There is no build step, no bundler, and no
framework.

The portfolio demonstrates frontend craft through the site itself
(layout, UX clarity, accessible interface patterns, responsive behavior, and
performance discipline) and
points visitors to the real product work it represents.

## Reviewer quick start

For a fast read of the work behind this portfolio:

1. Open the homepage and follow the **90-Second Review Path** section.
2. Start with the flagship case study: [`/work/codeherway/`](work/codeherway/) —
   a React + Supabase learning platform with a deduplicated, retry-safe progress
   and learning-state system. Its Related Case Studies section links
   focused stories: the [first HTML quiz](work/codeherway-html-quiz/),
   [analytics pilot](work/codeherway-analytics-pilot/), and
   [AI Interface Lab release check](work/codeherway-ai-interface-lab-release/),
   plus [four testing and delivery case studies](work/#codeherway-studies).
3. Review the additional source-linked studies: [`/work/study-journal/`](work/study-journal/)
   (notebook workflow and autosave) and [`/work/cinova/`](work/cinova/)
   (API failure and recovery states). These pages distinguish local checks from
   hosted CI, deployment, and user outcomes.
4. Then skim [`/work/ceo-os/`](work/ceo-os/) (local-first data integrity) and
   [`/work/aura-weather/`](work/aura-weather/) (defensive multi-API data handling).
5. Each case study leads with an **Evidence Snapshot** and a *What to verify in
   90 seconds* list — jump-linked from the case-study header — and is explicit
   about what is portfolio-ready vs. not yet production-grade.

Code access: [CEO OS](https://github.com/itcodegirl/ceo-os) and
[Aura Weather](https://github.com/itcodegirl/aura-weather) are public
repositories. The CodeHerWay platform code is in a private repository — a code
walkthrough is available on request via the contact links on the site.

## Stack

- HTML5 (semantic landmarks, accessible link patterns)
- CSS3 (custom properties, responsive design)
- JavaScript (vanilla, modular by file)
- Self-hosted WOFF2 fonts (Inter, Playfair Display)

Subtle transitions and reveal states are treated as progressive enhancement.
The primary story is UX-focused frontend product work with clear evidence.

## Project structure

```text
.
|-- index.html                  # main page
|-- 404.html                    # 404 page
|-- css/
|   |-- fonts.css               # local Inter + Playfair Display font faces
|   |-- styles.css              # base, layout, components, responsive
|   |-- hero.css                # hero section + static portrait styles
|   `-- projects.css            # selected work cards
|-- js/
|   |-- app.js                  # page bootstrapping, scroll, reveal, navigation
|   `-- projects.js             # selected work data + rendering
|-- scripts/
|   `-- check-static-site.mjs   # static performance and structure guardrails
|-- notes/
|   |-- index.html              # engineering notes index
|   |-- site-performance.html   # performance notes and budget decisions
|   |-- why-vanilla.html        # rationale for keeping the site framework-free
|   `-- notes.css               # shared notes styling
|-- work/
|   |-- index.html              # case study directory
|   |-- codeherway/             # flagship product case study
|   |-- ceo-os/                 # founder workflow case study
|   |-- aura-weather/           # weather app case study
|   |-- study-journal/          # notebook and autosave case study
|   |-- cinova/                 # API recovery case study
|   `-- work.css                # work and case study styling
|-- assets/
|   |-- images/                 # portrait + project images
|   |-- fonts/                  # self-hosted WOFF2 font assets
|   |-- evidence/               # dated reports and screenshots, when captured
|   |-- headshot.{png,webp}
|   |-- favicon.svg
|   `-- JennaZawaski-Resume.pdf
`-- CNAME                       # GitHub Pages custom domain
```

Project screenshots used by the Selected Work cards are stored in
`assets/images/projects/`.

## Resume source

The site's PDF resume is generated from `scripts/build-resume.py`; the matching
editable DOCX is stored in `assets/`. To rebuild both files, install
`python-docx` and LibreOffice, then run:

```bash
python scripts/build-resume.py --variant general --outdir assets
```

The script also has a `rainfocus` variant for a job-specific application draft.
Build that variant into a private output directory rather than the published
site assets.

## Evidence Layer

The portfolio leads with the engineering behind each project, not only claims.
Project cards and case studies surface owned work in concrete terms — CodeHerWay's
deduplicated, retry-safe progress and learning-state system (dedupe + retry/reconciliation), CEO OS's repository-pattern
data layer (versioned storage, optimistic concurrency, corruption recovery, offline
replay), and Aura's end-to-end nullish-rejection data contracts and QA pyramid —
alongside an Evidence Snapshot that shows what was built, what was hard, and what a
reviewer can verify in a short visit.

Where a capture does not exist yet (a deployed Lighthouse report, an exported axe
scan, a user-flow clip), it is marked as planned rather than presented as completed
proof. The checklist below tracks those remaining captures.

## Evidence Capture Checklist

- [ ] Capture deployed Lighthouse mobile and desktop reports (the manual
      `Lighthouse evidence` workflow needs a human dispatch from the Actions tab)
- [x] Export axe scan results for every portfolio surface
      (2026-08-16, `assets/evidence/accessibility/`)
- [x] Export one axe run of Aura's CI accessibility gate
      (2026-08-16, `assets/evidence/accessibility/aura-weather-app-axe-2026-08-16.md`)
- [ ] Export a CEO OS axe run the same way
- [ ] Capture responsive screenshots for mobile/tablet/desktop
- [ ] Capture key flow screenshots for CodeHerWay
- [ ] Add short interaction clip for the flagship learner flow
- [ ] Add dates for last verified QA checks

## Running locally

The site is fully static. Serve it with any static server.

One simple option:

```bash
npx serve .
```

Then open the local URL that `serve` prints.

A local server is recommended because some browser APIs and asynchronous assets
are more reliable over `http://` than the `file://` protocol.

## Quality checks

There is no build step, but the repo does include lightweight checks that fit a
static site:

```bash
node --check js/app.js
node --check js/projects.js
node --check scripts/check-static-site.mjs
node scripts/check-static-site.mjs
node scripts/check-links.mjs
node scripts/check-route-readiness.mjs
node scripts/check-external-links.mjs
node scripts/check-lighthouse-result.mjs --help
```

The static check protects JavaScript/CSS budgets, asset weight, image attributes,
local script loading, scroll and reveal behavior, direct-contact links, and local link
integrity.
The link check verifies internal page links, fragments, static assets, CSS
references, and project-card links before changes reach GitHub Pages.
The route-readiness check protects critical page structure: one H1, skip-link
wiring, canonical metadata, duplicate IDs, case-study sections, and clear
link-name alignment.
The external-link check inventories off-site URLs locally. Run
`node scripts/check-external-links.mjs --live` or the manual `External URL health`
workflow when you want network-backed status checks.

Deploy-preview evidence should be captured separately with the real preview URL,
date, viewport mode, and tool used. Do not publish Lighthouse or performance
claims unless the result has actually been captured.

The manual `Lighthouse evidence` GitHub workflow accepts a deployed URL, captures
a JSON report, checks it against `lighthouse-budget.json`, and stores the report
as an artifact for review. Netlify deploy previews are allowed a lower SEO
threshold because preview responses include `x-robots-tag: noindex`; production
URLs should still meet the normal SEO budget. The current Lighthouse budget is
an aspirational production-quality gate until verified reports exist; budget
targets should not be described as passing scores without attached reports.

## Deployment

Deployed via GitHub Pages from `main`. The `CNAME` file maps the site to
`itcodegirl.com`.

## GitHub repository metadata

Recommended sidebar metadata for the GitHub repo so the project reads clearly in
search and on the profile (apply via the repo **About** panel or
`gh repo edit`):

- **Description:** Personal portfolio for Jenna Zawaski, a UX-focused frontend
  developer building accessible, product-minded frontend interfaces and case studies.
- **Website:** https://itcodegirl.com
- **Topics:** `portfolio`, `frontend`, `html`, `css`, `javascript`,
  `accessibility`, `ux`, `case-studies`, `performance`, `github-pages`

## Accessibility and interface checks

- All interactive elements have visible focus states.
- A skip link is the first focusable element.
- User preferences keep non-essential effects and reveal-on-scroll
  transitions optional.
- `forced-colors` is respected.
- Contact options are direct links for email, LinkedIn, GitHub, and resume access.

## Engineering notes

Short writeups live under `/notes/`. Linked from the homepage footer.

- `/notes/why-vanilla.html` explains why this site stays vanilla JS instead of
  moving to React.
- `/notes/site-performance.html` covers performance guardrails and budget
  choices for the site.

## Case study structure

The live per-project case study pages under `/work/` follow this structure.
Sections are omitted only when truthful information is not available; labels are
not filled with marketing copy.

1. **Problem** - what was broken or missing.
2. **Users** - who the product is for.
3. **Goals** - what success looked like.
4. **Constraints** - time, scope, stack, or product constraints.
5. **My role** - what I owned, what I did not.
6. **Key decisions** - the choices that shaped the product.
7. **UX decisions** - interaction, hierarchy, copy, and flow choices.
8. **Engineering decisions** - architecture, data, and stack tradeoffs.
9. **Accessibility considerations** - what was checked, what is still open.
10. **Performance considerations** - what was checked, what was tuned, and what still needs fresh evidence.
11. **Current status** - what is shipped, what is in progress.
12. **What I would improve next** - the honest next iteration.

Where metrics are not yet known, sections use neutral labels
(`Current status`, `Engineering focus`, `Next iteration`) instead of
invented numbers.

## Roadmap

- Add measurable accessibility and performance evidence for the homepage and
  case-study pages from deployed previews.
- Refresh product screenshots and supporting media as newer captures become
  available.
- Continue tightening LCP image weight, responsive images, font loading, and
  static quality checks.

## Asset and case-study verification (November 4, 2026)

See [the verification record](assets/evidence/portfolio-repair-2026-11-04.md) for
the repaired résumé destinations, source revisions, and missing original captures.

## Local browser smoke

From the repository root, set `CHROME_BIN` to the executable for a locally
installed Chrome or Chromium, then run `node scripts/check-browser-smoke.mjs`
with Node 22 or newer. The script starts a loopback-only server and a disposable
browser profile; it does not contact the live portfolio. It checks 320px, 390px, and
1440px layouts, reduced-motion and static-strip behavior, skip-link focus,
keyboard operation of the portrait slider, project cards, and the contact link
to the founder-workflow section. This does not replace Safari, screen-reader,
Lighthouse, or signed-in CodeHerWay checks.
