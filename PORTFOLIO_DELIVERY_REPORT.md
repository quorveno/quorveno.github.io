# Portfolio Delivery Report

**Delivered:** 28 November 2026  
**Location:** `D:\profolio`  
**Production output:** `D:\profolio\dist`  
**Live deployment:** not performed. No account login, upload, DNS change or publish action was made.

---

## 1. What was built

A static, single-page developer portfolio with:

- Full-viewport, edge-to-edge layout with proximity scroll snapping between sections on the home page.
- New palette: near-black background (`#020203`) with milky-neon text and details (`#fffaf0`, cream and warm amber). Reduced-motion users get snapping disabled.
- Animated hero orbit, scroll reveals, hover micro-interactions and a clickable architecture playground.
- Five flagship cards: four audited case studies reached through hash routes (`#/case/<id>`) plus one verified-live-only NEXDIGI card with a direct demo link and no claimed case study.
- AXON Desktop and AXON Distributed Platform were confirmed by the user to be the same project; their evidence is merged into one AXON Desktop case study.
- A compact “Also built” list for eight additional audited projects.
- Project search across names, technologies and case-study stacks, with `/` to focus and `Esc` to clear.
- Smart related-project suggestions based on shared technologies and domain.
- A “Copy case link” action on every case study.
- A “Live demos and source” hub listing twelve external URLs: eleven fetched and checked links plus the user-supplied LinkedIn profile, which LinkedIn wraps in an auth wall for anonymous visitors. NEXDIGI, the Steadfast dashboard, NEXORA features and the NEXSTUDIO studio under NEXPLAY are all included.
- English default with a professional Arabic toggle, including RTL layout and Arabic case-study copy.
- Web Audio API interface sounds: short synthesized tones, on by default, persisted in `localStorage`, can be muted at any time, no sound on page load, AudioContext created only after a real user gesture.
- Quiet looping background music from the supplied `Deep Warm Drone` WAV, at 12% volume, with a separate mute/unmute button in the top bar and the choice persisted in `localStorage`. Autoplay is attempted; if the browser blocks it, playback starts on the first click/key/touch.
- A short opening sequence on first entry in a browser session, paired with the supplied `Awakening` WAV at 45% volume. The cue lives outside the overlay, so skipping does not cut it; if autoplay is blocked, the intro waits for a click and shows a hint instead of finishing silently. It animates for about 2.9 seconds, locks background scroll, and respects reduced-motion settings.
- Desktop fullscreen: the standard Fullscreen API is requested on load, retried on the first real click/key/touch where browsers require a gesture, and a top-bar button toggles it back off.
- Smart cursor: on fine-pointer devices the native pointer is replaced by a small dot and a contextual ring. The ring enlarges and shows a localized action label (`OPEN`, `VIEW`, `PRESS`, `TYPE`, `COPY`, `SOUND`, `FULL`, `SCROLL` and their Arabic equivalents); it shrinks while pressed. Touch, coarse-pointer and reduced-motion users keep native behavior.
- Scroll cue: the stray 1 px dash beside “Scroll to discover” was replaced by a compact circular down-arrow indicator with a gentle bob, a clear hover state and a reduced-motion static fallback.
- Page scrollbar: the native bar is now a slim 10 px floating pill with a transparent track, warm cream thumb and amber hover, using `scrollbar-gutter: stable` so layout does not shift. It remains draggable and keyboard/wheel/touch scrolling is unchanged; Firefox gets the matching `scrollbar-width: thin` / `scrollbar-color` treatment.
- CV-backed profile details: the supplied CV provided the confirmed name, role, Cairo location, public email, Web3 skill group, two freelance roles with dates, education and spoken languages. The phone number was intentionally not published.
- Evidence-first writing: architecture decisions, honest test status, verified links only, no invented users, metrics, seniority beyond the CV, or screenshots.
- SEO metadata, Open Graph / Twitter card tags, canonical tag, `robots.txt`, `sitemap.xml`, favicon, skip link and keyboard-accessible controls.

### Project logos and demo labels

Every rendered logo is the actual favicon/tab icon where one exists, otherwise a real mark taken from the project's own source or from a live page verified during the audit. Nothing is a generated monogram.

| Project | Logo source |
|---|---|
| Steadfast | `src/app/favicon.ico` from the local project, converted to PNG; the favicon is dark-on-transparent, so it is shown on a cream tile to stay visible on the near-black UI |
| AXON Desktop | `buildResources/icon.ico`, the app/tab icon, converted to PNG; the merged distributed control-plane evidence adds the `Sidebar.tsx` / `.brand-mark` mark to the case study |
| NEXPLAY | `src/app/favicon.ico` from the local project, converted to PNG; the favicon is dark-on-transparent, so it is shown on a cream tile. Also used for the live NEXSTUDIO hub entry |
| NEXORA | Live site `/icon.svg` tab icon — byte-identical to `src/app/icon.svg` |
| Sonora | iOS `AppIcon.appiconset` PNG from the local Flutter project |
| Marketo AI | Gradient tile + Lucide `Sparkles` glyph from `Layout.jsx` (no favicon found) |
| ORBIX | `OrbixMark` from `src/components/brand/logo.tsx` (no favicon found) |
| Smart Tutor | Inline shield/check SVG from the published docs page; no favicon file is served |
| SAKK Web3 | `.brand .mark` from `frontend/index.html` with brass tokens (no favicon found) |
| Lumina | The live site's inline data-URI favicon, extracted exactly |
| Project Genesis | `◈` brand glyph from the local dashboard with its teal token (no favicon found) |
| NEXDIGI | The live store's declared external favicon image, downloaded exactly |
| NEXSTUDIO | Live studio favicon decoded exactly; shown beside the NEXPLAY mark in the hub entry labelled NEXPLAY, with a note that the studio is part of NEXPLAY |
| LinkedIn | Official `linkedin.com/favicon.ico`, converted losslessly to PNG; the profile URL was supplied by the user |

Mind Kernel has no logo asset in any audited local folder, so it is shown without one rather than with an invented mark.

Live demos are labelled for the verified URLs: NEXDIGI, Steadfast (both the live dashboard and the source repo show the real Steadfast favicon), NEXORA (features), NEXPLAY (the verified live NEXSTUDIO editor URL is now used on the flagship card and in the case study), Smart Tutor (documentation) and Lumina. The NEXPLAY hub entry shows the real NEXPLAY and NEXSTUDIO marks together, with a note that the studio is part of NEXPLAY. Projects without a verified demo say “Local build · no published demo”; NEXDIGI is explicitly marked “Live · not locally audited” because it was not part of the original 25-project audit. Source links remain separate and honest. The GitHub and LinkedIn profile links are separated from project demos; LinkedIn redirects anonymous requests to its sign-in wall, so the profile contents were not independently fetched. NEXSTUDIO is not presented as a separate flagship.

### Stack

- Vite 6 + React 18 + TypeScript strict.
- No router, i18n, animation, UI or audio library.
- Hash routing, so static hosts need no rewrite rules.
- Google Fonts are the only external runtime request; all product content and images are local.

### Files people usually edit

| File | Purpose |
|---|---|
| `src/data/profile.ts` | Name, headline, intro, initials, location and contact channels |
| `src/data/cv.ts` | CV-backed roles, dates, education and spoken languages |
| `src/data/projects.ts` | Flagships, case-study text, scores, links and “Also built” list |
| `src/data/skills.ts` | Evidence-backed skill groups |
| `src/data/logos.ts` | Map of project names to real logo files, with provenance notes |
| `src/i18n.ts` | All interface strings and category labels |
| `src/styles.css` | Visual system, responsive rules and reduced-motion handling |
| `src/hooks/useMusic.ts` | Background music volume, loop, autoplay fallback and mute persistence |
| `src/components/MusicToggle.tsx` | Top-bar mute/unmute control |
| `src/components/Intro.tsx` | Opening sequence, skip control and autoplay-blocked hint |
| `src/hooks/useFullscreen.ts` | Desktop fullscreen request and first-gesture fallback |
| `src/components/FullscreenToggle.tsx` | Top-bar fullscreen enter/exit control |
| `public/audio/deep-warm-drone.wav` | Exact supplied background WAV; replace only with another licensed track |
| `public/audio/awakening.wav` | Exact supplied intro WAV; replace only with another licensed cue |
| `public/screenshots/` | Real project screenshots only |
| `public/logos/` | Real project logos only; see the provenance table above |
| `index.html`, `public/robots.txt`, `public/sitemap.xml` | Metadata; replace placeholder URLs before publishing |

---

## 2. Selected projects

| Project | Score | Why it was chosen | Public link shown |
|---|---:|---|---|
| Steadfast | 89 | Fail-closed moderation, RLS boundary, WebAuthn | Verified live dashboard + GitHub repo |
| AXON Desktop | 86 | Context-isolated Electron agent, bounded tool loop, OS secret storage, shell-free terminal, merged distributed claim/settle and lease-token logic | None — none was verified |
| NEXDIGI | — | Verified live Web3 storefront with wallet connect and ETH pricing; not locally audited | Verified live demo |
| NEXPLAY | 84 | Custom NEXSCRIPT language, pure core registry, 3D runtime, motion capture | Verified live NEXSTUDIO editor link on the card and case study; both NEXPLAY and NEXSTUDIO marks shown in the hub |
| NEXORA | 82 | ~45 real checks, published weights, SSRF guard, honest “unavailable” state | Verified live features page |

Additional projects in the compact list: Sonora, Marketo AI, ORBIX, Smart Tutor, SAKK Web3, Lumina, Mind Kernel and Project Genesis. Only verified URLs are rendered; projects without a verified URL show “Local build · no published demo” rather than a dead button.

Source evidence and the full 25-project score table are in `PORTFOLIO_PROJECT_AUDIT.md`. The merged AXON Desktop case study keeps to audit-backed capabilities and intentionally omits unrelated local experiments.

---

## 3. Build and local verification

### Build

```powershell
cd D:\profolio
npm install
npm run build
```

`npm run build` runs `tsc -b && vite build`. It completed successfully:

- `dist/index.html` — 2.07 kB
- `dist/assets/style-*.css` — ~38.81 kB (~8.67 kB gzip)
- `dist/assets/index-*.js` — ~241.36 kB (~78.85 kB gzip)
- `dist/audio/deep-warm-drone.wav` — 46,066,028 bytes (43.93 MiB), the exact WAV extracted from the supplied archive; served as local media with byte-range support.
- `dist/audio/awakening.wav` — 531,308 bytes (~519 KiB), the exact 2.77 s intro cue extracted from the supplied archive.
- Screenshots, real logos, both local WAV files, `robots.txt`, `sitemap.xml` and both Markdown reports copied into `dist/`.

### Browser smoke test

The built site was served with `npx vite preview --host 127.0.0.1 --port 4173` and tested in Chromium.

| Check | Result |
|---|---|
| Home load and console errors | Passed; no console errors |
| Opening sequence | Passed; shown once per session, labelled dialog, background scroll locked, EN/AR copy rendered, overlay removed after ~2.9 s |
| Intro cue | Passed; local `awakening.wav` loaded at `volume = 0.45` and plays to its end even when the overlay is skipped. The autoplay-blocked path shows a click hint and retries on a real gesture (automation allowed autoplay, so this branch was code-reviewed) |
| Skip intro | Passed; skip button dismisses the overlay and writes `sessionStorage 'portfolio.intro.seen' = '1'` |
| Fullscreen control | Passed; top-bar button renders with EN/AR labels and an `aria-pressed` state driven by `fullscreenchange` |
| Desktop fullscreen | Implemented with `requestFullscreen()` on load plus first-gesture retry; not confirmed in the automated headless tab, where fullscreen was refused |
| Full-screen layout | Passed; hero and sections span the viewport width, sections use `min-height: 100vh`, snap alignment `start` |
| Scroll snap | Passed; `html.home-route` uses `scroll-snap-type: y proximity`; case-study routes remove the class and snap |
| New palette | Passed; computed background `rgb(2, 2, 3)`, text `rgb(255, 250, 240)` |
| English → Arabic toggle | Passed; `lang="ar"`, `dir="rtl"`, `localStorage 'portfolio.locale' = 'ar'`, Arabic copy rendered |
| Arabic → English persistence | Passed across reload |
| CV-backed profile | Passed; headline, intro, Cairo location, role titles, dates, education and spoken languages render in EN and AR; no `tel:` link is present |
| CV panel | Passed; two freelance roles with `03/2020 – Present` and `04/2018 – Present`, education and languages are shown from the CV without added claims |
| Contact channels | Passed; the “Let’s build something real.” panel renders GitHub, the user-supplied LinkedIn profile and `mailto:topixyoussef@gmail.com` as three live `a` links in EN and AR, with no pending LinkedIn placeholder |
| Web3 skill group | Passed; the CV-backed card appears alongside the audit-backed groups with `Supplied CV` as evidence |
| Sound toggle | Passed; enabled on first visit, toggle changes `on → off → on`, label and `aria-pressed` update, no sound on page load |
| Music control | Passed; top-bar button toggles `aria-pressed` and label, and `localStorage 'portfolio.music.muted'` changes `off → on → off` |
| Music volume / loop | Passed; the audio element reports `volume = 0.12`, `loop = true`, and its local WAV request returns HTTP 206 |
| Music autoplay fallback | Passed; when autoplay was blocked, a first `pointerdown` started playback and `currentTime` advanced |
| Music mute / unmute | Passed; mute paused the element, unmute resumed it, and the choice survived reload |
| Music repeat | Passed; a near-end seek wrapped to the start with `loop = true` and no `ended` state |
| Filter chips | Passed; “Web Platforms” narrowed five flagships to Steadfast and NEXORA |
| Smart search | Passed; typing `electron` narrowed five flagships to AXON Desktop; `Esc` cleared back to five; `/` focused the field |
| Verified link hub | Passed; twelve links rendered — eleven fetched/checked URLs plus the user-supplied LinkedIn profile, which LinkedIn shows as an auth wall to anonymous visitors |
| Project logos | Passed; real local assets render for all twelve hub links and all eight “Also built” rows; flagship logos render at 64 px, hub logos at 44 px and case logos at 96 px; the dark Steadfast and NEXPLAY favicons sit on cream tiles and remain visible; no broken image URLs |
| Flagship order | Passed; Steadfast → AXON Desktop → NEXDIGI → NEXPLAY → NEXORA; no “AXON Distributed Platform” card or route remains |
| Live/local labels | Passed; Steadfast, NEXPLAY and NEXORA cards show verified live badges; NEXDIGI is labelled “Live · not locally audited” and has no case button; the hub shows Steadfast's favicon on both its live and source links, and the NEXPLAY/NEXSTUDIO entry shows both real marks together with the part-of-NEXPLAY note |
| NEXPLAY + NEXSTUDIO marks | Passed; the hub entry renders `nexplay-favicon.png` and `nexstudio-favicon.svg` side by side at 36 px, both decode successfully, the link still points to the verified studio URL and no separate flagship card was added |
| NEXPLAY live link | Passed; the flagship card and `#/case/nexplay` now expose the verified `https://nexstudio-theta.vercel.app/studio` URL, with the live badge replacing the previous “no published demo” note |
| LinkedIn profile | Passed; the contact CTA and the hub both use the exact user-supplied URL, with the official LinkedIn favicon at 44 px in the hub; an anonymous browser request was redirected to LinkedIn's auth wall, so no profile content is claimed |
| AXON merge | Passed; the AXON Desktop case study now includes the merged `claim_training_job`, lease-token, Jest and 17 API-route evidence; the separate distributed case study is gone |
| AXON copy scope | Passed; AXON text is limited to audit-backed capabilities in both languages; unrelated local experiments are not described |
| `#/case/nexora` | Passed; real NEXORA mark in the hero, live-demo button points to the verified features URL |
| `#/case/steadfast` | Passed; real star mark in the hero, live dashboard button and source link both point to verified URLs |
| `#/case/nexplay` | Passed; title, localized category, five evidence items, runtime screenshot loaded after lazy trigger |
| `#/case/axon-desktop` | Passed; three real screenshots loaded, merged distributed evidence present, related-project link resolved |
| Removed `#/case/distributed-ai` | Passed; the old route falls back to the home page instead of showing a stale case study |
| Related project | Passed; AXON Desktop suggests Steadfast and NEXORA still suggests Steadfast by shared domain and stack overlap |
| External links | Only verified URLs rendered; all use `target="_blank" rel="noreferrer noopener"` |
| Network errors | No 4xx or 5xx responses during case-study navigation |
| Smart cursor | Passed; fine-pointer check enables `html.smart-cursor-active`, native `cursor` computes to `none`, dot/ring follow pointer, contextual labels verified for SOUND, TYPE, VIEW, OPEN and SCROLL, pressed state shrinks the ring, Arabic labels verified in RTL; touch/coarse pointers and reduced motion fall back to native behavior by media query and code guard |
| Scroll cue | Passed; `.scroll-line` is gone, the 28 px circular `.scroll-indicator` renders with `scroll-bob` animation, keeps `data-cursor="scroll"`, and produces no console errors |
| Page scrollbar | Passed; `scrollbar-gutter: stable` and a 10 px reserved gutter remain, the thumb computes to a rounded cream pill on a transparent track, dragging still works, no console errors |
| Lighthouse (home) | Accessibility 1.00, Best Practices 1.00, SEO 1.00 on the final pass after music, intro, fullscreen, CV, live-link, AXON/NEXDIGI, smart-cursor, scroll-cue, scrollbar, hub-logo, card-logo, NEXPLAY live-link and LinkedIn changes, including the contact CTA; no failures |

Two issues from the first Lighthouse pass were addressed: the brand button’s visible text now matches its accessible name, and valid `robots.txt` / `sitemap.xml` files are served. The canonical and OG URLs remain explicit placeholders until a domain is confirmed.

### Not tested

- No source-project test suite was executed during the audits; “tests present” is not reported as “tests passing”.
- No real mobile device test was run. Responsive layouts were implemented at <980px and <760px breakpoints and inspected in the production stylesheet.
- No cross-browser matrix beyond Chromium was run.
- No audio was recorded for subjective listening. For both local WAV cues, playback state, volume, timing and responses were inspected in Chromium; the interface-sound no-autoplay guard remains in `src/hooks/useSound.ts`.

---

## 4. Deployment

### Cloudflare Pages (primary)

1. Push this folder to a Git repository.
2. In Cloudflare Pages, create a project from that repository.
3. Build command: `npm run build`
4. Build output directory: `dist`
5. Node version: 20 or newer.
6. Environment variables: none required.
7. Replace the placeholder URLs listed in section 5 before or immediately after the first publish.

Hash routes work on Cloudflare Pages without rewrites or `_redirects`.

### GitHub Pages (alternative)

1. Ensure `base: './'` remains in `vite.config.ts` — it already is, so project-site subpaths work.
2. Build with `npm run build`.
3. Publish the `dist` folder using GitHub Actions (`actions/upload-pages-artifact` + `actions/deploy-pages`) or by pushing `dist` to the `gh-pages` branch.
4. Set the site URL in `index.html`, `public/robots.txt`, `public/sitemap.xml` and the two report footers.

No backend, database, paid API, secret or server-side runtime is required.

---

## 5. Placeholders and information still needed

The supplied CV resolved the name, public email, Cairo location, role, freelance dates, education and spoken languages. Still missing, unresolved or deliberately omitted:

1. **Website** — blank. A LinkedIn profile URL was supplied and added to both the contact CTA and the hub; LinkedIn redirects anonymous requests to an auth wall, so its contents were not independently fetched. No personal website URL was supplied.
2. **Availability** — blank. The CV states freelance roles through “Present”; it does not state current availability for new work.
3. **Phone** — present in the CV but intentionally omitted from the site by user choice.
4. **Canonical / OG / Twitter URLs** — `https://example.invalid/` in `index.html`, `public/robots.txt` and `public/sitemap.xml`.
5. **OG image** — `https://example.invalid/og-image.png`. No image was fabricated; supply a real 1200×630 image after deployment.
6. **Report links** — the footer links to the two Markdown reports. Both are copied into `dist/`; verify them on the deployed domain.
7. **Mind Kernel logo** — no official logo was found in the audited folders. Supply a real asset if you want it displayed; no placeholder was invented.

---

## 6. Audit integrity statement

All project audits were read-only. No original project was edited, deleted, committed, built or uploaded. No secret or credential file was opened. No fake screenshot, live demo, test result, user count or client claim was added to the portfolio. The supplied CV was used only for the explicitly labelled profile, skill, experience and education details; no project or metric was inferred from it, and the phone number was left out. Where evidence was absent, the portfolio either omits the claim or states the limitation.
