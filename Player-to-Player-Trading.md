# Secure Direct Item Trading

*[Social](Home) · [All articles](All-Pages)*

> **Source of truth:** `Trading/TradeSystem.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

LevelCraft provides `/trade <player>` for player-to-player **item-for-item** trading without requiring a money transfer.

1. The initiating player sends an invitation; recipient can accept or deny it.
2. On acceptance, both players see the shared trade transaction GUI but do **not** get access to the other player's offer slots.
3. Players add/remove their own items only; modification resets both confirmation states.
4. Once both parties confirm the final offers, the transaction exchanges the committed items.
5. Cancellation, player quitting, inventory capacity and other safety paths are handled by the trade manager.

**Implementation:** `Trading/TradeSystem.java`. Feature depends on the corresponding command registration in `plugin.yml` and the plugin boot sequence.

[Shops](NPC-Shops-and-Guild-Buyers) · [Commands](Player-Commands)

---

[← Wiki home](Home) · [All pages](All-Pages)
