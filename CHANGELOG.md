# CHANGELOG

All notable changes to ChalkLine Oracle will be noted here. I try to keep this up to date.

---

## [2.4.1] - 2026-04-22

- Hotfix for a race condition in the waiver routing queue that was causing duplicate signature requests to go out to tier-2 subs when a pay app got resubmitted. Sorry about that one (#1337)
- Fixed the GC dashboard not refreshing lien status correctly after a conditional waiver got upgraded to unconditional — it was just sitting stale until you hard-reloaded
- Minor fixes

---

## [2.4.0] - 2026-03-08

- Added support for joint check agreements — you can now attach them directly to a sub tier and the system will factor them into the release-of-lien workflow instead of flagging them as anomalies (#892)
- Overhauled the pay app ingestion pipeline to handle more PDF formatting variations from the big estimating platforms. Was getting a lot of support tickets about Sage exports specifically
- The signature deadline escalation emails now include a summary of which waivers are still outstanding rather than just a generic nudge. Should have done this from the start honestly
- Performance improvements

---

## [2.3.2] - 2025-12-01

- Preliminary lien period tracking for Texas and Florida — the state-specific rules for preliminary notice windows are now enforced automatically instead of just showing a warning (#441)
- Fixed an edge case where a sub with zero retention on their pay app was still getting routed for a conditional final waiver. Logic error, been in there a while
- Minor UI cleanup on the waiver chain visualization, mostly spacing and label truncation issues at deeper tier levels

---

## [2.2.0] - 2025-09-14

- First real release of the tiered sub-chain auto-routing. The GC sets the prime contract, maps their subs, and waiver requests cascade down automatically based on scheduled values. This was the whole point of the thing (#388)
- Docusign integration is live. Waivers go out, get signed, come back, status updates. Straightforward but took longer than expected due to envelope template quirks on their end
- Added a pre-check warning when a check release is attempted and any waiver in the chain is still conditional — blocks the action and tells you exactly who hasn't signed
- Performance improvements