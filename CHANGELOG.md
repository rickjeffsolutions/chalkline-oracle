# CHANGELOG

All notable changes to ChalkLine Oracle will be documented here. Loosely following [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

Format: `[version] — date — initials`
<!-- not gonna lie i forget to update this half the time. sorry. -->

---

## [2.9.1] — 2026-05-27 — MJT

### Fixed

- **Lien waiver cascade engine**: finally fixed the double-trigger bug where conditional waivers were firing twice on subcontractor tier-3 rollups. was driving me insane. traced it back to `evaluateCascadeDepth()` not resetting the visited-node set between partial evaluations. Rahul spotted this in code review back in April, I kept saying "yeah I'll get to it" — well. here we are at 1:47am. it's fixed. closes #CLO-558
- **Signature routing**: routing logic was silently dropping co-signer requests when the primary signer had a `pending_notarization` status. No error. No log line. Just gone. Added explicit fallback queue + error surfacing. TODO: ask Priya if we need a separate alert for this or if Sentry is enough
- **Compliance flag logic**: `isFlagPropagated()` was returning `true` for expired flags under certain timezone edge cases (UTC offset rollover around midnight, specifically). Was only hitting prod in the Mountain timezone window, which is why we didn't catch it in staging. Magic number `86340` was off — should be `86400` minus the 60s grace buffer, not the raw day boundary. 다시는 이런 실수 하지 말자
- **Cascade engine — waiver inheritance**: parent project waivers were not propagating the `partial_release` attribute down to sub-tier nodes when `strict_mode = false`. Looked intentional in the old code but there's no ticket or comment explaining why, so... I changed it. If this breaks something Dmitri will know why, not me
- Removed stale `debug_dump_cascade()` call left in from the March 14th hotfix. that should NOT have shipped. sorry

### Changed

- Bumped internal schema version for waiver payloads to `3.4` — backward compatible, just adds the `propagation_trace` field for audit purposes (CLO-571)
- `SignatureRouter` now logs a `WARN` instead of silently swallowing unresolvable routing chains. breaking this out into its own ticket eventually: CLO-583

### Notes

<!-- this release took way longer than it should have. the cascade engine is a mess and honestly
     we need to refactor it properly before v3 or it's going to eat us alive. pas mon problème
     for tonight though -->
- No database migrations required
- Tested against v2, v2.5, and v2.8 waiver schemas — all pass
- Did NOT test against legacy v1 schema. nobody should be on v1 anymore but if they are... sorry

---

## [2.9.0] — 2026-05-09 — MJT / RVK

### Added

- New `CascadePolicy` configuration object — allows per-project override of default waiver inheritance rules (CLO-521)
- Signature routing now supports multi-party co-signer chains up to depth 4 (was 2). Had to rewrite the resolver, old one was recursive in a way that would've blown the stack at depth 3 anyway. not sure how nobody noticed
- Compliance flag audit trail — every flag mutation now gets a timestamped entry in `flag_history[]`. Should help with the OCIP reporting issues from Q1 (#CLO-509)
- `GET /api/v2/waiver/:id/cascade-trace` endpoint — returns full propagation path for debugging. not documented yet, Yusra is writing the docs

### Fixed

- Signature expiry window was calculated from `created_at` instead of `issued_at` — those are different fields and this caused valid signatures to appear expired in some edge cases. been broken since 2.7.0 apparently. отличная работа всем нам
- Null pointer in `ComplianceEngine.resolveFlagScope()` when project had zero active contracts. Reproduced locally, fixed, added test

### Deprecated

- `WaiverEngine.legacyCascade()` — still works, will be removed in 3.0. Use `WaiverEngine.cascade()` with the new policy object

---

## [2.8.3] — 2026-04-02 — MJT

### Fixed

- Hotfix: lien deadline calculator was off by one day when month boundary fell on a weekend + holiday combo. specific but real. CLO-544
- Removed hardcoded state override for Texas that was... definitely put there intentionally by someone at some point but there's no context and it was causing incorrect flag behavior for TX multi-tier jobs. removed. if this breaks TX compliance reporting that's a conversation we need to have

---

## [2.8.2] — 2026-03-18 — RVK

### Fixed

- Batch signature jobs were not respecting the `routing_priority` field. low priority jobs were going out before high priority ones. classic queue bug
- Fixed memory leak in cascade evaluator — node objects weren't being released after evaluation completed. only visible under sustained load but still

---

## [2.8.1] — 2026-03-07 — MJT

### Fixed

- Emergency patch for prod issue where compliance flags were not being cleared on waiver acceptance under `auto_release` mode. affected ~60 jobs. Sentry alert ID: 1029384756. we had a very bad morning

<!-- todo: write a postmortem for 2.8.1. it's been 6 weeks. probably won't happen -->

---

## [2.8.0] — 2026-02-20 — MJT / RVK / YCO

### Added

- Lien waiver cascade engine v2 — complete rewrite of the propagation logic. faster, actually understandable, has tests now
- Signature routing module extracted from monolith into standalone service class
- Compliance flag logic now supports conditional flags (flag only if condition X, CLO-488)

### Changed

- Minimum Node version bumped to 20 LTS
- Upgraded `pg` driver to 8.11 — had to patch a few queries, nothing major

---

## [2.7.x and earlier]

<!-- i didn't keep good notes before 2.8. ask Rahul. he remembers everything for some reason -->

_History not documented here. See git log._