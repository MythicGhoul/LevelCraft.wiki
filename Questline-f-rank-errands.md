# F-Rank Guild Errands — Questline

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Questline ID:** `f_rank_errands`

- Small, repeatable jobs for new adventurers.
- Low risk, low reward and always available.

## Questline settings

| Setting | Value |
| --- | --- |
| Display-Name | F-Rank Guild Errands |
| Icon | WRITABLE_BOOK |
| Slot | 14 |
| Sequential | No |
| Permission-Tier | F |

## Ordered quest steps

| Step | Quest | Objective type | Target | Amount |
| --- | --- | --- | --- | --- |
| 1 | [F-Rank: Zombie Patrol](Quest-f-errand-zombie-patrol) | KILL_MOB | ZOMBIE | 12 |
| 2 | [F-Rank: Skeleton Watch](Quest-f-errand-skeleton-watch) | KILL_MOB | SKELETON | 10 |
| 3 | [F-Rank: Spider Nests](Quest-f-errand-spider-nests) | KILL_MOB | SPIDER | 10 |
| 4 | [F-Rank: Livestock Cull](Quest-f-errand-livestock-cull) | KILL_MOB | COW | 12 |
| 5 | [F-Rank: Coal Delivery](Quest-f-errand-coal-delivery) | MINE_BLOCK | COAL_ORE | 24 |
| 6 | [F-Rank: Stone Quota](Quest-f-errand-stone-quota) | MINE_BLOCK | STONE | 64 |
| 7 | [F-Rank: Timber Bundle](Quest-f-errand-timber-bundle) | CHOP_LOG | ANY | 32 |
| 8 | [F-Rank: Wheat Crates](Quest-f-errand-wheat-crates) | HARVEST_CROP | WHEAT | 40 |
| 9 | [F-Rank: Carrot Baskets](Quest-f-errand-carrot-baskets) | HARVEST_CROP | CARROTS | 32 |
| 10 | [F-Rank: Excavation Shift](Quest-f-errand-excavation-shift) | DIG_BLOCK | ANY | 48 |
| 11 | [F-Rank: Fresh Catch](Quest-f-errand-fresh-catch) | CATCH_FISH | ANY | 8 |
| 12 | [F-Rank: Road Runner](Quest-f-errand-road-runner) | WALK_DISTANCE | ANY | 1000 |
| 13 | [F-Rank: Baker's Order](Quest-f-errand-bakers-order) | CRAFT_ITEM | BREAD | 8 |
| 14 | [F-Rank: Light The Way](Quest-f-errand-light-the-way) | CRAFT_ITEM | TORCH | 32 |

## Exact questline configuration

```yaml
f_rank_errands:
  Display-Name: '&eF-Rank Guild Errands'
  Description:
  - '&7Small, repeatable jobs for new adventurers.'
  - '&8Low risk, low reward and always available.'
  Icon: WRITABLE_BOOK
  Slot: 14
  Sequential: false
  Permission-Tier: F
  Quests:
  - f_errand_zombie_patrol
  - f_errand_skeleton_watch
  - f_errand_spider_nests
  - f_errand_livestock_cull
  - f_errand_coal_delivery
  - f_errand_stone_quota
  - f_errand_timber_bundle
  - f_errand_wheat_crates
  - f_errand_carrot_baskets
  - f_errand_excavation_shift
  - f_errand_fresh_catch
  - f_errand_road_runner
  - f_errand_bakers_order
  - f_errand_light_the_way
```

[All questlines](Quest-Lines) · [Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
