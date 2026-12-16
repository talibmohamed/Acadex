# Testing plan

Status: planning only. No application, test suite, fixtures, test results or coverage measurements exist yet. Tests will be implemented with features and referenced in the [traceability matrix](../project/requirements-traceability.md).

| Planned level | Focus |
| --- | --- |
| Kotlin unit tests | Weighted grades, target simulation, validation, availability rules and deterministic domain behavior. |
| Compose UI tests | Authentication/navigation, calendar, courses, study sessions, group roles and offline/error states. |
| Local persistence/integration checks | Room durability, account separation, local documents/index lifecycle and interrupted operations. |
| Remote authorization/integration checks | Supabase Auth, RLS ownership, project membership, Storage access and rejection of unauthorized requests. |
| Synchronization scenarios | Offline edits, reconnect, retries, duplicates, conflicts, deletion and transfer recovery after protocol selection. |
| Local AI evaluation | Actual-data grounding, passage relevance/citations, missing evidence, invalid function calls, document prompt injection and deterministic grade delegation. |
| Localization/accessibility/device checks | English/French/Spanish flows, locale formatting, TalkBack, text scaling, themes, supported Android devices and storage limits. |

Use synthetic or explicitly authorized anonymized fixtures; never commit personal academic data, credentials, downloaded model weights or local databases. Any connected test setup must remain free and isolated from real student records. Select test dependencies and versions only after validation.

The early local LLM feasibility benchmark should record device/API, runtime/model and license, dataset, model size, peak memory, startup/first-token latency, generation throughput, thermal/battery observations and grounding quality. No candidate, threshold or compatibility outcome is preapproved. See the [non-functional requirements](../requirements/non-functional-requirements.md) for unapproved target proposals and the [roadmap](../project/roadmap.md) for timing.
