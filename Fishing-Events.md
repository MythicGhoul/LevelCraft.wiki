# Timed Fishing Competitions

*[World](Home) · [All articles](All-Pages)*

> **Source of truth:** `FishingEventManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

Fishing events are timed competitions whose manager tracks each player's **number of catches**, **biggest individual fish weight** and **fish species** during a round. Event begin/end notices may be sent to Discord.

- Each registered player has a `FishingEventEntry` containing UUID, caught fish count, biggest fish type and biggest weight.
- The manager ranks competitors at the end using its sorted entry list and configured winner rewards.
- Normal fishing skill XP and fish-weight logic still apply independently.

**Source:** `WorldEvents/FishingEventManager.java`, `WorldEventDataManager.java`, `PlayerSkills/Fishing.java`, `DiscordHooks/FishingDiscordNotifier.java`.

[Fishing skill](Skill-Fishing) · [World events](World-Encounters)

---

[← Wiki home](Home) · [All pages](All-Pages)
