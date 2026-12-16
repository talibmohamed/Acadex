# Architecture overview

Status: agreed high-level direction with an approved [Class Diagram](../uml/class-diagram.puml) and [ERD](../database/erd.puml); no application modules, implemented schemas or synchronization implementation exist. See the [decision record](../decisions/0001-initial-technical-decisions.md), [functional requirements](../requirements/functional-requirements.md) and [non-functional requirements](../requirements/non-functional-requirements.md).

```text
Android Application
    |
    +-- Jetpack Compose UI
    +-- ViewModels
    +-- Kotlin Domain Logic
    +-- Repositories
    |
    +-- Local Data
    |   +-- Room Database
    |   +-- Local Documents
    |   +-- Document Search Index
    |
    +-- Local AI
    |   +-- Model Management
    |   +-- Inference Runtime
    |   +-- Validated Function Calling
    |   +-- Document Retrieval
    |
    +-- Synchronization
        |
        +-- Supabase Auth
        +-- Supabase PostgreSQL
        +-- Supabase Storage
```

## Android responsibilities and local access

Jetpack Compose with Material 3 presents localized, accessible UI and explicit offline, loading and error states. ViewModels manage screen state and dispatch user intents. Kotlin domain logic validates business operations and performs authoritative grade calculation and simulation deterministically. Repositories coordinate domain-facing data access and keep remote concerns outside the UI.

Room is the application's local source of truth for structured academic data. Local documents hold downloaded/imported files; a local search index supports retrieval over authorized processed content. Ordinary screens read local state and supported changes persist locally before synchronization. Unavailable remote-only documents and online-only actions must be identified explicitly. Room records, files and index entries need coordinated lifecycle rules; a relational transaction cannot by itself guarantee a complete file transfer.

## Managed backend and authorization

Supabase Free provides Auth, PostgreSQL and Storage in place of a custom application server. The Android client consumes its APIs for authentication and authorized remote operations. No custom backend or separate authentication implementation is selected.

Auth identifies the user; database authorization still requires explicit PostgreSQL Row Level Security policies for ownership and project membership. Storage requires appropriate document access policies as well. Personal courses, grades, notes, hints and documents must not become shared merely because a user joins a project. Owner and member capabilities need enforcement at the remote boundary, not only in Compose UI. Privileged keys must never be embedded in the application.

Offline access cannot freshly verify remote session revocation or project membership changes. Define cached-data access, logout, account switching and reconnect revalidation before implementation. Remote policies must reject stale or unauthorized writes even if the client queued them earlier.

## Synchronization boundaries

Supabase does **not** automatically implement Room synchronization. A deliberately designed synchronization layer must select eligible local records and files, exchange them through authorized APIs and apply remote results to local state.

Design contracts must address durable pending operations, stable identifiers, ordering, retries/backoff, idempotency, conflict detection/resolution, deletion/tombstones, schema evolution, account scoping, membership changes and transfer integrity. Document upload/download, cancellation and cache eviction need their own lifecycle. No queue implementation, background scheduler, conflict algorithm or realtime protocol has been selected. These contracts must inform schema design early, even though full synchronization is later in the roadmap.

## Safe local AI

Model management controls compatible model acquisition, validation, installation state, storage and removal. The inference runtime executes on the Android device. It is not a paid cloud AI API. A missing or incompatible model must produce an explicit state without preventing ordinary academic workflows.

The assistant can request only allowlisted application functions with validated arguments, account/project scope and bounded results. It has no unrestricted database connection or arbitrary SQL access. Tool results must come from actual local records; missing data must be reported rather than invented. Any future write-capable function needs an explicit permission and confirmation design before selection. Authoritative grade calculations call deterministic Kotlin domain functions; generated text is never the grade authority.

Course questions use local document processing, search and passage retrieval. Retrieved passages carry source metadata for grounded answers. Treat document text as content rather than permission to invoke tools or expand access. Index and retrieval scope must respect the same privacy boundary as source documents. Chunking, search/embedding strategy, citation format and quality thresholds remain unselected.

Local inference and retrieval are independent of remote synchronization: installed models and available academic content can support offline answers. New remote records, document downloads, model acquisition and shared updates may need connectivity. Synchronization must not send academic prompts or document context to cloud inference.

## Free quotas and open decisions

Strict zero-cost infrastructure is a constraint. Verify current Supabase Free quotas and terms before configuration; design storage/transfer budgets, monitoring and graceful quota-limit behavior without paid fallback. This document does not assume unverified quota numbers.

Technical validation and team approval are required before final selection of:

- Exact local LLM, its license, distribution method, inference runtime and device feasibility.
- Document formats, extraction libraries, local indexing/retrieval method and resource limits.
- Dependency versions, Android API levels and supported device matrix.
- Synchronization protocol, conflict/deletion policy, transfer lifecycle and background execution strategy.
- Resolution of [consistency questions in the approved Class Diagram and ERD](../database/README.md), followed by detailed PostgreSQL/Room constraints and RLS/Storage policy design.
- University timetable provider and compatibility; ICS/iCalendar is a proposal only.
- Session/cache policy, membership revocation, storage retention and detailed AI tool permissions.

English, French and Spanish resource foundations and synchronization contracts must inform design from the beginning. Arabic is optional. No database migrations, Android scaffold or final technical selections are introduced by this initialization.
