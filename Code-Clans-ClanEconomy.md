# ClanEconomy — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Clans/ClanEconomy.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Clans/ClanEconomy.java` · **Package:** `Clans` · **Lines:** 164.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Configuration paths read directly

| Path |
| --- |
| `Prefix` |
| `Clan-System.Economy.Enabled` |
| `Clan-System.Economy.Bypass-Permission` |
| `Clan-System.Economy.Create.Enabled` |
| `Clan-System.Economy.Create.Cost` |
| `Clan-System.Economy.Claim.Base-Cost` |
| `Clan-System.Economy.Claim.Increase-Per-Existing-Claim` |
| `Clan-System.Economy.Unclaim.Refund-Enabled` |
| `Clan-System.Economy.Unclaim.Refund-Percent` |
| `Clan-System.Economy.Home.Set-Enabled` |
| `Clan-System.Economy.Home.Set-Cost` |
| `Clan-System.Economy.Home.Teleport-Enabled` |
| `Clan-System.Economy.Home.Teleport-Cost` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `prefix()` | `String` | private |
| `getEconomy()` | `Economy` | private |
| `isEnabled()` | `boolean` | public |
| `hasBypass(Player player)` | `boolean` | private |
| `format(double amount)` | `String` | public |
| `charge(Player player, double amount, String reason)` | `boolean` | private |
| `refund(Player player, double amount, String reason)` | `void` | public |
| `chargeCreate(Player player)` | `boolean` | public |
| `refundCreate(Player player)` | `void` | public |
| `getClaimCost(ClanData clan)` | `double` | public |
| `getClaimCost(int existingClaims)` | `double` | public |
| `chargeClaim(Player player, double cost)` | `boolean` | public |
| `refundClaim(Player player, double cost)` | `void` | public |
| `refundUnclaim(Player player, int claimsBeforeUnclaim)` | `void` | public |
| `chargeSetHome(Player player)` | `boolean` | public |
| `chargeHomeTeleport(Player player)` | `boolean` | public |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
