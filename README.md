# ChalkLine Oracle
> Every lien waiver, every tier, every signature — automated before the check clears.

ChalkLine Oracle tracks the full cascade of conditional and unconditional lien waivers across every subcontractor tier on a construction project. It ingests pay applications, auto-routes waiver requests down the chain, and flags missing signatures before the GC cuts a check. This is the thing every construction attorney has been begging someone to build for 30 years.

## Features
- Full tier-cascade tracking for conditional and unconditional lien waivers across unlimited subcontractor depth
- Signature status resolution in under 340ms per project tree, even on jobs with 200+ subs
- Native integration with Procore pay application workflows via webhook ingestion
- Automatic hold flags surfaced to the GC before disbursement windows close — no more chasing paper
- Immutable waiver audit trail with jurisdiction-aware form templates baked in

## Supported Integrations
Procore, Sage 300 CRE, DocuSign, Textura, GCPay, LienBase, Levelset, BuilderTrend, ConstructIQ, NotaryBridge, Stripe, LienVault Pro

## Architecture
ChalkLine Oracle is built on a microservices backbone with a dedicated waiver-resolution engine that runs independently of the ingestion layer, so a bad pay app import never locks the cascade processor. The project graph is stored in MongoDB, which handles the nested sub-tier document structure exactly the way you'd want for deep contractor hierarchies. Signature state is cached in Redis for long-term waiver history lookups and cross-project reporting. Each service communicates over a lightweight internal event bus that I wrote myself because nothing off the shelf did exactly what I needed.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.