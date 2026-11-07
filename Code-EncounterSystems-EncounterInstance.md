# EncounterInstance — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/EncounterSystems/EncounterInstance.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/EncounterSystems/EncounterInstance.java` · **Package:** `EncounterSystems` · **Lines:** 78.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `getId()` | `UUID` | public |
| `getTemplateId()` | `String` | public |
| `getCenter()` | `Location` | public |
| `getOwnerPlayer()` | `UUID` | public |
| `getCreatedAt()` | `long` | public |
| `getMembers()` | `Set<UUID>` | public |
| `getParticipants()` | `Set<UUID>` | public |
| `addMember(UUID entityId)` | `void` | public |
| `removeMember(UUID entityId)` | `void` | public |
| `addParticipant(UUID playerId)` | `void` | public |
| `isCompleting()` | `boolean` | public |
| `setCompleting(boolean completing)` | `void` | public |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
