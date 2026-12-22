# pramukha.github.io

Personal portfolio of **Pramuk Wijerathne** — AI Architect · Solution Architect · Forward Deployed Engineer.

- Live: https://pramukha.github.io
- Repo: https://github.com/pramukha/pramukha.github.io
- Deploy: GitHub Pages → *Deploy from a branch* → `main` / root

The whole site is **one self-contained `index.html`**: inline CSS and JS, no build step, no frameworks, no npm.

## Files

| File | Purpose |
|---|---|
| `index.html` | The entire site. The hero photo is embedded in it as a base64 data URI, and the favicon is an inline SVG. |
| `og-image.jpg` | 1200×630 social preview image (`og:image` / `twitter:image`). |
| `profile.jpg` | 680×680 source photo. The page doesn't load it; it's the original for re-embedding and the `image` in the JSON-LD. |
| `robots.txt` | Allows all crawlers, names the AI search and assistant bots explicitly, points to the sitemap. |
| `sitemap.xml` | Home page, `resume.pdf` and `llms.txt`. Bump `lastmod` when content changes. |
| `llms.txt` | Plain-text profile for AI agents and recruiter tools: summary, links, experience, projects, skills, certifications, education. Linked from `<head>`. Keep it in step with the data constants. |
| `resume.pdf` | Linked from the hero "Download Resume" button. |
| `assets/about-film.mp4` | 20 s silent loop shown in About in place of the highlights grid (864×1080, H.264, no audio). Made in code; the source and render steps live in `D:\projects\motion-video\PCUB-health-safety\films\github-io`. |
| `assets/govhack-2025-winner.jpg` | GovHack 2025 winner certificate, shown in the viewer when the award card's "View certificate" is clicked. |
| `assets/about-film-poster.jpg` | The film's first frame, used as its poster and fallback image. |
| `assets/software-factory-business.mp4` | 2 min 45 s Software Factory business-case film (1920×1080, H.264, with sound, subtitles burned in), shown full width in the launch spotlight at the top of Projects. Plays only on click; source in `D:\projects\deeplearning\deepagent-loopengineering\linkedin\software-factory\2026-12-08-business-case`. |
| `assets/software-factory-business-poster.jpg` | 1280×720 poster for that film, from the LinkedIn cover image (a real GitHub screen). |

## First-time setup: connect this folder to GitHub

These files were copied from the repo without git history. To turn this folder into a working copy of the repo, run this once from inside `D:\projects\github-io`:

```bash
git init -b main
git remote add origin https://github.com/pramukha/pramukha.github.io.git
git fetch origin
git reset --mixed origin/main   # adopt the repo's history; your files stay as they are
git status                      # should report a clean tree
```

After that, publish with `git add . && git commit -m "..." && git push`. Pages redeploys in about a minute. You can also keep uploading `index.html` through GitHub's web UI.

## Preview locally

Open `index.html` directly in a browser, or serve the folder:

```bash
python -m http.server 8000   # then open http://localhost:8000
```

## Where to edit things

### Content: edit the data, not the markup
Most sections are rendered by JS from constants near the top of the single `<script>` block (search for `/* ============== DATA`):

| Const | Renders |
|---|---|
| `EXP` | Experience timeline (`role, co, loc, per, now, sum, pts[], tech[]`) |
| `PROJ` | Featured projects (`t, org, dt, cat, d, impact, tech[]`, optional `link:{u,l}` for a read-more link, optional `video:{id,t}` for a YouTube video shown as a click-to-play card). Filter buttons come from the unique `cat` values. |
| `SKILLS` | Skill groups (`c` category, `i` SVG path markup for the icon, `s[]` skills) |
| `CERTS` | Certifications & awards (`award:true` gives the amber treatment; optional `u` adds a "View credential" link; optional `img` + `alt` adds a "View certificate" button that opens the image in the `#lightbox` dialog) |
| `ACH` | The 2×2 highlights grid in About (`n` + `suf` gives an animated counter; `txt` shows a static value instead) |
| `EDU` | Education timeline |
| `GEO`, `GEO_ROUTES` | Career globe stops (`n` name, `la`/`lo` degrees, `y` years, `d` one line) and the routes between them as index pairs |
| `POSTS` | Writing section: the Medium build series in series order (`t` title, `s` subtitle, `d` date, `u` URL) |
| `MARQ` | Tech marquee under the hero |
| `ROLES` | Rotating role line in the hero (just below the RENDER block) |

The hero, About paragraphs, affiliations and contact details are plain HTML in `<main>`.

### Plain-HTML copy for crawlers and AI agents
Most AI crawlers and recruiter tools read the raw HTML and do not run JavaScript, so the JS-rendered sections would look empty to them. Each one therefore ships a plain-HTML copy beside its container: `<div class="pre" data-pre="KEY">` for `ach`, `exp`, `proj`, `posts`, `skills`, `certs` and `edu`. A one-line script in `<head>` adds `js` to `<html>`, which hides the copies, and the render script removes them before drawing the real UI, so visitors never see them. Without JS they show as simple readable text, and `.rv` content is shown too.

The copies are generated from the data by `PRE` in the render block, so there is one source of truth. **After editing a data constant:** open the page on localhost or from disk; the console warns for each copy that is out of date. Run `copy(prerender('exp'))` (or the key it names) in DevTools and paste the result over that block's contents.

### Design tokens (top of `<style>`)
Light values live on `:root` and dark values on `[data-theme="dark"]`. Dark is the default, and the toggle saves the choice to `localStorage`.

- Surfaces: `--bg`, `--bg-2` (feature band and footer), `--s1` (cards), `--s2` (pills and insets), `--s3`
- Text: `--fg`, `--fg-2`, `--muted-fg`
- Lines: `--border`, `--border-2`
- Accent: `--primary` (indigo, the single working accent), `--primary-soft`, `--accent` (cyan, used only in the hero gradient phrase and the progress bar), `--ok` (green, for "current" and "available")
- Type scale: `--fs-1` (h1) through `--fs-7` (labels)
- Other: `--radius`, `--radius-sm`, `--shadow`, `--shadow-lg`, `--ring`, `--ease`, `--maxw`

Fonts: **Sora** for headings, **Inter** for body text, **JetBrains Mono** for dates, labels and metadata.

### Motion hooks
| Hook | Effect |
|---|---|
| `.rv` + `style="--d:120ms"` | Scroll reveal with stagger delay |
| `.word` + `--wd` | Hero word-by-word reveal (applied automatically to `#h1` and `#sub`) |
| `.spot` | Cursor spotlight (styled on `.pcard` and `.hcard` only) |
| `.tilt` | Subtle 3D tilt (project cards, certification cards, the About film) |
| `[data-mag]` | Magnetic button (Download Resume only) |
| `.count` + `data-to` | Count-up number |
| `.tl-fill`, `.job.lit` | Timeline line draws and dots light up on scroll |
| `.mesh`, `.grain` | Ambient blobs and film grain |
| `.marq` | Marquee (pauses on hover) |
| `#prog` | Scroll progress bar |
| `#scene` | Hero 3D agent graph: a core, an agent shell and a tool/data shell with messages travelling the edges. Follows the pointer, fades as you scroll past the hero, and centres itself on the portrait. |
| `.photo-wrap` (`--rx`, `--ry`) | Portrait parallax: the frame, photo and "22+" chip sit at different depths and tilt with the pointer. |
| `canvas.solid` | A small rotating wireframe solid in each project banner, picked from the card's `cat` (AI: agent graph or nested solids, Cloud: stacked layers, Payments: gimbal rings). Spins faster on hover. |
| `#globe`, `#cats` | Skills sphere built from the first three skills of each `SKILLS` group. Drag to turn it; clicking a skill, or a category in the index beside it, fills the search box. Click again to clear. |
| `#earth`, `#stops` | Career globe at the top of Experience: dotted land (a packed 2° land mask in the script), a pin per entry in `GEO` and an arc per pair in `GEO_ROUTES`. It tours the stops by itself; drag it or pick a stop from the list. |
| `#wave` | Field of points rolling toward the viewer behind the Contact section. |
| `.cube` | 3D wireframe cube in the page loader (CSS only). |
| `.launch`, `.launch-film`, `.launch-body` | Launch spotlight above the project grid (plain HTML in `#projects`, not a data constant): a full-width 16:9 film over a two-column story that stacks on phones. The film uses native controls, `preload="none"`, and pauses when scrolled out of view. |
| `.yt`, `.yt-frame` | Project video card: a plain link styled as a play panel; on click it is swapped for a `youtube-nocookie.com` player. |
| `.film`, `#film` | About film. The video source loads only when About nears the viewport and pauses off-screen. With reduced motion the video never loads and the highlights grid shows instead; otherwise the grid stays in the page, visually hidden, for screen readers and search. |

All 3D is hand-written canvas 2D with its own projection, in the `/* ============== 3D` block near the end of the script: no WebGL and no libraries. One shared frame loop drives every scene, and each scene stops drawing while it is off-screen or the tab is hidden. Colours are read from the design tokens, so both themes work without extra code.

The `@media (prefers-reduced-motion: reduce)` block at the end of the CSS turns all of this off, and the 3D scenes draw a single still frame instead. Keep it.

## Constraints to keep
1. One file: all CSS and JS stay inline.
2. No new external requests. The only ones today are Google Fonts, `resume.pdf`, the About film and the launch film in `assets/` (same origin; the About film lazy-loads, the launch film loads only on play). Project YouTube videos request nothing until clicked.
3. Keep the photo embedded (base64) and the favicon inline.
4. Accessibility: keep the skip link, ARIA labels, visible focus rings, semantic sections and the reduced-motion block.
5. SEO: keep the OpenGraph and Twitter meta, the JSON-LD graph (`WebSite`, `ProfilePage`, `Person` with employer, occupation, credentials and award), the robots meta and the canonical URL. `og:image` must stay an absolute URL. Update the JSON-LD `hasCredential` list and `dateModified` when certifications change.
7. Agent readability: keep the `.pre` plain-HTML copies in step with the data (see below).
6. Facts (roles, dates, companies, certifications) come from the CV. Wording can be polished, but facts change only on purpose.

### Replacing the hero photo
Encode the new image and swap it into the `<img src="data:image/jpeg;base64,...">` inside `.photo`. Keep it around 680px and a moderate JPEG quality so `index.html` stays near 150 KB.

```bash
# macOS / Linux / Git Bash
base64 -w0 profile.jpg > photo.b64
```
```powershell
# PowerShell
[Convert]::ToBase64String([IO.File]::ReadAllBytes("profile.jpg")) | Set-Content photo.b64
```

## Changelog
- **Dec 2026: new `resume.pdf`.** Replaced with the current general CV (v3), which adds Software Factory and Loopwright.
- **Dec 2026: new CAS demo video.** The CAS-Agentic-RAG project card, its plain-HTML copy and `llms.txt` now link to the live demo at https://youtu.be/1O96QONie74 (was 8MIgP-N5PcA).
- **Dec 2026: agent and search readability.** Plain-HTML copies of experience, projects, writing, skills, certifications, education and the About highlights, so crawlers and AI agents that skip JavaScript can read the whole career (visitors see no change). JSON-LD upgraded from `Person` to a `WebSite` + `ProfilePage` + `Person` graph with employer, occupation, credentials, award, memberships and photo. Added a robots meta, a `<head>` link to `llms.txt`, and new `robots.txt`, `sitemap.xml` and `llms.txt` files. Without JS, scroll-reveal content now shows instead of staying transparent.
- **Dec 2026: figures aligned with `resume.pdf`.** 22+ years (was 20+) and, for CAS, 177K+ incident cases across 345 categories (was 150K+ and 350+), in the hero, About highlights, Experience, Projects, meta tags, JSON-LD, `llms.txt` and the `og-image.jpg` share card.
- **Dec 2026: Software Factory business case.** The spotlight now shows the 2 min 45 s business-case film from the 8 Dec LinkedIn post, full width, with the story rewritten around what the factory saves (about 11 hours to just over 1 by our estimate), the live Jira loop and the first 16 days (277 PRs, 19 releases). Links to the new post and the Nov launch post; the old square launch film was removed.
- **Nov 2026: Software Factory launch and project videos.** New spotlight at the top of Selected Work with the 72 s launch film, a summary of how the factory works, the 22 to 30 Nov figures (202 PRs, 10 releases, 1,700+ tests, 10 self-built PRs) and a link to the LinkedIn post. Click-to-play YouTube demos on the CAS-Agentic-RAG card ("Crash Analysis System: Agentic RAG") and the Multi-Agent Customer Service Chatbot card (govChatAI).
- **Nov 2026: certification.** Added Governing AI Agents with Databricks (DeepLearning.AI, Nov 2026) with a link to the credential, and credential links on Loop Engineering with LangChain Deep Agents, Agent Skills with Anthropic, Agentic AI Certification, Building Live Voice Agents with Google's ADK and Build AI Apps with MCP Server. The GovHack 2025 award card opens its certificate in a viewer over the page (`assets/govhack-2025-winner.jpg`, loaded on click). `CERTS` entries can now carry an optional `u` link.
- **Nov 2026: 3D layer.** Hero agent graph behind the portrait, portrait depth parallax, wireframe solids in the project banners, a draggable skills sphere with a category index that drives the search, a 3D loader cube, and cards that tip up into place on scroll. Then a second pass: a career globe in Experience with the four countries and the routes between them, a point field behind Contact, the hero graph pulling toward the viewer on scroll, and tilt on certification cards and the About film. If `assets/` is not beside the page, About now falls back to the highlights grid in place of an empty frame. Also fixed the doubled border on the skills search box, a stray closing tag in About, and category searches hiding every pill in the matching card. No content or facts changed; still one file with no new requests.
- **Oct 2026: Medium.** Medium icon in the hero socials. New 04 Writing section listing the CAS-RAG build series (later sections renumbered 05 to 08, Writing added to the navs). The CAS-Agentic-RAG card now states measured results (F1 0.42 to 0.63, then +5% from classifier priors), links to the series and lists DeBERTa-v3, fastapi-mcp and text-embedding-3-large. Three new Inov8 bullets from the posts. "150K+ datasets" now reads "150K+ incident cases" in the bullets, the About highlight and the film.
- **Oct 2026: About film.** A 20 s silent loop walks the career line (2004 Sri Lanka, 2014 Singapore, 2025 Wellington, GovHack 2025) and ends on the name card. It replaces the highlights grid on screen; the grid remains for reduced motion and assistive tech.
- **Sep 2026: design refresh.** Name-first hero with a rotating role line (the old typewriter line was empty). Fixed the stat-counter sizing bug. Folded Achievements into the About highlights grid. Numbered, left-aligned section headers. Three-tier surfaces in place of glass. Indigo-led palette. Fluid type scale. Experience dates moved into their own column. Removed decorative idle motion.
