# About this documentation

*[Reference](Home) · [All articles](All-Pages)*

This Wiki is generated specifically from the uploaded **LevelCraft (7)(1).zip** snapshot dated **7 November 2026**. The internal `plugin.yml` declares **LevelCraft v6.4.2** (`api-version: 26.3`).

- Source ZIP SHA-256: `db492c00940e777b6208ca4c4b9fc641f113fa56f57d19d0565465a65c9c4efb`
- Java source files examined: **320**
- Shipped skill definitions: **11**, spell registrations: **49**, races: **6**, configured paths: **5**.
- Configured quests: **240**, questlines: **41**, bosses: **20** and Guild Loot items: **48**.

**Important distinctions**

1. The documented values come from this actual archive, not earlier planned designs.
2. Some Java systems support features that have no matching entry in the supplied YAML. An example is the `THIEF` passive handler: it exists in Java, but there is no Thief/Shadow path in the supplied `RankConfig.yml`. We do **not** invent a sixth path.
3. Some old quest command rewards invoke external plugins or possibly obsolete commands. They are documented **as configured**; the Wiki does not claim those external commands will work.
4. Spell estimates include the level-40 default perk in the numerical values if the skill toggle remains enabled; disabled perks alter the value.
5. `MilestoneManager` stores announcement milestones at 10, 25, 40 and 50; several abilities are unlocked at 5, 15 and 20 too. These are deliberately documented separately.
6. The repository documentation never publishes the full proprietary Java source or private server files.

Where a page says **base damage**, that is the `SpellRegistry` number, not the final in-game damage. Refer to [Spell Damage Calculation](Spell-Damage-Calculation).

---

[← Wiki home](Home) · [All pages](All-Pages)
