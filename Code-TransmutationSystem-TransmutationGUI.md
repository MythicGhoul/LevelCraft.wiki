# TransmutationGUI — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/TransmutationSystem/TransmutationGUI.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/TransmutationSystem/TransmutationGUI.java` · **Package:** `TransmutationSystem` · **Lines:** 199.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `BUFFER_BUTTON` | `int` | `20` |
| `AUTOMATION_INFO` | `int` | `29` |
| `DECREASE_AMOUNT` | `int` | `30` |
| `AMOUNT_DISPLAY` | `int` | `31` |
| `INCREASE_AMOUNT` | `int` | `32` |
| `BLUEPRINT_SLOT` | `int` | `24` |
| `CREATE_BUTTON` | `int` | `33` |
| `SOUL_SACRIFICE` | `int` | `38` |
| `BALANCE_SLOT` | `int` | `40` |
| `SOUL_CREATE` | `int` | `42` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `open(Player player, Block block, UUID owner)` | `void` | public |
| `refresh(Player player, Inventory inv)` | `void` | public |
| `adjustReconstructionAmount(Inventory inv, int delta)` | `void` | public |
| `reconstructionAmount(Inventory inv)` | `int` | public |
| `decorate(Inventory inv)` | `void` | private |
| `bufferStats(Inventory gui)` | `BufferStats` | private |
| `ownerName(Inventory inv)` | `String` | private |
| `button(Material material, String name, List<String> lore)` | `ItemStack` | private |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
