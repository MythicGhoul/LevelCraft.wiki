# Level, Health, Rank and Nametag Displays

*[Players](Home) · [All articles](All-Pages)*

> **Source of truth:** `Utils/NametagManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

`NametagManager.java` creates dynamic player overlays so rank/guild information can appear alongside name, level, and scaled health values. The source includes config options for display height, teams, formatting and refresh cadence.

| Setting | Current default |
| --- | --- |
| Enabled | Yes |
| Update-Interval-Ticks | 10 |
| First-Line.Format | {name} {rank} |
| Stats-Line.Enabled | Yes |
| Stats-Line.Format | Lv. {level} • {health_color}{health}❤ |
| Stats-Line.Health-Colours.Enabled | Yes |
| Stats-Line.Health-Colours.Green-At-Percent | 75 |
| Stats-Line.Health-Colours.Yellow-At-Percent | 50 |
| Stats-Line.Health-Colours.Orange-At-Percent | 25 |
| Stats-Line.Health-Colours.Green |  |
| Stats-Line.Health-Colours.Yellow |  |
| Stats-Line.Health-Colours.Orange |  |
| Stats-Line.Health-Colours.Red |  |
| Stats-Line.Height-Offset | 2.3 |
| Stats-Line.View-Distance | 48 |
| Stats-Line.Hide-When-Sneaking | Yes |
| Stats-Line.Hide-When-Invisible | Yes |
| Format | [lvl: %levelcraft_total_level%] {rank} {name} [%levelcraft_health%❤] |
| Unknown-Group | [?] |
| Rank-Priority | List of 11 items: GM, Captain, Warden, S, A, B, C, D, E, F, Newcomer |
| Groups.Newcomer | [New] |
| Groups.F | [F] |
| Groups.E | [E] |
| Groups.D | [D] |
| Groups.C | [C] |
| Groups.B | [B] |
| Groups.A | [A] |
| Groups.S | [S] |
| Groups.Warden | [W] |
| Groups.Captain | [C] |
| Groups.GM | [GM] |

## Integration cautions

- Scoreboard/team plugins can overwrite team prefixes, suffixes and nametag sorting. Disable conflicting features or set the compatible mode.
- LevelCraft's visual health display is not necessarily equal to Bukkit's 20-real-health default, because `UniversalVirtualHealthManager` supports higher logical HP.
- Health-colour transitions should be checked against a live server's resource pack, client version and teammate plugin rules.

[PlaceholderAPI](PlaceholderAPI-Reference) · [Character card](Player-Stats-and-Character-Card)

---

[← Wiki home](Home) · [All pages](All-Pages)
