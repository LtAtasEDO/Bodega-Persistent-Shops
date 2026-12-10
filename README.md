# Bodega Persistent Shops for Cyberpunk RED

Persistent, scene-aware storefronts for **Foundry VTT (v12–v13)** and **Cyberpunk RED Core (0.92.1–0.93.0)**.

Bodega lets a GM run static or self-updating shops with serialized GM-authoritative purchases, protected vendor purses and Actor ledgers, package-aware buybacks with GM review for unverified stacks, Fixer/Operator pricing and gating, Preferred Customer discounts, clickable read-only item and seller previews, NPC Token HUD integration, and direct Monk's Active Tile Triggers binding.

- **Wiki & Guides:** [Bodega Persistent Shops Wiki](https://github.com/LtAtasEDO/Bodega-Persistent-Shops/wiki)
- **Manifest URL:** `https://github.com/LtAtasEDO/Bodega-Persistent-Shops/releases/latest/download/module.json`

---

## Compatibility & Recommended Modules

- **Foundry VTT:** v12–v13 (verified **13.351**)
- **Cyberpunk RED Core:** 0.92.1–0.93.0 (verified **0.93.0**)

| Recommended Module | Minimum | Verified | Maximum | Purpose |
| --- | --- | --- | --- | --- |
| **Simple Calendar** (Foundry v12) | 2.4.17 | 2.4.18 | 2.4.18 | In-world customer traffic & daily restocking |
| **Simple Calendar Reborn** (Foundry v13) | 2.5.4 | 2.5.4 | — | In-world customer traffic & daily restocking |
| **Monk's Active Tile Triggers** | 12.01 | 13.06 | — | Click-to-open Bodega Tiles |

All recommended modules are optional. Bodega opens shops through its Manager, bound NPC Tokens, and direct API without them; Simple Calendar enables automated background traffic and daily restocking.

### Simple Calendar vs. Simple Calendar Reborn Best Practices

- **Foundry VTT v12:** Enable **Simple Calendar** (`2.4.17–2.4.18`) and leave **Simple Calendar Reborn** disabled.
- **Foundry VTT v13:** Disable legacy **Simple Calendar** (`2.4.18`) and enable **Simple Calendar Reborn** (`2.5.4`).

Running both `2.4.18` and `2.5.4` simultaneously on Foundry v13 can cause legacy `2.4.18` to throw `e.find is not a function` (`getSceneControlButtons`) and `Cannot read properties of undefined (reading 'find')` (`createJournalDirectory`) errors—and because both write to `window.SimpleCalendar`, leaving the old module active can overwrite Reborn's API.

If your world requires both modules to be active, press **F12** after loading and confirm there are no `[Detected 1 package: foundryvtt-simple-calendar(2.4.18)]` errors and that Simple Calendar Reborn's main window opens normally.

---

## Installation

### Manifest Install (Recommended)
1. In Foundry Setup, go to **Add-on Modules → Install Module**.
2. Paste this Manifest URL and click **Install**:
   ```text
   https://github.com/LtAtasEDO/Bodega-Persistent-Shops/releases/latest/download/module.json
   ```
3. Launch your Cyberpunk RED world and enable **Bodega Persistent Shops**.

### Manual Install
1. Shut down Foundry completely.
2. Extract the release so the path is `FoundryVTT/Data/modules/bodega/module.json`.
3. Start Foundry and enable **Bodega Persistent Shops** in your world.

*Upgrading from legacy Bodega macros?* The module preserves the `bodega.db` world setting so existing shops carry over in place. Disable or delete the old Bodega and Autobind macros once confirmed—the GM socket bridge (`module.bodega`) now binds automatically.

---

## Quick Start (5 Minutes)

1. **Open the Manager:** As GM, click the storefront icon (**Bodega Manager**) under **Token Controls**, or run `game.bodega.openAdmin()`.
2. **Choose Era Theme (Optional):** Click **Options** to switch between the **2077** (dark slate/yellow/cyan) and **2045 RED** (dark slate/crimson/steel-grey) skins, set default Compendium/RollTable sources, or configure Fixer discounts and automatic high-price Fixer gating.
3. **Create a Shop:** Click **New Bodega**, name it, and choose whether it is **Scene-only** or available on **Any Scene**.
4. **Stock Items:** Use the scrollable **Quick Add** search bar (searches World Items + all Item compendiums with icons, market prices, and pack badges), drag Items into the drop zone, or enable **Dynamic Inventory**.
5. **Connect to the Map:** Choose any combination of:
   - **NPC Token / Actor Binding:** Drag an Actor/Token into **Actor-wide Vendor** (follows that NPC across Scenes), or select a single placed NPC Token on the canvas and click **Bind Selected Token** for a scene-specific override.
   - **Monk's Active Tile Triggers:** Select one or more Tiles, click **Bind Selected Tile(s)**, click **Tile Helper** once to create `Bodega — Open Bound Tile`, and call it from a Monk's **Run Macro** action (leave Arguments blank).
   - **Direct Script / Macro:** Click the **Copy Script** icon on any shop row in the Manager to copy `game.bodega.openShop("SHOP_ID")`.

---

## Key Features

### Large-Server Manager Organization
- **Live Search & Filter Chips:** Filter shops instantly by Name, ID, or Scene, and narrow with one-click chips (**All**, **Current Scene**, **Any Scene**, **Dynamic**, **Static**, **Unbound**).
- **Collapsible Scene Groups:** Automatically pins **Current Scene** at the top, followed by collapsible Scene folders and **Any Scene / Portable** shops.
- **Compact Rows:** One-click **Copy Script**, **Bind**, **Unbind**, **Edit**, and **Delete** controls per shop.

### Player Storefront, Portraits & Read-Only Inspection
- **Clickable Seller Portraits:** Clicking a shopkeeper's portrait opens a bounded, era-themed read-only portrait viewer showing the full artwork and seller name.
- **Read-Only Item Preview:** Clicking any stock item's name or icon opens a sanitized read-only preview displaying its description, market value, package size, and accurate CPR equipment stats (hiding inactive weapon defaults on ordinary cyberware, showing covered Body/Head SP and ablation on armor, and current/max Shield HP on shields). With an active GM connected, restricted World/Compendium items resolve securely without granting sheet access.
- **Serialized Purchases:** Every purchase commits through a per-shop GM-authoritative queue, immediately syncing live stock and Sold Out states to all open shop windows.

### Vendor Token / Actor HUD & Player Click Access
- **GM Access:** Bound vendor Tokens display an **Open Bodega** storefront button on the Foundry Token HUD.
- **Player Access (No NPC Ownership Required):** Players can open a bound vendor directly on the canvas using the configured gesture in **Configure Game Settings → Bodega → Player Vendor Token Interaction**:
  - **Ctrl/Cmd + Left Click** *(Recommended default)*
  - **Shift + Left Click** / **Alt + Left Click** / **Disabled (GM Token HUD only)**
- Specific Token overrides always take priority over Actor-wide bindings, and Bodega automatically excludes the vendor Token when selecting the customer Actor.

### Bound Tile Roster & Orphaned Tile Cleanup
- Deleting a bound Tile automatically removes its UUID from the owning Bodega via `deleteTile`.
- **Edit Bodega → Monk's Active Tile Binding** lists every bound Tile with its Scene name and flags deleted Tiles as **MISSING**, letting you unlink individual Tiles or click **Prune Missing** for that shop without touching valid bindings elsewhere.

### Pricing, Fixer Gating & Preferred Customers
- **Fixer / Operator Pricing:** Automatically detects Operator/Fixer ranks for buyback bonuses and Fixer-only purchase discounts (configurable in **Options**).
- **Automatic High-Price Fixer Gate:** Optionally mark items at or above a configurable eurobuck threshold (default `500 eb`) as Fixer-only. Automatic locks are tracked separately from manual Fixer-only toggles.
- **Preferred Customer Discounts:** Drop any PC Actor or Token into a Bodega's **Preferred Customer Discounts** list to grant a shop-specific purchase discount regardless of Role. Never bypasses Fixer-only access; if a Fixer qualifies for both, the better discount wins without stacking.

### Buybacks, Vendor Purses, Ledgers & GM Review
- **Purse & Ledger Protection:** Link a Container or Player Actor under **Ledger (Container/Player)** to use its wealth as the vendor's cash pool, or use the Bodega's standalone purse. Serialized buybacks refuse to debit below `0 eb`.
- **Buyback Value Cap:** Optionally enable **Limit Buyback Value** per Bodega to reject items whose original market item/package price exceeds the vendor's cap (evaluated before buyback percentages or Operator bonuses).
- **Package-Aware Proration:** Buybacks prorate stacked packages (such as 10-round CPR ammo packs) by individual units sold, rounded down to whole eurobucks. Buying shop packages delivers full package quantities (e.g., 2 × 10-round packs = 20 rounds).
- **GM Review for Unverified Stacks:** If a stacked non-ammo Item lacks trustworthy package provenance, the player clicks **GM Review** to send an interactive review dialog to the active GM. The GM verifies the original units per market package and approves or cancels; approved definitions can be stamped onto the remaining stack for future sales.

### Dynamic Inventory (Static + Dynamic + Trade-In)
Each Bodega can remain purely **Static** or enable **Dynamic Inventory** driven by Simple Calendar / Simple Calendar Reborn:
- **Protected Stock Classes:** **Static** (manual GM stock) and **Trade-In** (player-sold items) are never altered by background traffic or deliveries—only **Dynamic** rows rotate and restock.
- **Sources:** Pull from one or more **RollTables** (UUID, name, or `pack::name`, including nested tables), **Compendium Packs**, or a **Curated List** with scrollable search and drag-and-drop.
- **Default Cadence:** 5–10 products (1–6 qty), 2–3 randomized NPC customer cycles per day, and one daily restock at 06:00 (**Rotate & Refill** or **Refill Shelves**). Long calendar jumps collapse cleanly to the latest relevant delivery without replaying missed days one-by-one.
- **Manual Test Controls:** **Test Source**, **Generate Stock**, **Run Customer Cycle**, and **Restock Now** work at any time, even without Simple Calendar.

---

## Module API

All methods are exposed on `game.bodega` (and `globalThis.Bodega`):

### Storefront & Admin Windows
- `game.bodega.openAdmin()` — Open the GM Bodega Manager.
- `game.bodega.openOptions()` — Open global Bodega Options.
- `game.bodega.openShop(shopId, options)` — Open a specific Bodega for the active customer Actor.
- `game.bodega.launch(input)` — Compatibility launcher accepting a Tile/Monk's context or `{ id: "your-shop-id" }`.

### Tile & Vendor Token Integration
- `game.bodega.openBoundTile(context)` — Entry point used by the `Bodega — Open Bound Tile` Monk's Active Tile Triggers helper macro.
- `game.bodega.openTile(tile)` — Open the Bodega bound to a specific Tile document.
- `game.bodega.bindSelectedTiles(shopId)` — Bind currently selected canvas Tiles to a Bodega.
- `game.bodega.unbindSelectedTiles(shopId)` — Unbind currently selected canvas Tiles from a Bodega.
- `game.bodega.unbindTileUuid(shopId, tileUuid)` — Unlink a single Tile UUID from a Bodega (including missing/deleted Tiles).
- `game.bodega.pruneMissingTiles(shopId)` — Remove all deleted/missing Tile UUIDs from a specific Bodega.
- `game.bodega.createTileHelperMacro()` — Create or update the `Bodega — Open Bound Tile` Script Macro.
- `game.bodega.openVendorToken(token)` — Resolve and open a Bodega from a bound vendor Token.
- `game.bodega.resolveVendorToken(token)` / `resolveVendorTokenSync(token)` — Inspect which Bodega a vendor Token resolves to (specific Token first, then Actor-wide).
- `game.bodega.playerVendorInteractionMode()` — Read the configured player vendor modifier-click mode.
- `game.bodega.rebindVendorInteraction()` — Rebind the canvas pointer listener for player vendor clicks.

### Dynamic Inventory & Database
- `await game.bodega.generateDynamicStock(shopId, replace)` — Generate Dynamic stock for a Bodega (`replace = true` clears previous Dynamic rows).
- `await game.bodega.runCustomerCycle(shopId)` — Simulate one NPC customer traffic cycle.
- `await game.bodega.restockNow(shopId)` — Trigger an immediate restock for a Bodega.
- `await game.bodega.processDynamicInventory()` — Process all due calendar traffic and restocks across Dynamic Bodegas.
- `await game.bodega.loadAll()` / `await game.bodega.saveAll(db)` — Read or persist the normalized `bodega.db` world database.
- `game.bodega.bind()` — Manually ensure the `module.bodega` socket bridge is bound.

### Macro Examples

```js
// Open a specific Bodega directly
return game.bodega.openShop("your-shop-id");

// Compatibility launcher syntax
return game.bodega.launch({ id: "your-shop-id" });

// Universal Monk's Active Tile Triggers helper (auto-generated by Tile Helper)
return game.bodega.openBoundTile({
  args: typeof args === "undefined" ? null : args,
  tile: typeof tile === "undefined" ? null : tile,
  token: typeof token === "undefined" ? null : token,
  actor: typeof actor === "undefined" ? null : actor
});
```

---

## Credits & Asset Notice

Created by **Lt Atlas** for Cyberpunk RED on Foundry VTT, with development assistance from AI. Converted from the legacy Bodega Manager v2.0.3 / v2.0.3c community macros originally shared in the Cyberpunk RED Foundry VTT Discord.

This project is unofficial fan tooling and is not affiliated with R. Talsorian Games, Foundry Gaming LLC, or CD PROJEKT RED.

The bundled `assets/bodega.webp` icon is a human-modified storefront + shopping-cart derivative built from CC0 vectors on SVG Repo:
- **Store** — SVG Repo (**CC0 License**)
- **Shopping Cart** — SVG Repo (**CC0 License**)

Full attribution and license details are included in `THIRD_PARTY_NOTICES.md`.

## Legal / Homebrew Content Policy

This is unofficial homebrew content for use with Cyberpunk RED.

This project is provided free of charge under the R. Talsorian Games Homebrew Content Policy.

Bodega Persistent Shops for use with Cyberpunk RED is unofficial content provided under the Homebrew Content Policy of R. Talsorian Games and is not approved or endorsed by RTG. This content references materials that are the property of R. Talsorian Games and its licensees.

Cyberpunk RED and related properties are the property of R. Talsorian Games and their respective licensees.
