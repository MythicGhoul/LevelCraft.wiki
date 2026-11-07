# Path Power Tiers and Bonus Scaling

*[Paths](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/RankManagement/RankManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

`RankManager.getPowerTier()` determines how a configured path's passive statistics increase based on a player's Total Level. It is a multiplicative **tier weight**, not the XP level of an individual skill.

| Total Level | Power Tier |
| --- | --- |
| 1–49 | 1.00 |
| 50–99 | 1.25 |
| 100–199 | 1.60 |
| 200–299 | 2.25 |
| 300–399 | 3.00 |
| 400–499 | 4.00 |
| 500–550 | 5.00 |

For example, a Warrior whose melee bonus is configured as `0.05 × tier` gains a +5% bonus at tier 1 and +25% at tier 5. Source-defined maximums and chance caps can constrain other passives.

[All paths](Paths-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
