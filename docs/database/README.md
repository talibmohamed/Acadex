# Database design scope

No conceptual model, Class Diagram, Room entities, PostgreSQL schemas or migrations have been implemented. Design begins after joint validation of the complete Class Diagram.

Room is the local source of truth; Supabase PostgreSQL stores authorized remote data and Supabase Storage stores remote documents. Design ownership, private/shared boundaries, stable identifiers, relationships, constraints, deletion, pending operations, conflicts, file metadata and account isolation explicitly. PostgreSQL RLS and Storage access policies must be designed and tested. Supabase does not automatically synchronize Room.

Model and migration details remain open. See [architecture](../architecture/overview.md), [requirements](../requirements/functional-requirements.md), [decision record](../decisions/0001-initial-technical-decisions.md) and [roadmap](../project/roadmap.md).
