# Quest Objective Types and Validation

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Quests/QuestType.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

The source declares these quest objective types in `QuestType.java`:

| Objective type |
| --- |
| KILL_MOB |
| KILL_PLAYER |
| KILL_BOSS |
| MINE_BLOCK |
| DIG_BLOCK |
| CHOP_LOG |
| HARVEST_CROP |
| CATCH_FISH |
| CRAFT_ITEM |
| SMELT_ITEM |
| SMITH_ITEM |
| CAST_SPELL |
| CORRUPTION_CORE |
| WALK_DISTANCE |
| STATISTIC |
| VOTE |
| PAY_MONEY |

The quest editor chooses one objective, a target identifier, an amount, and optionally requirements. Some managers accept `ANY` targets; specific target IDs depend on the Bukkit material/entity or spell identifiers. `QuestManager` controls progress, completion and claims.

[Every quest](Quests-Overview) · [Questlines](Quest-Lines)

---

[← Wiki home](Home) · [All pages](All-Pages)
