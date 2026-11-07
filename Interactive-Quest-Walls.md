# 4×3 Interactive Sign Quest Walls

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `Quests/QuestWallManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

LevelCraft has **per-player dynamic** 4×3 sign wall displays. Twelve physical signs can act as a menu while sending different page content to each viewer, rather than changing the world's actual sign text for everyone.

## Navigation

1. Choose standard Quests or Promotion Exams.
2. Choose a rank tier **F–S**.
3. Select a questline.
4. Choose the desired quest or questline step and inspect its progress/rewards.
5. Accept or claim as allowed; use paging arrows to navigate additional content.

## Administrator setup

The `QuestWallManager` command supports creating/removing/listing walls, filtering and cancelling incomplete configuration.

- `/questwall create` — start wall selection/registration.
- `/questwall remove` — remove a managed wall.
- `/questwall list` — list existing walls.
- `/questwall filter ...` — filter/choose a wall mode where supported.
- `/questwall cancel` — abort registration.

All walls should be tested with two online players to confirm the client-specific update path does not overwrite a different viewer's page.

**Source:** `Quests/QuestWallManager.java`, `QuestGUI.java`, `QuestManager.java`.

[Quest catalogue](Quests-Overview) · [Questlines](Quest-Lines) · [Promotions](Promotion-Exams)

---

[← Wiki home](Home) · [All pages](All-Pages)
