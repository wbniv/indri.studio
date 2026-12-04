# TODO

Low-priority tasks that aren't blocking but shouldn't be lost.

## Open





### SNES player package

- [T1] **2026-07-27** After the first npm publish of `@wbniv/bsnes-jg-player`, swap the git dep
  (`github:wbniv/bsnes-jg-wasm#npm-package`) for the npm version and re-run `pnpm run sync-engine`.

### Astro 7 Migration

- [T3] **2026-06-26** **MathML build-time plugin** (do as part of the Astro 7 / Sätteri migration below) — author math as `$…$` / ```` ```math ```` in prose and emit MathML at build, replacing the hand-authored inline `<math>` block in `src/pages/blossom.astro` (the Hopalong equations). Sätteri's verbatim raw-HTML handling makes a HAST→MathML plugin clean; pair it with the `rehypeExternalLinks` port already on that item. Keep it pure MathML (no KaTeX CSS/fonts) to hold the zero-runtime-dep stance — [plan](docs/plans/2026-06-25-astro-7-migration.md)

- [T4] **2026-06-25** **Astro 7 migration (Sätteri pipeline)** — modernise the markdown pipeline; its verbatim raw-HTML handling would let inline Mermaid SVG survive uncorrupted, letting us delete the build-done `mermaid-inject` integration. Requires porting `rehypeExternalLinks` to a Sätteri HAST plugin. Major bump — branch + full Lighthouse before tagging — [plan](docs/plans/2026-06-25-astro-7-migration.md)


### Apt Packaging

- [T2] **2026-05-22** Add `curl | bash` installer for `claude-usage` at `apt.indri.studio/install-claude-usage.sh` (thin bootstrap → upstream `install.sh`); also tighten `install.sh` pre-flight checks for `glib-compile-schemas` / `systemctl --user` / `gnome-shell` — [plan](docs/plans/2026-05-22-claude-usage-curlbash-installer.md)

- [T3] **2026-05-21** Stand up a second apt repo at `apt.biohack.net` (own zone, own R2 bucket `biohack-net-secrets` + `biohack-net-apt`, own operator token). Decide whether biohack.net gets a fresh monorepo or piggy-backs on an existing biohack.net website repo. Reuse the same skill (`new-web-apt-repo`).
- [T2] **2026-11-12** Make `scripts/sync-65816-docs.sh` fail loudly when `md-to-html.sh` falls back to a plain code block for a Mermaid diagram (it runs with `>/dev/null 2>&1 || true`, so a mermaid.ink outage ships a PDF with a raw code block and no warning). `build-release-docs.sh` in llvm-mos-65816 has the same pattern and pins three docs to a deleted branch — [plan](docs/plans/2026-06-25-mermaid-diagram-label-clipping.md)

## Watch

### `wbniv/llvm-mos-65816` going public

- **2026-06-25** Publish "SNES C Compiler" (llvm-mos-65816) gallery entry — committed as `draft: true`; flip to `false` + `task publish` once `wbniv/llvm-mos-65816` is public (badge 404s until then) and any WDC outreach is settled — [plan](docs/plans/2026-06-25-add-llvm-mos-65816-to-the-indri-studio-product-gal.md)

## Parked

_Nothing parked._

## Done

- [x] 2026-12-05 — Erawan connectivity and wizard before examples; explicit protocol rows and current two-page A4. [Review](docs/plans/2026-12-05-erawan-connectivity.md).

- [x] Added Erawan Terms of Service and Home/Privacy links. [plan](docs/plans/2026-11-13-erawan-terms.md)

- [x] Locked final Erawan background settings and removed preview controls. [plan](docs/plans/2026-11-12-erawan-background-selector.md#2026-11-13--final-settings)

- [x] Added adjustable simulation background opacity. [plan](docs/plans/2026-11-12-erawan-background-selector.md#2026-11-13--adjustable-simulation-surfaces)

- [x] Made Erawan background motifs scroll with the document. [plan](docs/plans/2026-11-12-erawan-background-selector.md#2026-11-13--scroll-with-the-content)

- [x] Extended Erawan background motion through scrolling and kept comparison controls reachable. [plan](docs/plans/2026-11-12-erawan-background-selector.md#2026-11-13--background-throughout-the-page)

- [x] 2026-11-12 — Erawan background selector live in v0.1.289; 12 choices plus None. [plan](docs/plans/2026-11-12-erawan-background-selector.md)

- ✅ 2026-11-12 — [release-docs-mermaid] PDF path checked on a rendered page: single `<br />`, no clipped labels, no fix needed. See [plan](docs/plans/2026-06-25-mermaid-diagram-label-clipping.md).
- ✅ 2026-11-12 — [erawan-landing] Erawan landing page at /apps/erawan/, gallery card, Quick Start at /docs/erawan-quick-start/. See [plan](/home/will/erawan/docs/plans/2026-11-12-erawan-landing-page.md).
- ✅ 2026-10-31 — [debug-bridge-page] Live at /apps/world-foundry-v2/debug-bridge/, with five bridge views. See [plan](docs/plans/2026-10-31-world-foundry-debug-bridge-page.md).
- [x] 2026-10-18 — Added a real-panel demo video and transcript to the BGA app page — [plan](docs/plans/2026-10-17-bga-title-tray-catalogue.md).
- [x] 2026-10-18 — Replaced the oversized BGA page illustration with a compact actual panel capture — [plan](docs/plans/2026-10-17-bga-title-tray-catalogue.md).
- [x] 2026-10-18 — Updated the Board Game Arena Title Tray page for v0.4.7, the panel-only controls, and canceled-offer behavior — [plan](docs/plans/2026-10-17-bga-title-tray-catalogue.md).
- [x] 2026-10-17 — Added Board Game Arena Title Tray to the Indri catalogue and published v0.1.214; kept the embedded tray image and removed the redundant full-image link — [plan](docs/plans/2026-10-17-bga-title-tray-catalogue.md).

- [x] 2026-10-09 — Replaced Finding Your Way's screenshot link preview with a branded social card; published v0.1.185 — [plan](docs/plans/2026-10-09-finding-your-way-share-preview.md).

- [x] 2026-10-09 — Re-laid out Finding Your Way with the web link above four screenshots, three consistent installation guides, two-line APK download sizes, World Foundry logo and desktop/mobile mockups; removed the trailing release note; published v0.1.180–v0.1.184 — [plan](docs/plans/2026-10-09-finding-your-way-page-layout.md).

- [x] 2026-10-06 — Republished patient-framing v0.5.5 APK only; live page/download/private boundary pass. See [plan](docs/plans/2026-10-05-finding-your-way-milestones.md).

- [x] 2026-10-05 — Published compact Finding Your Way APK milestones with Π artwork. See [plan](docs/plans/2026-10-05-finding-your-way-milestones.md).

- [x] 2026-07-27 — [snes-package] Engine vendored from @wbniv/bsnes-jg-player; deployed v0.1.120; prod selfcheck PASS. See [plan](docs/plans/2026-07-27-snes-package-adoption.md).

- [x] **2026-07-24** Fixed the stale `scripts/sync-65816-docs.sh` manifest — found it already pointing every doc row at `main` (no `wt/321-snes-hwref` reference remained), no code change needed; just marking the TODO done. 
- [x] **2026-06-27** Fixed `/blossom` HUD clipping — `present()` cropped raw rows `[8,232)` (`yoff=8` "skip overscan"), but the active picture sits flush at the buffer top; gate refs use `[0,224)`. Set `yoff=0` in indri (`7b82611`), `bsnes-jg-wasm` source (`aaacbae`), and biohack (`v1.0.74`→regressed via `space-invaders` bundle re-sync→re-fixed `fc918d5`/`v1.0.76`); also centred the indri player (`82274c3`). Both sites verified live at 125% zoom (20–21 px margin) — [plan](docs/plans/2026-06-27-emulator-hud-overscan-crop-fix.md)
- [x] **2026-06-25** Embedded the live `bsnes-jg-wasm` emulator (cycle-accurate bsnes-jg 2.1.0, sha256-pinned) inline on `/apps/llvm-mos-65816/` running our `mandel-display` + the `0x9103` fidelity self-check; bundle at `public/apps/llvm-mos-65816/play/` (synced from `../bsnes-jg-wasm`). Found+fixed a prod CSP block (added `'wasm-unsafe-eval'`). Live + verified (`v0.1.69`); page isn't in the LH sample so the budget is untouched — [plan](docs/plans/2026-06-25-llvm-mos-emulator-embed.md)
- [x] **2026-05-21** Bootstrap `apt.indri.studio` + publish `claude-usage` 0.11.20 (apt-v0.1.1 green; InRelease + key.gpg live; verified `apt-cache show` end-to-end from clean ubuntu:latest) — [plan](docs/plans/2026-05-21-apt-indri-studio-bootstrap.md)
- [x] **2026-05-14** HTML cache: `no-store` via Worker (content-type check); `_headers` merges rules so `/*` catch-all broke `_astro/*` immutable cache in v0.1.35, corrected in v0.1.36 — [plan](docs/plans/2026-05-14-html-cache-no-store.md)
- [x] **2026-05-14** Fix gustos-colores LCP: eager-load first screenshot (`loading="eager"` + `fetchpriority="high"`); 94 → 96 on CI, Phase-5 threshold gate green on v0.1.34
- [x] **2026-05-14** Lighthouse pass 5 — 10-page sampling, per-tag prod archive at `/lh/<tag>/`, Phase-5 threshold gate (≥ 95); fixed gustos-colores 94→96 (font-display swap + 720w Screenshot breakpoint) on v0.1.33 — [plan](docs/plans/2026-05-14-lighthouse-pass-5.md)
- [x] **2026-05-14** Defensive CLS hardening: Material Symbols 1em slot + CI CLS-budget check (≤ 0.05); Perf 100/100/100, CLS 0/0/0.003; CI green on v0.1.28 — [plan](docs/plans/2026-05-14-cls-defensive-hardening.md)
- [x] **2026-05-14** Asset pipeline: roll-your-own `optimize-screenshots.mjs` → Astro native; hashed `_astro/*` URLs inherit immutable-1y cache; V1–V10 PASS — [plan](docs/plans/2026-05-14-asset-pipeline-cache-busting.md)
- [x] **2026-05-14** IAM token narrowing (audit H5 Path A): `iam-self/token.tf` expanded to cover all `global/` surfaces; narrow `indri-cf-token` replaced (new id `1834…`), SSM + GH Actions secret rotated, old bootstrap `90c2…` revoked — [plan](docs/plans/2026-05-14-iam-token-narrow.md) · [audit](docs/investigations/2026-05-14-iam-token-audit.md#resolved-2026-05-14)
- [x] **2026-05-14** Code review pass — 22 of 24 findings closed across 5 commits (B3 skipped per user, H3/H4 deferred to asset-pipeline follow-up plan) — [plan](docs/plans/2026-05-14-code-review-implementation.md)
- [x] **2026-05-14** CI: `task lighthouse` runs after every deploy (RUNS=1 to fit Free-tier budget, ~2 min added/deploy); JSON bundle uploaded as per-tag artifact + summary table in Actions UI — [plan](docs/plans/2026-05-14-lighthouse-ci.md)
- [x] **2026-05-14** Audit-doc cleanup — Pass-1 cross-cutting / per-page / recs / "will we get to 95" sections now annotated as superseded by Pass 2/3/4 — [plan](docs/plans/2026-05-14-audit-doc-stale-cleanup.md)
- [x] **2026-05-14** Lighthouse pass 4 — render-blocking + cache-TTL cleanup verified on prod; Perf medians 100/100/100 (SplitLedger +1), both targeted audits go to `null`/n-a on all 9 runs — [plan](docs/plans/2026-05-14-render-blocking-cache-ttl.md) · [audit](docs/investigations/2026-05-13-lighthouse-audit.md#pass-4--2026-05-14-render-blocking--cache-ttl-cleanup)
- [x] **2026-05-14** Self-host Space Grotesk + Inter via Astro Fonts API — 2 variable-font woff2 (~70 KB) under `_astro/fonts/`, optimizedFallbacks derive metric-matched fallback from real woff2 metrics — [plan](docs/plans/2026-05-14-self-host-fonts.md)
- [x] **2026-05-14** www→apex 301 redirect via Worker `fetch` handler (replaces deleted `cloudflare_ruleset`); prod verified, path + query preserved — [plan](docs/plans/2026-05-14-www-apex-redirect.md)
- [x] **2026-05-14** Lighthouse pass 3 — methodology study + re-baseline; `devtools` throttling chosen (summed Perf range 0 vs 35 for `simulate`), codified as `task lighthouse`; Phase-5 ≥ 95 target met (100 / 100 / 99); NEW #9 + #10 resolved — [plan](docs/plans/2026-05-14-lighthouse-pass-3.md) · [audit](docs/investigations/2026-05-13-lighthouse-audit.md#pass-3--2026-05-14-methodology-study--re-baseline)
- [x] **2026-05-14** Scroll-to-top ^ button on long app pages, gated to >1 viewport, lifts above footer when it enters view — [plan](docs/plans/2026-05-14-scroll-to-top.md)
- [x] **2026-05-14** Land Rec #8: inline critical CSS via Astro `build.inlineStylesheets: 'always'`, every built page now carries inlined Base.css, no external `_astro/*.css` link — [design](docs/plans/2026-05-13-inline-critical-css.md) · [exec](docs/plans/2026-05-14-land-inline-critical-css.md)
- [x] **2026-05-14** Lighthouse pass 2 against prod (post-`v0.1.24`) — A11y now 95 across the board, SplitLedger Perf 57→94, but new CLS regression (font/icon swap) and Rec #8 plan never wired in — [plan](docs/plans/2026-05-14-lighthouse-pass-2.md) · [audit](docs/investigations/2026-05-13-lighthouse-audit.md#pass-2--2026-05-14)
- [x] **2026-05-14** Pinstripe BG: static gradient on fixed pseudo-element, animated via transform — fixes Chrome/Linux segmented-line bug — [investigation](docs/investigations/2026-05-14-animated-gradient-segmentation.md)
- [x] **2026-05-13** Pinstripe BG: animate line width (95s) + gap (140s) alongside drift/rotate — [plan](docs/plans/2026-05-13-stripe-width-gap-pulse.md)
- [x] **2026-05-13** Contact email `hello@indri.studio` via Cloudflare Email Routing, footer mail icon — [plan](docs/plans/2026-05-13-contact-email-routing.md)
- [x] **2026-05-13** Hero: phone/tablet/console/TV/web icon strip under tagline with sequential Phosphor glow — [plan](docs/plans/2026-05-13-hero-platform-icon-strip.md)
- [x] **2026-05-13** 404 page with ring-tailed-lemur-as-the-0 + ring-tail sweep, inverted-tagline copy — [plan](docs/plans/2026-05-13-404-page.md)



## Inbox — auto-captured plan deferrals

_Auto-added from plan "Out of scope"/"Deferred" sections at commit time. Triage each into M1/M2/etc. and delete it here — it will not come back._

<!-- BEGIN auto-captured-deferrals (managed by audit-plan-deferrals.sh — triage these into the curated sections above; the fingerprint ledger means a deleted item is NOT re-added) -->
- [ ] **(triage)** **Aspect fixed.** The raw framebuffer is **256×224** samples (8:7 grid). `present()` corrects the horizontal pixel aspect for the traditional **4:3 SNES television picture**, matching the displayed game image. (Also fixed an `imageData`-null deref this exposed.) — _from [2026-06-25-llvm-mos-emulator-embed.md](docs/plans/2026-06-25-llvm-mos-emulator-embed.md)_  <!-- fp:cc0400430a355c48 -->
- [ ] **(triage)** **Dropped** the "Host C reference vs the SNES render — pixel-for-pixel" screenshot (`mandel-compare.png`) — the live emulator demonstrates it better. — _from [2026-06-25-llvm-mos-emulator-embed.md](docs/plans/2026-06-25-llvm-mos-emulator-embed.md)_  <!-- fp:0963b00889e45689 -->
- [ ] **(triage)** A fresh capture of the Blender panel showing the Frame / Step / Resume row. The panel code draws it under conditions the capture did not hit. — _from [2026-10-31-world-foundry-debug-bridge-page.md](docs/plans/2026-10-31-world-foundry-debug-bridge-page.md)_  <!-- fp:36845d9b8617177d -->
- [ ] **(triage)** A capture of `wf-edit` going through its own bridge, or a build of `wf-edit` (no binary was found). — _from [2026-10-31-world-foundry-debug-bridge-page.md](docs/plans/2026-10-31-world-foundry-debug-bridge-page.md)_  <!-- fp:9b9579c2ffaca1bf -->
- [ ] **(triage)** A write-up of the bridge protocol on the page. The page shows it; the command reference lives in the engine repo. — _from [2026-10-31-world-foundry-debug-bridge-page.md](docs/plans/2026-10-31-world-foundry-debug-bridge-page.md)_  <!-- fp:5e32792e8e5cdc1e -->
- [ ] **(triage)** **`task sync-docs` is broken** — its manifest references the deleted `wt/321-snes-hwref` branch (from the worktree consolidation). Re-syncing all docs is blocked until the manifest points the consolidated docs at `main`. Tracked in TODO. — _from [2026-06-25-mermaid-diagram-label-clipping.md](docs/plans/2026-06-25-mermaid-diagram-label-clipping.md)_  <!-- fp:e0d0a53b699fdd36 -->
- [ ] **(triage)** **Astro 7 / Sätteri migration** — `docs/plans/2026-06-25-astro-7-migration.md`. Its verbatim raw-HTML handling would let inline SVG survive uncorrupted, making the build-done integration **removable** (simpler). Verify the verbatim claim during the migration before deleting the integration. — _from [2026-06-25-mermaid-diagram-label-clipping.md](docs/plans/2026-06-25-mermaid-diagram-label-clipping.md)_  <!-- fp:f237de8d600fbf21 -->
- [ ] **(triage)** **Dev mode** — the integration runs on `astro build` only, so `astro dev` shows an empty diagram box (production is correct). Acceptable; revisit if dev preview of diagrams is needed (a tiny client-side DOMParser hydrator would cover dev). — _from [2026-06-25-mermaid-diagram-label-clipping.md](docs/plans/2026-06-25-mermaid-diagram-label-clipping.md)_  <!-- fp:a2fb0927155a7f7c -->
- [verify] **2026-12-05-erawan-connectivity** — Verification section present but no PASS recorded — run + record the steps. _from [2026-12-05-erawan-connectivity.md](docs/plans/2026-12-05-erawan-connectivity.md)_  <!-- fp:a697c4d4b85ed154 -->
<!-- END auto-captured-deferrals -->

- [x] Implement Erawan v5 terminal replay, commands, input diagrams, scale-to-fit layouts, transcript and full-terminal view. [Plan](https://github.com/wbniv/erawan/blob/main/docs/plans/2026-11-14-erawan-landing-page-visual-plan-v5.md).
