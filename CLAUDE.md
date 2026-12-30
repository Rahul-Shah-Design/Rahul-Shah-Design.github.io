# CLAUDE.md — Rahul Shah Vibe Coded Portfolio

This repo is a GitHub Pages site with two halves: a **design portfolio** at the root, and a
collection of small tools and experiments vibe coded with Claude Code under `ClaudeProjects/`.

The root `index.html` is the design portfolio — case studies, craft polaroids, résumé. The
vibe-coded projects have their own index at `ClaudeProjects/index.html`, which is deliberately
**not linked from anywhere**; it is reachable only by typing the URL.

## Repo Structure

```
/
├── index.html                  ← Design portfolio (the page people are sent to)
├── assets/                     ← Images, résumé and Lottie bundle for the root page
├── CLAUDE.md                   ← This file
├── .claude/skills/tailor-portfolio/ ← Skill for building a new employer page from a job posting
├── tools/build-artifact.py     ← Builds a CSP-safe Artifact preview of any page
├── tools/build-resume.py       ← Renders a folder's resume.docx into resume.pdf + resume.png
├── modern-classroom-project/   ← Employer-tailored variant of the root page
├── wayfinder/                  ← Wayfinder pitch, restyled in Wayfinder's own brand
├── wayfinder-classic/          ← The earlier Wayfinder pitch in the portfolio's own style
├── codepath/                   ← CodePath pitch (Senior Product Designer)
├── playlab/                    ← Playlab pitch, restyled in Playlab's own brand
├── playlab-classic/            ← The earlier Playlab pitch in the portfolio's own style
├── dreambox/                   ← DreamBox pitch, in a DreamBox-inspired palette
├── parentsquare/               ← ParentSquare pitch, in a ParentSquare-inspired palette
├── collegeboard/               ← College Board pitch (Onboard team), portfolio style
├── panorama/                   ← Panorama Education pitch, in a Panorama-inspired palette
├── wikimedia/                  ← Wikimedia Foundation pitch (Reader Growth), styled as a Wikipedia article
├── opensesame/                 ← OpenSesame pitch (workplace learning), restyled in OpenSesame's own brand
└── ClaudeProjects/
    ├── index.html              ← Unlinked card grid of the vibe-coded projects
    ├── BudgetTracker/
    │   ├── budget-tracker.html
    │   └── CLAUDE.md
    ├── WadaPalette/
    │   ├── wada-palette.html
    │   └── CLAUDE.md
    └── User State Map/
        ├── state-map.html
        └── process-states.py
```

## How to Add a New Project

1. **Create a folder** inside `ClaudeProjects/` named after the project (PascalCase, no spaces preferred).
2. **Build the project** inside that folder. Single-file HTML apps are the default — no build step, no npm, just a `.html` file that opens in the browser.
3. **Add a card** to `ClaudeProjects/index.html` inside the `<main class="projects">` section — *not*
   to the root `index.html`, which is the design portfolio. `href`s there are relative to
   `ClaudeProjects/`, so a card points at `BudgetTracker/budget-tracker.html`, not
   `ClaudeProjects/BudgetTracker/...`. Copy an existing card and update:
   - `href` — path to the project's HTML file
   - `--card-accent` — a hex color for the top border hover accent
   - `card-icon` — an emoji that fits the project
   - `card-title` — short project name
   - `card-tag` — one-word category label (e.g. Finance, Visualization, Tool, Game)
   - `card-desc` — 1–2 sentence description of what it does
4. **Add a `CLAUDE.md`** inside the project folder documenting its architecture (see the BudgetTracker one as a reference).

## Project Conventions

- **Single-file HTML** is the default. Put CSS in `<style>` and JS in `<script>` in the same `.html` file.
- **No build tools.** No npm, no bundler, no framework. Vanilla JS only unless there is a strong reason to use a CDN library.
- **CDN libraries** are fine (Chart.js, D3, Leaflet, etc.) — load them from a CDN in `<script src>`.
- **Dark theme** with CSS variables is preferred to match the portfolio aesthetic, but light-themed projects are fine too.
- **localStorage** for persistence where needed — keep the key namespaced to the project (e.g. `'bgt3'` for budget tracker).
- **Mobile-friendly** — use `<meta name="viewport">` and make layouts responsive.

## Existing Projects

| Project | Folder | Description |
|---|---|---|
| Budget Tracker | `ClaudeProjects/BudgetTracker/` | Single-file budgeting SPA with paycheck calculator and YTD dashboard |
| User State Map | `ClaudeProjects/User State Map/` | Interactive US map of college destination flows by state |
| Atlas Run | `ClaudeProjects/atlas-run/` | Geography quiz game — pick/find/type countries on an interactive D3 world map |
| Wada Palette | `ClaudeProjects/WadaPalette/` | Explorer for Sanzo Wada's color combinations, with locks, shades, skin tone and a wardrobe/outfit mode |
| Card Games | `ClaudeProjects/CardGames/` | Solo Scoundrel and solo Regicide, the pass-the-phone team game Twelve Crowns, and a boss tracker for real cards; installable to a phone home screen |
| Spectrum Dial | `ClaudeProjects/SpectrumDial/` | Landscape-only party guessing dial: spin a hidden target, re-roll spectrum cards, drag the needle, reveal and score |

## Chiron Session Replay (root page)

The Chiron card on the root `index.html` is a 7-slide replay of one tutoring session rather
than a screenshot slideshow. It opens on the diagnose-and-build chat, whose narration introduces Chiron, then the loop diagram. (A
first slide showing a full screenshot of the session was dropped as too busy; its `shot` slide
type, `rpShot` and `chiron-replay-session.webp` are kept so it can come back.) **All of its copy lives in the `replays` object in the page
script**: slide names, narration, chat messages, the token machine's table, card rounds. Edit
it there; the `rp*` render functions below it only handle layout. Each slide's `narration` is
Rahul's speech bubble, plain text, shown with the same talker and bubble as the other cases. In
the slide copy, `**text**` is bold and `==text==` gets the soft highlighter.

- Styles are the `CHIRON REPLAY` block, scoped to `.replay` with `rp-` class names, built on
  the site tokens. Its window is fixed at 540px tall and every slide must fit it without
  scrolling at 1440 and 1024 wide; recheck both after copy changes.
- Slide 1 folds the opening questions and the build into one: the chat on the left, a tall
  crop of the Module 1 page on the right (`chiron-replay-module.webp`, `tall: true`), faded out
  at the bottom.
- Slide 3 is the next-token machine as Chiron built it in Module 1: the module's own markup,
  wording, dark theme and fonts (Atkinson Hyperlegible, Bricolage Grotesque), scoped under
  `.rp-mod` inside a dark Module 1 frame. Its logic is the module's, with the token table's
  grammar fixed so every path reads as a sentence (no "a leaf disks", "float leaf in" or
  "count bubbles form"; see the comment in the data). The run list shows the latest 2 runs so
  the panel fits the window.
- The window is its own warm tray (`--rp-tray`, no grid), so it reads as a panel on the card
  rather than a hole to the page; cards inside it are solid white. `--ink-faint` is darkened
  inside it to keep 4.5:1. Side notes
  (`.rp-hand`, the loop diagram's notes) use Inter in pen blue, not Rock Salt, for legibility.
- Each slide plays in: `RP_ENTER` in the script lists which pieces enter and when. Chat slides
  run on a conversation's rhythm (teacher fast, Chiron after a longer beat: thinking, then
  reply). The first slide waits until the card is on screen; reduced motion shows it all at once.
- Images are `assets/chiron-replay-*.webp`. The knowledge check and the Module 1 page were
  captured at 2x from the module's own HTML in its dark scheme (the module crop at 440px wide so
  its text stays legible in the half-width column).
- The scribble track chains copies of its 6-stroke Lottie when a slideshow has more than 6
  slides; `buildExtendedScribble` handles it.
- Every employer page carries the same replay, with its own copies of the `chiron-replay-*.webp`
  images in its folder. The portfolio-style pages (`modern-classroom-project/`, `wayfinder-classic/`,
  `codepath/`, `playlab-classic/`, `collegeboard/`) use the root page's block as is. `playlab/`, `wayfinder/`, `dreambox/`, `parentsquare/`, `panorama/` `wikimedia/` and `opensesame/` use
  it too, followed by a short brand bridge (`CHIRON REPLAY: PLAYLAB BRAND` / `WAYFINDER BRAND` / `DREAMBOX BRAND` / `PARENTSQUARE BRAND` / `PANORAMA BRAND` / `WIKIMEDIA BRAND` / `OPENSESAME BRAND`)
  that maps the root tokens and fonts onto the brand, swaps the scribble for the brand's progress
  segments, and trims the window's padding so the slides still fit. A copy or layout change to
  the replay has to be made in all thirteen pages.

## Employer-Specific Portfolio Pages

To build a new one from a job posting, use the `tailor-portfolio` skill
(`.claude/skills/tailor-portfolio/`); its `references/facts.md` lists the facts copy may use and
the corrections Rahul has already made. Keep it current when a page or résumé gains a new fact.

Some pages are tailored portfolios built for a specific job application, not general vibe-coded projects. These live at the **repo root** (not under `ClaudeProjects/`) so the URL is short and memorable, e.g. `rahul-shah-design.github.io/modern-classroom-project`.

- **Folder name** = URL slug, kebab-case, named after the employer/role (e.g. `modern-classroom-project/`).
- **`index.html`** inside that folder is the page — GitHub Pages serves folder/`index.html` at `/folder-name`.
- These are for direct-link sharing with a specific employer, not general browsing, so nothing links to them.
- Single-file HTML convention still applies (inline CSS/JS, no build step).

| Page | Folder | Built for |
|---|---|---|
| Modern Classrooms Project pitch | `modern-classroom-project/` | Application to Modern Classrooms Project |
| Wayfinder pitch | `wayfinder/` | Application to Wayfinder (Senior Product Designer). Restyled in Wayfinder's own brand: Forest/Sun Pop, Poppins + Lora + Londrina Solid, topo textures, no doodles or drawing toolbar |
| Wayfinder pitch, classic | `wayfinder-classic/` | The earlier version in the portfolio's own graph-paper style, kept for reference |
| CodePath pitch | `codepath/` | Application to CodePath (first Senior Product Designer). Portfolio style; cases reordered onboarding → Chiron → staff tools → design system |
| Playlab pitch | `playlab/` | Application to Playlab (Senior Product Designer). Restyled in Playlab's own brand: cream/mist bands, cyan hero with a cut-paper collage holding a team-page portrait card (`rahul-team.webp`, greyscale until hovered), Inter Tight standing in for Neue Haas Grotesk, Ink buttons at a 4px radius, pink graph-paper panel, a "How I made this page" section with a screenshot of the moodboard session, ruled-paper résumé band, no doodles or drawing toolbar. Copy angled at building with AI and educators as makers; cases ordered Chiron → educator tools → onboarding → other disciplines |
| Playlab pitch, classic | `playlab-classic/` | The earlier version in the portfolio's own graph-paper style, kept for reference |
| DreamBox pitch | `dreambox/` | Application to DreamBox / Discovery Education (Product Designer, student-facing K–8 math). DreamBox-inspired palette pulled from dreambox.com (navy, blue, lime, sky, sun; green and orange decorative only), Fredoka + Nunito standing in for Mikado/Proxima, a blocks hero (sky flat, lime rod, loose units, a purple Z and a pink upside-down T where the portrait was, each cell one square of the flat's grid and sharing its tilt; `rahul-team.webp` is no longer used here) with a "Prepared for" lockup of DreamBox's logo (`dreambox-logo.webp`, from dreambox.com). The motion reel opens on the onboarding section icons (`icon-animation-loop.gif`, My Profile / Plan Your Future / Match with Colleges / Match with Scholarships), then the nav bar and the module-launch rocket. Order: motion reel → onboarding → Encourage for Educators → Chiron → accessibility + React Native → process → résumé preview. The replay's user bubbles are cream on the sky tray, not blue on blue, and its `play()` holds the window's overflow until entrances land (the rise-in otherwise flashed a scrollbar). Visible `.todo` flags mark placeholders and open questions; clear them all before sharing |
| ParentSquare pitch | `parentsquare/` | Application to ParentSquare (Senior Product Designer, family and educator communications). Built from the DreamBox page, restyled from parentsquare.com's theme CSS: its petal palette (green, blue, orange, pink, purple, each with a pale tint) on white, black headings at weight 500 with Figtree standing in for Atyp BL (Adobe Fonts), Inter body, forest buttons with light-green text at an 11px radius, and the homepage's pastel tiles with rounded-square dots (the "At a glance" list, section labels, process steps). Each section takes one petal color through `--well` and `--dot`. The hero follows Wayfinder's layout on plain white: headline beside an "At a glance" card, intro line below (a translated class-post stack and then DreamBox's blocks were tried and cut). Copy names students and educators only: Rahul hasn't designed for parents; the "Prepared for" lockup uses ParentSquare's own logo (`parentsquare-logo.svg`, the four-petal mark and wordmark, from parentsquare.com). No motion reel. Order: onboarding (framed as problem first → measured result) → Encourage for Educators → Chiron (a Claude Skill; the design problem is giving the learner exactly what they need in the moment) → accessibility, cross-platform, built for everyone → how I work (problem first, research, crit + design system + mentoring, AI) → résumé. No translation/RTL or family copy: Rahul has no multilingual work to cite and found it too on the nose. No `.todo` flags remain; mentoring is the RIT UX club, in the "Crit, craft and mentoring" card |

| College Board pitch | `collegeboard/` | Application to College Board (Senior Product Designer, Onboard team: provisioning, sign-in, activation). Built from the CodePath page in the portfolio's own graph-paper style (Rahul chose his own branding over a College Board palette); the "Prepared for" lockup is College Board's acorn wordmark (`collegeboard-logo.png`, captured from collegeboard.org's header and recoloured to the page ink). The posting asks for a portfolio showing *leading design research*, so the onboarding narration is framed research first (classroom sessions → the real drop-off → Encoura's first A/B test); Rahul kept the CodePath titles at their original length. Order: onboarding → Encourage for Educators → Chiron → design system, data and craft |
| Panorama pitch | `panorama/` | Application to Panorama Education (Lead Product Designer: educator-facing student data, AI-native features, design system, data viz, WCAG 2.2 AA). Built from the Playlab page (AI first) and restyled in a Panorama-inspired palette pulled from panoramaed.com's stylesheets: ink `#111`, cream/sand bands, pale mint, greens `#5FCB73`/`#1FAA4A` as fills only (the deep green is 3:1 on white), Platypi (their own serif, on Google Fonts) for headings and Nunito Sans standing in for Proxima Nova; cards take their one-big-corner shape (`0 40px 0 0`). Hero follows ParentSquare's layout (headline beside an "At a glance" card); the "Prepared for" lockup is Panorama's header SVG (`panorama-logo.svg`) unmodified. Playlab's collage, portrait and "How I made this page" were cut. Rahul hasn't shipped AI at Encoura, so Chiron leads as where he learned to design with AI. Order: Chiron → Encourage for Educators → Data (Data Jams, explaining statistics such as Simpson's paradox, salary and college population views, Pendo over MCP) → onboarding → how I work (design system, accessibility, AI in process, crit and mentoring) → résumé. A `.todo` flag in the Data section asks for the salary/college population views' audience and screenshots; clear it before sharing |
| Wikimedia Foundation pitch | `wikimedia/` | Application to the Wikimedia Foundation (Senior UX Designer, Product Design team working with Reader Growth: learning and engagement for new and casual Wikipedia readers). Rahul chose the College Board page as the base; it is built on ParentSquare's branded skeleton carrying College Board's research-first angle. First restyled as the Foundation's marketing site, then, at Rahul's request, as a **Wikipedia article** in the Vector 2022 skin with Codex tokens: #202122 text, #36c links with no underline until hover/focus (#6a60b0 visited), system sans for text and Linux Libertine/Georgia for headings (no web fonts), a sticky "Contents" rail that marks the section in view (hidden below 1200px), Article/Talk and Read/View history tabs (Talk goes to Contact, View history to the résumé), a biography infobox, italic hatnotes for each case's status, thumb-frame slideshows with Codex icon buttons, and a See also list. The header sets his name like the wordmark (serif small caps, tagline "Learning-focused product designer"); it does not use Wikipedia's logo or "free encyclopedia" line, so the page reads as his, styled after Wikipedia. The onboarding GIF slide is the close-up of the section-complete icons (`icon-animation-loop.gif` from `dreambox/`, fitted whole into the frame on its near-white ground), not the browser recording. The "Prepared for" lockup is the Foundation's horizontal logo (`wikimedia-logo.svg`, from its site header, viewBox added), where Wikipedia puts its language button. The lead is third person, like a Wikipedia biography; the cases stay in his voice. **Links go to real Wikipedia articles** (class `wl`, checked to exist via the API) on key nouns and on the UX and instructional-design terms he uses (chunking, cognitive load, progress bar, A/B testing, Socratic method, zone of proximal development, formative assessment, misconception, faceted search, call to action, WCAG, screen reader, React Native); each opens in a new tab with a hidden "(Wikipedia, opens in new tab)". Micro-interaction, empty state and Storybook have no article and stay unlinked. Paragraphs with links can't carry `data-flatten` (it would hide the links from screen readers), so none do. Order: lead + infobox → onboarding → Chiron → Encourage for Educators → design system, accessibility, React Native and a short "Working with teams" list (crit and RIT UX club mentoring, Data Jams, working with developers) → See also → résumé → contact. "How I work" was cut at Rahul's request. Onboarding narration says "our classroom research found", not "we watched". No claims about readers, languages or Free Knowledge communities |
| OpenSesame pitch | `opensesame/` | Application to OpenSesame (Senior Product Designer: owns a product area, prototypes in Claude, contributes to the design system; workplace training marketplace). Built from the Panorama page and restyled in OpenSesame's own brand from opensesame.com's stylesheet: white ground, Poppins at 500 with tight tracking, pill buttons, `#F28132` orange as a fill with black text (white on it is 2.6:1), their hover orange `#A33F1B` for orange text, peach `#FEF6F0` bands, deep green `#1D3832` panels and footer, a dot grid behind the grey panel. The hero card borrows their curation-assistant panel (greeting, white pills, notched corner); every pill is a real link to a case, not a fake chat input. No highlighter, so no `data-flatten`. "Prepared for" logo is their header SVG (`opensesame-logo.svg`), unmodified. Order: Chiron → AI in my design process (prototyping, Pendo over MCP, the tailoring skill and build scripts as a repeatable workflow, Data Jams) → onboarding → Encourage for Educators → design systems and craft → résumé. Onboarding's chip reads "A/B tested" because "Shipping Fall 2026" had passed. No claims about workplace or enterprise learners |

`wayfinder2/` is only a redirect to `/wayfinder`: the branded page lived there while it was compared
with the original, and those links were shared.

The root `index.html` and the employer pages (`modern-classroom-project/`, `wayfinder-classic/`, `codepath/`, `playlab-classic/`, `collegeboard/`) share a design: the root page is the
general-audience version, the employer page is that same page with a "Prepared for" logo lockup and
copy angled at one role. Their headings are Atkinson Hyperlegible Next at 650 (the only weight loaded), over
Inter body text; it replaced Fraunces, which read as AI-made, so don't bring that back. `wayfinder/` and `playlab/` are the exceptions: same content and scripts, but restyled
wholesale in the employer's own brand. They are **separate files with separate asset copies** — the root page reads
from `assets/`, the employer page from its own folder — so retargeting copy for one employer can never
silently rewrite the page everyone else sees. The cost is that a swapped image (a new résumé, a new
screenshot) has to be dropped in every copy; check the other folders whenever you replace an asset.

## Résumés

Each page folder has its own résumé, so one employer's version can be tailored without touching
the others. **The `.docx` is the source; edit it, never the PDF.**

| File | What it is |
|---|---|
| `resume.docx` | Source, exported from Rahul's Google Doc. Edit this. |
| `resume.pdf` | The download link. Generated. |
| `resume.png` | The image shown on the page (1836×2376). Generated. |

`assets/resume.docx` is the general master. `wayfinder/resume.docx` is tailored for Wayfinder
(`wayfinder-classic/` holds the earlier copy of it). `codepath/resume.docx` is tailored for CodePath (built from the Wayfinder copy: design system first, flows and IA in the summary).
`playlab/resume.docx` is tailored for Playlab (built from the CodePath copy: AI prototyping leads the Encoura bullets, AI first in Skills); `playlab-classic/` holds a copy of it.
`dreambox/resume.docx` is tailored for DreamBox (built from the CodePath copy: onboarding with chunking and micro-interactions leads the Encoura bullets, Storybook/Chromatic UI review on the design system, interaction design and accessibility first in Skills).
`parentsquare/resume.docx` is tailored for ParentSquare (the Wayfinder copy as is, which Rahul prefers to the more heavily tailored versions, with the link changed to its page and the contact line centred).
`collegeboard/resume.docx` is the ParentSquare copy with the link changed to `/collegeboard`.
`panorama/resume.docx` is tailored for Panorama (built from the College Board copy: AI prototyping, Data Jams and a design system bullet lead the Encoura bullets, Research & Data in Skills with Statistics and Data Visualization; the Chiron mastery-gating and "maintaining completion" lines corrected).
`wikimedia/resume.docx` is the College Board copy with the link changed to `/wikimedia` and only two lines corrected in his own wording: the Chiron bullet "finds where a learner is stuck" instead of gating on mastery, and onboarding "holding completion near 84%" instead of "maintaining completion rates". A more heavily rewritten version was built first and Rahul rejected it as overbaked.
`opensesame/resume.docx` is the Wikimedia copy with only the link changed to `/opensesame`.
`modern-classroom-project/resume.docx` is a copy of the root master, not yet tailored.

**A tailored résumé shows and links its own page.** The header's site link in `playlab/resume.docx`
reads `rahulshah.design/playlab` and points to `https://rahulshah.design/playlab`, so whoever opens
the PDF lands on the version made for them; only the master in `assets/` uses the bare domain. When
you copy a résumé into a new folder, change both the header run in `word/document.xml` and the
hyperlink `Target` in `word/_rels/document.xml.rels`. `tools/build-resume.py` checks this and
refuses to build a résumé whose link doesn't match its folder. As of November 2026 `playlab/`,
`dreambox/`, `parentsquare/`, `collegeboard/`, `panorama/`, `wikimedia/` and `opensesame/` follow it; `wayfinder/`, `wayfinder-classic/`, `codepath/`, `playlab-classic/` and
`modern-classroom-project/` still show the bare domain and need the fix before their next rebuild.

**The header is centred.** The name, contact line and summary each sit on the page's centre line:
`<w:jc w:val="center"/>` and no left, right or first-line indent. Don't fake it with a left
indent tuned to one URL; a longer `/slug` then pushes the line off centre, which is how
`codepath/` ended up 32pt right and `playlab/` 11pt. `tools/build-resume.py` measures the three
lines on the rendered PDF and refuses anything more than 3pt off; `codepath/` and `playlab/` (and
the copies built from them) need the fix before their next rebuild.

Edit `word/document.xml` inside the `.docx` (unzip, edit, re-zip; no pretty-printing), then:

```
apt-get install -y --no-install-recommends libreoffice-writer poppler-utils   # not preinstalled
python3 tools/build-resume.py wayfinder
```

The script writes a tagged PDF and the PNG, and refuses to write a résumé that isn't one page.
Fit it by tightening paragraph spacing (`w:spacing` before/after) or copy, not by shrinking type.
The container has no Arial, so LibreOffice renders in the metric-identical Liberation Sans; for
exact Google Docs output, upload the `.docx` to Google Docs and export the PDF from there.

## Previewing a Page as a Claude Artifact

Design iteration happens in a Claude Artifact, which previews far faster than
waiting on a Pages deploy. An Artifact renders under a CSP that blocks **every**
external host, so it cannot use relative image paths or the Google Fonts `<link>`
that the deployed page relies on.

**Never hand-maintain a second copy for this.** That copy drifts, and the drift is
invisible until it is published — a swapped asset breaks only in the Artifact, and
missing `@font-face` rules silently fall back to Georgia, so design decisions get
made against type the live page never uses. Both happened before this was automated.

Generate it instead:

```
python3 tools/build-artifact.py                    # -> build/<page>.artifact.html
python3 tools/build-artifact.py --page some-dir --out /tmp/x.html
python3 tools/build-artifact.py --page . --out build/portfolio.artifact.html   # the root page
```

The script treats `<page>/index.html` as the single source of truth and inlines
every font, image, script and PDF as a `data:` URI, then **verifies** the result —
it refuses to write a file that still holds an external URL, an un-inlined local
asset (in markup *or* in a JS array), or leftover `<html>`/`<body>` scaffolding.

Consequences for page code:

- Write the page for **deployment**: relative paths, normal `<link>` to Google Fonts.
- Any logic that inspects an asset URL must accept both forms, since the build
  turns `"x.gif"` into `"data:image/gif;base64,…"`. Match on
  `/(?:\.gif$|^data:image\/gif)/i`, not on the extension alone.
- `build/` and `.artifact-cache/` are gitignored. Fonts are cached on first run so
  later builds need no network; the build is byte-for-byte reproducible.

## Analytics

The root page and the employer pages load **GoatCounter** (cookieless, so no consent banner)
from one tag just before `</body>`, reporting to `https://rahulshah.goatcounter.com`. Each path
is counted separately, so a visit to `/wayfinder` shows up as its own row. Give any new page
the same tag, comment line included: `tools/build-artifact.py` matches that comment to strip
the tag from Artifact previews, which would otherwise fail verification on the external script.

## Accessibility Conventions (root page and employer pages)

The portfolio pages were audited against WCAG 2.1 AA in September 2026; `ACCESSIBILITY.md`
holds the audit record and the open items. Keep these conventions when editing them:

- **Landmarks and headings.** `<header>` (top bar), one `<main id="main">`, `<footer>`. Every
  `<section>` gets `aria-labelledby` pointing at its heading. Case-study titles are `h2`;
  do not skip heading levels.
- **Skip link** is the first tab stop and targets `#main`. Keep it first in `<body>`.
- **Anything that updates in place is a live region.** The "Slide X of N" caption and the
  commentary bubble carry `aria-live="polite" aria-atomic="true"`. Short status messages
  (animation pause/play) go through `announce()`, which writes to the hidden `#sr-status`
  region. Only write text that actually changed, or it gets re-announced.
- **Styled inline text gets `data-flatten`.** VoiceOver reads a block that contains `<em>`
  or a highlight `<span>` twice, the second time as "N items". Any heading or paragraph
  with inline styling carries `data-flatten`; a small script hides the styled markup from
  assistive tech and adds a hidden single-text-node twin built from the DOM, so the spoken
  copy never drifts from the visible copy. The hero `h1` and `.hero-sub` use it.
- **Prefer hidden text over ARIA groups.** VoiceOver makes users "interact" into a
  `role="group"`, which reads as getting stuck. The speech bubble is introduced by a
  visually hidden "Rahul says:" span instead.
- **Slideshows** are `role="region" aria-roledescription="carousel"` with an `aria-label`.
  Prev/Next use `aria-disabled` at the ends (never `disabled`, which would drop focus).
  Left/Right arrow keys navigate anywhere inside the region.
- **Enlargeable images** are `<img>` inside a real `<button class="zoom-btn">`; the button's
  `aria-label` is updated in `render()` alongside the alt. The lightbox is `role="dialog"
  aria-modal="true"`, makes the rest of the page `inert`, traps Tab, and returns focus on close.
- **Animated GIFs need a still.** Every GIF has a first-frame poster (`*-poster.webp`, made by
  drawing the GIF onto a canvas) and a "Pause animation" button. One page-wide preference
  drives all of them and starts paused under `prefers-reduced-motion`. The Lottie scribble
  jumps to its end state under reduced motion instead of drawing in.
- **Contrast.** Text needs 4.5:1; UI state indicators need 3:1. `--ink-faint` is the
  lightest text colour allowed on paper or the grid. The doodle toolbar's pressed state is
  carried by the `--pen` border, not the tint.
- **Links that open a new tab** carry a visually hidden " (opens in new tab)" span. Arrow
  glyphs that decorate a link are `aria-hidden`.
- **The doodle toolbar is deliberately invisible to assistive tech** (`aria-hidden` plus
  `tabindex="-1"` on its buttons). Freehand drawing is pointer-only by nature (the WCAG 2.1.1
  path-dependent exception), so a screen-reader or keyboard user could reach the buttons but
  never use what they switch on; VoiceOver testing showed it as a dead end. Keep it that way.

## GitHub Pages

This site is served via GitHub Pages from the `main` branch root. The portfolio is live at:
`https://rahulshah.design` (custom domain via `CNAME`; `rahul-shah-design.github.io` redirects there)

When working on a new project, develop on a `claude/...` branch and merge to `main` to deploy.

`_config.yml` keeps working files in the repo but off the site: `CLAUDE.md` files, `README.md`,
`ACCESSIBILITY.md`, `chiron-stress-test/` and `tools/` are excluded (and Jekyll skips dot-folders
such as `.claude/` on its own). They stay readable on GitHub while the repo is public. Add any new
notes file or project `CLAUDE.md` to the list.
