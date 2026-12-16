# Development roadmap

Planning baseline: December 16, 2026. Working submission deadline: **January 17, 2027, 23:59**, with **January 20, 2027** defense (Europe/Paris planning basis; confirm official arrangements). There are two student developers. This is a preliminary sequencing proposal, not an approved allocation of individual responsibilities or a promise that all scope is feasible in the available time.

All 39 accepted use cases remain in scope. Implementation and tests are pending. Documentation completion is not application completion. The approved [Class Diagram source](../uml/class-diagram.puml) ([SVG](../uml/class-diagram.svg)) and [ERD source](../database/erd.puml) ([SVG](../database/erd.svg)) are now recorded alongside the unchanged [Use Case Diagram source](../uml/use-case-diagram.puml) ([SVG](../uml/use-case-diagram.svg)). All three passed PlantUML validation; see [rendering details](../uml/README.md) and [consistency notes](../database/README.md). No schema or application implementation is included in this documentation step.

## Ordered work and proposed time windows

Rows preserve the proposed development order. Windows are planning estimates, with overlap only for independent work after its design dependencies are agreed.

| Order | Work | Proposed window | Exit evidence / current status |
| --- | --- | --- | --- |
| 1 | Repository initialization | Dec 16 | Initial structure and documentation recorded. |
| 2 | Functional requirements | Dec 16 | All 39 baseline requirements and traceability documented; implementation pending. |
| 3 | Class Diagram design | Dec 17–18 | Approved source recorded and PlantUML validation/SVG export complete; consistency questions documented. |
| 4 | Database conceptual model | Dec 18–19 | Approved ERD recorded and PlantUML validation/SVG export complete; consistency questions documented. |
| 5 | PostgreSQL and Room schema design | Dec 19–20 | Detailed schema, constraints and sync/authorization contracts still pending; approved ERD is the design baseline. |
| 6 | Component and deployment diagrams | Dec 20 | Reviewed architecture diagrams; pending. |
| 7 | Sequence diagrams | Dec 20–21 | Reviewed critical online/offline and AI flows; pending. |
| 8 | Early local LLM feasibility benchmark | Dec 21–22 | Measured candidate runtime/model results on available devices; pending. |
| 9 | Final technology selection | Dec 22 | Team approval based on validation, including dependencies and remaining protocols; pending. |
| 10 | Android project initialization | Dec 23 | Buildable native Kotlin/Compose scaffold; pending. |
| 11 | Supabase configuration | Dec 23–24 | Free-tier setup, Auth, schema and reviewed authorization policies; pending. |
| 12 | Authentication and navigation | Dec 24–26 | Tested account access, session/cache boundaries and navigation; pending. |
| 13 | Academic calendar | Dec 26–28 | Calendar views, events, reminders and validated import approach; pending. |
| 14 | Course workspaces and document management | Dec 28–30 | Local course/file flows and transfer states; pending. |
| 15 | Grade calculator and professor hints | Dec 30–31 | Deterministic calculation tests and course hint flows; pending. |
| 16 | Local AI assistant | Jan 1–3 | Validated tools, local retrieval and grounded answers; pending. |
| 17 | Study content generation | Jan 3–4 | Summaries, flashcards, quizzes and review flows; pending. |
| 18 | Collaborative group projects | Jan 4–7 | Shared workspaces, resources, tasks and enforced roles; pending. |
| 19 | Offline synchronization | Jan 7–10 | Durable retry/conflict/transfer flows and reconnect tests; pending. |
| 20 | Localization, testing and release validation | Jan 10–14 | Three mandatory languages, unit/UI tests, device checks and APK validation; pending. |
| 21 | Academic reports and defense preparation | Jan 14–17; rehearsal Jan 18–19 | Reports, diagrams, source, tests, APK, README and PDF presentation assembled; pending. |

## Coordination, foundations and feasibility

Agree work ownership together at each planning checkpoint. A possible two-person working pattern is one developer on an agreed feature while the other handles an independent feature or validates it, with both reviewing shared contracts and integration. This is a coordination suggestion only; no individual assignments or names are approved here.

Design synchronization contracts, private/shared ownership, authorization boundaries and localization resources from the beginning. Full synchronization is later in the order, but earlier persistence and UI work must expose pending/error states and avoid assumptions that block it. Write unit and UI tests alongside implemented behavior; step 20 consolidates release evidence rather than starting all testing at the end. Draft academic reports as designs stabilize.

Use the local LLM benchmark as an early feasibility gate. If device constraints, unavailable timetable integration, free quotas or calendar capacity threaten delivery, bring measured evidence to the team for an explicit scope/technology decision. Do not silently drop or rename accepted use cases. Holiday availability and integration time still need confirmation from both developers.

Target feature integration by January 10 and reserve January 11–14 for failures and release validation. January 15–17 includes packaging and final report review; avoid new scope then. Confirm the final upload before 23:59 on January 17. Rehearse the defense on January 18–19 and defend on January 20.

## Academic checklist

- Functional and technical specifications reports, accepted and subsequently approved UML diagrams.
- APK, source code, unit/UI tests, README and PDF presentation.
- Evidence of Kotlin/Compose, local and remote databases, API consumption, offline behavior, at least three languages, originality and relevant classmate-presented skills (specific skills and evidence still to identify).
- Submission archive named `II3510_EOMP2627_name1_name2.zip`, replacing placeholders only when actual team names are known.
- Keep [requirements traceability](requirements-traceability.md) current with real implementation and test references; never substitute documentation status for feature status.
