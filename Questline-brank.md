# Rank Exam > B — Questline

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Questline ID:** `brank`

- Complete the B-Rank woodcutting and crafting examination.
- Requires C-Rank access.

## Questline settings

| Setting | Value |
| --- | --- |
| Display-Name | Rank Exam > B |
| Icon | LAPIS_LAZULI |
| Slot | -1 |
| Sequential | Yes |
| Permission-Tier | C |
| Rank-Promotion | Yes |

## Ordered quest steps

| Step | Quest | Objective type | Target | Amount |
| --- | --- | --- | --- | --- |
| 1 | [Loggers Unite!](Quest-brank-oak) | CHOP_LOG | OAK_LOG | 1000 |
| 2 | [This Is A Birch To Do](Quest-brank-birch) | CHOP_LOG | BIRCH_LOG | 1000 |
| 3 | [Acacia Didn't Know...](Quest-brank-acacia) | CHOP_LOG | ACACIA_LOG | 1000 |
| 4 | [Real Men Use Pink](Quest-brank-cherry) | CHOP_LOG | CHERRY_LOG | 1500 |
| 5 | [Night Shift Loggers Unite?!](Quest-brank-pale-oak) | CHOP_LOG | PALE_OAK_LOG | 2000 |
| 6 | [There's Not Mush-room Left Here](Quest-brank-dark-oak) | CHOP_LOG | DARK_OAK_LOG | 2000 |
| 7 | [Well That Really Spruce'd The Place Up](Quest-brank-spruce) | CHOP_LOG | SPRUCE_LOG | 2500 |
| 8 | [A Parrot Those Would Look Reaaal Nice](Quest-brank-jungle) | CHOP_LOG | JUNGLE_LOG | 3000 |
| 9 | [Storage? What's That?](Quest-brank-chests) | CRAFT_ITEM | CHEST | 1000 |
| 10 | [Now You're Gonna Die-Mon](Quest-brank-diamond-axes) | CRAFT_ITEM | DIAMOND_AXE | 25 |
| 11 | [Nether Thought That Scrap'd Make A Good Axe](Quest-brank-netherite-axes) | SMITH_ITEM | NETHERITE_AXE | 5 |
| 12 | [Guild Examination Fee](Quest-brank-money) | PAY_MONEY | ANY | 225000 |
| 13 | [A Vote For B-Rank](Quest-brank-votes) | VOTE | ANY | 60 |
| 14 | [B Is For Back, Foul Demon!!!!](Quest-brank-boss) | KILL_BOSS | B_RANK_PROMO | 1 |

## Exact questline configuration

```yaml
brank:
  Display-Name: '&6Rank Exam > &9B'
  Description:
  - '&7Complete the B-Rank woodcutting and crafting examination.'
  - '&7Requires C-Rank access.'
  Icon: LAPIS_LAZULI
  Slot: -1
  Sequential: true
  Permission-Tier: C
  Rank-Promotion: true
  Quests:
  - brank_oak
  - brank_birch
  - brank_acacia
  - brank_cherry
  - brank_pale_oak
  - brank_dark_oak
  - brank_spruce
  - brank_jungle
  - brank_chests
  - brank_diamond_axes
  - brank_netherite_axes
  - brank_money
  - brank_votes
  - brank_boss
```

[All questlines](Quest-Lines) · [Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
