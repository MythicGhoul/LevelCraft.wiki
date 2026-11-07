# Rank Exam > E — Questline

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Questline ID:** `erank`

- Completing this questline will
- Advance you to E-Rank

## Questline settings

| Setting | Value |
| --- | --- |
| Display-Name | Rank Exam > E |
| Icon | COPPER_INGOT |
| Slot | 15 |
| Sequential | Yes |
| Permission-Tier | F |
| Rank-Promotion | Yes |

## Ordered quest steps

| Step | Quest | Objective type | Target | Amount |
| --- | --- | --- | --- | --- |
| 1 | [Milling About](Quest-erank-harvest1) | HARVEST_CROP | WHEAT | 30 |
| 2 | [Supple Sourdough](Quest-erank-bread1) | CRAFT_ITEM | BREAD | 10 |
| 3 | [Creepy Crawlies](Quest-erank-spider) | KILL_MOB | SPIDER | 25 |
| 4 | [Explosive Whispers](Quest-erank-creeper) | KILL_MOB | CREEPER | 25 |
| 5 | [Into The Boneyard](Quest-erank-skeleton) | KILL_MOB | SKELETON | 25 |
| 6 | [Crypt Purification](Quest-erank-zombie) | KILL_MOB | ZOMBIE | 25 |
| 7 | [Of "Cores" It's Corrupted](Quest-erank-core) | CORRUPTION_CORE | CORRUPTION_CORE | 1 |
| 8 | [Rank Up Promotion](Quest-erank-up) | KILL_BOSS | E_RANK_PROMO | 1 |

## Exact questline configuration

```yaml
erank:
  Display-Name: '&bRank Exam > &7E'
  Description:
  - Completing this questline will
  - Advance you to E-Rank
  Icon: COPPER_INGOT
  Slot: 15
  Sequential: true
  Permission-Tier: F
  Rank-Promotion: true
  Quests:
  - erank_harvest1
  - erank_bread1
  - erank_spider
  - erank_creeper
  - erank_skeleton
  - erank_zombie
  - erank_core
  - erank_up
```

[All questlines](Quest-Lines) · [Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
