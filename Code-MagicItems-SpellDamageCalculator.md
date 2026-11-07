# SpellDamageCalculator — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/MagicItems/SpellDamageCalculator.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/MagicItems/SpellDamageCalculator.java` · **Package:** `MagicItems` · **Lines:** 171.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `getScaledDamage(Player player, SpellData spell)` | `double` | public |
| `getSpellPowerMultiplier(SpellData spell)` | `double` | public |
| `getDamageLore(Player player, SpellData spell, boolean compact)` | `List<String>` | public |
| `getIdealSingleTargetTotal(SpellData spell, double scaledDamage)` | `double` | public |
| `isMultiHit(SpellData spell)` | `boolean` | private |
| `getSpecialDamageNote(SpellData spell)` | `String` | private |
| `format(double value)` | `String` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `ExpSystem.SkillToggleManager` |
| `ExpSystem.SkillType` |
| `ExpSystem.SkillXPManager` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
