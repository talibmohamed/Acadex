# Non-functional requirements

These are design requirements, not verified product capabilities. See [functional requirements](functional-requirements.md), [architecture](../architecture/overview.md) and the [testing plan](../testing/README.md). Mandatory requirements below are separate from proposed numeric targets, which require approval and device measurements.

## Mandatory requirements

| ID | Area | Requirement | Planned verification evidence |
| --- | --- | --- | --- |
| NFR-001 | Offline functionality | Previously available academic data and supported local edits remain usable without a connection; installed local AI works on available local data. Online-only actions and missing content have explicit states. | Airplane-mode scenarios covering calendar, notes, grades, documents and AI; reconnect scenarios. |
| NFR-002 | Reliability | Persist local changes durably; expose pending, failed and conflicting synchronization; prevent silent data loss and incomplete files appearing complete. | Restart, interrupted transfer, retry, duplicate delivery and conflict scenarios after protocol selection. |
| NFR-003 | Security | Use Supabase Auth, PostgreSQL RLS and appropriate Storage policies. Scope data by user and project membership. Never ship privileged backend keys, log credentials or grant AI unrestricted database access. Validate function inputs. | Authentication, cross-account, cross-project and Storage denial tests; secret review. |
| NFR-004 | Privacy | Keep personal academic data separate from project shares. Run inference and retrieval locally, without sending academic context to a cloud AI service. Define cache, logout, retention, deletion and revoked-membership behavior. | Data-flow review, offline/account-switch tests and privacy review; policy decisions pending. |
| NFR-005 | Maintainability | Use English identifiers and documentation; separate UI, domain, repositories, local data, AI and synchronization responsibilities. Keep decisions and traceability current. Avoid unnecessary infrastructure. | Code/design review and maintained decision records. |
| NFR-006 | Accessibility | Provide meaningful screen-reader semantics, scalable text, understandable errors, sufficient contrast and controls usable without relying solely on color. | TalkBack, enlarged-font, theme and Compose semantics checks; detailed acceptance baseline pending. |
| NFR-007 | Localization | Support English, French and Spanish across user-visible application flows, with locale-aware dates, times and numbers and externalized strings. Arabic is optional and requires RTL design if adopted. | Locale UI checks for all mandatory languages, formatting and missing-string review. |
| NFR-008 | Performance | Keep UI interaction responsive; perform costly inference, document processing and synchronization outside blocking UI work. Expose loading, progress and cancellation where appropriate. | Profiling and representative-device benchmarks; no measurements exist yet. |
| NFR-009 | Android compatibility | Select and document supported Android API levels and devices through validation, including model memory/storage needs, notifications and background limits. Handle unsupported AI devices explicitly. | Device/API matrix and runtime feasibility evidence; no API levels or compatibility results selected yet. |
| NFR-010 | Testability | Support isolated unit tests for deterministic domain logic and Compose UI tests for key flows. Test offline behavior, access isolation and synchronization failure modes. | Future unit, UI and integration test references in traceability; no tests executed yet. |
| NFR-011 | Zero cost | Use only free infrastructure and compatible free local tooling; avoid paid inference, paid hosting and subscriptions. Remain within current Supabase Free quotas without automatic paid fallback. | Verify current quotas and terms before configuration; document monitoring and graceful limit behavior. No numeric service limits assumed here. |
| NFR-012 | AI grounding | Ground answers in authorized local records or retrieved passages, preserve source context, acknowledge insufficient evidence and distinguish generated study material from authoritative records. Deterministic Kotlin calculates grades. | Controlled corpus, missing-evidence cases, invalid tool-call tests and answer/source review. |
| NFR-013 | Storage limitations | Explicitly manage space for documents, model weights, indexes and temporary processing. Surface unavailable space and incomplete downloads; protect unsynchronized work from eviction. Never commit private data, local databases or model files. | Low-storage and interrupted-acquisition tests; format, size, retention and eviction policies pending. |

## Proposed measurable targets — unapproved and unverified

These are candidates for the feasibility and testing discussions, not commitments or measured results. Approve representative devices, datasets, measurement methods and thresholds before adopting them.

| Candidate | Proposed target for evaluation | Still required |
| --- | --- | --- |
| Local screen loading | p95 at or below 500 ms for cached calendar/course views on an agreed reference dataset and device. | Dataset, cold/warm definition and benchmark method. |
| Local write durability | No lost acknowledged local edits in an agreed process-restart test suite. | Define acknowledgement, failure injection and supported storage assumptions. |
| AI feasibility | Measure time to first token, generation throughput, peak memory, battery/thermal behavior, model size and retrieval quality; numerical pass thresholds remain TBD. | Candidate models/runtimes and representative physical devices. |
| Storage behavior | Zero complete-file indicators for partial downloads in interruption scenarios. | Transfer design and supported document/model fixtures. |
| Localization coverage | 100% of identified user-visible application strings covered in the three mandatory locales. | String inventory and review process. |

No device benchmark, performance result, test pass rate or accessibility certification is claimed by this document.
