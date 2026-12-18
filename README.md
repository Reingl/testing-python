# Rei's RPG Bedrock Server (Endstone 0.11 + Bedrock 1.26)

A lightweight, one-handed-friendly Minecraft Bedrock RPG server built on **Endstone** (`Python 3.14`), **UMoney**, **UShop**, **More Bosses v2.1**, **EasyRpgHub v7.3.1**, and **BalanceNametag v1.4.1**.

---

## 1. Interactive Pre-Launch Control Center (`./start_rpg.sh`)
Run `./start_rpg.sh` inside `/opt/endstone_server` to open the live pre-launch dashboard before booting:

* **[1 / Enter] Launch RPG Server Now:** Starts the server with active season settings and auto-rerolls if a season timer expires.
* **[2] Season & World Manager:**
  * Reroll Next Season (`Season N+1` with a new all-biomes seed)
  * Set a Custom World Seed for the active season
  * Add `+30 Days` to the current season
  * Trigger a `6-Day Finale Countdown` to test the 7-day end-of-season alert
  * Reset cleanly back to `Season 1` (preserves all player gear, money, clans, friends & upgrades)
* **[3] Gameplay & Performance Settings:** Cycle Difficulty (`Easy` / `Normal` / `Hard`), cycle View Distance (`6` / `8` / `10` / `12` chunks), change Max Players, or toggle Texture Pack Required / Whitelist.
* **[4] Server Title & Rainbow Color Stylizer:** Customize your multiplayer server title with **Rainbow**, **Bold Rainbow**, **Gold**, **Aqua**, **Crimson**, **Emerald**, **Royal Purple**, or **Plain White**.
* **[5] Players, Clans & Owner Controls:** Inspect saved player vaults & clans, toggle `[👑Owner]` Rainbow mode ON/OFF, or edit any player's `UMoney` balance before launch.
* **[6] Stack New Add-ons:** Automatically merges `.mcaddon` / `.mcpack` files from `/home/reifr/Desktop/mcasson/` via `python stack_all.py`.
* **[7] Create Full Backup:** Saves a timestamped `.tar.gz` archive of `worlds/`, `plugins/`, `season_state.json`, and `permissions.json` into `backups/`.
* **[8] View Last Crash Reports:** Lists recent server crash logs.

---

## 2. Multi-Month Seasons & Cross-Season Carryover
* **Randomized Season Lengths (3, 5, or 7 Months):** Every season (`season-1`, `season-2`, etc.) randomly selects a **3, 5, or 7-month** duration and picks a verified **all-biomes Bedrock seed** (Plains, Jungle, Snowy Peaks, Desert, Swamp, Badlands, Forest, and Ocean near spawn).
* **Live 7-Day End-of-Season Countdown:**
  * Displays remaining days and hours in the Compass Hub header.
  * During the final **7 days**, displays a live countdown above your hotbar (`! SEASON X ENDS IN Xd Xh Xm Xs`) before archiving the old world (`worlds_archive/`) and generating the next season.
* **100% Gear & Progress Preservation:** Across every season reset and server restart, all players keep their **36-slot inventory, equipped armor, XP levels, UMoney balance, RPG upgrades, friends list, and clan**.

---

## 3. Clean Split HUD & Sidebar RPG Locator
* **Bottom Hotbar (Steady & Centered):** Displays your live `` balance (plus your `[Shield: 30s]` countdown when spawn-protected) without flashing or clashing with held item names.
* **Right-Side RPG Locator (`DisplaySlot.SIDE_BAR`):**
  * Shows your current cardinal facing direction (`N`, `NE`, `E`, `SE`, `S`, `SW`, `W`, `NW`) and live distances + directional arrows (`⬆ ↗ ➡ ↘ ⬇ ↙ ⬅ ↖`) to:
    * `$Shop` — Server `Shop_Merchant`
    * `+Home` — Personal Home waypoint
    * `XDeath` — Last death coordinates
    * `!Boss` — Active **More Bosses v2.1** biome bosses nearby
    * `^Rally` — Shared Clan Rally Point
    * `*Waypoint` — Custom pinned boss, structure, or map spot
    * `@Friend` — Online friends/clanmates (optional toggle; respects stealth privacy)

---

## 4. One-Handed Compass Menu (`RPG Hub`)
Right-click / tap with a **Compass** (given automatically on join and respawn):

1. **Locator Bar & Map Pins:**
   * Pin an active biome boss to your Sidebar Locator
   * Locate & pin the nearest structure (`$250` — Ancient City, Trial Chambers, Stronghold, Nether Fortress, Bastion, Pillager Outpost, Village, Ocean Monument, End City)
   * Drop a custom map waypoint pin at your current location
   * Set a shared Clan Rally Pin for all clanmates
   * Toggle friend icons on your Sidebar Locator (`ON / OFF`) or toggle the entire Sidebar Locator (`ON / OFF`)
2. **Friends, Clans & Privacy:**
   * **One-Tap Friend Teleports:** Every online friend appears as a direct **`TP to <Friend>`** or **`Bring <Friend> Here`** button (with `Accept / Deny` confirmation popups).
   * **Custom Clans (`$100,000` to Found):** Create a clan with any **2–16 character name** and **8 custom tag colors** (`Aqua`, `Gold`, `Red`, `Green`, `Light Purple`, `Blue`, `Yellow`, `White`), shared **Clan Base**, **Clan Bank**, **Clan Friendly-Fire Toggle**, and popup invites.
   * **Privacy, PvP & Stealth Settings:**
     * **PvP Combat Mode (`ON` / `OFF Peaceful`):** Opt out of PvP combat completely (30s anti-combat-log cooldown).
     * **Hide Me on Locator Bar (`ON Stealth` / `OFF Visible`):** Hide yourself from everyone else's Sidebar Locator.
     * **Overhead Role/Clan/Bal (`Always Show` / `When Looked At` / `Always Hidden`):** Control when others see your stacked overhead tag (`[👑Owner]` -> `Name` -> `[Clan]` -> ` Balance`).
     * **Bottom Balance HUD (`ON / OFF`)**, **TP Requests (`Everyone` / `Friends & Clan` / `Off`)**, and **Friend/Clan Invites (`ON / OFF`)**.
3. **TP to Home Shop NPC & Open Buy/Sell Shop (`/us`):** Instant teleport or direct shop access.
4. **RPG Stat Upgrades (6 Stats, Up to Lv. 5 Each):**
   * **+2 Max Hearts** (`$2,000` / lv — up to +10 extra hearts)
   * **+Attack Power (Strength)** (`$3,500` / lv — up to Lv. 5)
   * **+Armor Toughness (Resistance)** (`$4,000` / lv — up to Lv. 5)
   * **+Swiftness Speed** (`$2,500` / lv — up to Lv. 5)
   * **+Mining Haste** (`$2,500` / lv — up to Lv. 5)
   * **+Regen Aura** (`$4,500` / lv — up to Lv. 5)
5. **Mystery Loot Crates:** Roll **Adventurer Crates (`$2,000`)** or **Mythic Boss Crates (`$10,000`)** for Diamonds, Netherite, Totems, Enchanted Golden Apples, Boss Summoners, or `$25,000` cash jackpots.
6. **Bounties & Leaderboard:** View top monster/boss slayers and place `$2,500` or `$10,000` bounties on players.
7. **Claim Daily Reward:** Collect `$1,500` + `3 XP Levels` every 24 hours (`+$250/day` streak bonus up to 7 days).
8. **Emergency Heal & Food (`$750`):** Instant full health, `Regeneration II`, and full saturation.
9. **TP to Last Death (`$500`):** Teleport straight back to your death coordinates to recover items before the 30s drop despawn timer expires.
10. **Buy +5 XP (`$1,000`) & Personal Home (`TP to My Home` / `Set My Home Here`).**

---

## 5. Survival Protection, Dynamic Market & Admin Commands
* **30-Second Post-Respawn Immortality Shield:** Newly respawned players receive **30 seconds of full damage immunity** (`[Shield: 30s]`) so they can recover safely and fight mobs while being blocked from attacking other players until the shield expires.
* **Hardcore Drop & Death Rules:** `keepinventory` is **OFF**, dropped ground items despawn after **30 seconds**, and dying deducts **10%** of your `UMoney` balance (awarded to your killer + any active bounty in PvP).
* **Live Dynamic Market & Boss Bounties:**
  * Shop prices shift automatically every Minecraft day and during random flash events, with **4 random items** discounted by **50% OFF**.
  * Killing hostile mobs awards **`$100`**; defeating any **More Bosses v2.1** boss awards **`$2,500`**.
* **Owner / Admin Commands (Console & In-Game Chat):**
  * `/announce <message>` (aliases: `/announcement`, `/alert`, `/speaker`, `/a`, `/s`) — Broadcasts a server-wide gold announcement.
  * `/discount <percent> <minutes> [message]` — Triggers a live shop-wide discount immediately.
  * `/hike <percent> <minutes> [message]` — Triggers a live shop-wide price hike immediately.
