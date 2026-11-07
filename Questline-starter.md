# New Beginnings — Questline

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Questline ID:** `starter`

- This Quest Is To Help Players Understand
- Our World And Its Core Features

## Questline settings

| Setting | Value |
| --- | --- |
| Display-Name | New Beginnings |
| Icon | OAK_SAPLING |
| Slot | 10 |
| Sequential | Yes |
| Permission-Tier | F |

## Ordered quest steps

| Step | Quest | Objective type | Target | Amount |
| --- | --- | --- | --- | --- |
| 1 | [Woodcutting Skill](Quest-woodsman) | CHOP_LOG | OAK_LOG | 10 |
| 2 | [Miners Vision](Quest-mining) | MINE_BLOCK | COAL_ORE | 45 |
| 3 | [A New Journey](Quest-exploration) | WALK_DISTANCE | ANY | 300 |
| 4 | [Diggy Diggy Hole](Quest-diggyhole) | DIG_BLOCK | ANY | 40 |
| 5 | [Your First Rarity Item](Quest-craft) | CRAFT_ITEM | STONE_SWORD | 1 |
| 6 | [First Blood](Quest-first-blood) | KILL_MOB | ZOMBIE | 15 |
| 7 | [New Life](Quest-start-farm) | HARVEST_CROP | WHEAT | 10 |
| 8 | [Breaking Bread](Quest-breaking-bread) | CRAFT_ITEM | BREAD | 2 |

## Exact questline configuration

```yaml
starter:
  Display-Name: '&aNew Beginnings'
  Description:
  - This Quest Is To Help Players Understand
  - Our World And Its Core Features
  Icon: OAK_SAPLING
  Slot: 10
  Sequential: true
  Permission-Tier: F
  Quests:
  - woodsman
  - mining
  - exploration
  - diggyhole
  - craft
  - first_blood
  - start_farm
  - breaking_bread
```

[All questlines](Quest-Lines) · [Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
