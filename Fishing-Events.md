# Timed Fishing Competitions

Fishing events are timed competitions whose manager tracks each player's **number of catches**, **biggest individual fish weight** and **fish species** during a round. Event begin/end notices may be sent to Discord.

- Each registered player has a `FishingEventEntry` containing UUID, caught fish count, biggest fish type and biggest weight.
- The manager ranks competitors at the end using its sorted entry list and configured winner rewards.
- Normal fishing skill XP and fish-weight logic still apply independently.

[Fishing skill](Skill-Fishing) · [World events](World-Encounters)

---

[← Wiki home](Home) · [Browse all features](All-Pages)
