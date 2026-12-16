# Database design baseline

The approved Entity Relationship Diagram is available as [PlantUML source](erd.puml) and [SVG for the academic report](erd.svg). Its entities, attributes, relationships, cardinalities and vertical layout constraints are preserved exactly as supplied. See the approved [Class Diagram source](../uml/class-diagram.puml) and [SVG](../uml/class-diagram.svg), and the [PlantUML validation details](../uml/README.md).

Room is the local source of truth; Supabase PostgreSQL stores authorized remote data and Supabase Storage stores remote documents. The ERD distinguishes synchronized data, Room-only data and remote-only invitations. It documents the design, not an implemented schema. No Room entities, SQL, migrations, RLS or Storage policies have been implemented. Supabase does not automatically synchronize Room.

## Consistency review — no approved source changes

| Topic | Observation | Follow-up for later design review |
| --- | --- | --- |
| Course–project cardinality | The Class Diagram links each `Project` to zero or one `Course`. The ERD instead uses `project_course_links`, keyed by `(project_id, user_id)`, allowing different users to link the same project to different courses. | Clarify whether the class association is intended as a per-user view. The diagrams currently express different global cardinalities. |
| Preferences cardinality | `User` composes exactly one `UserPreferences` in the Class Diagram. The ERD allows a `profiles` row to have zero or one `user_preferences` row; an Auth user may also have no profile row yet. | Specify whether missing rows are only a provisioning state or whether default preferences are represented without a stored row. |
| Quiz-question nullability | Class attributes `options: List<String>` and `explanation: String` are non-null, while ERD `options_json` and `explanation` are not marked required. | Define null-to-empty/default mapping or agree a later design correction. Preserve the current sources. |
| Numeric representation | Domain grades, weights and coefficients use `Double`; the ERD uses `DECIMAL`. | Define conversion, precision and rounding so deterministic grade calculations remain consistent across local and remote representations. This is a mapping question, not a PlantUML syntax error. |

Persistence-specific additions are expected: `User` maps across Auth and profiles; junction entities implement study-source relationships; local files and pending operations model infrastructure; services and enums do not each need a table. The ERD also gives `ai_models` an ID absent from the domain class. These differences require mapping details rather than automatic edits to approved diagrams.

## Constraints still requiring implementation design

The diagrams alone do not enforce same-project task assignees/sprints, course ownership of project links, same-course assessment/event/hint links, or exactly one applicable source for a local file. Foreign keys, validation and authorization must address these boundaries explicitly. Project ownership must agree with membership roles, and the owner-only use cases must be enforced remotely. Minimum child counts shown in either diagram also require lifecycle rules beyond ordinary child foreign keys.

Define synchronization conflicts/deletions, cache lifecycle, enum value validation and RLS/Storage policies before implementing schemas. Syntax validation does not validate these database rules. See [architecture](../architecture/overview.md), [requirements](../requirements/functional-requirements.md), the [initial decision record](../decisions/0001-initial-technical-decisions.md) and [roadmap](../project/roadmap.md).
