# Acadex

Acadex is an intelligent, offline-first academic workspace for students, with an on-device AI assistant. It brings calendars, course documents, notes, assessments, grades, study resources and collaborative projects into one native Android application.

**Status: design and specification phase.** The project has been approved for ISEP's **II.3510 — Mobile Development in Android** module. This repository contains documentation, the accepted use case baseline v1.0, and the approved Class Diagram and Entity Relationship Diagram (ERD). All three diagrams have been validated with PlantUML and exported to SVG for the academic report. Android modules, databases, synchronization and AI inference have not been implemented. There are no installation instructions or verified application test or performance results yet.

## Objectives and functionality

- Centralize daily, weekly and monthly academic planning, timetable import, reminders and availability checks.
- Organize course workspaces, academic files, offline downloads, notes and professor hints.
- Track assessments and calculate weighted grades and target-grade simulations deterministically.
- Answer questions against actual local academic records and course documents using on-device inference and local retrieval/RAG.
- Generate summaries, flashcards and practice quizzes and support local study sessions.
- Coordinate group resources, tasks, assignments, sprint boards, invitations and membership.
- Preserve useful offline operation while synchronizing authorized data when connected.

## Confirmed technical direction

| Area | Confirmed decision |
| --- | --- |
| Android | Native Kotlin, Jetpack Compose, Material 3 |
| Local persistence | Room and local document storage |
| Managed backend | Supabase Free: Auth, PostgreSQL, Storage |
| Authorization | PostgreSQL Row Level Security and appropriate Storage policies |
| AI | On-device LLM inference and local document retrieval/RAG |
| Testing | Unit tests and Compose UI tests |
| Languages | English, French and Spanish mandatory; Arabic optional |
| Collaboration | GitHub version control and project management; two student developers |
| Cost | Strict zero-cost infrastructure; no paid AI API, hosting or subscriptions |

The exact model, inference runtime, document processing libraries, dependency versions and synchronization protocol remain undecided. They require technical validation and team approval. See the [initial decision record](docs/decisions/0001-initial-technical-decisions.md) for confirmed choices and excluded alternatives.

## Architecture and offline design

Compose UI and ViewModels interact with Kotlin domain logic and repositories. Repositories read application data from Room, the local source of truth, and local files. A separate synchronization layer exchanges eligible records and documents with Supabase Auth, PostgreSQL and Storage. Supabase replaces a custom backend; it does not automatically synchronize Room.

Local AI uses an installed model, a local document search index and validated application functions. It must stay within the active user's authorized data, ground answers in real records and passages, and delegate authoritative grade calculations to deterministic Kotlin logic. No paid remote inference is planned. Model acquisition and remote synchronization may need a connection; inference on available local data is intended to work offline. Queuing, retries, conflicts, session behavior and document transfers still require explicit design.

See the [architecture overview](docs/architecture/overview.md) and [non-functional requirements](docs/requirements/non-functional-requirements.md).

## Repository structure and documentation

```text
.
├── docs/
│   ├── requirements/
│   │   ├── functional-requirements.md
│   │   └── non-functional-requirements.md
│   ├── uml/
│   │   ├── README.md
│   │   ├── use-case-diagram.puml
│   │   ├── use-case-diagram.svg
│   │   ├── class-diagram.puml
│   │   ├── class-diagram.svg
│   │   ├── sequence/README.md
│   │   ├── activity/README.md
│   │   └── state/README.md
│   ├── architecture/overview.md
│   ├── database/
│   │   ├── README.md
│   │   ├── erd.puml
│   │   └── erd.svg
│   ├── decisions/0001-initial-technical-decisions.md
│   ├── testing/README.md
│   └── project/
│       ├── roadmap.md
│       └── requirements-traceability.md
├── .gitattributes
├── .gitignore
└── README.md
```

- [Functional requirements: all 39 accepted use cases](docs/requirements/functional-requirements.md)
- Use Case Diagram: [PlantUML source](docs/uml/use-case-diagram.puml) · [SVG](docs/uml/use-case-diagram.svg)
- Class Diagram: [PlantUML source](docs/uml/class-diagram.puml) · [SVG](docs/uml/class-diagram.svg)
- Entity Relationship Diagram: [PlantUML source](docs/database/erd.puml) · [SVG](docs/database/erd.svg)
- [UML validation and rendering](docs/uml/README.md)
- [Database design and diagram consistency notes](docs/database/README.md)
- [Testing strategy](docs/testing/README.md)
- [Requirements traceability](docs/project/requirements-traceability.md)
- [Development roadmap and academic milestones](docs/project/roadmap.md)

## Academic delivery and contribution conventions

The project must demonstrate Kotlin/Compose, local and remote databases, offline functionality, API consumption, unit and UI tests, at least three languages, original functionality and relevant skills presented by classmates. Specific classmate-presented skills still need to be identified and mapped to evidence.

Working submission deadline: **January 17, 2027, at 23:59** (Europe/Paris planning basis). Defense: **January 20, 2027**. Confirm official submission arrangements with the module instructions. Deliverables: functional and technical specifications reports, UML diagrams, APK, source code, tests, README and PDF presentation. Submission archive: `II3510_EOMP2627_name1_name2.zip`; replace placeholders with the actual team names when known.

Use English for code, documentation, commit messages and technical identifiers. Keep the Git workflow straightforward and preserve existing history. Do not commit credentials, Supabase privileged keys, personal academic data or model weights. No open-source license has been selected. The approved diagrams are preserved as supplied; consistency notes identify questions for later review. Application and database implementation remain pending.
