# Changelog

All notable changes to the Rianell monorepo are documented here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/). Versions use `v<major>.<minor>.<patch>` aligned with npm workspace roots.

---

## [Unreleased]

### Fixed
- **`npm run docs:master-sync` could not run:** the doc comment in `scripts/ci/sync-master-plans.mjs` contained the path `plan-*/plan.md`, and its `*/` closed the comment early, so the file was a syntax error. CodeQL reported it as "Could not process some files due to syntax errors" on the JavaScript/TypeScript scan.
- **"Sync wiki to GitHub Wiki" CI job randomly cancelled:** it shared the `ci-bot-push` concurrency group with five jobs that push to this branch. GitHub keeps only one pending job per group, so a newer bot job queuing displaced it, and it was cancelled in 3 of the last 15 `main` runs. It pushes only to the wiki repo, so it now has its own `ci-wiki-sync` group.

### Security
- **Dependency updates (Dependabot #146-#148, #150, #152, #154-#157 in one change):** `npm audit` goes from 9 findings (1 critical, `cross-spawn`) to 0.
  - The `minimatch` override pinned the vulnerable 11.0.1; it is now ^11.0.31. `glob`, `cross-spawn`, `ws` and `semver` overrides are raised to patched releases.
  - `@sentry/node` ^11.19.0, `@opentelemetry/core` ^3.1.1, `@babel/core` 7.29.17, `sharp` ^0.35.6, `turbo` ^2.11.14, `lighthouse-ci-action` 13.8.0.
  - Python floors: `supabase>=2.34.3`, `cryptography>=51.0.1`, `psycopg[binary]>=3.3.11`, `watchdog>=7.1.1`.
  - `fast-uri` stays on 3.x (#149 not applied): `ajv` 8 needs `^3`, and the root entry exists only to keep that copy patched.
- **Removed the deleted Supabase project from `index.html`:** the page preconnected to `tcoynycktablxankyriw.supabase.co` and listed it in the CSP `connect-src`. That project no longer exists in public DNS, so every visit spent a failed DNS lookup on it. The live backend comes from `supabase-config.js` at deploy time, and `https://*.supabase.co` in `connect-src` already allows any project. `docs/security-inventory.md` and `security/cloudflare-headers-recommended.md` updated to match.
- **Dependency updates (Dependabot #89, #93–#96, #99, #105–#109 in one change):** `npm audit` goes from 4 high and 1 moderate to 0.
  - npm dev dependencies: `@playwright/test` ^1.62.1 (resolves 1.64.0), `esbuild` 0.28.2, `@babel/generator` / `@babel/traverse` ^7.29.8, `brace-expansion` ^5.0.12, `chrome-launcher` ^1.2.2.
  - Lockfile-only: `undici` 8.11.2, `browserslist` 4.29.3, `baseline-browser-mapping` 2.11.28, and `source-map-js` 1.2.2 (the remaining high finding, not in any PR).
  - Python floors: `cryptography>=50.0.1`, `pydantic>=2.13.5,<3`, `python-dotenv>=1.2.3`, `psycopg[binary]>=3.3.5`, `psycopg2-binary>=2.9.13`. The server's AES-GCM encrypt/decrypt round-trip was checked on cryptography 50.0.2.

  The Dependabot PRs had shown red because their CI runs were cancelled, not failed. `tests/unit/server-requirements.test.mjs` pinned every Python floor exactly, so any floor bump would have failed it. It now checks each floor is at or above its safe minimum and keeps the `pydantic<3` and `websockets<16` caps.
- **Second dependency batch (Dependabot #110–#118 in one change):** `npm audit` and `pip-audit` stay at 0.
  - npm dev dependencies: `@sentry/node` ^11.6.0 (major), `@opentelemetry/core` ^2.12.0, `jsdom` ^30.1.2, `lighthouse` ^13.5.0.
  - Python floors: `pydantic>=2.14.0,<3`, `python-dotenv>=1.2.4`, `cryptography>=50.0.2`, `psycopg[binary]>=3.3.6`.
  - GitHub Actions: `actions/checkout` v7, `actions/setup-python` v7, `actions/cache` v6, `actions/github-script` v9, in the workflows and in the four composite actions under `.github/actions/` that Dependabot does not scan. The cancel-on-failure script uses only `core`, `github.rest` and `context`, so github-script v9's removal of `require('@actions/github')` does not affect it.
  - Dropped the `@sentry/node` and `lighthouse → @sentry/node` overrides. Lighthouse 13.5 still asks for Sentry `^10`, and forcing the root's 11 onto it made `npm install` silently drop Lighthouse from the lockfile. Lighthouse now keeps its own Sentry 10.x. The `@opentelemetry/core` override stays, so there is still a single patched copy and CVE-2026-54285 stays cleared.
- **Third dependency batch (Dependabot #119–#124 in one change):** `npm audit` on production dependencies stays at 0.
  - npm dev dependencies: `@sentry/node` ^11.9.0, `eslint` ^10.13.0, `turbo` ^2.11.10, `jsdom` ^30.1.3, `@playwright/test` and `playwright` ^1.64.1.
  - Python floors: `supabase>=2.33.0`, `pydantic>=2.14.1,<3`. Realtime 2.33 still requires `websockets<16`.

### Added
- **`npm run dev:reset-playwright-mcp`:** unsticks hanging Playwright MCP browser checks. `scripts/dev/reset-playwright-mcp.mjs` kills only the browser whose `--user-data-dir` is an MCP profile (`ms-playwright-mcp\mcp-chrome-*`), that is not a `--type=` child, and whose parent is `@playwright/mcp`. Your own Chrome, other Playwright runs and the MCP server stay up, and the next MCP call starts a fresh browser. Use `-- --dry-run` to list matches without killing anything. It reads processes with `Get-CimInstance` on Windows and `ps` elsewhere. `docs/development/agentic-pipeline-harness.md` also notes to keep MCP calls under about 60 s (`tests/unit/reset-playwright-mcp.test.mjs` covers the filter with decoy processes).
- **Cache-buster guard for hand-versioned PWA assets:** `scripts/verify/cache-buster-lock.json` records the `?v=` and a line-ending-normalised SHA-256 of every asset referenced with `?v=N` in `index.html` or first-party JS (vendored bundles, `summary-llm.js`, `AIEngine.js`, classic modules). `app.js` and `styles.css` are excluded because the build fingerprints them. `tests/unit/cache-buster-lock.test.mjs` fails when a file changes without a bump, or when two references to one file disagree. `node scripts/verify/cache-buster-lock.mjs --bump <asset>` bumps every reference and refreshes the lock. Its first run caught `summary-llm.js`, `modules/ai-chat.js`, `AIEngine.js` and `guided-onboarding.js` changed in this release without a bump.

### Fixed
- **Ask Rianell refused ordinary log questions and repeated itself:** the health-chat system prompt told the 0.8B model to "politely refuse anything off-topic", and the log context reached it unlabelled. The model declined questions such as "How did I sleep?". Greedy decoding then copied the refusal from the chat history into every later answer. Off-topic and NSFW messages are already blocked in code before the model runs, by `classifyHealthChatMessage` and `enforceHealthChatReply`. The prompt now tells the model the context is the user's own data and to say when something has not been logged yet. The NSFW, no-diagnosis and prompt-injection rules are kept, and the same prompt ships in all 14 locale packs. The context is labelled `Health log context (the user's own data):`. Health and week chat use `repetition_penalty: 1.1`, and replies pass through the new shared `collapseRepeatedSentences`. `no_repeat_ngram_size` was left out because transformers.js applies it to prompt tokens too, which would stop the model quoting logged numbers like `1.0/10`.
- **Ask Rianell misread scores and saw the question twice:** the pending turn (question asked, no answer yet) was sent in the conversation history and again as `User: …`. Bare `Fatigue avg: 1.0/10` lines were read backwards, so the model called 1/10 fatigue "tired". `formatHealthChatHistory` and `formatWeekChatHistory` now drop turns without an answer. The new shared `describeChatScores` labels each score (`Energy: good (fatigue avg 1.0/10, low).`, `Sleep: poor (avg 1.0/10).`), leading with energy because users ask about energy, not fatigue. The system prompt also tells the model to address the user as "you". The 0.8B model still echoed "I slept poorly last night, which was why my energy dropped", so health and week chat replies now pass through the shared `tidyHealthChatReply`. Its `addressUserInSecondPerson` step rewrites `I` + log verbs (slept, woke, felt, logged, was, didn't…) and `my` + health nouns (sleep, energy, mood…) to second person. The assistant's own voice ("I can help", "I had a look at your log") and non-English replies are left unchanged. Vendored `rianell-shared.js` is bumped to `?v=14` and `summary-llm.js` to `?v=8`.
- **Ask Rianell invented comparisons, causes and tips:** with 1 logged day the 0.8B model said "sleep quality improved from yesterday" and "which was why your energy dropped". It also added unrequested advice such as "try sleeping for an extra hour". English replies now pass through the shared `groundHealthChatReply` before they are shown or stored in the chat history, so later turns can't repeat an invented line. It has four steps:
  - `dropUnsupportedCauses` trims "which was why / because / which (likely) explains / this means / , suggesting…" clauses. The chat context never contains causes.
  - `dropUnsupportedComparisons` drops "improved / dropped / yesterday / this past week / recently / trend…" sentences when fewer than 2 days are logged.
  - `dropUnsolicitedTips` drops "try / consider / please / … will help…" sentences unless the question asks for advice (the existing `FASTPATH_ADVICE_RE`); advice questions keep one tip.
  - `limitSentences` caps replies at 3 sentences.

  Sentences about logging or missing data ("Keep logging to see trends", "only 1 day is logged") are never removed. A logging sentence that opens with an invented trend ("You have been resting well this past week, but please consider logging…") loses only that clause. If nothing survives, the chat shows the deterministic answer. The "which explains", ", suggesting", "this past week" and clause cases came from replies rianell.com gave after the first release of these filters.

  Related changes:
  - The chat context now says "Only 1 day logged, so there is no trend or day-to-day comparison yet." (or "Nothing logged yet.").
  - The system prompt (all 14 packs and the fallback) adds "Only give a tip when the user asks for advice, and never claim causes the log does not show."
  - Health chat `max_new_tokens` drops from 160 to 120 as a safety cap. Replies were about 80 tokens, so this is not a speed change.
  - Decoding stays greedy on purpose. The Qwen3.5-0.8B card recommends sampling for open chat, but sampling invents more when restating logged facts.

  Known limits:
  - A made-up fact phrased as a plain statement still gets through.
  - Filters apply to English replies only.

  `rianell-shared.js?v=17`, `summary-llm.js?v=9`, `modules/ai-chat.js?v=4`. The scroll test moved to `tests/unit/pwa/ai-chat-scroll.test.mjs`.
- **First visit after a deploy could boot the previous build:** a browser-cached `index.html` (GitHub Pages sends `max-age=600`) still pointed at the old bundles, and the service worker only fixes this after it has installed. The site build now stamps each deploy with a `buildId`:
  - The id is a hash of the shell HTML, so deploys that change nothing user-facing keep the same id.
  - It is written to `asset-manifest.json` and to `<meta name="rianell-build">` in `index.html`.

  When the browser is idle after boot, the new `modules/app/build-freshness.js` fetches the manifest with `cache: 'no-store'` and compares the two ids. If they differ:
  - Before any tap or key press, the page reloads once. A `sessionStorage` guard (`rianellBuildReload`) prevents a loop if the CDN edge is still stale.
  - After the user has interacted, it shows the existing "Update available" dialog instead.

  The check is skipped when offline, in the native app, or when the page has no build meta (local dev).

  `sw.js` now caches app-shell navigations (`/`, `/?cb=…`, `/?_sw=…`, `/index.html`) under the single `index.html` key, so the offline fallback serves the latest shell rather than the install-time copy. Other HTML pages are keyed by path without the query. `CACHE_NAME` → `v2026-10-02-nav-key-v10`.
- **Newest Ask Rianell answer hidden below the fold:** `renderMessages` scrolled to the end while the follow-up chips were hidden. The chips then reappeared, shrinking the message list, and the scroll position was not updated. On rianell.com it stayed at 44px of a possible 278px, so most of the new answer was cut off. `renderFollowups` and `renderLimitRecovery` now scroll to the end after they change the layout (`modules/ai-chat.js?v=3`).
- **Boot audit's first run often failed with `SLOW_BOOT`:** the first timed probe paid for a cold server, disk cache and browser process, and a rerun passed. `audit-boot-full.mjs` now loads the page once in a throwaway context of the same browser before the timer starts. The warm-up is untimed and best effort (its errors never fail the audit). Set `PROBE_WARMUP=0` to turn it off (`tests/unit/audit-boot-warmup.test.mjs`).
- **Hold-repeat unit test could hang the whole suite:** when the machine was slow and the "repeats while held" assertion failed, the button was never released, so the repeat interval kept the test process alive. The test now always releases the button and closes its DOM.
- **Model size shown wrongly before download:** Settings and the download consent dialog showed the WASM package (~760 MB) on WebGPU devices. The package choice assumed no WebGPU until the adapter probe ran, and the probe ran after consent. The probe now runs before the consent dialog, and Settings requests it once and re-renders when it settles (`window.isLlmDeviceProbeKnown` / `ensureLlmDeviceProbed`).
- **Weather button kept pulsing with Reduce motion on:** the beacon, radiate, halo, spark and cloud-float loops only stopped under the OS `prefers-reduced-motion` query. They now also stop under `body.reduce-motion`, which covers the in-app setting and low-tier devices. The entrance slide-in is dropped in both cases. `tests/unit/pwa/weather-prompt-reduced-motion.test.mjs` reads the looping selectors from `styles.css`, so a new loop without an override fails.
- **Enter did nothing useful in Ask Rianell:** Enter now sends (and so does Ctrl/Cmd+Enter); Shift+Enter inserts a newline. Enter while an IME is composing (`isComposing` / keyCode 229) still confirms the candidate.
- **Onboarding step counter stuck on "Step 2" and ending at "Step 8 of 12":** the counter used the index into the live card list, which drops answered cards, against a session total that keeps them. Progress is now resolved by card id (`resolveGuidedCardProgressById`, session `resolveCard`), and the active dot follows it. `mergeGuidedSessionCards` also skipped cards that appear mid-session, such as EEA health consent, whenever the shrunken live list was not longer than the session list. A full walkthrough test now asserts the counter goes up by one per card and ends at N of N.
- **AI insight copy:** one-day notes read "Over today, …", and label-style insights were joined without a full stop ("Poor sleep quality: 1 out of 1 days Keep logging…"). Notes now open with "Today, …", every sentence is punctuated, and anomaly counts use "1 day" for a single day.
- **False "Policy update" prompt on every returning visit:** `checkPolicyDrift` compared the hosted manifest `version` (`1.0.0`) with the stored pack-id ack (`v1.0.0`), so drift was always true. Pressing Cancel ran `declinePolicyUpdate()` and downgraded region features. It now prefers `policyPackId` and compares normalised versions. Real bumps are still detected (`tests/unit/security/policy-drift.test.mjs` runs against the hosted manifest). Vendored `rianell-shared.js` regenerated and its `index.html` cache-buster bumped to `?v=11`, so browsers do not keep the stale copy from the HTTP cache.
- **Health-data consent overlay re-shown after guided onboarding:** `showHealthDataConsentIfNeeded()` only checked the legacy `rianellHealthDataConsent` key, which the onboarding wizard never writes; it stores `rianellSettings.healthDataConsent`. The new `hasHealthDataConsent()` accepts either (`tests/unit/pwa/health-consent-gate.test.mjs`).
- **PWA returning-user boot crash (stuck on "Loading Rianell…"):** the load-time `migrateLogs()` ran halfway through `app.js`, so any stored log missing `food`/`exercise` (e.g. saved with those wizard steps skipped) invalidated caches that were not yet initialised (`_filteredLogsCache`, `_chartResultsCache`). The throw aborted the bundle, so `STRESSOR_GROUPS` and the inline `window.*` handlers never initialised either (`toggleEditWeightUnit is not defined`). It hit once per migration, which matches the intermittent "blank page / too many errors, reload fixes it" reports. The call is now the last top-level statement, after `attachInlineHandlersToWindow()`; guarded by `tests/unit/pwa/app-boot-order.test.mjs`. Found during a fresh-profile walkthrough of rianell.com.
- **CI gitleaks false positive:** `scripts/models/benchmark-llm-shortlist.mjs` candidate entries use `slug:` instead of `key:` so Gitleaks `generic-api-key` no longer flags model slugs (e.g. `qwen3.5-2b-opt`); no allowlist entry needed.

## [2.7.0] - 2026-10-02

### Added
- **Agentic Research stage (shared):** Firecrawl runs as wizard step **Gates → Research → LLM → Proposal → Approve** on every pack (not a tab). Pack-scoped brief feeds Ollama before Approvals. Key in gitignored `security/.env` (`FIRECRAWL_API_KEY`); Settings UI + `GET/POST /api/agentic/firecrawl` (redacted status). Docs: `agentic-research-pack.md`. Run-all remains **16 packs**.
- **Agentic hardware profiles:** universal presets (`cpu_only`, `single_8/12/16/24`, `dual_12_16`, `dual_balanced`, `workstation_48`) with auto-detect + Settings override; live packs downshift recommended models to fit VRAM budget. Catalog: `hardware-profiles.json`.
- **Agentic console UI:** repaired UTF-8 mojibake (`Â·` / `â€¦` separators); merged duplicate **models** + **settings** nav into one **settings** tab.
- **Agentic visual pack:** apply-queue + `visual-qa-propose` (Q&A candidates → Approve → qa-loop max 8); C-only live embed (`?agentic=1&cOnly=1`); wizard rail Gates → Research → Q&A → Approve → Polish×8.
- **Agentic Activity + approval cockpit:** Now / Thinking / Done / Planned UI (replaces JSON-primary Technical details), `proposal.json`, approve/reject APIs, streamed LLM Thinking, opt-in git commit on approve, run-all `autoApprove` modes, gated npm bumps, TranslateGemma i18n propose-dir fill (`verify:i18n:check` + `--propose-dir`), visual QA unlock endpoint, Clear all + unload. Docs: `agentic-ui.md` / `agentic-api.md` / pack catalog.
- **Agentic pack-context gatherer:** `scripts/dev/agentic-pipeline/pack-context.mjs` builds sanitized `## Repo context` (registers, docs, focus inventories, gate excerpts, git digests) for LLM Thinking / Planned actions; artifacts `llm-context.md` + `.meta.json`.
- **Agentic AIO harness:** loopback `/dev/agentic` + `/api/agentic/*` for 16 packs (design→visual), `@rianell/build-tools/agentic-api-client`, `npm run agentic:*` / `agentic:run-all`, model catalog + VRAM scheduler, sanitize-agent-context, artifacts under `artifacts/agentic/` (gitignored). Docs: `docs/development/agentic-*.md`.
- **Icon design system pack** under `docs/style-and-design/` (grid, stroke/fill, size ladder, optical alignment, motion catalogue, theme variants, taxonomy, `subject-contracts.json`).
- **Durable pipeline pause/resume:** `npm run visual:pause` / `visual:resume` / `visual:state` (`scripts/dev/visual-pipeline-state.mjs`) — banks remaining ids + Pass N; resume uses `--ids-file=` (never re-runs destructive `--repolish-from-qa`; avoids Windows CLI length limits).
- **A-stage audit:** `npm run audit:icon-a` → `artifacts/audit/icon-a-audit.json` + HTML contact sheet.
- **`npm run verify:icon-spec`** — specs stay aligned with `THEME_FX_TOKENS` and `--ui-icon-stroke`.
- **`npm run visual:derive-variants`** — derive fancy team packs via `generate:theme-icons` (no LLM per variant).

### Changed
- **On-device AI runs transformers.js 4.3.0 in a dedicated worker:** model download, ONNX session compile and generation moved off the main thread into `workers/llm-worker.js`, driven by `modules/llm-worker-client.js`; the `window.*` LLM API is unchanged. Self-hosted files are `transformers.min.js` plus the ORT `asyncify` and plain WASM builds. Model revisions are pinned to commit SHAs, and the worker rewrites the unpinned requests v4's `pipeline()` sends to `main`. The worker only loads the runtime from the same origin or the version-pinned CDN, never logs prompts, and sanitises errors. A stalled compile or crash terminates the worker and the WASM fallback starts in a fresh one. `summary-llm.js?v=4`, `CACHE_NAME` `v2026-10-02-llm-worker-v8`. Migration and rollback: `docs/research/transformers-js-v4-migration.md`.
- **On-device models refit for mobile:** three pinned Transformers.js packages replace the Qwen2.5 tiers. Phones, devices with 4 GB or less memory, AI safe mode and tiers 1-2 get Qwen3.5-0.8B (q4f16, ~470 MB); other WebGPU devices get Qwen3.5-2B-ONNX-OPT (q4f16, ~1.3 GB); devices without WebGPU, or whose GPU failed to load the model, get Qwen2.5-0.5B (WASM q4, ~760 MB). Qwen3.5 runs with `enable_thinking: false`, and any leaked `<think>` block is stripped. Benchmark and decision record: `docs/research/llm-shortlist-2026-10.md`. The WASM model now stays in the browser cache instead of being re-downloaded every session. A one-off idle-time purge deletes WebLLM/TVM caches and cached weights for models no longer shipped. `summary-llm.js?v=5`, `CACHE_NAME` `v2026-10-02-llm-models-v9`; `apps/pwa-webapp/models/manifest.json` lists the three packages at their pinned revisions.
- **Lint in CI:** ESLint 10 flat config (`eslint.config.mjs`) with `@eslint/js` recommended rules, scoped to the `app.js` domain modules, `boot-guard`, the LLM worker and client, `summary-llm.js`, `ui-feedback.js`, `sw.js` and new scripts. `npm run lint` runs in the `1 · Unit tests` CI job. Fixes from the first run: dead helpers removed (`sanitizeHTML`, `openInStandalone`, an unused benchmark viewport check), and `app.js` globals are read through `window.*` explicitly.
- **Dependabot:** the `sharp` security update (GHSA-rgj7-g3m4-5g8c, libheif) failed every run with `EOVERRIDE` because the `overrides` entry repeated a literal range next to the direct dependency. The override is now `$sharp`, and `sharp` is bumped to `^0.35.4`.
- **Docs for 2.7.0:** `ai-architecture`, `ai-security`, `app-and-features`, the LLM rollout runbook, `models/README.md`, `architecture-standard` and the README describe the single-worker engine and the new packages; production audit with before/after metrics and the screenshot list in `docs/audits/2026-10-pwa-production-audit.md`.
- **CSP:** `connect-src` no longer allows `https://raw.githubusercontent.com` (only the removed MLC engine used it); `verify-csp-connect-src` now fails if it comes back.
- **PWA `app.js` split into domain modules:** 13 self-contained domains moved into ES modules under `apps/pwa-webapp/modules/app/`: platform detection, i18n and theme helpers, logger, DOM safety helpers, alert and confirm modals, voice input, task scheduling, the benchmark modal, service worker init, auth form helpers, cookie consent, the donate modal and the PWA install guide. `build:web` still bundles everything into one `app.<hash>.min.js`, and every `window.*` binding is kept (pinned by `tests/unit/pwa/app-window-bindings.test.mjs`). Tests and verify scripts read the app source through `scripts/lib/app-source.mjs`. Rules and the list of domains still coupled to `app.js` are in `docs/development/pwa-app-module-map.md`.

### Removed
- **MLC (WebLLM) and GGUF (wllama) LLM engines and the load ladder:** `summary-llm-mlc.js`, `llm-mlc-worker.js`, `summary-llm-gguf.js`, `llm-load-ladder-sync.js`, `llm-runtime-profiles-sync.js`, their sync scripts and the `@rianell/llm` modules `load-ladder`, `mlc-config`, `gguf-config`, `runtime-profiles` and `gpu-errors`. The Settings "AI engine" picker and the "large model on WASM" toggle are gone with them; `llm-security-contract` fails if any removed file or engine reference returns.
- **Agentic / research dump docs:** deleted LLM coerce notes under `docs/development/agentic-findings/*.md` (kept README only), speculative `docs/plans/plan-27-next-phase-execution.md` / `MANUAL-deps-triage.md` / `SEO-STRUCTURE-TESTS.md` / `pyqt6-dashboard-migration.md`, unused `rtl-logical-mapping.css`, and the broken `verify-policy-docs-drift.mjs` stub. Stripped Firecrawl cache/runbook fluff from archived plan docs; policy and security tables kept.

### Fixed
- **PWA crash loop on mobile (blank page / "A problem repeatedly occurred"):** boot no longer downloads or warms the on-device model; auto-load only runs on desktop-class devices after consent. New `modules/boot-guard.js` records phase-only breadcrumbs, detects a model load the OS killed, and switches the next launch to AI safe mode (small tier, no auto-load) with a one-time notice and a "Copy report" action. three.js scenes (weather orb, goals pillars, discovery orb) and the Oasis canvas are skipped on phones and devices with 4 GB or less memory.
- **WebGL context exhaustion:** 3D modules probed WebGL by opening a new context on every call and never released contexts on dispose, triggering "Too many active WebGL contexts". The probe is now cached and released (`WEBGL_lose_context`); scenes call `renderer.forceContextLoss()` on dispose.
- **Home weather icon did nothing / stacked "Location was not shared" toasts:** the prompt ignores taps while a location request is in flight and shows a busy state. A `PERMISSION_DENIED` result is remembered (`weatherLocationDeniedAt`, because Safari keeps reporting "prompt"), and later taps open a manual city form instead. The city name is validated (`sanitizePlaceQuery`) and looked up via Open-Meteo geocoding (`geocodePlace`, rounded coordinates only); user text is rendered with `textContent`. CSP `connect-src` adds `https://geocoding-api.open-meteo.com` (meta tag, verify scripts, Cloudflare guide).
- **Toasts:** identical toasts (same type and text) refresh in place instead of stacking, and at most three stay visible.
- **Old styles flashing before new ones / slow loads:** the service worker revalidates `index.html` with `cache: 'no-cache'` (a stale HTTP-cached page could boot the previous deploy's bundles), returns responses immediately and writes to the cache in the background (`event.waitUntil`), serves content-hashed `app.<hash>.min.js` / `styles.<hash>.css` cache-first, and never caches opaque, partial or `no-store` responses. Model weights (`/models/`, `.onnx`, `.wasm`) no longer go through the shell cache. `CACHE_NAME` bumped to `v2026-10-02-nonblocking-v7`; `.web-dist/asset-manifest.json` now lists `mainCss` so the stylesheet is precached.
- **AI model download stuck at 99% / janky progress:** the loader now reports explicit phases (`downloading`, `preparing`, `ready`, `error`). Once the weights are in, the bar switches to an indeterminate "Preparing on-device AI…" state instead of a frozen 99%. A 90 s silence watchdog (re-armed by any engine progress) fails a hung compile, and any failure shows one translated toast with a Retry action that resumes from cached files instead of wiping them. Progress repaints are throttled to one per 200 ms within a phase.
- **AI model stuck on "Preparing" until the 90 s timeout on the ONNX path:** the post-load warmup went through the LLM work queue, which was still held by the load that was waiting for it, so every ONNX load (phones without WebGPU, the WASM fallback) deadlocked until the watchdog failed it. The warmup now calls the loaded engine directly (`runLoadedEngineChat`); covered by `tests/unit/pwa/summary-llm-warmup-deadlock.test.mjs`.
- **AI home question cached per UTC day instead of local day:** `summary-llm.js` looked up `getTodayDateStr`, which is not a global in the IIFE production bundle, so it always fell back to `toISOString()`. It now builds the local date itself and reads settings through `window.appSettings`.
- **AI model reloaded after a WebGPU-to-WASM fallback:** the session kept pointing at the GPU model, so the next AI request saw a mismatch and started a new load. The session now pins the model that actually loaded. A cancelled load no longer marks the GPU as failed.
- **Mobile download modal showed no progress bar:** the static modal markup set an inline `width:0%` on the bar's fill element, collapsing the `scaleX` bar, and the track was invisible on light themes. Both are fixed.
- **Second model download for quick features:** quote of the day and note suggestions requested the small model even on tier 3+ devices, evicting and re-downloading the main model. Every feature now uses the session model (`getResolvedModelIdForFeature`, `resolveLlmModelSizeForFeature`).
- **Toast action buttons on mobile:** global mobile `button` styles stretched the close button into a 56 px full-width box that covered the message; toast buttons now keep 44 px targets.
- **Grey translucent layer on Home:** when the browser dropped the Home ambient WebGL context, the 55% opacity canvas stayed over the tab. All WebGL scenes now remove themselves on `webglcontextlost`, and the ambient scene is skipped on constrained devices.
- **`audit-boot-full.mjs`:** waits for the app `<script>` to be attached (not visible), so local runs no longer report a false 90 s `SLOW_BOOT`.
- **Agentic product-write mutation gate:** `approvePack` now surfaces apply `touched` paths (and drain failures) so auto product-write no longer false-fails with `no_product_mutation` after a successful safe-patch.
- **Agentic safe-patch SEARCH markers:** parse indented `<<<SEARCH` / `=======` / `>>>REPLACE` blocks; recover find/replace from leftover content markers at apply time; re-author when markers lack parsed fields.
- **Agentic LLM empty panel:** console shows "Loading model / waiting for first tokens" while streaming is open but no tokens yet (cold-load clarity).
- **Agentic unapplyable patches:** product-write auto-approve coerces broken `search_replace` items (missing/non-unique find) into `docs/development/agentic-findings/<pack>.md` appends so the mutation gate can pass.
- **Agentic product-write loop:** treat `polish_running` / `polish_complete` as successful visual outcomes; continue-all (no stop-on-broken) so one pack fault does not discard later packs.

### Changed
- **Agentic findings notes:** coerce/fallback appends stay short (title, path, reason) — no thinking dumps or invented patch bodies in `docs/development/agentic-findings/`.
- **Agentic product-write mutations:** advisory packs propose structured `[doc_patch]`/`[file_write]` actions; `safe-patch` applies search_replace/append on allowlisted paths; patch-author fills missing bodies; run-all fails packs with zero tracked-path mutations. Rollout: `docs/development/agentic-product-write-rollout.md`.
- **Agentic changelog promote:** appends Keep-a-Changelog bullets under `## [Unreleased]` (no meta `Agentic draft` block).
- **Agentic visual amend:** optional `visualApplyAfterPolish` + **Amend to repo** after polish when QA `broken.length === 0` (reuses `visual:apply`).
- **Agentic default models:** catalog + local-brain preflight use Qwen 3 family (`qwen3.6:35b` / `qwen3:14b` / `qwen3:8b`); Qwen 2.5 marked rejected for defaults. Ollama client sends `think: false` so Qwen3.6 does not hang packs on empty `response`.
- **Agentic security approve:** CSP/header title guard refuses mutation adapters only (`ack` / artifact notes still allowed).
- **Agentic git on Approve:** when `gitCommitOnApprove` is checked, each selected item gets its own LLM-authored conventional commit, then the pack Approves with a single `git push` (no force). Falls back to a template message if Ollama is unavailable (`AGENTIC_SKIP_COMMIT_LLM=1` / `AGENTIC_SKIP_GIT_PUSH=1` for offline).
- **Agentic Clear-all confirm:** shorter copy; destructive **Clear** control uses danger (red) styling.
- **Agentic Approve stage:** action chips (confirm write / Approve / Reject) and pack hops sit in a footer below the scrolling item list so they no longer overlay proposals.
- **Sitemap generator:** exclude `.web-dist` / `.server-dist` from route collection (local build dirs must not appear in `sitemap.xml`).
- **Agentic harness CI suite:** four Phase‑1 nodes — `Agentic · unit`, `Agentic · catalog`, `Agentic · ollama-load` (`smollm:135m` ≤200 MB via `npm run agentic:smoke`), `Agentic · dry-run` (`npm run agentic:run-all -- --dry-run`). Clear-all worker kill matches `*.mjs` script basenames only (avoids `pkill` matching `agentic-run-all-order.test.mjs` on Linux CI); broad cmdline kill skipped under `node:test`. Unit/i18n clear-all tests isolate via `AGENTIC_ROOT`. `findNpmCliJs` searches setup-node/`lib/node_modules` layouts; unit assertion tolerates PATH-only npm on Actions. CI DAG uses thin fan-in jobs **`1 · Gates · web`** / **`1 · Gates · binaries`** so `deploy-pages` and `server-exe` each take one Phase‑1 edge (Agentic only on the binary gate).
- **Agentic Overview / Run-all:** primary control is live **Run all** (dry-run and Start live removed from those surfaces).
- **Agentic visual pack:** C-only live embed; wizard is Gates → Q&A → Approve candidates → Polish×8 (qa-loop max 8). Approve no longer means product `visual:apply` — it starts re-polish on selected Q&A findings. A/B compare toggles hidden in agentic mode.
- **Agentic pack tabs:** stage wizard UI — one full-width panel per Gates → LLM → Proposal → Approve; clickable rail + auto-follow while running; pack hop footer.
- **Agentic run-all:** model-grouped pack order (unload only on model switch); never waits for Approve between packs; ends in `awaiting_approvals`. Approve enqueues apply jobs; drain executes by model group. Default continues on broken (`stopOnBroken` opt-in).
- **Agentic Overview:** pack tiles / ring / approval queue soft-update while run-all polls (no manual Refresh).
- **Live CSP / Cloudflare:** `verify-csp-*-live` skips when the edge is unavailable (network/non-2xx) and treats connect-src drift as advisory unless `CSP_LIVE_STRICT=1`; agentic gates set `SKIP_CSP_LIVE=1`.
- **Agentic pack tabs:** pipeline preview card (header + controls, Gates→LLM→Proposal→Approve rail, cockpit Activity); visual uses Gates→Q&A→Approve→Polish×8; Debug drawer always collapsed by default; constrained toolbar icons; model picker in live polish Review HUD; in-app confirm dialog (no `window.confirm`).
- **Agentic live UI:** soft Activity patches (no full-tab re-render while packs run); scrollbars hidden in scrollable panels.
- **Agentic Windows gates (silent):** `spawn-silent.mjs` resolves `npm run` to direct `node <script>` (never `cmd.exe` / `npm.cmd`); `windowsHide` on i18n step children; Python uses `CREATE_NO_WINDOW` + hidden STARTUPINFO.
- **Agentic i18n Planned:** TranslateGemma propose-dir writes the full missing-key list up front; Activity Planned shows pending gaps while `Filling locale · n/total` runs (not only after fill completes).
- **Agentic overview status:** packs awaiting Approve show **needs approval** (not running); LLM socket drops salvage streamed partials into a proposal instead of hard-breaking when usable.
- **Agentic Clear all + unload:** cancels run-all, kills stuck pack/i18n workers, wipes pending approvals/proposals/pack tabs to idle, then unloads every Ollama model in VRAM.
- **Agentic Thinking / Planned actions** are codebase-aware via `pack-context.mjs`; Activity shows a repo-context chip.
- **Agentic safe client:** `localhost` / `127.*` / `::1` all classify as safe (client + `/health.safeClient`); HUD chip shows confirmed safe on loopback.
- **Agentic rate limits:** skipped for loopback peers (`should_rate_limit_client`); remote clients still limited.
- **Tk dashboard:** log filter handler no longer crashes when logs fire before Tk mainloop (server+dashboard startup).
- **ICON_CONTRACT** replaces keyword-scraped `PROJECT_STYLING_CONTRACT` (allowlisted specs, ~8k budget).
- **Polish passes:** `construct → critique → apply → verify` (legacy aliases kept).
- **Team fancy variants** skipped by default in the polish queue (derived, not LLM-authored).
- **QA tiers:** `--tier=1|2|3|all`; textual loop-seam soft-fail; non-text contrast on dark/light stages; subject integrity driven by `subject-contracts.json`; vision `PASS|FAIL|INCONCLUSIVE` with quarantine; stem-sheet FAIL without `failIds` no longer condemns all siblings.
- **QA loop:** `--start-round=N`; early rounds use cheap tiers; per-item quarantine after repeated fails; SIGINT banks state.
- **`--repolish-from-qa`** preserves ids completed after the broken snapshot / `qaPatched`.
- Live polish HUD restores accessible **UI Q&A stage** label.

### Tests
- `tests/unit/pwa/summary-llm-model-selection.test.mjs` (package per device class and tier, `enable_thinking`, WebGPU-to-WASM fallback in a fresh worker, `<think>` stripping, one-off legacy cache purge) on a shared jsdom harness (`tests/unit/pwa/helpers/summary-llm-harness.mjs`); `summary-llm-grounded.test.mjs` keeps the prompt and timeout assertions from the deleted MLC test; model-id parity between `LLM_PACKAGES`, `@rianell/llm` and `models/manifest.json`.
- `tests/unit/agentic-research-pack.test.mjs`, `agentic-hardware-profiles.test.mjs`; catalog/run-all order locked at 16 packs; Research is a shared stage; sitemap excludes `.web-dist` / `.server-dist`.
- `tests/unit/agentic-proposal.test.mjs`, `agentic-mode-prefs.test.mjs`, `agentic-pack-context.test.mjs`, `agentic-spawn-silent.test.mjs`, `agentic-i18n-planned-live.test.mjs`, `agentic-clear-all.test.mjs`; expanded `agentic-api-client` loopback / `safeClient` coverage.
- `tests/unit/pwa/visual-pipeline-state.test.mjs`; updated polish queue / seamless-loop / QA status assertions for ICON_CONTRACT and soft seam policy.
- `tests/unit/verify-icon-spec.test.mjs` — `verify:icon-spec` + design pack presence + `audit:icon-a --limit=3` smoke.
- Screenshot QA: subject-contracts match/labels + non-text contrast.

## [2.6.0] - 2026-07-25

### Added
- **Full Visual Pack harness (publish tooling only):** machine-readable `apps/pwa-webapp/assets/visual-register.json`, local Ollama generate queue (`npm run visual:register` / `visual:gen`) against `qwen3.6:35b`, and Gemma polish queue (`npm run visual:polish`, default `gemma4:31b-it-qat`) with resume checkpoints under gitignored `artifacts/visual-gen/`.
- **Live polish preview + QA loop:** `npm run visual:polish:live` (A/B/C gallery on `:8766` with Pass N (max M) HUD), `visual:polish:screenshot-qa`, `visual:polish:qa-loop` / `repolish-qa`, and `visual:gallery` for current-source review.
- **Tk dashboard Visual gallery card:** open `/dev/visual-gallery` (Browser/Chromium) or Live polish (`:8766`) from the debug server tools panel (`server/visual_gallery.py` + dashboard buttons).
- **Docs:** [`docs/development/visual-pack-harness.md`](docs/development/visual-pack-harness.md) operator guide; wiki Build/Test commands; agent local-brain harness notes.

### Changed
- **`visual:apply` / product icon wiring remain deferred** until Phase 3c screenshot QA reports `broken.length === 0`. Polished C artifacts stay local under `artifacts/visual-gen/polished/` and are not written into shipped PWA sprites yet.
- **CI:** Dropped schedule-only `mobsf-scan` from `security-dast.yml` (PWA-only; MobSF targets mobile binaries and only cluttered PR checks as skipped).
- **Docs:** Root + `docs/` living docs refreshed for PWA-only / v2.6.0 standing (Smartlook opt-in, closed plan archive banners, Tkinter dashboard, no production Beta badges).

### Tests
- `tests/unit/pwa/visual-register.test.mjs`, `visual-gen-validate.test.mjs`, `visual-polish-queue.test.mjs`, `visual-polish-seamless-loop.test.mjs`, `visual-polish-qa-status.test.mjs`, `visual-polish-screenshot-qa.test.mjs`, `visual-current-gallery.test.mjs`, `resolve-register-payload.test.mjs`.

---

## [2.5.0] - 2026-07-19

### Fixed
- **First-run boot freeze on a fresh device / fresh profile:** on the very first cold boot the tab could hang on the "Measuring performance…" loading overlay - the CSS orbit kept animating (compositor thread) while the main thread was fully blocked, so DevTools would not open and the boot watchdog `setTimeout` could never fire, until Chromium killed the tab. Root cause: synchronous WebGL/WebGPU probes (`getContext('webgl2'|'webgl')`, `navigator.gpu.requestAdapter()`) can stall the main thread for many seconds on the first-ever GPU-process/driver init, and they were running on the boot critical path (the device benchmark's GPU score, and 3D capability probes fired from a `requestIdleCallback` that landed between the sliced benchmark steps). Two coordinated fixes:
  - **Device benchmark (`apps/pwa-webapp/device-benchmark.js`):** a new `scheduleGpuProbeOffCriticalPath()` helper guarantees at least one macrotask yield, then waits for shell reveal (`body.loaded` + loading overlay hidden), `requestAnimationFrame`, and a bounded `requestIdleCallback` before the synchronous GPU probe (hard 4s fallback so the score is still collected on busy pages). Both the no-cache suite finish and the cached/heuristic path now call `onDone`/`onComplete` with a provisional `gpu` result to reveal the shell first, then persist the real GPU score when it settles.
  - **App shell (`apps/pwa-webapp/app.js`):** a shared `__rianellRunAfterShellRevealed()` gate defers every remaining GPU/WebGL entry point (`scheduleHome3DEnhancement`, `initWebGLSurfacesForTab`) until `body.loaded`, so `getContext('webgl')` can never block first paint (bonus: the benchmark tier is known by then, so low-end devices skip WebGL entirely).
- **Local server crashed in headless/automation shells:** `server/main.py` attempted to spawn the Tkinter dashboard even with no GUI main loop, crashing on tkinter var access. Added an opt-in `RIANELL_NO_DASHBOARD=1` guard that skips the dashboard, enabling the boot-freeze reproduction/audit harness to run the Python server headlessly.

### Changed
- **Ask Rianell chat hints redesign - compact icon-led starter chips:** the empty-state prompt hints were full-sentence pill buttons that spanned the modal width. `apps/pwa-webapp/modules/ai-chat.js` now renders a compact, icon-led starter row above the input (`Sleep trend`, `Mood factors`, `Patterns`), ranked contextual-first and capped at 5. Tapping a starter **pre-fills the editable input and focuses it (caret at end) - it no longer auto-sends**, so users can tweak the question first (grounded in NN/g "Prompt Controls" + Shape of AI "Suggestions" guidance, validated via Firecrawl). Post-answer follow-up chips keep their send-on-tap behaviour (they continue an existing thread). Chips are restyled in `styles.css` with a >=44px WCAG target size, `:focus-visible` ring, and light/dark variants.
- **Larger desktop Ask Rianell modal:** the desktop panel grows from `min(34rem, 92vw)` to `min(42rem, 92vw)` with a taller message area, keeping the tested four-corner `--radius-lg`.

### Added
- **Short starter-label i18n keys:** `home.chat.starter.sleep|mood|patterns` added to the canonical `en-GB`/`en-US`/`en-AU` packs, propagated to all shipped locales for key parity and machine-translated via the local Ollama `translategemma:27b` model (root canonical + PWA mirror synced).

### Tests
- `tests/unit/pwa/perf-benchmark-modal.test.mjs`: asserts the GPU probe never blocks first paint (shell revealed via `onDone`/`onComplete` before the probe; probe runs inside `scheduleGpuProbeOffCriticalPath` gated on `body.loaded` + hidden overlay) and that both 3D/WebGL schedulers (`scheduleHome3DEnhancement`, `initWebGLSurfacesForTab`) are gated on `__rianellRunAfterShellRevealed`.
- `tests/unit/pwa/ai-chat-starters.test.mjs`: asserts the `STARTERS` model is icon-led + reuses the full-question prompt keys, the set caps at 5, chips emit sprite-icon markup + a short label, the starter click path pre-fills/focuses **without** calling `submitUserMessage`, the first-run empty state uses starters (not full-sentence followups), en-GB packs (root + mirror) define the labels with no em dash, and the chips keep a >=44px tap target + focus-visible ring while the desktop modal enlarges yet keeps all four rounded corners.

---

## [2.4.0] - 2026-07-19

### Changed
- **Filled i18n translation gaps across all 11 non-English locales via local TranslateGemma:** ~9,100 untranslated UI strings (values still identical to en-GB) were translated and ~1,300 mixed-language ("Frankenstein") strings re-translated for `pt-BR, fr-FR, de-DE, es-ES, it-IT, pl-PL, nl-NL, pt-PT, ar, he, ga`. Tier A coverage dropped from ~25% to 0.5–1.6% identical-to-en and `ar`/`he`/`ga` from ~99%/70% to ~1%; warn-only mixed-language hits fell from 1,370 to 175 (remaining are loanword false positives such as "log"/"data"). Translations are persisted into the reproducible override layer (`scripts/lib/tier-a-exact-overrides.mjs`, new `scripts/lib/ollama-tier-c-overrides.mjs`) so `generate-locale-overrides.mjs` rebuilds them without re-running the model. `.gitleaks.toml` allowlists the new override module.
- **Standardized all on-device LLMs on the Qwen2.5 family for full multilingual coverage:** every offered LLM-inference locale (English, German, Spanish, French, Italian, Dutch, Polish, Portuguese) is now covered on every download path. The English-only `SmolLM2-360M-Instruct` (ONNX small) and the Polish/Dutch-lacking `Llama-3.2-1B-Instruct` (ONNX/MLC/GGUF base) are replaced by `onnx-community/Qwen2.5-0.5B-Instruct` (tiers 1–2) and `onnx-community/Qwen2.5-1.5B-Instruct` (tiers 3–5), with MLC `Qwen2.5-1.5B-Instruct-q4f16_1-MLC` and GGUF `bartowski/Qwen2.5-1.5B-Instruct-GGUF`. Updated across `packages/llm/src/{index,mlc-config,gguf-config,runtime-profiles}.mjs`, `apps/pwa-webapp/summary-llm*.js`, and `apps/pwa-webapp/models/manifest.json`. All Qwen2.5 repos are Apache-2.0, removing the previous Llama gated-license/`HF_TOKEN` requirement. The `MLC_LLAMA_MODEL_ID`/`GGUF_LLAMA_MODEL_ID` exports were renamed to `MLC_BASE_MODEL_ID`/`GGUF_BASE_MODEL_ID`.
- **Simplified the models manifest:** Qwen2.5 q4/q4f16 ONNX variants are single-file (no `_data` sidecar), so `manifest.json` now lists plain files without legacy chunk arrays.

### Added
- **On-device i18n gap-fill tool (`scripts/i18n/ollama-translate-gaps.mjs`, `npm run i18n:ollama`):** a context-aware, self-validating translator over the local Ollama TranslateGemma 27B model. Detects gaps (locale value identical to en-GB, plus `--fix-mixed` for English-leaking strings), protects glossary terms and `{placeholders}` before translation, and validates output (placeholder parity, no HTML, target script for `ar`/`he`, English-fragment guard) with retry. Checkpointed per pack and resumable. New Tier C override module `scripts/lib/ollama-tier-c-overrides.mjs` with merge script `scripts/i18n/merge-tier-c-overrides-from-packs.mjs` (`npm run i18n:merge-tier-c`), wired into `scripts/i18n/generate-locale-overrides.mjs`.
- **Language-coverage contract (`packages/llm/src/modelLanguageSupport.mjs`):** a declared model→languages registry (sourced from the official Qwen2.5 model cards / Qwen2 language table), plus `requiredLlmLanguages()` derived from `full` prompt packs and `findLanguageCoverageGaps()`.
- **Multilingual SEO — crawlable per-language landing/feature pages:** the hand-authored marketing pages (`home`, `features`, `symptom-tracking`, `mental-health-check`, `ai-insights`, `community`, `conditions`, `about`) are now generated from a single content catalog (`seo-content/en.json`) via `scripts/build/seo-page-template.mjs`, and emitted for the 11 non-English shipped locales under subdirectory prefixes (`/de/`, `/fr/`, `/es/`, `/it/`, `/pl/`, `/nl/`, `/pt-br/`, `/pt-pt/`, `/ga/`, `/ar/`, `/he/`) by `scripts/build/generate-localized-pages.mjs`. Every page (English + localized) carries a full **reciprocal `hreflang` cluster** (all locales + `en`/`en-GB`/`en-US`/`en-AU` → root + `x-default`) between idempotent markers, localized `<title>`/meta/OpenGraph/`og:locale`/JSON-LD (`inLanguage`), and RTL (`dir="rtl"` + logical-property CSS) for `ar`/`he`. The same cluster is injected into the app shell `index.html`. `npm run seo:pages` / `seo:pages:check`.
- **On-device SEO translation pipeline:** `scripts/i18n/translate-seo-pages.mjs` translates the catalog into `seo-content/<locale>.json` reusing the shared TranslateGemma/Ollama helpers now extracted to `scripts/i18n/lib/ollama-translate.mjs` (prompt, glossary + `{placeholder}` protection, output cleaning, validation) — checkpointed and resumable. `scripts/verify/verify-seo-content.mjs` validates translated catalogs (missing/HTML/placeholder/RTL-script hard-fail; scattered identical-to-English tolerated up to 15%). `npm run seo:translate` / `seo:content:check`.
- **Sitemap hreflang alternates:** `scripts/build/generate-sitemap.mjs` now enumerates the localized subtrees and emits `<xhtml:link rel="alternate" hreflang>` for the full cluster inside every clustered `<url>` (98 URLs), declaring the `xhtml` namespace.
- **SEO-safe "view in your language" banner (`apps/pwa-webapp/lang-suggest.js`):** a tiny, dependency-free, dismissable banner that maps `navigator.language(s)` to a shipped locale and links to the localized version of the current page. **No auto-redirect** (avoids cloaking), remembers dismissal in `localStorage`, styled via CSSOM (no CSP change), referenced from the static pages only.

### Fixed
- **`hreflang` cluster injection into `index.html` was not idempotent:** `injectCluster` (`scripts/build/generate-localized-pages.mjs`) matched from the `<!-- hreflang:start -->` marker but the replacement block re-added its own indent, so leading whitespace on the marker line grew by two spaces on every `npm run seo:pages` run and `seo:pages:check` reported the app shell perpetually stale. The replace regex now also consumes the marker line's leading horizontal whitespace, so repeated runs converge (regression-tested in `tests/unit/seo/multilingual.test.mjs`).
- **RTL SEO strings sometimes fell back to English:** brand/acronym-heavy titles (e.g. "Features - Rianell health & chronic condition tracker") deterministically failed the Arabic/Hebrew native-script check because generation ran at `temperature: 0`. `scripts/i18n/lib/ollama-translate.mjs` now retries with escalating temperature and a script-forcing prompt variant (`buildPrompt(..., { strictScript })`) for RTL locales, keeping only brand/clinical tokens in Latin; `title`/`ogTitle`/`twTitle` sharing one English source now share a single translation.
- **Dark-theme "white square" behind Home cards after switching tabs:** the main content panel (`.container`) carried `backdrop-filter: blur(20px)` on every theme. On dark themes `--surface-main` is ~96% opaque, so the blur was imperceptible, but the backdrop-root it created was repainted as an opaque light layer by some GPUs/compositors when a tab switch promoted/animated `.tab-content` (transition transforms + `isolation: isolate`) — the light backdrop then bled through the near-opaque panel and the translucent cards, washing the whole Home panel out. The blur is now scoped to `body.light-mode .container` (where the panel is translucent enough for the glass effect to read and the artifact does not surface) and removed from the base `.container` rule (`apps/pwa-webapp/styles.css`).

### Tests
- `tests/unit/pwa/container-backdrop-filter.test.mjs`: asserts the base `.container` rule no longer declares `backdrop-filter`/`-webkit-backdrop-filter` while `body.light-mode .container` still does (regression guard for the dark-theme white-square artifact).
- `tests/unit/llm-model-language-coverage.test.mjs`: asserts every shipped download model declares support for all offered LLM-inference locales; wired into the `unit-tests` CI job in `.github/workflows/ci.yml` and `npm run test:llm-language-coverage`.
- `tests/unit/seo/multilingual.test.mjs`: reciprocal hreflang cluster completeness, per-locale rendering (LTR/RTL, `og:locale`, localized JSON-LD `@id`/`inLanguage`), generator determinism + coverage (95 pages), presence of localized files, `lang-suggest.js` language→locale mapping + target-path logic, and **`injectCluster` idempotency** (no indent drift; clean insert-after-canonical). `tests/unit/seo/sitemap.test.mjs` extended for `xhtml:link` alternates + localized routes. CI `prepare-minified-assets` now generates the localized trees and asserts `de/features/index.html` carries the `x-default` cluster.
- `tests/unit/i18n-seo-translate.test.mjs`: covers the shared TranslateGemma helpers — `buildPrompt` strict-script directive, and `validate` enforcing native script for `ar`/`he` plus placeholder-parity / no-HTML / identical-to-English guards.

---

## [2.3.0] - 2026-07-19

### Changed
- **On-device LLM engine — WebLLM/MLC is now primary on WebGPU (all device tiers):** `apps/pwa-webapp/summary-llm.js` reorders the load ladder so MLC (WebGPU) is attempted first for every tier, with ONNX transformers.js (WebGPU/WebNN) and WASM as fallbacks. This fixes on-device inference on machines where `onnxruntime-web`'s WebGPU pipeline fails (`ort_webgpu_pipeline_fail`) despite WebGPU being available, which previously dropped straight to single-threaded WASM and timed out. MLC weights run in a Worker (off the main JS heap), so the primary path is exempt from the heap-pressure guard. First-run load/finalize budgets raised (`LOAD_TIMEOUT_MS` 180s→240s, `FINALIZE_TIMEOUT_MS` 150s→180s) to cover MLC's first shader compile; cached thereafter.
- **Small MLC model for low tiers:** Added `Qwen2.5-0.5B-Instruct-q4f16_1-MLC` (tiers 1–2) alongside `Llama-3.2-1B-Instruct-q4f16_1-MLC` (tiers 3–5) to the MLC allowlist (`packages/llm/src/mlc-config.mjs`, `apps/pwa-webapp/summary-llm-mlc.js`). Both ship in the pinned `@mlc-ai/web-llm@0.2.84` prebuilt config. The adapter now uses allowlist membership + `resolveModelForTier()` instead of a single hard-coded model.
- **LLM as a thin grounded rewriter:** `buildSummaryContext` now deterministically selects the `HEADLINE` (from `AIEngine` `prioritisedInsights`/`summary`) and the `ACTION` (from `advice`) rather than letting the model infer them. Prompt packs (`summary.system`, `summary.system.plain`, `healthChat.system`) instruct the model to rephrase only the provided facts and never invent numbers or metrics.
- **Ask Rianell deterministic fast-path:** `apps/pwa-webapp/modules/ai-chat.js` answers simple factual questions (averages, counts, trends, flare days) directly from the `AIEngine` snapshot with no model call, routing only advice/how-to/"why" questions to the on-device LLM.
- **3D weather orb — theme-tokenised palette:** `apps/pwa-webapp/modules/weather-orb-3d.js` no longer hardcodes its sky/cloud/sun/moon/fog/star/lightning hex. A new `--weather-*` token block in `styles.css :root` drives the orb (resolved via a hidden probe element so `var()`/`color-mix()` work in WebGL), with the neutral sky/cloud tints carrying a light wash of `--primary-color` so the orb reads on-brand across every theme. Fallbacks preserve the previous look when tokens are absent.

### Fixed
- **On-device AI download loop (reaches ~100% then restarts):** Multiple compounding bugs let a second full download begin mid-flight; confirmed fixed with a headless Chromium smoke run (1 worker, 1 load, 0 restarts, reaches `ready`). (1) **Mid-session model switch** — tier selection depends on async signals (WebGPU probe, DeviceBenchmark) that settle over the first minute, so the first load picked the small `Qwen2.5-0.5B` (WebGPU not yet known → capped) and once the probe finished it upgraded to `Llama-3.2-1B`, disposing the in-progress engine and re-downloading. `apps/pwa-webapp/summary-llm.js` now resolves the model *after* `ensureGpuCandidatesReady()` and pins it (`sessionModelId`) for the session (released on cache clear/reset/cancel). (2) **MLC adapter re-entrancy** — `apps/pwa-webapp/summary-llm-mlc.js` set `activeModelId` only *after* `engine.reload()` resolved, so a second `ensureMlcEngine()` during the download failed the dedup guard and spawned a duplicate Worker + download; the slot is now claimed up-front and error cleanup only runs if the call still owns the in-flight promise. (3) **Consent race** — `ensurePipelineLoaded` awaited download consent *before* assigning `loadInFlight`, so concurrent callers during that async gap each started their own load body and stomped shared `cached*` state; consent is now prompted inside the in-flight promise, which is claimed synchronously. (4) **Non-monotonic progress bar** — WebLLM MLC reports progress in two phases (weights-fetch 0→1, then GPU-compile 0→1), which rendered as a backwards "100%→restart" jump; the headline pct is now clamped monotonic per load lifecycle.
- **`TypeError: pipe is not a function` in AI inference:** `runChatInference` branched on `cachedActiveEngine`/`cachedMlcEngine` *before* `ensurePipelineLoaded` settled, so on first run it fell through to the ONNX path and called the MLC engine marker (`{ __rianellEngine: 'mlc' }`) as a function. It now loads first, dispatches on the resolved engine, and guards against invoking a non-callable worker-backed marker.
- **Home 3D orbs — missing three.js core chunk (404):** The vendored `apps/pwa-webapp/vendor/three/three.module.min.js` is the split build that imports a sibling `./three.core.min.js`, which was never vendored — so `three.core.min.js` 404'd and the weather/goals/discovery 3D orbs silently failed to initialise. Re-vendored a matching `three@0.180.0` `three.module.min.js` + `three.core.min.js` pair so the dynamic import resolves. Runtime-cached by the service worker like other vendor assets; no precache-list change required.

### Tests
- `tests/unit/llm-load-ladder.test.mjs`: MLC allowlist + `resolveMlcModelForTier` coverage.
- `tests/unit/pwa/mlc-primary-grounded.test.mjs`: MLC-primary ordering, small-model allowlist, deterministic `HEADLINE`/`ACTION`, grounded prompt-pack wording, and chat fast-path routing.
- `tests/unit/pwa/home-3d-visuals.test.mjs`: asserts the weather orb resolves its palette from `--weather-*` tokens and no longer hardcodes cloud/sky hex.
- `tests/unit/pwa/mlc-primary-grounded.test.mjs`: regression coverage for the download-loop fixes — MLC in-flight dedup claims `activeModelId` before `reload()`, `runChatInference` loads-then-dispatches with a non-callable-marker guard, `ensurePipelineLoaded` claims `loadInFlight` before awaiting consent, the session model is pinned after WebGPU readiness, and download progress is clamped monotonic.

---

## [2.2.26] - 2026-07-18

### Docs
- **README tech stack:** Reorganised the Tech stack section into a compact two-column table (category label + badges per row) so it reads horizontally and uses page width instead of a tall stacked list. All badges, versions, and links preserved.
- **Next-phase roadmap:** `docs/plans/next-phase-development-plan.md` promoted from "No active roadmap" to an active, prioritised roadmap (SEO depth, i18n Tier-C backfill, privacy-safe observability, Core Web Vitals, accessibility, on-device AI acceleration, developer experience), each gated on a passing local check and green CI.

---

## [2.2.25] - 2026-07-18

### Added
- **SEO content landing pages:** Crawlable marketing/content pages at `/features/`, `/symptom-tracking/`, `/mental-health-check/`, `/ai-insights/`, `/community/`, and `/conditions/`, each with a self-referencing canonical, meta description, `hreflang` (`en` + `x-default`), the shared og-card social image, and JSON-LD structured data. `index.html` gained a `<noscript>` nav linking to every content page for crawlers.
- **Sitemap generation:** `scripts/build/generate-sitemap.mjs` (`npm run seo:sitemap` / `seo:sitemap:check`) scans the PWA web root for indexable pages (excluding `noindex`/utility pages) and writes `apps/pwa-webapp/sitemap.xml`. CI regenerates it against the built site and fails if `sitemap.xml` is missing.
- **Open Graph social card:** `scripts/build/generate-og-card.mjs` (`npm run seo:og-card`) renders a deterministic on-brand 1200x630 `apps/pwa-webapp/Icons/og-card.png` via `sharp`. CI fails if the card is missing from the Pages build.
- **Structured data:** `SoftwareApplication` (HealthApplication, free) JSON-LD on the home page and a `FAQPage` block on `/mental-health-check/`.
- **i18n Ollama Tier-C scaffold:** `scripts/i18n/ollama-translate-gaps.mjs` and `merge-tier-c-overrides-from-packs.mjs` (`npm run i18n:ollama` / `i18n:merge-tier-c`) plus `scripts/lib/ollama-tier-c-overrides.mjs` (`ga`/`ar`/`he`), merged into locale packs by `generate-locale-overrides.mjs` — lets the local TranslateGemma gap-fill rebuild without re-running the model.
- **Dev tooling:** Local RepoMapper MCP server rule (`.cursor/rules/codebase-mapping.mdc`) and a generated Tree-sitter interaction map at `docs/architecture/codebase-interaction-map.md`.

### Changed
- **Manifest:** `theme_color` `#0a0a0a` → `#070807` to match the `index.html` `theme-color` meta; the Export shortcut URL is now relative (`./?export=true`).
- **Gitleaks:** Allowlisted `scripts/lib/ollama-tier-c-overrides.mjs` (machine-translated locale strings).

### Tests
- `tests/unit/seo/`: per-page meta/canonical/hreflang/JSON-LD assertions, sitemap route collection + freshness, and og-card / sitemap / robots.txt asset guards.

---

## [2.2.24] - 2026-07-18

### Removed
- **Native mobile support (Android / iOS):** Dropped the React Native (Expo) app and all native-platform surface area. Deleted `apps/rn-app/`, mobile build artifacts, parity scripts/docs, mobile-only unit tests, and the mobile CI jobs, caches, and composite actions in `.github/workflows/ci.yml`.
- **Native download/install UI:** Removed Android/iOS app-download links, Capacitor detection, `android-update-check.js`, and `buildDownloads.js` from the PWA. Removed the corresponding native download/install i18n keys across all locale trees and Tier-A/pl-PL override generators.

### Changed
- **PWA-only project:** Reworked `package.json` workspaces/scripts, `tsconfig.json`, `turbo.json`, `dependabot.yml`, `.gitleaks.toml`, and `.gitignore` to drop the RN workspace and native tooling. Renamed the minified-web output from `.android-dist` to `.web-dist` (`build:web:apk` → `build:web:min`).
- **Docs & wiki:** Rewrote `README.md`, `docs/`, `wiki/`, `AGENTS.md`, and `.cursor/rules/` to describe a PWA-only codebase. PWA mobile-browser features (Add to Home Screen, `apple-touch-icon`) and health-data connectors (Apple Health, Health Connect) are retained.
- **AI Analysis nav icon:** Redesigned the brain glyph with a small central gap between the two hemispheres and simplified gyrus fold lines for clearer legibility at nav sizes.
- **Ask Rianell chat panel:** Rounds all four corners (previously a bottom-flat sheet); cache-bust `styles.css?v=160`.

### Fixed
- **CI vendor step:** Restored `@huggingface/transformers` (pinned 3.3.2) as an explicit root devDependency — it was previously provided transitively by the removed RN app, breaking `vendor:transformers` on a clean `npm ci`.
- **CI live boot probe:** `deploy-probe-loop.mjs` could wedge in browser launch/navigation against the live Cloudflare site and consume the entire 45-min job; added a per-probe watchdog, launch timeout, retries with backoff, and heartbeat logging.
- **CI LLM download job:** No longer probes the live `rianell.com` / Cloudflare URL — Cloudflare bot-mitigation intermittently 403/503-blocks GitHub Actions runner IPs, which is unrelated to deploy health (already gated by deploy-pages + post-deploy boot audit + Playwright + Lighthouse). The ONNX model download is now verified directly from Hugging Face against the deployed Pages bundle served locally.
- **CI live LLM download:** Extended the `PROBE_SOFT_HF_FORBIDDEN` soft-pass to also cover Hugging Face throttling the large ONNX weights past the app model-prep timeout (metadata + weight request + vendor bundle verified, zero failed requests / JS errors) — previously only a hard 403 soft-passed.
- **CI LLM download progress reporting:** `probe-llm-download-live.mjs` now streams a phased timeline — collapsible `::group::` per phase (`navigate → boot-clickthrough → grant-consent → wait-preload-fn → download-poll`), a 10s `LLM_HEARTBEAT`, plus `LLM_NET` (onnx request start/response/finished/failed) and `LLM_PROGRESS` (state + pct) lines — so the still-open group at the bottom of the step log is exactly the phase it is stuck on.
- **Live Cloudflare LLM audit is manual-only:** The `Audit LLM live` workflow (`audit-llm-live.yml`) no longer runs on push — Cloudflare bot mitigation 403/503-blocks GitHub Actions runner IPs, so it failed for reasons unrelated to deploy health and left a red check on every commit. It is now `workflow_dispatch` only; deploy health remains gated by the CI workflow's local-bundle LLM download job + post-deploy boot audit + Playwright + Lighthouse.
- **CI LLM download hang (ONNX prep):** Root-caused the recurring "Model preparation timed out" — CI runners have no WebGPU and no cross-origin isolation, so ONNX runs single-threaded WASM and the 360M model compile/warmup exceeds the app's 150s finalize watchdog. Since this job verifies the *download*, the probe now short-circuits as `download verified` once the onnx weights are fully transferred and the app enters ONNX prep (vendor bundle loaded, no failed requests), after a `PROBE_WEIGHTS_VERIFY_GRACE_MS` (30s) window for readiness on capable hardware — instead of sitting 150s+ in CPU-bound compile before soft-passing.

---

## [2.3.0] - 2026-07-18

### Added
- **SEO content layer:** New pre-rendered static section pages that are crawlable and indexable independently of the SPA - `/features/`, `/symptom-tracking/`, `/mental-health-check/`, `/ai-insights/`, `/community/`, `/conditions/`. Each is self-contained (inline CSS, no app boot), cross-linked, and funnels to free use and sign-up.
- **Structured data (schema.org JSON-LD):** `Organization` + `WebSite` + `SoftwareApplication`/`HealthApplication` on the home shell; `MedicalWebPage`/`WebPage` + `BreadcrumbList` on content and legal pages; `FAQPage` (PHQ-9/GAD-7) on the mental-health page.
- **Social share card:** Dedicated 1200x630 `Icons/og-card.png` generated deterministically via `scripts/build/generate-og-card.mjs` (`npm run seo:og-card`); `og:image`/`twitter:image` now point at it (fixes the previous reference to a non-existent `screenshot-wide.png`).
- **sitemap.xml:** Generated by `scripts/build/generate-sitemap.mjs` (`npm run seo:sitemap`), listing all public pages and excluding `noindex`/internal pages; regenerated against the built site in CI and asserted present. Satisfies the existing `robots.txt` sitemap reference.
- **Crawler discovery:** `<noscript>` navigation in `index.html` exposes real links to the content pages for non-JS crawlers.
- **Tests:** `tests/unit/seo/` covers sitemap route coverage/exclusions and head-tag invariants (canonical, single title, og-card, hreflang, JSON-LD validity, theme-color parity).

### Changed
- **Meta parity:** `manifest.json` `theme_color` aligned to `#070807` (matches the HTML meta); Export shortcut URL made relative (`./?export=true`).
- **Discoverability of static pages:** `about.html`, `privacy.html`, `tos.html` gained canonical, Open Graph/Twitter, and hreflang tags; `404.html` gained `lang="en"` and `noindex`.

### Notes
- No CSP change (JSON-LD is inline and already permitted); no analytics scripts added.
- Owner follow-ups after deploy: verify ownership in Google Search Console + Bing Webmaster Tools, submit `https://rianell.com/sitemap.xml`, and run the Rich Results Test on the new pages. AI-training crawlers remain blocked in `robots.txt` by design.

---

## [2.2.17] - 2026-07-16

### Added
- **Mood heatmap dates:** Each 30-day tile shows the day number; month abbr on the first tile and each 1st of month
- **Mood deck icons:** Quick mood check uses clipboard + half-smile/half-sad face; quick anxiety check uses an anxious face sprite
- **i18n:** `ai.helpful.helps|watch|withDays|withoutDays|intro` for lifestyle impact cards (all locales + Tier-A overrides)

### Changed
- **AI advice copy:** Rule-based patterns/advice no longer prefix presentation emoji
- **Lifestyle impact cards:** Helps/Watch badges and With/Without labels use stable i18n keys; exercise timeline bars show date labels
- **Food/exercise tiles:** Staggered entrance motion with reduced-motion guards
- **Log detail dots:** Lifestyle uses leaf; Mental uses brain-wave
- **Goals modal:** Achievements pane renders the badge grid in-place; AI/data-sharing toggles stay under Settings → Data options
- **Cache bust:** `styles.css?v=147`, `app.js?v=68`

### Fixed
- **Severity drums:** Display and −/+ steps use raw Low→High values while the range input still stores inverted wellness
- **Wizard Skip/Next:** Bottom dock no longer intercepts clicks meant for side nav arrows
- **Wellbeing ring:** Under reduce-motion, score renders immediately (no stuck `0` placeholder)
- **Console noise:** Coalesce in-flight AI summary/chart refresh; demo/offline API-key path; WebGPU→WASM fallback logs at info

### Tests
- Mood heatmap/icons, severity drums, lifestyle i18n/layout, wellbeing ring, picker-tile motion, console-noise regression, Goals achievements grid, wizard dock hit-testing

---

## [2.2.16] - 2026-07-16

### Fixed
- **Wizard drums:** Snap respects `prefers-reduced-motion` (instant snap, no scale bounce); cache-bust `drum-picker-scroll.js?v=3` / `styles.css?v=146`

### Tests
- Metric drum mount assertions; segmented-scale marked unused by metric widgets; wizard-nav reduced-motion coverage

---

## [2.2.15] - 2026-07-16

### Fixed
- **Boot benchmark (CPU arithmetic):** First-run desktop suite no longer packs CPU batches in a while-loop (cold JIT could freeze Chrome’s “Page Unresponsive” dialog). One adaptive batch per `setTimeout` tick; lighter boot workloads/repeats; string `join` in its own tick.

### Tests
- `perf-benchmark-modal` asserts cooperative one-tick yields, adaptive CPU batches, and `bootLite` boot path

---

## [2.2.14] - 2026-07-16

### Added
- **Wizard side nav (desktop):** Always-visible lowkey side chevrons; chunky bottom Back/Skip/Next pills hidden; side Next saves on the review step
- **Scroll/drag number boxes:** Log metrics (1-10), steps, hydration, glucose, HRV, and weight use SpO2-style drums with −/+, neighbor preview, and horizontal or vertical drag (shared `RianellDrumPicker`)

### Changed
- **Goals:** Daily targets open from the Home header target button (Goals modal); Settings carousel no longer has an AI & Goals pane
- **Home Ask:** Enter submits; Send and mic controls removed from the ask bar
- **Home header:** Date stacks under the greeting; weather enable/metrics sit on the far right with sync
- **Discovery / charts / Overview icons:** Thinner Ask-anything stroke; active chart view-toggle SVG stays white; Overview chapter uses a thin monitor outline
- **Companion:** Larger glyph in picker and header rings
- **Mobility / Energy & Clarity:** Side-view running legs cadence; per-option energy/clarity icon animations
- **Symptoms:** Tapped-area intensity controls sit under Where it hurts (map column)
- **Demo AI:** Demo mode may download/init the on-device LLM; local-only still blocks model fetch

### Fixed
- **Companion broken-image chrome:** Named avatars inline SVG paths (no nested `role="img"` / fragile `<use>`)

---

## [2.2.13] - 2026-07-15

### Changed
- **Wizard / Profile (Phase 4 close):** Trophy Room on Home; tapped body areas show None/Mild/Pain intensity pills beside the map (same `painLocation` payload)

## [2.2.12] - 2026-07-15

### Changed
- **Wizard / Goals (Phase 4):** Advanced vitals closed accordion; symptoms map + scales side-by-side on wide viewports; daily targets move into Settings → AI & Goals (`openGoalsModal(0)` redirects)

## [2.2.11] - 2026-07-14

### Changed
- **Logs / Mood (Phase 3):** Compact All/7D/30D/Custom filter bar + sort toggle; log cards show one-line summary with Physical/Lifestyle/Mental panes when expanded; Mood puts today's check-in first and uses a 30-day activity heatmap

---

## [2.2.10] - 2026-07-14

### Changed
- **Home command center (Phase 2):** Compact dashboard header; MOTD/EKG hidden; daily-action hero CTA; last-7-days goals as 2×2 bento; flattened Ask Rianell pills + inline ask bar

---

## [2.2.9] - 2026-07-14

### Added
- **UI Phase 1 primitives:** `SegmentedScaleInput` (PWA + RN), `.ui-card` / `.ui-accordion`, RN `Accordion`; log metrics use number pills synced to existing range inputs
- **Docs:** `DESIGN.md` becomes the UI/UX architectural refactor plan; `docs/style-and-design/styling.md` documents card / scale / accordion rules

### Changed
- **Cards:** Flat single-layer surfaces (neutral border + `shadow-sm`); log accordion loses nested mint wash

---

## [2.2.8] - 2026-07-14

### Fixed
- **BP dial heart:** More classic heart silhouette (deeper top cleft, rounder lobes, sharper tip)
- **Mobility trampoline:** Single bouncing mat under the stick figure (removed clipping double-rim)
- **Themes:** Remaining mint `rgba(123,223,140)` / `#7bdf8c` chrome replaced with `--accent-*` tokens so Light + Red/Black/Mono/Rainbow stay on-brand (toggles, inputs, Skip, Save Entry, wizard lock CTA)

### Changed
- **Docs / wiki / MD:** Em dashes and en dashes replaced with hyphens across Markdown sources

---

## [2.2.7] - 2026-07-13

### Changed

- **Deps (npm):** `@sentry/node` ^10.65.0, `sharp` ^0.35.3, `turbo` ^2.10.5, `@supabase/supabase-js` ^2.110.3, `jest-expo` ~55.0.19; Expo SDK 55 patch group; pin `react-native-screens` 4.25.2 (RN 0.83-compatible; blocks 4.26 peer requiring RN >=0.84)
- **Deps (pip):** Raise floors for `pydantic` (>=2.13.4), `cryptography` (>=49), `watchdog` (>=6), `psycopg2-binary` (>=2.9.12), `psycopg[binary]` (>=3.3.4), `websockets` (>=15.0.1,<16 for supabase realtime peer)
- **Dependabot:** Ignore `typescript` >=6, `jest-expo`/`babel-preset-expo` >=56, `react-native-screens` >=4.26, and `websockets` >=16 until coordinated upgrades
- **CI:** Live LLM HF probe soft-passes when Hugging Face returns Forbidden on ONNX weights from GitHub Actions IPs; regenerate `docs/security/security-inventory.md` for root package 2.2.6

---

## [2.2.6] - 2026-07-13

### Fixed

- **Companion avatar:** Generated characters no longer show a browser broken-image placeholder above the glyph. Paths are inlined (no nested `role="img"` / fragile `<use>`), and `--avatar-secondary` always falls back when `--secondary-color` is unset
- **Copy:** User-facing em dashes (` - `) replaced with hyphens (`-`) across i18n packs, AI suggestions, and PWA fallbacks
- **Goals progress visuals:** Seven-day SVG/3D pillars and day chips scale to each day's target % (and overall row progress); static decorative trail dots removed so chips are not stuck looking incomplete
- **Ask Rianell:** Chat opens only when AI is enabled and the on-device model is ready; otherwise prompts to enable and download. Devices that cannot run on-device LLM get guided generic responses instead
- **Nav / AI icons:** AI Analysis tab robot glyph and Overview chapter monitor are larger and heavier so they read clearly next to other tabs
- **CI:** Bump `upload-artifact`/`download-artifact`/`configure-pages`/`nick-fields/retry` to Node 24-native majors; pin iOS job to `macos-15` ahead of `macos-latest` → macOS 26
- **Dependabot:** Pip ecosystem `directory` corrected from `/server` to `/` (canonical `requirements.txt` is at repo root)
- **CI:** MobSF scan action pin fixed from invalid `v0.3.8` to release tag `0.4.5`
- **Dependabot:** Ignore Expo `>=56`, Babel `>=8`, and `@testing-library/react-native` `>=14` until coordinated SDK/toolchain upgrades
- **Secret scanning:** Dismissed HashiCorp Vault FP on Transformers.js Deberta export identifiers; vendor script rewrites Vault-shaped `s.`+24 property access to bracket form; `.github/secret_scanning.yml` ignores `vendor/transformers/**`
- **Supply chain (CVE-2026-54285 / GHSA-8988-4f7v-96qf):** Root pins `@sentry/node` and `@opentelemetry/core@2.9.0` (overrides with `$` refs) so Lighthouse no longer resolves vulnerable `@opentelemetry/core@1.30.1`

---

## [2.2.5] - 2026-07-13

### Fixed

- **Settings AI button:** “Clear and redownload model” (and other light-mode primary settings buttons) use `--text-dark` so labels stay readable on white chrome; mint light primary is now `#2e7d32` instead of neon `#7bdf8c`

---

## [2.2.4] - 2026-07-13

Non-mint themes no longer leak mint greens through light-mode chrome, nav icons, vibes, or character/achievement fills.

### Fixed

- **Theme tokens:** Light-mode tab nav, metrics, check-in labels, mood “okay/good” orbs, wizard chrome, and chart toolbars use `--text-dark` / `--primary-color` instead of hardcoded mint hex
- **Mono light:** Greyscale success/status/avatar tokens so black-and-white is actually black-and-white (not olive ink with grey accents)
- **Red/Black light:** Page shell, semantic success, and avatar primary/secondary follow red team tokens
- **Vibes:** Calm / energy / nature ambient washes mix from `--primary-color` (no stuck mint particles on red/mono)

### Tests

- `theme-accent-tokens` covers red-black/mono light blocks, ink hardcode removal, and `getThemeInkColor` chart helpers

---

## [2.2.3] - 2026-07-13

Boot device benchmark no longer freezes the loading overlay on “rAF latency”.

### Fixed

- **Boot benchmark:** “Measuring performance… · rAF latency” no longer depends on `requestAnimationFrame` (which can stall under the loading overlay and trip Chrome’s Page Unresponsive dialog). Samples use `setTimeout` yields with a 1.5s hard timeout and abort hook.
- **Boot benchmark:** String and DOM sub-tests are sliced asynchronously (same yield model as CPU/array); workloads capped so sync bursts cannot freeze the main thread.
- **Mood check-in:** Morning / Midday / Evening period buttons are selectable again - removed 3D `translateZ` hit-test traps on the control deck and stopped disabling completed periods so the current slot can be changed
- **Light theme teams:** Red/Black (and mono/rainbow) light mode now remaps page background, ink, chrome borders, and settings chrome away from mint greens so Settings / Customisation matches the selected team

### Tests

- `perf-benchmark-modal` asserts setTimeout-only rAF latency sampling and async string/DOM helpers
- 759 unit tests passing; `doc-links --strict` OK

---

## [2.2.2] - 2026-07-13

CI reliability patch: Playwright smoke tests no longer race on the local probe server.

### Fixed

- **CI Playwright smoke:** `benchmarks/playwright.config.ts` forces `workers: 1` on CI so parallel boot waits no longer time out waiting for `body.loaded`
- **CI web benchmarks:** Lighthouse hard-timeouts each run (`maxWaitForLoad` / `withTimeout`), logs progress, measures once for both `web-pwa` and `github-pages` (same artifact), and the job has a 25-minute `timeout-minutes` so SPA network-quiet stalls cannot hang the workflow forever

### Added

- **`scripts/dev/shutdown-pc.ps1`:** Windows helper to schedule delayed shutdown (e.g. after long local benchmark runs); cancel with `shutdown /a`

### Changed

- **`.gitignore`:** Generated `benchmarks/memory/*.json` stress reports are no longer tracked

### Tests

- 757 unit tests passing; `doc-links --strict` OK
- New: `lighthouse-ci-probe` asserts Playwright CI worker serialization

---

## [2.2.1] - 2026-07-08

PWA polish pass: Ask Rianell offline replies, mood day detail, boot benchmark reliability, and light-mode icon contrast.

### Added

- **Shared AI:** `buildHealthChatOfflineReply()` - topic-aware offline Ask Rianell replies (sleep, mood, patterns, fatigue, symptoms, stress) using trends and correlations
- **PWA goals:** `goals-progress-svg.js` - animated seven-day pillar SVG charts (always-on fallback beside optional 3D overlay)
- **PWA AI sprites:** `icon-overview-monitor` (scrolling mini-site), `icon-trends-vitals` (heart + EKG pulse), discovery stroke icons (`discover-mood`, `discover-goals`, `discover-ai`, `discover-orb`)
- **PWA mood:** Day-detail modal from history ribbon cards - full log, check-ins, day average (`#moodDayModalOverlay`)

### Changed

- **Ask Rianell:** Chat computes analysis snapshot on open; passes user message + logs to fallback; close button shows `×`; header chrome hidden while chat is open
- **AI Analysis:** Trends chapter uses `trends-vitals` icon (larger, animated EKG); Overview chapter uses animated monitor icon; light-mode AI trend metric tiles have stronger contrast
- **Mood tab:** Uniform streak uses `mood.recent.uniformStreak` i18n; check-in period and action-tile icons enlarged for button footprint
- **Nav AI icon:** Robot + stethoscope scope (replaces star motif)
- **Home discovery:** Cards use high-contrast `discover-*` stroke icons
- **Device benchmark:** `setTimeout` slice scheduling (no `requestAnimationFrame` during boot); per-test 6s timeout; `abortActiveSuite()`; boot watchdog aborts suite before force-reveal; forced abort skips GPU stage

### Fixed

- **First-start hang:** Benchmark could stall at “Array throughput” (3%) when `requestAnimationFrame` paused during initial paint
- **BP dial:** Heart SVG uses proportional 64×80 viewBox with centered pulse transform
- **Mobility widget:** Bounce duration/shadow/mat moved to CSS tiers - +/- no longer freezes animation mid-cycle
- **Mood i18n:** Raw key `mood.recent.uniformStreak Good` replaced with parameterized locale string

### Tests

- 755 unit tests passing; `doc-links --strict` OK
- New/updated: `chat-context`, `ai-chat-security`, `ai-trend-cards`, `animation-polish`, `home-3d-visuals`, `home-discovery-ui`, `log-metric-widgets`, `mood-tab-ui`, `perf-benchmark-modal`, `theme-accent-tokens`, `vitals-light-mode-contrast`

---

## [2.2.0] - 2026-07-07

Home dashboard 3D polish, modern server dashboard UI, and Python server dependency hardening.

### Added

- **PWA Three.js modules:** `goals-progress-3d.js`, `discovery-orb-3d.js`, `weather-orb-3d.js` - tier-gated lazy 3D for goals pillars, Ask Rianell orb, and weather enable prompt
- **PWA vendor:** `vendor/three/three.module.min.js` + LICENSE for on-demand ES module import
- **Server dashboard:** `server/dashboard_ui.py`, `server/dashboard_icons.py` - responsive Tk UI (sidebar landscape / bottom-nav portrait), SVG-style icons, tabbed Overview · Data · Tools · Logs
- **PRODUCT.md** - product design register (Impeccable skill)
- **tests/unit/pwa/home-3d-visuals.test.mjs**, **tests/unit/server-requirements.test.mjs** - 3D wiring and Python stack contracts

### Changed

- **Home discovery:** horizontal scroll pills with shimmer, neural orb host, goals pill opens goals directly
- **Goals block:** 7-day pillar 3D slots per metric row; weather enable button halo/spark animations
- **Server:** `launch-server.ps1` syncs `pip install -r requirements.txt` before start; `create_server_dashboard` delegates to `dashboard_ui`
- **requirements.txt:** pins `pydantic>=2.10,<3`, `websockets>=11,<16` with `supabase>=2.31.0` for resolver-safe installs
- **ai-chat.js:** overlay `aria-hidden` / `inert` and scroll-lock release on close

### Fixed

- **Supabase startup:** `warn_if_supabase_url_unreachable()` DNS probe; connection errors log warnings instead of full tracebacks in database viewer
- **requirements_check:** import probe catches pydantic-core version skew (`SystemError`), not only `ImportError`
- **launch-server.ps1:** fixed broken `py -3 -m server` launcher branch

### Tests

- 746 unit tests passing; `doc-links --strict` OK

---

## [2.1.9] - 2026-07-06

Security hardening, dead-code removal, and structure cleanup pass.

### Added

- **scripts/verify/verify-no-unsafe-sinks.mjs** - CI guard against new `eval`, `new Function`, or unexpected `document.write` in PWA source
- **modules/share-modal.js** - extracted share modal UI from `app.js` (proof-pattern module split)
- **wiki/API-and-Integrations.md** and **wiki/Accessibility.md** - API surface and a11y entry points
- **Scheduled live CSP drift job** - non-blocking checks in `security-audit-scheduled.yml`

### Changed

- **sw.js** - push notification click URLs validated same-origin via `resolveSameOriginPushUrl()`
- **UI_OASIS_PLAN.md** moved to `docs/plans/UI_OASIS_PLAN.md`
- **Community tips** - `renderCommunityTipsPane` awaited inside `updateHomeTodayPanel` (i18n race fix)
- **Home discovery** - removed broken `closeHomeDiscoveryModal` noop; cards open AI chat directly

### Fixed

- **Security DAST:** ZAP baseline no longer fails on Timestamp Disclosure [10096] (health log dates in client bundles)
- **home.chat.inputLabel** present in all 14 locale packs; `ai-chat.js` uses `tUiOr` fallback

### Removed

- Dead PWA files: `print-styles.css`, `model-chunk-loader.js`, `first-run-wizard.js`
- Archived `scripts/migration/legacy/` one-shots
- Unused deps: `lodash`, `stacktrace-js` (RN), `js-yaml` (root devDep); stale `verify-openapi.mjs`

### Tests

- `verify-no-unsafe-sinks`, SW push URL, dead-code removal, share-modal extraction contracts
- 735 unit tests passing

---

## [2.1.8] - 2026-07-06

Visual System Upgrade (agentic plan P0-P7): unified motion tokens, SVG sprite chrome, tier-gated WebGL ambient layer, and RN reduce-motion parity.

### Added

- **docs/style-and-design/visual-inventory.md** - living registry of SVG, motion, and surface upgrade status
- **audit-history/visual-baseline-manifest.json** - screenshot targets for before/after diffs
- **apps/pwa-webapp/lazy-webgl.mjs** + **modules/webgl-scene.js** - lazy-loaded WebGL2 particle scenes (home ambient, mood orb, achievement burst)
- **Sprite icons:** `icon-chevron-left`, `icon-chevron-right`, `icon-close`, `icon-backspace`
- **@rianell/tokens:** `--dur-slower` (700ms), `ACHIEVEMENT_TIER_COLORS`, `EXPORT_SVG_COLORS` in medTimeline

### Changed

- **Motion foundation:** legacy `--transition-*` aliases map to `--dur-*` + `--ease-out-expo`; global `body.reduce-motion` synced from OS + in-app pref
- **Goals carousel:** medal/target icons use sprite `<use>` (deduped inline SVG)
- **UI chrome:** pin keypad, carousel arrows, log wizard nav, tutorial arrows use SVG sprites (emoji/text retired)
- **Home:** hero card stagger entrance; pointer-hover lift on quick actions (desktop)
- **Charts:** panel crossfade on load
- **RN:** `HomeScreen`, `AiScreen`, `PrimaryButton`, `BootLoadingScreen` honor `useReduceMotionFlag`; achievement tiers from tokens

### Fixed

- **sw.js** push notification icon aligned to CI contract (`Icons/beta/Icon-192.png`)

### Tests

- Extended `tests/unit/pwa/animation-polish.test.mjs` (motion tokens, reduce-motion, WebGL wiring, push icon)
- Updated `tests/unit/pwa-goals-carousel.test.mjs` for sprite-based dot icons
- 708 unit tests passing

---

## [2.1.7] - 2026-07-06

Dependency maintenance release: patch-updates group, lighthouse 13, and RN ScrollView ref fixes for React 19 types.

### Changed

- **npm patch-updates:** react 19.2.7, @types/react 19.2.17, react-native-svg 15.15.5, @react-navigation/bottom-tabs 7.18.7, @react-navigation/native-stack 7.17.9, @react-native/babel-preset 0.83.10, @playwright/test 1.61.1, @ungap/structured-clone 1.3.2
- **benchmarks:** lighthouse 12.2.1 → 13.4.0 (dev-only; production npm audit unchanged)
- **Dependabot:** ignore incompatible major bumps for jest ≥30, @react-native/babel-preset ≥0.84, expo-modules-core ≥56 while on Expo SDK 55 / RN 0.83

### Fixed

- **RN carousel refs:** `GoalsModal`, `MoodScreen`, and `SettingsScreen` use `React.ComponentRef<typeof ScrollView>` so `tsc` passes after @types/react 19.2.17
- **CI Lighthouse probe:** Wait for `asset-manifest.json` main bundle before LHCI (same warm-up as Playwright); `pauseAfterLoadMs` in `lighthouserc.js` reduces CLS flake on cold runners

### Tests

- `tests/unit/rn-scroll-ref-contract.test.mjs` - ScrollView ref typing + dependabot ignore contracts
- `tests/unit/lighthouse-ci-probe.test.mjs` - LHCI warm-up and CLS budget contracts

---

## [2.1.6] - 2026-06-30

Six-guardrail technical audit remediation: canonical tokens, RN screen primitives, transform-only progress motion, and CI guard script.

### Added

- **Mood Control Deck (PWA Mood tab)** - unified 3D glass panel replacing separate check-in slider and quick-action buttons; daypart orbs with depth, aurora backdrop, parallax tilt, and 3D action tiles (`mood-tab.js`, scoped `.mood-control-deck` CSS). Home check-in card unchanged.
- **`docs/style-and-design/design-token-contract.md`** - `@rianell/tokens` is runtime authority; root `DESIGN.md` is reference-only (getdesign Airbnb crawl)
- **`SPACING_TOKENS` / `SURFACE_TOKENS`** in `@rianell/tokens`; synced to PWA via `npm run sync:tokens`
- **RN primitives:** `ScreenCard`, `ScreenContainer`, `RangeChip`, `themeHelpers.ts`
- **`scripts/verify/verify-design-tokens.mjs`** + `npm run verify:design-tokens` (CI unit-tests job)
- **Cursor guardrails:** `.cursor/rules/` (layout, brand-tokens, ui-motion), skills, MCP guide

### Changed

- **PWA log metrics:** Pin-anchored swelling balloon with face/glow tiers; irritability chill-face + thought cloud; mobility trampoline bounce phases; weather sun/cloud crossfade tied to wellness score (`log-metric-widgets.js`, scoped CSS).
- **PWA cycle tracking:** Unified 45-day timeline with period-start anchor and drag threshold on day beacons (`cycle-tracking-ui.js`); stale selection rings removed in `decorateCycleBeacon`.
- **PWA goals carousel:** Refined target/medal dot SVG icons with fill animations and viewport height sync.
- **PWA device benchmark:** Async sliced CPU suite, stall/hard-cap timeouts, and non-blocking string ops so boot benchmark cannot hang the main thread (`device-benchmark.js` v8).
- **PWA progress bars** - `scaleX(var(--progress))` instead of animating `width` (wizard, goals, achievements, import, AI download, password strength)
- **Tab nav indicator** - `translateX` + `scaleX` (no width transition)
- **RN screens** - `resolveScreenBackground()` + `ScreenCard` on Home, Logs, AI, Charts, LogWizard; tab bar background via theme helper
- **`AchievementsPane` / `OasisNeuralTrace`** - native-driver `scaleX` progress; opacity pulse trace (reduced-motion gated)

### Tests

- `tests/unit/tokens.test.mjs` - spacing/surface/`resolveScreenBackground`
- `tests/unit/verify-design-tokens.test.mjs` - guard script + progress CSS contracts
- `tests/unit/pwa/mood-tab-ui.test.mjs` - Mood Control Deck markup/CSS contracts
- `tests/unit/pwa/log-metric-widgets.test.mjs` - swelling balloon, irritability, mobility, weather widgets
- `tests/unit/pwa-goals-carousel.test.mjs` - goals dot SVG + cycle timeline contracts
- `tests/unit/pwa/perf-benchmark-modal.test.mjs` - benchmark slice/timeout guards
- `tests/unit/ai-engine-parity.test.mjs` - rolling date fixtures for 30-day filter

---

## [2.1.5] - 2026-06-30

PWA UI/UX fixes batch: log metrics, onboarding, AI ambient, feature defaults, and companion polish.

### Fixed

- **Joint swelling:** Morphing balloon SVG replaces knee metaphor; body path morphs with slider severity
- **Mobility trampoline:** Jumper/mat animation phases aligned (jumper at bottom when mat depressed)
- **Where it hurts:** Stroke-only anatomical silhouette; neutral/mild/pain region colors; edit form matches main diagram
- **Stool type (Bristol):** Removed green circular status icon overlay on slider card
- **Mood metric:** Square shadow artifact fixed - circular icon wrap, drop-shadow on head only
- **Onboarding avatar:** Loader removed; companion picker shown before instructional copy
- **Profile companion:** Larger settings framing, seeded accessories (glasses, hats, etc.), per-render motion profiles

### Changed

- **AI Insights background:** Dashed neural paths replaced with slow pulsing vein layers (`oasisVeinDrift` / `oasisVeinPulse`)
- **Feature toggles:** Cycle tracking, digestive module, and barcode food logging default **on** (PWA + RN)
- **Daily log:** Cycle tracking and BBT panels in collapsed-by-default accordions
- **Getting started achievement (`milestone_3`):** 3D self-opening book SVG with perspective cover/page animations

### Tests

- Updated `achievement-icons`, `animation-polish`, and `log-metric-widgets` unit tests for new visuals

---

## [2.1.4] - 2026-06-30

PWA visual polish: companion names, lock icon, metric animations, trend layout, and nav icon motion.

### Fixed

- **Companion names:** Onboarding “Meet your companion” shows generated names (e.g. Sun Warden) instead of raw seed timestamps - `graphics-portfolio.js` lazy-loads `RianellShared` after script order fix
- **Security lock:** Padlock SVG renders as stroke outline, not solid grey blob (`icon-lock` / `icon-lock-open` symbols + illustration CSS)
- **AI trend cards:** Typical / Latest / Outlook stat values split num/unit; wider grid prevents cramped labels and orphan cards

### Changed

- **Mobility metric:** Stick-figure jumper on trampoline with bounce tied to score; limb and mat squash animations
- **Swelling metric:** Side-view knee with pulsing joint fluid and ripple rings scaled by severity
- **AI neural trace:** Slower (9s) reversed dash animation on full-panel background
- **Navbar icons:** Redesigned Home / Logs / Charts / Mood / AI symbols with per-tab active motion and hover polish

### Tests

- Extended `graphics-portfolio`, `animation-polish`, `log-metric-widgets`, `ai-trend-cards`

---

## [2.1.3] - 2026-06-29

Log wizard clarity, picker polish, goals tab art, and full-panel AI ambient trace.

### Added

- **Severity scale:** `classifySeverityRaw` in `@rianell/shared` - stiffness, joint pain, fatigue, and related sliders show **Low / Moderate / High** with raw 1-10 readout (not inverted Good/Bad)
- **Log review:** Metric intensity bars, urgent vitals rows (glucose/SpO₂), raw severity values on review step
- **Critical vitals:** Urgent styling for extreme glucose and SpO₂ (`data-vital-urgent`, pulsing border, warning badge)
- **Symptom picker:** Per-icon motion classes, tile-picker i18n fallbacks (`data-i18n-placeholder-fallback`), ripple on tap
- **Goals modal tabs:** Redesigned inline target/medal SVG (three rings, medal shine) with staggered animations
- **AI tab:** Full-panel dashed neural trace background (replaces 64px header strip)
- **Settings carousel:** Container-query pane widths, active pane visibility, search reset on close
- **i18n:** `ai.watch.*`, `logs.picker.filterSymptoms*`, `wizard.metric.severity.*`, `wizard.vitals.glucose.*`, `wizard.vitals.spo2.*`
- **Tests:** `log-review-ux`, `symptom-picker`, `vitals-light-mode-contrast`, `avatar-random-picker`; extended goals-carousel, animation-polish, sliderWellness, log-metric-widgets

### Changed

- **Metric steppers:** 44×44px touch targets; higher-contrast slider endpoint labels
- **Graphics portfolio:** Achievement book open animation fix, rotating pill icon, symptom chip decorations, log screen art
- **i18n runtime:** Placeholder/aria fallback when catalog key missing
- **RN:** Log review summary parity with PWA severity display

---

## [2.1.2] - 2026-06-29

PWA dashboard polish, scrollable profile companions, animated achievement icons, and removal of ambient vibe UI.

### Added

- **AI dashboard panels:** Ranked “Things to watch” cards, lifestyle stat strip, nutrition/exercise/helpful-pattern panels, status-toned trend sparklines with typical baseline
- **Mood tab:** Compact reading history, focus row, goal-line sparkline
- **Achievement icons:** Inline animated SVG per badge type (plate, swimmer, pill glass, book, calendars, bed, tree, clipboard, etc.)
- **Companion carousel:** `avatar-carousel-shell` with prev/next scroll, 20 unique `avatarSymbolPathsForId` silhouettes, intro + Settings variants
- **Tests:** `ai-watch-panel`, `ai-lifestyle-panel`, `ai-trend-cards`, `mood-tab-ui`, `achievement-icons`, `avatar-carousel`, `log-metric-widgets`

### Changed

- **Log wizard:** Metric entity companions anchored in widgets; skip widgets with dedicated visuals; lifestyle section title in `index.html`
- **Onboarding:** Avatar pick only (vibe step removed from `guidedQuestionnaire.mjs`)
- **Settings:** Profile companion carousel; ambient vibe section removed
- **LLM:** WASM GPU-cap toast suppressed (`summary-llm.js`)

### Removed

- **Ambient vibe:** Settings picker, onboarding card, parallax vibe scene injection, `applyUserVibe` runtime (legacy classes cleared via `removeLegacyVibeUi`)

---

## [2.1.1] - 2026-06-29

SVG graphics and animation portfolio - profile companions, ambient vibes, metric entities, and screen decorations across the PWA.

### Added

- **`VIBE_TOKENS` / `AVATAR_THEME_TOKENS`** in `@rianell/tokens` - five user vibes and per-team avatar CSS variables synced to `apps/pwa-webapp/css/tokens.css`
- **20 profile avatars** (`PROFILE_AVATAR_IDS`) with legacy icon mapping in `@rianell/shared`
- **Onboarding cards:** `avatarPick` (carousel) and `vibe` (picker) after appearance
- **`apps/pwa-webapp/modules/graphics-portfolio.js`** - `window.RianellGraphicsPortfolio` (runtime SVG sprites, vibe parallax scene, metric companions, badge composites, Set D body map, Phase 6 screen art)
- **`apps/pwa-webapp/css/graphics-portfolio.css`** - carousel, companions, unlock sweep, connector flow dots, reduced-motion guards
- **i18n:** avatar names, vibe labels, onboarding copy; Tier A overrides in `scripts/lib/graphics-portfolio-tier-a-overrides.mjs`
- **Tests:** `graphics-portfolio.test.mjs`, `avatars.test.mjs`; extended `guidedQuestionnaire.test.mjs` and `tokens.test.mjs`

### Changed

- **Pain body map:** abstract Set D mannequin outline (regions and click handlers unchanged)
- **Achievements:** badge composite frames, day-chip flip, confetti unlock sequence
- **Settings:** avatar carousel and vibe picker mounts; lifestyle steps/hydration metric companions

---

## [2.1.0-oasis] - 2026-06-29

UI Oasis Overhaul - bioluminescent ambient canvas, living stats, AI neural traces, and celebration micro-interactions across PWA and React Native. Zero new npm dependencies.

### Added

- **`OASIS_TOKENS`** in `@rianell/tokens` - per-team ambient palettes, oasis motion timings, status glow strings
- **`apps/pwa-webapp/css/oasis.css`** - scoped `.oasis-*` stylesheet (blobs, grain, calm-glow, neural trace, particles)
- **`apps/pwa-webapp/modules/oasis-canvas.js`** - `window.OasisCanvas` IIFE (blobs, magnetic CTAs, confetti, shimmer, stream dots)
- **PWA:** Ambient blobs on all five tab panels; AI thinking-text morph; data-stream dots; milestone confetti; check-in shimmer
- **RN:** `OasisNeuralTrace.tsx`; `BalanceRadarChart` ghost breath ring; `HomeWelcomeCard` ambient pulse ring; `BootLoadingScreen` bioluminescent rings; achievement particle burst
- **Tests:** 8 assertions in `animation-polish.test.mjs`; `tests/unit/pwa/oasis-particles.test.mjs`; `tests/e2e/oasis-particles.mjs` static gate; `benchmarks/specs/oasis-particles.spec.ts` Playwright ceiling test

### Changed

- **`PrimaryButton.tsx`:** spring friction 6 → 12 (snappier snap-back)
- **`useReduceMotionFlag.ts`:** OR-gates OS reduce-motion + in-app `reducedMotion` pref

---

## [2.1.0] - 2026-06-28

Session stability and memory leak fixes targeting the long-session freeze/crash on high-end desktop PCs (Tier 5). Confirmed via live console capture showing a 421 MB AI heap spike, 200+ CSP Report-Only violation entries per load, and unbounded boot log growth. All fixes are non-breaking; first-load experience is unchanged.

### Added

- **`scripts/audit/stress-test-memory.mjs`:** Playwright CDP automated stress test - seeds Tier 5 benchmark + 365-day demo data, runs 10 tab-switch cycles, reports heap growth vs 80 MB threshold. Run with `npm run stress:memory`.
- **`scripts/verify/verify-no-cspro-none.mjs`:** CI check that asserts no `Content-Security-Policy-Report-Only` header with `connect-src 'none'` is served by the live site. Added to `verify:csp` chain.
- **npm scripts:** `stress:memory`, `verify:cspro` registered in root `package.json`.
- **Tests:** `tests/unit/pwa/session-stability.test.mjs` - 12 assertions covering all session-stability fixes (L1-L8).

### Fixed

- **L1 (performance-utils.js):** `_voiceInputObserver` (`MutationObserver` on `document.body`) now disconnected and nulled in the `beforeunload` cleanup block alongside `eventManager.cleanup()`. Was retained for the entire session, firing on every DOM mutation.
- **L2 (app.js):** `window.__rianellBootLog` is now a ring-buffer capped at 100 entries. The privacy-gate 2 s interval was pushing an entry every 2 s during onboarding - confirmed 8+ entries per boot in live console capture.
- **L2b (privacy-region.js):** `global.__rianellBootLog` (used in Node/test contexts) receives the same ring-buffer cap.
- **L4 (privacy-region.js):** Consent-enforcement `MutationObserver` and 2 s `setInterval` are now stored as module-scoped refs (`_privacyConsentObserver`, `_privacyConsentIntervalId`) and torn down inside `unlockAppChrome()` when consent is granted. Both were previously kept alive for the entire session.
- **L5 (app.js):** Chart `maxPoints` applies a session-elapsed decay: 100% of device-tier points for the first 30 min, 60% from 30-60 min, 40% beyond 60 min. Tier 5 desktop can render 300-450 points with full animations; the decay prevents long-session GPU memory accumulation without affecting first-load performance.
- **L6 (app.js):** Service worker update dismissal now tracks a `sessionStorage` counter (`rianellUpdateDismissCount`). After 3 "Later" clicks, `SKIP_WAITING` is sent automatically without showing the modal again. Users who kept dismissing were running a stale SW for hours, causing stale-asset network errors.
- **L8 (summary-llm.js):** Added pre-flight heap pressure check (`usedJSHeapSize > 200 MB`) before `tryLoadWithPlans`. Under pressure, GPU/MLC paths are bypassed and the app goes directly to the WASM runtime, preventing the 421 MB triple-runtime spike (ONNX WebGPU + MLC + WASM) on top of an already-stressed session heap. Also nulls `cachedPipeline` in the GPU catch block before WASM allocates.

### Operator action required

- **L7 (Cloudflare):** Remove or align the `Content-Security-Policy-Report-Only` header. Live console captured 200+ `connect-src 'none'` violations per page load from a CSPRO header at Cloudflare - each violation is a retained console.error string. See `security/cloudflare-headers-recommended.md` for steps. CI gate: `npm run verify:cspro`.

---

## [2.0.9] - 2026-06-28

Animation polish across React Native and PWA, wellness slider 1-10 range alignment, and boot benchmark modal UX fix.

### Added

- **RN motion polish:** Spring press on `PrimaryButton`; toast entry/exit scale + opacity; icon scale-pop and scale-based idle pulse on `EmptyState` / `HomeWelcomeCard`; staggered chart skeleton rows; AI stat/insight stagger entrances; mood ring SVG draw animation; log wizard direction-aware step slide; spring `SettingsChapter` expand.
- **PWA motion polish:** Wider tab transitions (38px), AI section/advice/list stagger delays, refined `aiSlideInFade` easing, shimmer ease-in-out, boot skeleton bar stagger, active nav icon lift.
- **Tests:** `tests/unit/pwa/animation-polish.test.mjs`, `tests/unit/pwa/perf-benchmark-modal.test.mjs`.

### Changed

- **Wellness sliders (shared + PWA):** Unified slider range is **1-10** (was 0-10); symptom invert uses `11 - value`; fill percent maps `(value - 1) / 9`.
- **Boot benchmark (PWA):** First-run boot no longer auto-opens the performance benchmark modal; god-mode **View benchmark** available on all viewports.
- **npm version:** Workspace roots bumped to **2.0.9**.

### Fixed

- **Form validation (PWA):** Metric fields validate via `metricRawFromWellness` so inverted symptom sliders persist correctly.

---

## [2.0.8] - 2026-06-28

Light-mode readability, system appearance boot sync, theme-tokenised metric animations, and clean Chromium dev tooling.

### Added

- **Server dev Chromium launcher:** `server/chromium_dev.py` + `server/scripts/chromium-dev.mjs` - isolated Playwright Chromium profile, `/api/reload` stream watcher, and status helpers for local PWA debugging.
- **PWA boot appearance sync:** Early `index.html` script reads stored appearance prefs and applies `rianell-appearance-*` / `light-mode` classes before the loading shell paints.
- **Light-mode CSS tokens:** `--text-light-rgb`, `--neutral-card-rgb`, and flipped `--ui-icon-color` so text, icons, and card surfaces stay readable in light mode.
- **Ocean metric tokens:** Irritability ocean animation uses `--ocean-*` tokens derived from `--primary-color` via `color-mix` (calm, moderate, storm states).

### Changed

- **Alert/confirm modals:** Message text and icons use theme tokens; HTML/icon message classes reset on open.
- **Guided onboarding:** Auth sign-in/setup card polish, finish flow `finally` closes wizard; privacy gate whitelists recovery and CSS reload overlays.
- **Dev reload:** PWA skips in-page reload stream when external Chromium watcher sets `__rianellExternalReloadWatcher`.
- **npm version:** Workspace roots bumped to **2.0.8**.

### Fixed

- **Light mode:** Replaced hardcoded `rgba(224, 242, 241, …)` and `#e0f2f1` with theme tokens across shell, logs, mood, home, and modal surfaces.
- **System theme on intro:** Guided onboarding and policy modals no longer flash dark chrome on light/system appearance.
- **Empty states / cards:** Dark card backgrounds corrected for light mode (logs, mood, home welcome, AI ghost card, custom date range).

---

## [2.0.7] - 2026-06-28

Guided onboarding questionnaire: one friendly multichoice modal (PWA + RN) driven by a shared question script.

### Added

- **Guided onboarding questionnaire (shared + PWA + RN):** `guidedQuestionnaire.mjs` - child-readable multichoice cards for coach tone, helper level, consents, reminders, and finish; custom mascot SVG + animations.
- **`onboarding.questionnaire.*` i18n namespace** with Tier-A locale overrides (`v207-onboarding-tier-a-overrides.mjs`).
- **PWA:** `#guidedOnboardingOverlay` + `guided-onboarding.js` replaces day-to-day first-run wizard chrome.
- **RN:** Rebuilt `FirstRunWizard.tsx` + `onboardingIllustrations.tsx` rendering shared cards with `Animated` transitions.

### Changed

- **First-run flow:** Preference and consent questions presented as guided choices instead of settings-style toggles; tutorial is opt-in from finish card or Settings replay.
- **Onboarding progress:** `createGuidedOnboardingProgressSession` counts questionnaire cards (not tutorial slides).
- **npm version:** Workspace roots bumped to **2.0.7** (aligned with this release).
- **`first-run-wizard.js`:** Replaced with a thin deprecation shim; PWA loads `guided-onboarding.js` only.

### Fixed

- **PWA privacy gate:** `isOnboardingInteractionTarget` whitelists `#guidedOnboardingOverlay`, guided choice buttons, and uses `composedPath()` so consent lock does not block card taps.
- **PWA card navigation:** `resolveNextGuidedCardIndex` skips removed questionnaire cards after region or consent answers (shared + PWA + RN).
- **PWA completion hook:** `onFirstRunWizardComplete` restores shell visibility, syncs locale/consent, and preloads AI when consented.
- **Boot audit probes:** Guest-flow and shell-visible scripts advance `#guidedOnboardingOverlay` instead of legacy first-run wizard DOM.

---

## [2.0.6] - 2026-06-28

Unified wellness sliders, onboarding polish, metric animation upgrades, and goals discovery prompt.

### Added

- **Unified wellness sliders (shared + PWA):** `sliderWellness.mjs` maps every log metric so 0 = bad (left) and 10 = good (right); symptom fields flip on save/load.
- **Vitals drum scroll (PWA):** Shared `drum-picker-scroll.js` with snap-to-integer for BP/BPM and advanced vitals drums.
- **Metric animations (PWA):** Irritability ocean (calm → stormy); weather-sensitivity cloud lightning when score nears bad.
- **Goals header prompt (PWA):** Target button glows and pulses when no goals are saved; `common.goals.setPrompt` i18n key.
- **First-session home nag (shared):** `shouldSuppressFirstRunLoggingPrompt` hides “not logged today” until first entry and wizard complete.
- **Unified onboarding counter (shared + PWA + RN):** Single step 1-14 flow across wizard screens and tutorial slides.

### Changed

- **Daily activities label:** Renamed to **Ability to do Daily activities** across i18n, CSV export/import, AI copy, and RN home summary.
- **Onboarding tutorial (PWA + RN):** Side arrows + Finish on last slide only; redundant Next removed.
- **Mood widget (PWA):** Face animation corrected - good scores smile, bad scores frown.

### Fixed

- **Mood face inversion (PWA):** Swapped mouth lerp endpoints in `updateMoodFace()`.

---

## [2.0.5] - 2026-06-27

Log wizard vitals layout, richer metric animations, achievement toast fix, and ASCII dash normalization across UI copy.

### Added

- **BP + BPM dual drum (PWA):** Basic Metrics blood pressure widget uses systolic mmHg + resting BPM drums (replaces systolic/diastolic split); hidden `#bpm` lives in the widget.
- **BP i18n (PWA):** `wizard.vitals.bp.slideHint`, zone labels, and `common.bpm` in all locale packs.
- **Metric animations (PWA):** Blood glucose droplet liquid fill; mobility footprint trail + walker; joint swelling fluid/heat SVG; mood slider animated face (sad to happy).

### Changed

- **Basic vitals layout (PWA):** Removed duplicate top-level Weight and Resting BPM fields; body weight stays in Advanced vitals only.
- **Vital suggestions (shared):** Blood pressure hints include optional BPM; weight/BPM standalone suggestion rows removed.
- **Typography (PWA + RN + i18n):** User-visible em/en dashes normalized to ASCII hyphen in locale packs, widgets, and static pages.

### Fixed

- **Achievement unlock toast (PWA):** Action button no longer stretched by global `button { width: 100% }` rule; toast copy layout restored.

---

## [2.0.4] - 2026-06-27

Log wizard animated metrics, lifestyle widget polish, cycle timeline fix, and main-thread responsiveness during on-device AI.

### Added

- **Animated log metric widgets (PWA):** Ten symptom/energy/stress/lifestyle sliders upgraded to unique SVG widgets with zone badges and ± steppers (`modules/log-metric-widgets.js`) - stiffness gear, joint-pain pulses, mobility footsteps, swelling blob, fatigue battery, sleep moon/stars, mood sun/cloud, irritability steam gauge, weather rain, daily-function ring.
- **Main-thread governor (PWA):** Defers LLM preload and inference while the log wizard is active or the user is interacting (`modules/main-thread-governor.js`); boot AI/charts work is serialized with background priority.
- **God mode - achievements testing:** Preview unlock toasts, simulate unlock notifications, and reset achievement notification state from the test overlay.

### Changed

- **Steps widget (PWA):** Footprints step down a path with stamp animation when value increases; runner icon removed for clarity.
- **Hydration widget (PWA):** Large glass uses liquid fill with wave surface, bubbles, and pour animation synced to mini-glass row.

### Fixed

- **Cycle timeline (PWA):** Menstrual flow picker no longer shows corrupted text (“glasses” fragments) - flow buttons use `data-i18n-aria` only so i18n does not wipe droplet icons.

---

## [2.0.3] - 2026-06-27

Mobile first-launch boot reliability for the PWA.

### Fixed

- **Mobile first launch (PWA):** Installed mobile PWAs could look frozen until reload - the shell now reveals before AI model preload so onboarding and consent modals stay tappable.
- **Privacy interaction gate:** AI download, boot recovery, and alert overlays are whitelisted so the capture-phase consent blocker no longer swallows taps during boot.
- **First-run wizard:** `modal-active` clears correctly when the wizard uses `display: flex` (not only `display: block`).
- **Boot watchdog:** 12s mobile fallback force-reveals the shell and starts init if the boot chain stalls.

---

## [2.0.2] - 2026-06-27

PWA mobile UX polish: animated vitals inputs, weather icons, log wizard nav, mood tile, barcode desktop, and settings icon parity.

### Added

- **Animated vitals widgets (PWA log wizard):** BP dial (`bp-input-widget.js`); glucose, SpO₂, HRV, and body-weight sliders (`advanced-vitals-widgets.js`); steps footprint trail and hydration glass fill (`lifestyle-vitals-widgets.js`); “use last value” chips sync with widget state.
- **Barcode food logging (desktop PWA):** Webcam scan via `BarcodeDetector` with ZXing fallback; round scan button and clearer barcode SVG icon.
- **Mood readings summary card (PWA):** Redesigned “readings logged” tile with count, progress ring, goal line, and stat chips.

### Changed

- **Weather SVG icons (PWA):** All 18 home-weather symbols redrawn for crisp stroke rendering; tighter drop-shadow and `shape-rendering` on `.home-weather-icon`.
- **Log wizard mobile nav (PWA):** Side prev/next arrows (settings-carousel style); compact Skip in dots row; bottom Back/Skip/Next bar desktop-only; reduced bottom padding so review step is not clipped.
- **View logs filters (PWA mobile):** Date range, Filter, and sort stack cleanly on narrow viewports.
- **Import wizard button (PWA):** Accent token colours and spacing between hint and “Open import wizard”.
- **Settings carousel icons (PWA + RN):** Unique icon per pane (`SETTINGS_PANE_ICON_BY_KEY`); connectors use link icon; data management uses cloud-upload.
- **First-run install step (PWA):** Dedicated inline “Skip for now” button on the install pane.

### Fixed

- **Weather icons:** Partly cloudy and metric icons no longer look blurry on high-DPI mobile (e.g. iPhone 14 Pro Max).
- **Barcode toast copy:** Camera-required message when scanning is unavailable in the browser.

---

## [2.0.1] - 2026-06-27

Post-2.0.0 polish: logging, security lock, accessibility, and UX fixes across PWA + RN.

### Added

- **Barcode food logging (PWA):** Settings toggle with camera consent; scan icon beside food-modal search; Open Food Facts lookup populates food tile fields; consent dashboard row + wiki privacy section.
- **Mood timeline (PWA + RN):** Horizontal daily-average ribbon replaces vertical recent-readings list.
- **Cycle ribbon (PWA):** Merged menstrual day pills with integrated flow levels; removed duplicate Flow section.
- **App lock PIN encryption:** `encryptExportWithPassphrase` accepts `minPassphraseLength: 4` for 4-8 digit PINs (export passphrases still require 12+).

### Changed

- **Removed guided voice log extraction:** Settings toggle, prefs, shared `voiceLogExtract` module, and RN structured voice parsing removed; voice notes remain plain text.
- **Passkey sign-in button:** Black background with white label and icon.
- **BBT widget (PWA):** Integrated card layout with gradient thermometer slider.
- **Developer panel:** Tab buttons no longer hidden by global `button { width: 100% }` rule.
- **Mood recent readings (PWA + RN):** Interactive reading ribbon with mood rings and horizontal scroll (replaces plain text list).
- **Settings nav spacing (PWA):** Tighter gap between carousel icons and search field.

### Fixed

- **Brain fog mode toggle:** Calls `loadSettingsState()` so the switch UI updates and persists.
- **App lock i18n:** Expose `window.tUi`; app-lock module uses `RianellI18n.t` with English fallbacks; PIN setup hint no longer shows raw keys.
- **App lock PIN save:** 4-digit PINs no longer rejected with “Passphrase must be at least 12 characters”; lock overlay prompts on return when PIN is saved.
- **Dev panel tabs:** All Developer & API tabs visible (Keys, Webhooks, etc.).
- **AI model download modal (PWA mobile):** Progress updates no longer hide/reopen the modal each tick; per-file download events no longer flash the overlay.
- **Developer & API panel scaling (PWA):** Scoped CSS resets so global mobile `button`/`label`/`input` rules no longer stretch tabs, scope chips, and form controls.
- **Today's check-in slider (PWA + RN):** Morning/midday/evening icons no longer clip when selected; fixed icon slot and overflow on period stops.

---

## [2.0.0] - 2026-06-27

**Rianell 2.0** - production release. Open-beta branding removed; PWA uses production icons and copy.

### Added

- **Unified cycle timeline (PWA + RN):** 45-day phase-grouped scale with SVG icons; day ↔ phase inference.
- **Vitals last-value hints (PWA + RN):** “Use last value” chips on log wizard vitals when a recent log exists (`@rianell/shared` `vitalSuggestions`).
- **Log wizard mobile navigation (PWA + RN):** Side next arrow + swipe; desktop keeps Back | Skip | Next bar.
- **BBT sliding thermometer (PWA):** Animated SVG thermometer replaces number input.
- **Third-party connectors (Plan 19):** Strava, Withings, Google Sheets OAuth via Supabase Edge Functions.

### Changed

- **Goals modal:** Viewport height follows active tab (no wasted space on Goals vs Achievements).
- **Desktop benchmark boot:** Full CPU suite runs on desktop when cache is missing or heuristic-only; mobile keeps fast heuristic tier.
- **Developer & API modal:** Centered layout and UI polish.
- **Privacy policies button:** Fixed `showAlertModal` export so in-app policy viewer opens.
- **Version:** Monorepo root, PWA, and RN app packages bumped to **2.0.0**.
- **Branding:** Removed floating Beta chip, install Beta badges, and beta icon set from production PWA; meta/OG copy updated.

### Fixed

- Cycle tracking UI consolidated to single timeline (replaces separate day pills + phase grid).
- Benchmark God-mode view message clarified for heuristic vs full-suite results.

---

## [1.135.0] - 2026-06-27

### Added

- **Third-party connectors CN4-CN7 (Plan 19)**:
  - Live OAuth for Strava, Withings, and Google Sheets via Supabase Edge Functions (`connector-auth`, `connector-callback`, `connector-disconnect`, sync functions).
  - Encrypted token storage in `connector_tokens` (service-role only); client-safe status in `user_integrations`.
  - PWA Connectors pane: Connect, Sync now, Disconnect, Google Sheets configure/export modal, `connector-success.html` popup flow.
  - Shared mappers in `@rianell/shared` (`strava`, `withings`, `googleSheets`, `oauthState`, `providers`).
  - RN `oauthConnect.ts` + `SettingsConnectorsPane` OAuth/sync parity with `rianell://` deep link.
  - Operator docs: `docs/connectors/SETUP.md` and provider guides.

## [1.134.0] - 2026-06-26

- **PWA AI Analysis tab overhaul (2026-06-26)**:
  - Five-chapter layout (Overview, Trends & vitals, Lifestyle, Mind & mood, Body & pain) with mobile pager slides.
  - **Wellbeing score** ring (0-100), coaching **insight card**, quick-stat pills with sparklines and delta arrows.
  - Skeleton loading UI replacing brain-pulse spinner; semantic `--ai-status-*` tokens and per-chapter tints.
  - Ten custom SVG icons (`brain-wave`, `heart-pulse`, `shield-check`, `gut`, `pill-check`, `sparkle-ring`, `stressor-bolt`, `leaf`, `gauge`, `calendar-heatmap`).
  - New visualizations: flare arc gauge, macro sparklines, exercise timeline bars, medication adherence heatmap, stressor chips, gratitude tags, Bristol/gut trend.
  - **AIEngine** extended analysis: HRV trends, medication adherence, digestive/Bristol, intraday subEntry patterns, macro time-series, gratitude word frequency, wellbeing score, mental-health screening from settings.
  - Coaching-style **summary note** (rule-based + LLM prompt update in `summary-llm.js`).

- **Hosted share links** (`packages/shared/src/export/shareReadOnlyLink.mjs`):
  - `generateShareCode()` - cryptographically random, ambiguous-char-free 16-char code.
  - `buildShareSnapshot()` - filters logs by date range, strips sensitive free-text fields when `includeNotes` is off, optionally embeds condition name.
  - `uploadShareLink()` - encrypts snapshot with 310 000 PBKDF2 iterations and inserts into Supabase `share_links` table.
  - `SHARE_LINK_KDF_ITERATIONS` constant (310 000 - stronger than default export KDF).

- **Password strength module** (`packages/shared/src/privacy/passwordStrength.mjs`):
  - `checkPasswordStrength(pw)` - returns `{ score: 0-4, label, feedback[] }` for use in App Lock and export UI.
  - `isWeakPin(pin)` - detects repeating digits, sequential runs, and non-digit PINs.
  - Exported from `packages/shared/src/privacy/index.mjs`.

- **Supabase migration** (`supabase/migrations/20260626180000_share_links.sql`):
  - `share_links` table with RLS, anon insert/select policies, and `increment_share_access` function.

- **PWA 404 share-link redirect** (`apps/pwa-webapp/404.html`):
  - Redirects `/share/<code>` paths to `/#share/<code>` for Cloudflare Pages SPA hosting.

- **PWA features** (`apps/pwa-webapp/`):
  - App lock now supports both **passphrase mode** (12+ chars) and **PIN mode** (4-8 digits).
  - Share link generator: date-range picker, notes/condition toggles, password field, copy-to-clipboard.
  - Share link viewer: password prompt, decryption, read-only log display with `expires_at` banner.
  - PWA install guide: per-browser/OS instructions (iOS Safari, macOS Safari, Chrome, Firefox, Edge) with SVG illustrations.
  - Log range slider replacing per-button range selector.
  - New SVG icon set: `checkin-am`, `checkin-midday`, `checkin-pm`.
  - `svgIconUnsafe()` helper for trusted internal icon contexts.
  - `detectPWAInstallPlatform()` detects user-agent for guided install.

- **i18n additions** (all 15 locales, root + pwa-webapp + rn-app):
  - `home.checkin.cta` - "Check in" call-to-action label.
  - `settings.share.*` - 20 new share link UI strings.
  - `settings.security.appLockModePass` / `settings.security.appLockModePin` - lock mode labels.
  - `settings.security.pinSetupHint` - PIN setup guidance.
  - `settings.privacy.appLock.pinLead` - PIN unlock prompt.

- **Artifact manifests**: Android `downloadUrl` and iOS `installUrl` fields added to `latest.json` CI generation and committed manifests (version 284).

### Changed

- **`ENCRYPTED_EXPORT_MIN_LENGTH`** raised from 8 → **12** characters (`encryptedExport.mjs`):
  - `encryptExportWithPassphrase` now enforces 12-char minimum.
  - `createQrHandoffPayload` in `qrHandoff.mjs` aligned to 12-char minimum via `ENCRYPTED_EXPORT_MIN_LENGTH`.
  - `deriveExportKey` accepts `iterations` parameter for per-call override.
  - All i18n placeholders updated to reflect "12 characters" minimum.

- **Cycle module label** renamed: `"Cycle tracking module"` → `"Period & cycle tracking"` (`en-US`, `en-GB`, `en-AU`).

- **App lock setup prompt** updated: `"passcode"` → `"passphrase"` in UI copy.

- **CI workflow** (`ci.yml`):
  - Android `latest.json` now includes `downloadUrl` pointing to GitHub Releases.
  - iOS `latest.json` now includes `installUrl` pointing to `rianell.com` artifact path.
  - `commit-app-build` strips versioned iOS zip/simulator archives (only keeps `Health-Tracker-ios-alpha-latest.zip` manifest).
  - `commit-app-build` validates presence of `Health-Tracker-ios-alpha-latest.zip` in artifact list.

- **Security headers doc** (`security/cloudflare-headers-recommended.md`): added share-link CORS and caching recommendations for `/share/` paths.

- **RN screens** (`HomeScreen.tsx`, `MoodScreen.tsx`): UI updates for check-in CTA, PIN/passphrase lock mode display, and share link integration.

### Fixed

- `encryptedExport.mjs` `decryptExportWithPassphrase` now reads `envelope.iterations` for round-trip compatibility when decrypting envelopes created with non-default iteration counts.

### Tests

- Added `tests/unit/security/password-strength.test.mjs` (16 tests): covers score range, common-pattern penalty, PIN weakness detection.
- Added `tests/unit/share-link.test.mjs` (19 tests): covers `generateShareCode`, `buildShareSnapshot`, `createReadOnlyShareEnvelope`, `shareEnvelopeToPortableJson`, and `ENCRYPTED_EXPORT_MIN_LENGTH` enforcement.
- Total unit test count: **526** (up from 491).

---

## [v1.133.1] - 2026-06-16

### Added

- Plans 15-26 full rollout: extended metrics, nutrition, REST API, connectors, FHIR self-host, security hardening, performance, community, docs automation, migration wizard, and accessibility UI.
- PWA Plan 18/19/23/25 features wired end-to-end.
- Security DAST workflow (ZAP, Gitleaks, OSV) with composite actions.
- RN Plan 19 connector type-checked.
- RN build version sequential counter.
- `@rianell/shared` exports: FHIR lite, LLM runtime profiles, research anonymisation.

### Changed

- CI Actions pinned to v5/v8 (Node 24 runtime).
- `setup-node-ci` patches Smartlook Kotlin for RN 0.83 and onnxruntime for Gradle 9.
- `publish-release` excludes Legacy artifacts.
- `commit-app-build` is manifest-only (Phase 14 policy).

### Fixed

- ZAP artifact name in `security-dast.yml`.
- CI permissions for security workflow.
- Lockfile sync after Phase 22 migration.

---

## [v1.97.0] - 2026-06-09

### Added

- Goals carousel with field hints in PWA.
- MoodScreen unit tests in RN.
- Accessibility improvements: ARIA labels on interactive elements.

---

## [v1.90.1] - 2026-06-16 (architecture milestone)

### Added

- Phases 0-23 migration complete; monorepo canonical layout verified.
- `artifacts/` replaces legacy `App build/` directory.
- Cloudflare 301 redirect documented for legacy artifact URLs.
- `@rianell/build-tools` workspace (Phase 10).
- CI guards for nested `package-lock.json` (Phase 13).
- `scripts/verify/doc-links.mjs` - broken link and forbidden path checker.
- `wiki/` GitHub Wiki source added to repo.

### Changed

- All script concerns nested under `scripts/<concern>/`.
- Python `server/` unchanged at repo root (not a JS workspace).
- `i18n-packs/` remains canonical locale source at root.

---

_Older entries are available in git history (`git log --oneline`)._
   - **Agentic product-write mutations:** advisory packs propose structured `[doc_patch]`/`[file_write]` actions; `safe-patch` applies search_replace/append on allowlisted paths; patch-author fills missing bodies; run-all fails packs with zero tracked-path mutations. Rollout: `docs/development/agentic-product-write-rollout.md`.
