# Requirements traceability

Baseline: accepted use case diagram v1.0. This matrix covers all 39 use cases, including the included retrieval use case. [Functional requirements](../requirements/functional-requirements.md) define the initial acceptance criteria. Actor inheritance and include relationships remain in the [accepted source](../uml/use-case-diagram.puml).

Documentation exists; no application functionality or test is implemented. Replace pending references with concrete source and test paths as development progresses. Maintain this matrix for the final functional and technical reports.

| Use case identifier | Functional requirement | Module | Future implementation reference | Future test reference | Current status |
| --- | --- | --- | --- | --- | --- |
| `UC_Register` | [AUTH-001](../requirements/functional-requirements.md#auth-001--register) | Account management | Pending | Pending | Not implemented; tests pending |
| `UC_Login` | [AUTH-002](../requirements/functional-requirements.md#auth-002--log-in) | Account management | Pending | Pending | Not implemented; tests pending |
| `UC_Logout` | [AUTH-003](../requirements/functional-requirements.md#auth-003--log-out) | Account management | Pending | Pending | Not implemented; tests pending |
| `UC_Profile` | [AUTH-004](../requirements/functional-requirements.md#auth-004--manage-profile) | Account management | Pending | Pending | Not implemented; tests pending |
| `UC_Settings` | [AUTH-005](../requirements/functional-requirements.md#auth-005--change-language-and-theme) | Account management | Pending | Pending | Not implemented; tests pending |
| `UC_ViewCalendar` | [CAL-001](../requirements/functional-requirements.md#cal-001--view-calendar) | Academic calendar | Pending | Pending | Not implemented; tests pending |
| `UC_Events` | [CAL-002](../requirements/functional-requirements.md#cal-002--manage-calendar-events) | Academic calendar | Pending | Pending | Not implemented; tests pending |
| `UC_Import` | [CAL-003](../requirements/functional-requirements.md#cal-003--import-university-timetable) | Academic calendar | Pending | Pending | Not implemented; tests pending |
| `UC_Reminders` | [CAL-004](../requirements/functional-requirements.md#cal-004--configure-reminders) | Academic calendar | Pending | Pending | Not implemented; tests pending |
| `UC_Availability` | [CAL-005](../requirements/functional-requirements.md#cal-005--check-availability) | Academic calendar | Pending | Pending | Not implemented; tests pending |
| `UC_Courses` | [COURSE-001](../requirements/functional-requirements.md#course-001--manage-courses) | Course workspaces | Pending | Pending | Not implemented; tests pending |
| `UC_Workspace` | [COURSE-002](../requirements/functional-requirements.md#course-002--access-course-workspace) | Course workspaces | Pending | Pending | Not implemented; tests pending |
| `UC_Documents` | [COURSE-003](../requirements/functional-requirements.md#course-003--manage-documents) | Course workspaces | Pending | Pending | Not implemented; tests pending |
| `UC_Download` | [COURSE-004](../requirements/functional-requirements.md#course-004--download-documents) | Course workspaces | Pending | Pending | Not implemented; tests pending |
| `UC_Notes` | [COURSE-005](../requirements/functional-requirements.md#course-005--manage-notes) | Course workspaces | Pending | Pending | Not implemented; tests pending |
| `UC_Hints` | [COURSE-006](../requirements/functional-requirements.md#course-006--record-professor-hints) | Course workspaces | Pending | Pending | Not implemented; tests pending |
| `UC_Assessments` | [COURSE-007](../requirements/functional-requirements.md#course-007--manage-assessments) | Course workspaces | Pending | Pending | Not implemented; tests pending |
| `UC_Grades` | [COURSE-008](../requirements/functional-requirements.md#course-008--calculate-weighted-grades) | Course workspaces | Pending | Pending | Not implemented; tests pending |
| `UC_Simulation` | [COURSE-009](../requirements/functional-requirements.md#course-009--simulate-target-grade) | Course workspaces | Pending | Pending | Not implemented; tests pending |
| `UC_Query` | [AI-001](../requirements/functional-requirements.md#ai-001--query-academic-data) | AI assistant | Pending | Pending | Not implemented; tests pending |
| `UC_RAG` | [AI-002](../requirements/functional-requirements.md#ai-002--ask-about-course-documents) | AI assistant | Pending | Pending | Not implemented; tests pending |
| `UC_Retrieve` | [AI-003](../requirements/functional-requirements.md#ai-003--retrieve-relevant-passages) | AI assistant | Pending | Pending | Not implemented; tests pending |
| `UC_Summary` | [AI-004](../requirements/functional-requirements.md#ai-004--generate-summaries) | AI assistant | Pending | Pending | Not implemented; tests pending |
| `UC_Flashcards` | [AI-005](../requirements/functional-requirements.md#ai-005--generate-flashcards) | AI assistant | Pending | Pending | Not implemented; tests pending |
| `UC_Quiz` | [AI-006](../requirements/functional-requirements.md#ai-006--generate-practice-quizzes) | AI assistant | Pending | Pending | Not implemented; tests pending |
| `UC_Review` | [AI-007](../requirements/functional-requirements.md#ai-007--review-flashcards) | AI assistant | Pending | Pending | Not implemented; tests pending |
| `UC_CompleteQuiz` | [AI-008](../requirements/functional-requirements.md#ai-008--complete-practice-quiz) | AI assistant | Pending | Pending | Not implemented; tests pending |
| `UC_Model` | [AI-009](../requirements/functional-requirements.md#ai-009--manage-local-ai-model) | AI assistant | Pending | Pending | Not implemented; tests pending |
| `UC_CreateProject` | [PROJECT-001](../requirements/functional-requirements.md#project-001--create-project) | Group projects | Pending | Pending | Not implemented; tests pending |
| `UC_JoinProject` | [PROJECT-002](../requirements/functional-requirements.md#project-002--join-project) | Group projects | Pending | Pending | Not implemented; tests pending |
| `UC_ViewProject` | [PROJECT-003](../requirements/functional-requirements.md#project-003--view-project-workspace) | Group projects | Pending | Pending | Not implemented; tests pending |
| `UC_Resources` | [PROJECT-004](../requirements/functional-requirements.md#project-004--manage-shared-resources) | Group projects | Pending | Pending | Not implemented; tests pending |
| `UC_Tasks` | [PROJECT-005](../requirements/functional-requirements.md#project-005--manage-tasks) | Group projects | Pending | Pending | Not implemented; tests pending |
| `UC_Assign` | [PROJECT-006](../requirements/functional-requirements.md#project-006--assign-tasks) | Group projects | Pending | Pending | Not implemented; tests pending |
| `UC_Status` | [PROJECT-007](../requirements/functional-requirements.md#project-007--update-task-status) | Group projects | Pending | Pending | Not implemented; tests pending |
| `UC_Board` | [PROJECT-008](../requirements/functional-requirements.md#project-008--view-sprint-board) | Group projects | Pending | Pending | Not implemented; tests pending |
| `UC_Invite` | [PROJECT-009](../requirements/functional-requirements.md#project-009--invite-members) | Group projects | Pending | Pending | Not implemented; tests pending |
| `UC_Members` | [PROJECT-010](../requirements/functional-requirements.md#project-010--manage-members) | Group projects | Pending | Pending | Not implemented; tests pending |
| `UC_Sync` | [SYNC-001](../requirements/functional-requirements.md#sync-001--synchronize-academic-data) | Synchronization | Pending | Pending | Not implemented; tests pending |
