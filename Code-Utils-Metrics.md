# Metrics — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Utils/Metrics.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Utils/Metrics.java` · **Package:** `Utils` · **Lines:** 844.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `METRICS_VERSION` | `String` | `"2.2.1"` |
| `REPORT_URL` | `String` | `"https://bStats.org/api/v2/data/%s"` |

## Configuration paths read directly

| Path |
| --- |
| `enabled` |
| `serverUuid` |
| `logFailedRequests` |
| `logSentData` |
| `logResponseStatusText` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `addCustomChart(CustomChart chart)` | `void` | public |
| `appendPlatformData(JsonObjectBuilder builder)` | `void` | private |
| `appendServiceData(JsonObjectBuilder builder)` | `void` | private |
| `getPlayerAmount()` | `int` | private |
| `addCustomChart(CustomChart chart)` | `void` | public |
| `startSubmitting()` | `void` | private |
| `submitData()` | `void` | private |
| `sendData(JsonObjectBuilder.JsonObject data)` | `void` | private |
| `checkRelocation()` | `void` | private |
| `compress(final String str)` | `byte[]` | private |
| `getChartData()` | `JsonObjectBuilder.JsonObject` | protected |
| `getChartData()` | `JsonObjectBuilder.JsonObject` | protected |
| `getChartData()` | `JsonObjectBuilder.JsonObject` | protected |
| `getChartData()` | `JsonObjectBuilder.JsonObject` | protected |
| `getRequestJsonObject(BiConsumer<String, Throwable> errorLogger, boolean logErrors)` | `JsonObjectBuilder.JsonObject` | public |
| `getChartData()` | `abstract JsonObjectBuilder.JsonObject` | protected |
| `getChartData()` | `JsonObjectBuilder.JsonObject` | protected |
| `getChartData()` | `JsonObjectBuilder.JsonObject` | protected |
| `getChartData()` | `JsonObjectBuilder.JsonObject` | public |
| `appendNull(String key)` | `JsonObjectBuilder` | public |
| `appendField(String key, String value)` | `JsonObjectBuilder` | public |
| `appendField(String key, int value)` | `JsonObjectBuilder` | public |
| `appendField(String key, JsonObject object)` | `JsonObjectBuilder` | public |
| `appendField(String key, String[] values)` | `JsonObjectBuilder` | public |
| `appendField(String key, int[] values)` | `JsonObjectBuilder` | public |
| `appendField(String key, JsonObject[] values)` | `JsonObjectBuilder` | public |
| `appendFieldUnescaped(String key, String escapedValue)` | `void` | private |
| `build()` | `JsonObject` | public |
| `escape(String value)` | `String` | private |
| `toString()` | `String` | public |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
