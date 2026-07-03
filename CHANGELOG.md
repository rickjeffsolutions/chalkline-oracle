# Changelog

All notable changes to ChalkLine Oracle will be documented in this file.

<!-- formato: Keep a Changelog / semver loosely. Lena keeps asking me to be more consistent. I will. Eventually. -->

## [2.14.3] — 2026-07-03

### Fixed

- **Waiver cascade routing**: fixes the bug where multi-tier waivers were getting swallowed at the L2→L3 handoff when `cascade_depth > 4`. Was silently dropping the tail. No error, no log. Nothing. Just gone. I hate this codebase sometimes. (#CL-4471)
- **Signature timeout logic**: bumped default timeout from 8s to 22s after the Frankfurt cluster kept nuking in-flight signatures during peak hours. Also added a backoff — should have done this in 2.13.x honestly. See internal thread "sig_timeout disaster march" for full context
- **Tier reconciliation**: fixed an off-by-one in `reconcile_tier_weights()` that was causing T3 entries to bleed into T1 slots under certain sort conditions. Andrei spotted this on staging last Tuesday, hat tip. Ticket: CL-4489

### Changed

- Waiver routing now logs cascade depth at each hop (finally). Was flying blind before
- `signature_context` object now includes `issued_epoch` so downstream validators don't have to guess — à bientôt the ambiguity
- Adjusted retry ceiling in `tier_sync_worker` from 3 to 5. Three was not enough. Five might also not be enough but let's see

### Notes

<!-- TODO: ask Marcus about the CL-4502 regression on the canary — haven't heard back since June 30 -->
<!-- BLOCKED: the oracle weight normalization rewrite is still sitting in draft. не трогай пока -->

---

## [2.14.2] — 2026-06-18

### Fixed

- Patch for signature replay vulnerability introduced in 2.14.1 — only affected instances running with `strict_mode: false` which hopefully is nobody in prod but who knows
- `resolve_waiver_path()` was throwing a KeyError on missing `origin_tier` instead of falling back gracefully. Added the fallback. Should have been there from day one

### Changed

- Oracle evaluation window narrowed from 90s to 60s. Dmitri's suggestion, seems right
- Minor cleanup in `cascade_router.py` — removed ~80 lines of dead code from the v2.11 era. The `legacy_passthrough` block. Do NOT remove the comment block above it, that's load-bearing documentation

---

## [2.14.1] — 2026-06-02

### Added

- Initial `signature_timeout_policy` config key — values: `strict`, `lenient`, `adaptive`. Docs TBD (sorry)
- Tier reconciliation now emits a reconciliation receipt object. Format not finalized, don't build on it yet

### Fixed

- Null pointer in `oracle_evaluate()` when input payload has empty `waivers` list
- CL-4401: cascade router was ignoring `bypass_flags` entirely. Classic

### Notes

<!-- 2.14.1 shipped at like 2:47am, may god have mercy on us all. tests passed. probably fine -->

---

## [2.14.0] — 2026-05-14

### Added

- Waiver cascade routing engine (first pass). Replaced the old `static_route_map` approach which was held together with zip ties
- `TierReconciler` class — see `oracle/reconciler.py`
- Support for multi-origin signature chains (was blocking the Reyes integration for like 6 weeks)

### Changed

- Minimum Python version bumped to 3.11. Sorry if this breaks anyone's local setup. It's time
- Config schema v2 — old v1 configs still load with a deprecation warning until 2.16.x

### Removed

- `legacy_oracle_bridge.py` — finally. RIP. Circa 2023. 안녕히 가세요

---

## [2.13.5] — 2026-04-29

### Fixed

- Hotfix: tier weight overflow on inputs > 32 entries. Was wrapping to negative. Very bad. Production incident 2026-04-28 ~11pm UTC, lasted 40 minutes. Post-mortem in Notion (ask Fatima for link)

---

## [2.13.4] — 2026-04-11

### Fixed

- `cascade_depth` wasn't being reset between evaluation cycles — state was leaking across requests. How did this survive review
- Various small fixes to error messages, they were useless before

### Changed

- Logging now includes request_id at every level. Should make tracing less of a nightmare

---

## [2.13.0] — 2026-03-19

### Added

- ChalkLine Oracle v2 evaluation pipeline — big internal refactor, mostly invisible externally
- `oracle_config.yaml` replaces the old env-var soup. Still supports env vars as override

<!-- first stable release after the Q1 rewrite sprint. we made it. barely. -->

---

*Older entries archived in `CHANGELOG_legacy.md` — goes back to v1.0.0 (2024-08-something)*