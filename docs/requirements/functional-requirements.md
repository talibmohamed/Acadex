# Functional requirements

Accepted functional baseline: **version 1.0**, derived from the unchanged [use case source](../uml/use-case-diagram.puml). All 39 requirements below are specifications; application implementation and tests are pending. Acceptance criteria are initial design criteria, not verified results. Availability describes intended behavior, subject to the explicitly identified design questions.

Project Member inherits Student capabilities; Project Owner inherits Project Member capabilities. Supabase and the University Calendar Provider are external systems. Actor inheritance does not grant access to another student's private data. Offline access always depends on locally available data and the account/session policy; remote authorization cannot be freshly verified without connectivity.

Local AI must operate on actual local academic data through validated application functions, without unrestricted database access or invented academic records. Authoritative grade calculations belong to deterministic Kotlin domain logic. Private academic records and shared project records remain separate. Supabase Auth provides authentication; no separate authentication backend is planned.

## Account management

### AUTH-001 — Register

- **Description:** Create an account through Supabase Auth.
- **Actor:** Student.
- **PlantUML use case:** `UC_Register`.
- **Expected behavior:** Submit valid registration details and display the authentication outcome; explain any configured verification step.
- **Initial acceptance criteria:** Valid details reach Supabase Auth; rejected or duplicate details show actionable feedback without creating a local authenticated identity.
- **Online/offline availability:** Online required; registration cannot complete offline.
- **Dependencies / unresolved questions:** Verification policy, credential rules and account recovery flow require design.

### AUTH-002 — Log In

- **Description:** Authenticate an existing account through Supabase Auth.
- **Actor:** Student.
- **PlantUML use case:** `UC_Login`.
- **Expected behavior:** Establish an authenticated session and open the correct account workspace.
- **Initial acceptance criteria:** Valid credentials select the matching workspace; invalid credentials do not expose another account’s data.
- **Online/offline availability:** Online required for fresh authentication; access using a previously established session and cached data requires an explicit offline session policy.
- **Dependencies / unresolved questions:** Session expiry, refresh, reauthentication and offline access rules remain open.

### AUTH-003 — Log Out

- **Description:** End access to the active account using Supabase Auth session handling.
- **Actor:** Student.
- **PlantUML use case:** `UC_Logout`.
- **Expected behavior:** Clear local session access and prevent the next user from reading the previous account’s private data.
- **Initial acceptance criteria:** After logout, protected views and AI access are unavailable; online logout invokes the selected Supabase Auth sign-out scope.
- **Online/offline availability:** Local sign-out must work offline; remote revocation requires connectivity.
- **Dependencies / unresolved questions:** Define sign-out scope, cache cleanup and treatment of unsynchronized changes before implementation.

### AUTH-004 — Manage Profile

- **Description:** View and edit the student’s profile.
- **Actor:** Student.
- **PlantUML use case:** `UC_Profile`.
- **Expected behavior:** Read locally available profile data and persist permitted edits for synchronization.
- **Initial acceptance criteria:** Saved local edits survive reopening; another account cannot read or modify the profile.
- **Online/offline availability:** Cached profile and local edits offline; remote propagation online.
- **Dependencies / unresolved questions:** Editable fields, validation, account isolation and conflict policy remain to be designed.

### AUTH-005 — Change Language and Theme

- **Description:** Select application language and theme preferences.
- **Actor:** Student.
- **PlantUML use case:** `UC_Settings`.
- **Expected behavior:** Persist preferences and apply English, French or Spanish and the selected theme.
- **Initial acceptance criteria:** Each mandatory language can be selected and persists after reopening; theme changes apply consistently.
- **Online/offline availability:** Available offline; any cross-device preference synchronization is undecided.
- **Dependencies / unresolved questions:** Arabic is optional; theme options, default locale and preference scope require design.

## Academic calendar

### CAL-001 — View Calendar

- **Description:** Browse academic events in daily, weekly and monthly views.
- **Actor:** Student.
- **PlantUML use case:** `UC_ViewCalendar`.
- **Expected behavior:** Display locally stored classes, exams and assignment deadlines in their correct time slots.
- **Initial acceptance criteria:** All three views show the same stored events on the correct dates; an empty calendar has an explicit empty state.
- **Online/offline availability:** Local calendar offline; newly synchronized events require connectivity.
- **Dependencies / unresolved questions:** Timezone, recurrence and display rules require design.

### CAL-002 — Manage Calendar Events

- **Description:** Create, read, edit and delete academic calendar events.
- **Actor:** Student.
- **PlantUML use case:** `UC_Events`.
- **Expected behavior:** Persist classes, exams, assignment deadlines and other academic events locally.
- **Initial acceptance criteria:** A valid edit survives reopening; invalid date ranges are rejected; deletion removes the event from local views.
- **Online/offline availability:** Local operations offline; remote synchronization online.
- **Dependencies / unresolved questions:** Event fields, recurrence, assessment links and conflict handling require design.

### CAL-003 — Import University Timetable

- **Description:** Import a university timetable after validating provider compatibility.
- **Actor:** Student; University Calendar Provider.
- **PlantUML use case:** `UC_Import`.
- **Expected behavior:** Parse supported timetable data into reviewable academic events without silently duplicating imports.
- **Initial acceptance criteria:** A supported fixture imports expected dates; unsupported or malformed input reports failure without corrupting existing events.
- **Online/offline availability:** Provider fetch online; import of an already available file may work offline if selected integration supports it.
- **Dependencies / unresolved questions:** ICS/iCalendar is proposed, not selected; provider, authentication, refresh, mapping and duplicate handling need validation.

### CAL-004 — Configure Reminders

- **Description:** Configure reminders for locally available academic events.
- **Actor:** Student.
- **PlantUML use case:** `UC_Reminders`.
- **Expected behavior:** Store reminder preferences and schedule supported Android notifications.
- **Initial acceptance criteria:** With required permission granted, a reminder is scheduled for its configured event; changing or deleting the event updates its reminder.
- **Online/offline availability:** Local reminders offline; remote events must first be synchronized.
- **Dependencies / unresolved questions:** Notification permission, exact scheduling, battery restrictions, reboot and timezone behavior require validation.

### CAL-005 — Check Availability

- **Description:** Check free time against the student’s stored academic calendar.
- **Actor:** Student.
- **PlantUML use case:** `UC_Availability`.
- **Expected behavior:** Identify occupied and free intervals within a requested period.
- **Initial acceptance criteria:** An interval overlapping a stored event is marked occupied; an interval without overlap is shown as free relative to available local data.
- **Online/offline availability:** Available offline using cached events; freshness must be clear.
- **Dependencies / unresolved questions:** Working hours, boundary rules, recurrence and timezone handling remain open.

## Course workspaces

### COURSE-001 — Manage Courses

- **Description:** Create, view, update and remove personal courses.
- **Actor:** Student.
- **PlantUML use case:** `UC_Courses`.
- **Expected behavior:** Persist course details and expose each course’s dedicated workspace.
- **Initial acceptance criteria:** A valid course survives reopening; edits appear in its workspace; removal follows an explicit related-data policy.
- **Online/offline availability:** Local management offline; remote synchronization online.
- **Dependencies / unresolved questions:** Course fields, uniqueness and deletion of related records require design.

### COURSE-002 — Access Course Workspace

- **Description:** Open a dedicated space for a selected course.
- **Actor:** Student.
- **PlantUML use case:** `UC_Workspace`.
- **Expected behavior:** Show the course’s documents, notes, hints and assessments from local storage.
- **Initial acceptance criteria:** Opening one course displays only its linked records; absent or unavailable content has an explicit state.
- **Online/offline availability:** Cached course workspace offline; missing remote documents require connectivity.
- **Dependencies / unresolved questions:** Navigation and information layout remain to be designed.

### COURSE-003 — Manage Documents

- **Description:** Add, organize and remove academic files within course workspaces.
- **Actor:** Student.
- **PlantUML use case:** `UC_Documents`.
- **Expected behavior:** Associate documents with courses and track local availability and remote transfer state.
- **Initial acceptance criteria:** A supported local file is linked to the intended course; removal respects the chosen local-versus-remote deletion policy; failed transfers remain visible.
- **Online/offline availability:** Local file management offline; upload and remote changes online.
- **Dependencies / unresolved questions:** Formats, size limits, metadata, duplicate handling, retention and Storage authorization require design.

### COURSE-004 — Download Documents

- **Description:** Download authorized documents from Supabase Storage for offline use.
- **Actor:** Student; Supabase.
- **PlantUML use case:** `UC_Download`.
- **Expected behavior:** Persist complete downloads locally and distinguish available files from pending or failed transfers.
- **Initial acceptance criteria:** A completed download opens offline; interrupted transfer is not presented as a complete file; unauthorized downloads are denied.
- **Online/offline availability:** Download online; access to completed local copies offline.
- **Dependencies / unresolved questions:** Retry, integrity checking, eviction, quota and local storage limits remain open.

### COURSE-005 — Manage Notes

- **Description:** Create, read, update and remove course notes.
- **Actor:** Student.
- **PlantUML use case:** `UC_Notes`.
- **Expected behavior:** Save notes locally under the correct course and queue eligible remote changes.
- **Initial acceptance criteria:** Saved edits survive reopening and remain linked to the chosen course; deletion removes the note from local views.
- **Online/offline availability:** Local notes offline; synchronization online.
- **Dependencies / unresolved questions:** Editor format, conflict handling and retention policy require design.

### COURSE-006 — Record Professor Hints

- **Description:** Record and maintain professor hints within a course.
- **Actor:** Student.
- **PlantUML use case:** `UC_Hints`.
- **Expected behavior:** Store student-entered hints and their course context for later review and validated AI retrieval.
- **Initial acceptance criteria:** A saved hint survives reopening, appears in its course and is never represented as a verified statement from the professor.
- **Online/offline availability:** Local recording and review offline; synchronization online.
- **Dependencies / unresolved questions:** Hint fields, source attribution and links to assessments require design.

### COURSE-007 — Manage Assessments

- **Description:** Maintain assessments, deadlines, grades and weights for courses.
- **Actor:** Student.
- **PlantUML use case:** `UC_Assessments`.
- **Expected behavior:** Validate and persist assessment data locally for calendar use and deterministic calculations.
- **Initial acceptance criteria:** Valid data survives reopening; invalid grade or weight inputs are rejected according to a documented grading policy.
- **Online/offline availability:** Local assessment management offline; synchronization online.
- **Dependencies / unresolved questions:** Grading scale, missing grades, weight totals and calendar linkage require design.

### COURSE-008 — Calculate Weighted Grades

- **Description:** Calculate authoritative weighted grades using deterministic Kotlin domain logic.
- **Actor:** Student.
- **PlantUML use case:** `UC_Grades`.
- **Expected behavior:** Compute results from recorded assessments and clearly expose missing inputs and applied rules.
- **Initial acceptance criteria:** Known fixtures produce expected results independently of AI output; incomplete or invalid weights are handled explicitly.
- **Online/offline availability:** Available offline from locally stored assessments.
- **Dependencies / unresolved questions:** Grading formula, normalization, precision and rounding require agreement and unit tests.

### COURSE-009 — Simulate Target Grade

- **Description:** Estimate grades needed to reach a chosen course target.
- **Actor:** Student.
- **PlantUML use case:** `UC_Simulation`.
- **Expected behavior:** Include Calculate Weighted Grades and apply the same deterministic rules to hypothetical inputs.
- **Initial acceptance criteria:** A known fixture produces the expected required grade; impossible targets are indicated; simulation does not alter recorded grades.
- **Online/offline availability:** Available offline with local assessment data.
- **Dependencies / unresolved questions:** Depends on COURSE-008; remaining assessments, limits and rounding need design.

## AI assistant

### AI-001 — Query Academic Data

- **Description:** Ask global academic questions against actual local academic records.
- **Actor:** Student.
- **PlantUML use case:** `UC_Query`.
- **Expected behavior:** Use allowlisted, validated application functions with account-scoped inputs and results.
- **Initial acceptance criteria:** An answer refers to existing local records; absent data is stated; unauthorized or invalid function calls are rejected; grades use deterministic Kotlin functions.
- **Online/offline availability:** On-device operation offline once a compatible model is installed and data is local.
- **Dependencies / unresolved questions:** Model, runtime, function schemas and read/write permissions require validation; no unrestricted database access or fabricated records.

### AI-002 — Ask About Course Documents

- **Description:** Ask questions about documents in a selected course using local RAG.
- **Actor:** Student.
- **PlantUML use case:** `UC_RAG`.
- **Expected behavior:** Include Retrieve Relevant Passages and ground answers in authorized locally processed documents with source references.
- **Initial acceptance criteria:** A supported question cites relevant source passages; missing evidence is acknowledged; other courses or accounts are excluded unless explicitly authorized by scope.
- **Online/offline availability:** Offline after model, documents and index are locally available.
- **Dependencies / unresolved questions:** Depends on AI-003; supported formats, extraction, indexing, context limits and citation design remain open.

### AI-003 — Retrieve Relevant Passages

- **Description:** Retrieve relevant passages from the local document search index.
- **Actor:** Student, via Ask About Course Documents.
- **PlantUML use case:** `UC_Retrieve`.
- **Expected behavior:** Search authorized course content and return passages with document and location metadata.
- **Initial acceptance criteria:** A known fixture retrieves its relevant passage and source; no matching content returns an explicit empty result; inaccessible documents never appear.
- **Online/offline availability:** Available offline for locally indexed content.
- **Dependencies / unresolved questions:** Index type, embeddings if any, chunking, ranking, extraction and index update strategy need validation.

### AI-004 — Generate Summaries

- **Description:** Generate study summaries from selected academic content locally.
- **Actor:** Student.
- **PlantUML use case:** `UC_Summary`.
- **Expected behavior:** Use the available model and actual selected records or passages, retaining source context.
- **Initial acceptance criteria:** A summary identifies its input sources; absent content produces an actionable state; generated content is distinguishable from original academic records.
- **Online/offline availability:** Offline after required model and source content are available locally.
- **Dependencies / unresolved questions:** Model feasibility, input limits, summary persistence and review criteria remain open.

### AI-005 — Generate Flashcards

- **Description:** Generate flashcards from selected course content.
- **Actor:** Student.
- **PlantUML use case:** `UC_Flashcards`.
- **Expected behavior:** Create reviewable question-and-answer study cards grounded in the selected material.
- **Initial acceptance criteria:** Generated cards have usable fronts and backs and source context; missing source content is reported.
- **Online/offline availability:** Offline with installed model and local source content.
- **Dependencies / unresolved questions:** Generated-card validation, editing and persistence rules require design.

### AI-006 — Generate Practice Quizzes

- **Description:** Generate practice quizzes from selected academic content.
- **Actor:** Student.
- **PlantUML use case:** `UC_Quiz`.
- **Expected behavior:** Produce reviewable practice questions, proposed answers and source context.
- **Initial acceptance criteria:** Questions and expected answers are available for a known source; generated answers remain distinguishable from authoritative grades or exam results.
- **Online/offline availability:** Offline with installed model and local source content.
- **Dependencies / unresolved questions:** Question types, scoring rules, answer validation and persistence require design.

### AI-007 — Review Flashcards

- **Description:** Review previously available flashcards as study resources.
- **Actor:** Student.
- **PlantUML use case:** `UC_Review`.
- **Expected behavior:** Present locally saved cards and reveal their answers during a review session.
- **Initial acceptance criteria:** An available card can be reviewed offline; an empty collection has an explicit state; review does not modify authoritative academic grades.
- **Online/offline availability:** Offline for saved cards; inference is not required merely to display them.
- **Dependencies / unresolved questions:** Review progression and any scheduling algorithm remain undecided.

### AI-008 — Complete Practice Quiz

- **Description:** Complete a previously available practice quiz.
- **Actor:** Student.
- **PlantUML use case:** `UC_CompleteQuiz`.
- **Expected behavior:** Collect answers and provide feedback under a defined practice scoring policy.
- **Initial acceptance criteria:** Submitted responses receive feedback against the quiz’s expected answers; practice results remain separate from course assessment grades.
- **Online/offline availability:** Offline for saved quizzes; any optional generative feedback requires the local model.
- **Dependencies / unresolved questions:** Scoring, attempts, explanations and generated-answer reliability require design.

### AI-009 — Manage Local AI Model

- **Description:** Manage the locally executed language model and its availability.
- **Actor:** Student.
- **PlantUML use case:** `UC_Model`.
- **Expected behavior:** Expose model installation state, storage needs and removal; allow supported acquisition and validation.
- **Initial acceptance criteria:** A missing model is reported clearly; a compatible installed model can run offline; removal releases managed model storage without deleting academic records.
- **Online/offline availability:** Model use and removal offline; downloading a model requires connectivity, while local import depends on the selected runtime.
- **Dependencies / unresolved questions:** Exact model, license, runtime, integrity checks, device requirements and acquisition method remain undecided.

## Group projects

### PROJECT-001 — Create Project

- **Description:** Create a collaborative group project.
- **Actor:** Student.
- **PlantUML use case:** `UC_CreateProject`.
- **Expected behavior:** Create project metadata and establish its creator as Project Owner with explicit shared scope.
- **Initial acceptance criteria:** A created project has an owner; private courses, grades and notes are not shared implicitly.
- **Online/offline availability:** Local draft creation may be supported offline; authoritative shared creation and membership require online validation.
- **Dependencies / unresolved questions:** Draft behavior, identifiers, ownership rules and authorization require design.

### PROJECT-002 — Join Project

- **Description:** Join an existing project through an authorized mechanism.
- **Actor:** Student.
- **PlantUML use case:** `UC_JoinProject`.
- **Expected behavior:** Validate an invitation or joining mechanism and establish permitted membership.
- **Initial acceptance criteria:** Valid authorization grants membership; invalid or expired authorization does not expose project data.
- **Online/offline availability:** Online required to validate and establish membership; cached existing membership access follows the offline policy.
- **Dependencies / unresolved questions:** Invitation format, expiry and joining rules require design.

### PROJECT-003 — View Project Workspace

- **Description:** View a project’s shared workspace.
- **Actor:** Project Member.
- **PlantUML use case:** `UC_ViewProject`.
- **Expected behavior:** Show authorized shared resources, tasks and board data while isolating private academic content.
- **Initial acceptance criteria:** A member can view the project’s cached content; non-members cannot fetch it; private student records never appear automatically.
- **Online/offline availability:** Cached authorized content offline; current membership verification and new remote data online.
- **Dependencies / unresolved questions:** Membership revocation and cached shared-data policy require design.

### PROJECT-004 — Manage Shared Resources

- **Description:** Add, organize and remove resources explicitly shared with a project.
- **Actor:** Project Member.
- **PlantUML use case:** `UC_Resources`.
- **Expected behavior:** Apply project permissions and track local file availability and synchronization.
- **Initial acceptance criteria:** A member shares a resource only with the intended project; unauthorized access is denied; transfer failures are visible.
- **Online/offline availability:** Local cached resources and permitted queued edits offline; remote transfers online.
- **Dependencies / unresolved questions:** Resource types, permissions, quotas, deletion and revocation behavior require design.

### PROJECT-005 — Manage Tasks

- **Description:** Create, view, update and remove project tasks.
- **Actor:** Project Member.
- **PlantUML use case:** `UC_Tasks`.
- **Expected behavior:** Store task information in the shared project scope with pending local changes recorded.
- **Initial acceptance criteria:** A valid task survives reopening; tasks belong to the correct project; unauthorized remote edits are denied.
- **Online/offline availability:** Cached tasks and permitted queued edits offline; remote validation and synchronization online.
- **Dependencies / unresolved questions:** Task fields, edit permissions, conflicts and deletion require design.

### PROJECT-006 — Assign Tasks

- **Description:** Assign project tasks to eligible project members.
- **Actor:** Project Member.
- **PlantUML use case:** `UC_Assign`.
- **Expected behavior:** Validate assignee membership before accepting authoritative shared assignment.
- **Initial acceptance criteria:** An eligible assignee can be selected; a non-member cannot receive an authoritative assignment; failed validation is visible.
- **Online/offline availability:** Tentative assignment from cached membership may be queued offline; authoritative validation online.
- **Dependencies / unresolved questions:** Assignment cardinality, permissions, stale membership and conflict policy require design.

### PROJECT-007 — Update Task Status

- **Description:** Change the status of a shared project task.
- **Actor:** Project Member.
- **PlantUML use case:** `UC_Status`.
- **Expected behavior:** Apply allowed status changes locally and synchronize them subject to authorization.
- **Initial acceptance criteria:** A permitted change updates the task and board consistently; invalid transitions are rejected; conflicts are visible.
- **Online/offline availability:** Local cached task changes may be queued offline; remote confirmation online.
- **Dependencies / unresolved questions:** Status vocabulary, allowed transitions and conflict policy remain undecided.

### PROJECT-008 — View Sprint Board

- **Description:** View a lightweight project sprint board.
- **Actor:** Project Member.
- **PlantUML use case:** `UC_Board`.
- **Expected behavior:** Group locally available project tasks by their defined status and expose pending changes.
- **Initial acceptance criteria:** Each task appears in the column matching its status; a status change is reflected consistently; empty columns remain understandable.
- **Online/offline availability:** Cached board offline; new shared updates online.
- **Dependencies / unresolved questions:** Board columns, sprint scope and optional filtering require design; no additional methodology is selected.

### PROJECT-009 — Invite Members

- **Description:** Invite students into a project under owner authorization.
- **Actor:** Project Owner.
- **PlantUML use case:** `UC_Invite`.
- **Expected behavior:** Create an authorized invitation without disclosing private academic information.
- **Initial acceptance criteria:** An owner can issue an invitation through the selected mechanism; a member without owner rights cannot do so.
- **Online/offline availability:** Authoritative invitation creation online; offline drafting, if any, requires design.
- **Dependencies / unresolved questions:** Delivery mechanism, expiry, cancellation and authorization policies remain open.

### PROJECT-010 — Manage Members

- **Description:** Manage authorized project membership.
- **Actor:** Project Owner.
- **PlantUML use case:** `UC_Members`.
- **Expected behavior:** Apply permitted membership changes while maintaining ownership and private-data isolation.
- **Initial acceptance criteria:** Only the owner can perform owner-only changes; removal denies subsequent remote access; cached-data handling follows the documented revocation policy.
- **Online/offline availability:** Authoritative membership changes online; cached roster may be viewed offline.
- **Dependencies / unresolved questions:** Owner transfer, last-owner protection, role changes and offline revocation policy require design.

## Synchronization

### SYNC-001 — Synchronize Academic Data

- **Description:** Synchronize eligible Room records and document transfers with Supabase.
- **Actor:** Student; Supabase.
- **PlantUML use case:** `UC_Sync`.
- **Expected behavior:** Keep Room as local source of truth; explicitly track pending operations, retry state, conflicts and transfers.
- **Initial acceptance criteria:** A local change survives restart while offline; reconnecting attempts authorized synchronization; failed operations remain pending or visibly failed; conflicts follow an agreed policy without silent data loss.
- **Online/offline availability:** Local access and durable queuing offline; remote synchronization online.
- **Dependencies / unresolved questions:** Protocol, operation queue, retries, idempotency, ordering, deletion, conflict resolution, account separation and document lifecycle require explicit design; Supabase does not supply automatic Room synchronization.
