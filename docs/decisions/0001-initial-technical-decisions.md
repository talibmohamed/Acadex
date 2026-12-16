# ADR 0001 — Initial technical decisions

- **Date:** 2026-12-16
- **Status:** Confirmed initial direction; implementation and detailed validation pending.
- **Context:** Professor-approved Acadex project for ISEP II.3510, developed by two students, with local and remote databases, offline use, API consumption, testing and multilingual requirements under a strict zero-cost constraint.

## Confirmed decisions and rationale

| Decision | Rationale and consequence |
| --- | --- |
| Native Kotlin Android application | Meets the module requirement and gives direct access to Android platform capabilities. |
| Jetpack Compose with Material 3 | Uses the required declarative Android UI approach with a consistent component system. |
| Room local database | Provides structured local persistence for the offline-first application; Room is the local source of truth. |
| Supabase Free managed backend | Supplies managed remote services while respecting the zero-cost objective, subject to validation of current quotas and limits. |
| No custom application server | Keeps backend operations manageable for two students; the Android client consumes managed service APIs. |
| Supabase Auth | Delegates authentication/session services to the selected backend instead of a separate authentication backend. |
| Supabase PostgreSQL | Provides remote relational storage; explicit Row Level Security policies enforce data authorization. |
| Supabase Storage for documents | Provides remote file storage with appropriate access policies; local copies enable offline access. |
| On-device AI and local document retrieval/RAG | Supports questions over actual local academic data without internet-dependent or paid cloud inference. Feasibility still needs benchmarking. |
| Validated application functions and deterministic Kotlin grade logic | Constrains AI access and keeps authoritative calculations reproducible; no unrestricted database access or invented records. |
| Offline-first design | Local reading and supported changes remain useful without a connection; explicit synchronization is still required. |
| Strict zero-cost infrastructure | Excludes paid AI APIs, hosting and subscriptions; quota handling must not rely on paid fallback. |
| No OpenSpec | Use repository Markdown and PlantUML documentation without introducing this framework. |
| English, French and Spanish mandatory | Satisfies the minimum three-language academic requirement; Arabic is optional. |
| Unit tests and Compose UI tests | Supplies required verification of domain behavior and application flows once implementation exists. |
| GitHub version control and project management | Keeps team collaboration and traceability in the agreed repository with a straightforward Git workflow. |

## Explicitly excluded technologies

OpenSpec, a custom Ktor backend, Node.js, TypeScript, Firebase, paid cloud AI APIs, paid hosting and paid subscriptions are **not selected and must not be introduced**. No open-source license is selected at this stage.

## Proposals and decisions still open

The exact local language model, inference runtime, document processing libraries, dependency versions and synchronization protocol require technical validation and team approval. No candidate is selected by this ADR. Benchmark model quality, memory, storage, latency, license suitability and Android compatibility before committing to a local AI stack.

ICS/iCalendar is a proposed timetable integration; the university provider, available formats and compatibility remain to be verified. Android API levels, index/chunking strategy, storage budgets, sync retries/conflicts/deletions, session rules, AI function permissions and database/RLS schemas remain open. Arabic requires a separate scope decision and RTL validation.

## Consequences and follow-up

Supabase removes the need to operate a custom server but does not implement full Room synchronization. Design a durable synchronization contract, policy enforcement and document lifecycle explicitly. Separate private academic information from shared project information at every access boundary.

Local AI feasibility is a schedule risk, so benchmark early before final selection. Build localization and synchronization foundations into initial design. Verify service quotas before configuration and define graceful limit behavior. No paid fallback or automatic expansion of scope is authorized.

This decision record preserves the agreed direction, not a finished design or measured result. Later approved decisions should be recorded with their evidence and rationale and reflected in the [architecture](../architecture/overview.md), [requirements](../requirements/functional-requirements.md) and [roadmap](../project/roadmap.md).
