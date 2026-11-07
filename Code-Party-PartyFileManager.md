# PartyFileManager — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Party/PartyFileManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Party/PartyFileManager.java` · **Package:** `Party` · **Lines:** 235.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `setup()` | `void` | public |
| `createFile(File file)` | `void` | private |
| `loadDefaults()` | `void` | private |
| `reload()` | `void` | public |
| `saveAll()` | `void` | public |
| `saveConfig()` | `void` | public |
| `saveData()` | `void` | public |
| `saveMessages()` | `void` | public |
| `save(FileConfiguration configuration, File file, String name)` | `void` | private |
| `getConfig()` | `FileConfiguration` | public |
| `getData()` | `FileConfiguration` | public |
| `getMessages()` | `FileConfiguration` | public |
| `getRawMessage(String path)` | `String` | public |
| `getMessage(String path)` | `String` | public |
| `getMessage(String path, Map<String, String> placeholders)` | `String` | public |
| `getStandaloneMessage(String path, Map<String, String> placeholders)` | `String` | public |
| `getColoredMessageList(String path)` | `List<String>` | public |
| `color(String message)` | `String` | public |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
