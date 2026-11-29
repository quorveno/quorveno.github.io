# Portfolio Project Audit

**Audit date:** 28 November 2026  
**Auditor:** local read-only source review  
**Scope:** development folders on `C:\Users\PC\Desktop`, `C:\Users\PC\source`, and `D:\`, bounded to a marker-based scan of roughly four directory levels.  
**Purpose:** select honest flagship case studies for a static developer portfolio.

---

## 1. Method and limits

### What was done

- Enumerated project markers (`package.json`, `pyproject.toml`, `requirements.txt`, `Cargo.toml`, `*.sln`, `*.unity`, `index.html`, `README.md`, `docs/`, `src/`) under the three development roots.
- De-duplicated obvious copies by comparing manifests, git history, tracked file counts, blob hashes, and file inventories.
- Read source, manifests, docs and git metadata only.
- Verified three public URLs by fetching them on the audit date.
- Counted test and source files statically; **no project test suite was executed**.

### What was deliberately not done

- No edits, deletes, commits, installs, builds, or uploads to any original project.
- No `.env*`, key files, tokens, credentials, SSH material, wallet files, password stores, browser data, `node_modules`, `dist`, `build`, caches, or `.git` internals were opened.
- No git remotes were configured or changed; no login was attempted.

### Interpretation of scores

Scores are a **static engineering judgment**, not a certification. Test files are counted as present, never as passing. Internal documents that claim passing tests are quoted as claims only. Live URLs prove availability, not correctness of every feature.

### Rubric

| Dimension | Maximum | Meaning |
|---|---:|---|
| Architecture | 20 | Clear boundaries, dependency direction, isolation of risky operations |
| Completeness | 20 | Working vertical slice, not a scaffold or assertion in a README |
| Code quality | 15 | Naming, typing, error handling, maintainability, visible trade-offs |
| Complexity | 15 | Real technical difficulty actually implemented |
| Originality | 10 | Non-generic design or non-trivial problem framing |
| Testing | 10 | Real test files, configurations, and realistic reliability work |
| Docs / demonstrability | 10 | Run instructions, evidence, screenshots, or a verifiable live artifact |

**Tiers:** 80+ flagship candidate, 60–79 additional work, below 60 early/prototype work. Selection also required demonstrable evidence and honest framing.

---

## 2. Consolidated score table

All 25 unique projects found in the bounded audit. Duplicate folders are excluded from the count.

| # | Project | Root / canonical path | Arch /20 | Complete /20 | Quality /15 | Complexity /15 | Originality /10 | Testing /10 | Docs /10 | Total | Tier |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| 1 | Steadfast | `D:\New folder (45)` | 19 | 18 | 13 | 14 | 9 | 9 | 7 | **89** | Flagship |
| 2 | AXON Desktop | `D:\AXON-Desktop` | 18 | 17 | 12 | 14 | 9 | 9 | 7 | **86** | Flagship |
| 3 | NEXPLAY / NEXSTUDIO | `D:\New folder (51)` | 18 | 16 | 11 | 15 | 9 | 9 | 6 | **84** | Flagship |
| 4 | AXON Distributed AI Platform | `D:\AXON` (control-plane app) | 18 | 16 | 12 | 14 | 9 | 7 | 7 | **83** | Flagship |
| 5 | NEXORA | `D:\nexora-app` | 17 | 16 | 12 | 13 | 9 | 6 | 9 | **82** | Flagship |
| 6 | AXON Runs | AXON monorepo / runs service | 16 | 15 | 11 | 12 | 8 | 8 | 8 | **78** | Additional |
| 7 | Sonora | local Sonora folder | 15 | 15 | 11 | 12 | 8 | 8 | 9 | **78** | Additional |
| 8 | Marketo AI | local Marketo folder | 14 | 14 | 10 | 11 | 7 | 7 | 8 | **71** | Additional |
| 9 | ORBIX | local ORBIX folder | 14 | 14 | 10 | 11 | 7 | 6 | 8 | **70** | Additional |
| 10 | phase10 client | AXON-related client | 14 | 13 | 10 | 11 | 7 | 6 | 8 | **69** | Additional |
| 11 | AXON Control Center | AXON monorepo / control UI | 13 | 13 | 10 | 11 | 7 | 6 | 8 | **68** | Additional |
| 12 | Smart Tutor | local Smart Tutor folder | 12 | 12 | 9 | 10 | 7 | 5 | 7 | **62** | Additional |
| 13 | Mind Kernel (browser) | `C:\Users\PC\Desktop\MindKernel3D` | 14 | 12 | 11 | 10 | 8 | 1 | 5 | **61** | Additional |
| 14 | Mind Kernel 3D (Unity port) | `C:\Users\PC\Desktop\MindKernel3D_Unity` | 14 | 12 | 10 | 11 | 7 | 1 | 6 | **61** | Additional |
| 15 | SAKK Web3 | local SAKK folder | 12 | 11 | 9 | 9 | 7 | 5 | 8 | **61** | Additional |
| 16 | NEXDIGI Store | local NEXDIGI folder | 12 | 12 | 9 | 9 | 6 | 5 | 8 | **61** | Additional |
| 17 | Project Genesis | `D:\New folder (19)\Project-Genesis` | 14 | 13 | 10 | 10 | 7 | 1 | 5 | **60** | Additional |
| 18 | Lumina | local Lumina folder | 11 | 12 | 9 | 8 | 5 | 3 | 8 | **56** | Prototype / starter |
| 19 | PromptToInvoice | local PromptToInvoice folder | 10 | 10 | 8 | 8 | 5 | 3 | 6 | **50** | Prototype |
| 20 | MindKernel3D (block variant) | `C:\Users\PC\Desktop\New folder (14)\MindKernel3D` | 10 | 9 | 8 | 8 | 6 | 1 | 3 | **45** | Early prototype |
| 21 | MindKernelUnity | `C:\Users\PC\Desktop\MindKernelUnity` | 10 | 9 | 8 | 8 | 6 | 1 | 2 | **44** | Early prototype |
| 22 | nexaffiliates | local nexaffiliates folder | 9 | 8 | 7 | 6 | 5 | 2 | 5 | **42** | Early prototype |
| 23 | 3D Multiplayer Browser Game | `D:\New folder (53)` | 9 | 10 | 6 | 7 | 5 | 0 | 3 | **40** | Early prototype |
| 24 | NexaTrade | local NexaTrade folder | 8 | 7 | 6 | 6 | 4 | 2 | 4 | **37** | Early prototype |
| 25 | AXON-Operations | `D:\AXON-Operations` | 6 | 6 | 5 | 4 | 4 | 1 | 3 | **29** | Scripts only |

---

## 3. Selected flagship projects

### 3.1 Steadfast — 89/100

- **Evidence:** Next.js App Router + React 19 + TypeScript strict; Supabase Postgres with five RLS migrations; FastAPI moderation/crisis service; WebAuthn passkey flow; server actions over a data-access layer.
- **Key files:** `src/app/api/moderate/route.ts`, `src/app/actions/checkin.ts`, `supabase/migrations/0001_init.sql`, `backend/app/moderation/engine.py`, `backend/tests/test_moderation.py`.
- **Strongest decision:** the moderation proxy is the only writer of moderated chat and returns `503` when its Python dependency is unavailable. A failed safety check is treated as unsafe, not skipped.
- **Also notable:** authorization lives in RLS, not hidden buttons; the Python client has an offline crisis fallback.
- **Caveat:** latest migrations are uncommitted; test files were not executed. No live demo was verified.
- **Public link:** `https://github.com/topixyoussef-lab/steadfast`

### 3.2 AXON Desktop — 86/100

- **Evidence:** Electron 33 + React 18 + TypeScript, context-isolated preload bridge, ~47 sender checks, root-guarded file tools, shell-free `execFile`, bounded 8-step tool loop, OS `safeStorage` for secrets, Vitest suite, NSIS installer configuration.
- **Key files:** `src/main/main.ts:357`, `src/preload/preload.ts:393`, `src/main/ai/service.ts:25`, `src/main/brainlab/service.ts`, `docs/PHASE6_3_TEST_REPORT.md`.
- **Strongest decision:** one auditable `contextBridge` surface; renderer receives presence booleans for secrets, never values.
- **Honest trade-off:** the phase 6.3 report records 234 tests **and** a failing lint gate with 182 problems. The main process is large.
- **Screenshots:** real local captures copied to `public/screenshots/` (`axon-chat.png`, `axon-capabilities.png`, `axon-terminal.png`).
- **Public link:** none found; the portfolio must not imply one.

### 3.3 NEXPLAY / NEXSTUDIO — 84/100

- **Canonical path:** `D:\New folder (51)` — active `main`, 23 commits, HEAD `0eafb16` dated 2026-11-28, clean tracked tree.
- **Evidence:** Next.js 16.4.6 + React 19; custom NEXSCRIPT lexer/parser/interpreter; pure NEXCORE operation registry; graph and text editors; three.js runtime with physics, animation and skeletal characters; MediaPipe face/hand/pose engines and retargeting; GameFlow editor; file-backed published worlds; 54 test files.
- **Key files:** `src/lib/nexscript/interpreter.ts`, `src/lib/nexcore/ops.ts`, `src/lib/engine3d/runtime3d.ts`, `src/lib/nexmotion/retarget.ts`, `scripts/meshEdit.test.ts`.
- **Strongest decision:** pure core modules avoid React/three imports, so one registry drives both text and visual authoring and the logic is testable without a browser.
- **Caveats:** README is still create-next-app boilerplate; docs drift (`mesh-editing-design.md` calls deferred work that exists in code); marketing pages use static mock data; publish endpoint trusts an `x-user-id` header, so auth is not real; several files are 2k–6k lines.
- **NEXMOTION** is a subsystem here, not a separate flagship. **NEXSTUDIO** is the studio surface of the same product.
- **Public link:** a Vercel config exists, but no live URL was verified; none is shown.

### 3.4 AXON Distributed AI Platform — 83/100

- **Evidence:** Next.js 14 control plane, typed route handlers, Zod validation, Supabase migrations with atomic SQL functions, hashed lease tokens, BullMQ/Redis rate limiting, four Jest configurations.
- **Key files:** `src/app/api/contributors/register/route.ts`, `src/modules/contributors/service.ts`, `supabase/migrations/002_functions_and_rls.sql`, `tests/security/phase1.3.security.test.ts`.
- **Strongest decision:** `claim_training_job`, `reserve_tokens` and `settle_tokens` are SQL functions, so concurrent callers cannot race past business rules. Contributor nodes train; they are not in the production inference path.
- **Caveat:** phase 1 only; local verification requires correctly configured Supabase. Tests were not run.
- **Public link:** none found.

### 3.5 NEXORA — 82/100

- **Evidence:** Next.js App Router, TypeScript strict, PostgreSQL via `pg`, Zod, ~45 real checks across six weighted layers, SSRF/private-host/DNS-rebinding guard, scrypt password hashing and hashed session tokens.
- **Key files:** `src/lib/analysis/engine.ts:1416` (published `CATEGORY_WEIGHTS`), `src/lib/analysis/url-guard.ts`, `src/lib/auth/password.ts`, `src/lib/store.ts`.
- **Strongest decision:** checks that need a rendered browser are reported as **unavailable**, not guessed. Integrations that are not configured say so explicitly.
- **Verified live URL:** `https://nexora-app-lemon.vercel.app/` — fetched successfully on 2026-11-28.
- **Caveat:** no automated test files were found; availability was verified, not correctness of every check. The engine is a large single module.

---

## 4. Additional and prototype work

- **High additional:** AXON Runs (78), Sonora (78), Marketo AI (71), ORBIX (70), phase10 client (69), AXON Control Center (68).
- **Mid additional:** Smart Tutor (62), Mind Kernel browser (61), Mind Kernel 3D Unity (61), SAKK Web3 (61), NEXDIGI Store (61), Project Genesis (60).
- **Prototypes:** Lumina (56), PromptToInvoice (50), MindKernel3D block variant (45), MindKernelUnity (44), nexaffiliates (42), 3D Multiplayer Browser Game (40), NexaTrade (37), AXON-Operations (29).

Notes that affect how these may be presented:

- Smart Tutor has a verified docs URL and public repo, but its score does not justify a full case study.
- Lumina has a verified live URL but no public repo found.
- Sonora and SAKK Web3 have public repos; no live URLs were verified.
- Mind Kernel variants are distinct implementations, not byte-identical duplicates. They are best shown as iterations, not three separate products.
- Project Genesis is a local FastAPI/SQLite/WebSocket simulator with template-driven output — no external LLM calls were found. Its README is garbled in UTF-8.
- `3d-multiplayer-browser-game` has a likely gem-collection callback bug and a README port mismatch; it is process evidence only.

---

## 5. De-duplication and exclusions

### Duplicates collapsed

| Family | Canonical | Other copies / status |
|---|---|---|
| NEXPLAY | `D:\New folder (51)` | `New folder (51) - Copy` (older divergent, 2 commits), `New folder (52) - Copy` (older worktree with distinct AI/world-generator files), `New folder (54)` (gitless snapshot with server logs), `C:\Users\PC\Desktop\New folder (51)` (older 2026-10-22 snapshot, Next 16.4.2). |
| Mind Kernel | `C:\Users\PC\Desktop\MindKernel3D` (browser) and `MindKernel3D_Unity` (full port) | `MindKernelUnity` and `New folder (14)\MindKernel3D` are separate earlier variants, not copies. |
| AXON | `D:\AXON` / `D:\AXON-Desktop` | `D:\axon-client` is runtime data only; `D:\AXON-Operations` is scripts only and scored separately. |

### Not found in the bounded audit

- **NOCTERRA** — only Chrome/AVAST PWA shortcut files on the Desktop; no source tree found.
- **Circles** — no text or filename evidence in any inspected project.
- **Dream Pools** — no text or filename evidence; only Turbopack build artifacts named `pool_entry-*.js`, which are excluded caches, not a feature.

### Never treated as evidence

Browser shortcuts, build output, generated caches, vendored minified libraries inside unrelated folders, and files under excluded secret/system paths.

---

## 6. Verified links

| Project | URL | Verification |
|---|---|---|
| Smart Tutor docs | `https://topixyoussef-lab.github.io/smart-tutor/docs/` | Fetched successfully 2026-11-28; matches local project |
| Lumina | `https://lumina-saas-tau.vercel.app/` | Fetched successfully 2026-11-28; matches local project |
| NEXORA | `https://nexora-app-lemon.vercel.app/` | Fetched successfully 2026-11-28; matches local project |

GitHub account `topixyoussef-lab` shows 17 public repositories. Repos connected to audited projects include `steadfast`, `smart-tutor`, `sonora`, `sakk-web3`, `VOLT`, `elite-bet`, `QuickVoiceDialer`, `crypto-trading`, `velo-tiktok-clone`, `SCAFFOLOD_ETH`, `thalor-token`, `my-dapp`, `hardhat-example`, `my-new-project`, `navbook-assessment`, plus an `opencode` fork and a `meteora-invent` fork. Not every repo was deep-audited; only those tied to scored projects are used in the portfolio.

---

## 7. Information deliberately left blank

- **Name:** `Youssef Topix` is inferred from a local CV filename and the GitHub handle. It needs explicit confirmation before publishing.
- **Email:** blank — no verified address was used.
- **LinkedIn:** blank — no verified profile found. An unrelated `linkedin.com/in/luxury` string inside a generated OSINT report was not used.
- **Location and availability:** blank — no verified claim.
- ** OG / canonical URLs:** placeholder `https://example.invalid/` until a deployment domain is confirmed.
- **No fake buttons:** projects without a verified live URL or repo show no such link.

---

## 8. Recommendation

Use the five flagships above. Lead with **Steadfast** for safety-critical architecture, **AXON Desktop** for agent isolation, **NEXPLAY** for originality and depth, **AXON Distributed Platform** for concurrency and database invariants, and **NEXORA** for honest measurement. Show the remaining projects as a compact “Also built” list. Before publishing, confirm personal details, replace OG placeholders with the real deployment URL, and consider adding a short screen-recorded demo for NEXPLAY, whose written documentation is currently its weakest evidence.
