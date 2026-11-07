# Party — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Party/Party.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Party/Party.java` · **Package:** `Party` · **Lines:** 108.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `getId()` | `UUID` | public |
| `getLeader()` | `UUID` | public |
| `setLeader(UUID leader)` | `void` | public |
| `getCreatedAt()` | `long` | public |
| `isLeader(UUID uuid)` | `boolean` | public |
| `isMember(UUID uuid)` | `boolean` | public |
| `addMember(UUID uuid)` | `boolean` | public |
| `removeMember(UUID uuid)` | `boolean` | public |
| `size()` | `int` | public |
| `isEmpty()` | `boolean` | public |
| `getMembers()` | `Set<UUID>` | public |
| `getOnlineMembers()` | `List<Player>` | public |
| `getFirstOnlineMember()` | `UUID` | public |
| `broadcast(String message)` | `void` | public |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
