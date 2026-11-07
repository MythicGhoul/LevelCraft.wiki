# GemType — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/SocketSystem/GemType.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/SocketSystem/GemType.java` · **Package:** `SocketSystem` · **Lines:** 373.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `getId()` | `String` | public |
| `getBaseId()` | `String` | public |
| `getItemModelId()` | `String` | public |
| `getDisplayName()` | `String` | public |
| `getBaseDisplayName()` | `String` | public |
| `getMaterial()` | `Material` | public |
| `getMaterial(boolean resourcePackEnabled)` | `Material` | public |
| `getCustomModelData()` | `int` | public |
| `getModelData()` | `int` | public |
| `getCategory()` | `GemCategory` | public |
| `getTier()` | `int` | public |
| `getRomanTier()` | `String` | public |
| `getDescription()` | `String` | public |
| `getEffectLore()` | `List<String>` | public |
| `tierValue(double tierOne, double tierTwo, double tierThree)` | `double` | private |
| `cleanDecimal(double value)` | `String` | private |
| `isSameFamily(GemType other)` | `boolean` | public |
| `fromId(String id)` | `GemType` | public |
| `getById(String id)` | `GemType` | public |
| `getDisplay()` | `String` | public |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
