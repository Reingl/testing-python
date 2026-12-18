# Rei's RPG Bedrock Server (Endstone 0.11 + Bedrock 1.26)

A lightweight, one-handed-friendly Minecraft Bedrock RPG server built on **Endstone** (`Python 3.14`), **UMoney**, **UShop**, **More Bosses v2.1**, **EasyRpgHub v4.7.0**, and **BalanceNametag v1.4.0**.

---

## 1. Quick Start & Server Scripts
* **Start the Server:**
  ```bash
  ./start_rpg.sh
  ```
* **Force a New Season / Reroll World Seed:**
  * **In-Game (One-Tap):** Open your **Compass** -> `[Admin] Control Panel` -> `Reroll New All-Biomes World`
  * **From Terminal:** `touch reroll.flag && ./start_rpg.sh`
* **Reset Back to Season 1:**
  ```bash
  rm -rf bedrock_server/worlds/* bedrock_server/season_state.json && ./start_rpg.sh
  ```
* **Add New Bedrock `.mcaddon` / `.mcpack` Files:**
  * Drop them into `/home/reifr/Desktop/mcasson/` and run `python stack_all.py` before launching `./start_rpg.sh`.

---

## 2. Multi-Month Seasons & Gear Preservation
* **Randomized Season Cycles (3, 5, or 7 Months):**
  * Every season (`season-1`, `season-2`, etc.) randomly selects a **3, 5, or 7-month** duration and picks a verified **all-biomes Bedrock seed** (Plains, Jungle, Snowy Peaks, Desert, Swamp, Badlands, Forest, and Ocean near spawn).
* **7-Day Live End-of-Season Countdown:**
  * **Compass Header:** Always displays the remaining days and hours for the active season.
  * **Final 7 Days:** Displays a live hotbar countdown (`⚠ SEASON X ENDS IN Xd Xh Xm Xs`) and periodic title alerts, ending with a 60-second live countdown before archiving the old world (`worlds_archive/`) and generating the next season.
* **100% Cross-Season Carryover:**
  * Whenever a new season generates, every player keeps their **full inventory (36 slots), equipped armor, XP levels, UMoney balance, RPG stat upgrades, friends list, and clan**.

---

## 3. One-Handed Compass Menu (`RPG Server Hub`)
Right-click / tap with a **Compass** (given automatically on join and respawn; 1-second anti-duplicate cooldown):

1. **TP to Home Shop NPC:** Instantly teleports you to the server's `Shop_Merchant` NPC.
2. **Open Buy/Sell Shop (`/us`):** Opens the full categorized shop (also opens by tapping `Shop_Merchant`).
3. **RPG Stat Upgrades:** Spend `UMoney` on permanent character stats:
   * **+2 Max Hearts** (up to Lv. 5 — +10 extra hearts total)
   * **+Attack Damage (Strength)** (up to Lv. 3)
   * **+Armor Toughness (Resistance)** (up to Lv. 3)
   * **+Move Speed** (up to Lv. 3)
4. **Friends & Clans (TP):** Manage friends, teleport requests, custom clans, and privacy settings.
5. **Claim Daily Reward:** Collect **`$1,500` + `3 XP Levels`** every 24 hours (scales up by `+$250/day` up to a 7-day streak).
6. **TP to Last Death (`$500`):** Teleports you straight back to your last death coordinates so you can recover your dropped loot before the 30-second despawn timer expires.
7. **Buy +5 XP (`$1,000`):** Instant XP levels for enchanting and anvils.
8. **TP to My Home / Set My Home Here:** Personal home waypoint.

---

## 4. Dynamic Economy, Boss Bounties & Admin Market Commands
* **Live Dynamic Market (`UShop` + `EasyRpgHub`):**
  * Every in-game Minecraft day (`20` real minutes) and at random intervals, shop buy and sell prices dynamically shift (`Flash Sale -35%`, `Merchant Boom +40% Sell`, `Trader Surplus`, `Price Hike +30%`, `Inflation Spike +45%`), and **4 random items** are discounted by **50% OFF** as Featured Deals.
* **Owner / OP Market Broadcast Commands (Subtle Chat + Actionbar Alerts):**
  * `/discount <percent> <minutes> [optional message]` — Example: `/discount 25 15 Weekend Sale!`
  * `/hike <percent> <minutes> [optional message]` — Example: `/hike 30 10 Supply Shortage!`
* **Combat & Boss Cash Bounties:**
  * Killing hostile mobs awards **`$100`** automatically.
  * Defeating any **More Bosses v2.1** boss awards **`$2,500`** and broadcasts your victory.
* **Hardcore Death Rules:**
  * `keepinventory` is **OFF**, ground drops despawn after **30 seconds**, and dying deducts **10%** of your `UMoney` balance (transferred to your killer in PvP).

---

## 5. Friends, Custom Clans & Privacy System
* **Friend Teleport System (Accept / Deny Popups):**
  * **TP to a Friend:** Sends an `Accept / Deny` popup to your friend; teleports you to them on accept.
  * **Bring a Friend Here:** Sends an `Accept / Deny` invite popup to bring your friend to your location.
* **Custom Clans (`$100,000` to Found):**
  * Type any **custom clan name** (2–16 characters) and choose from **8 custom tag colors** (`Aqua`, `Gold`, `Red`, `Green`, `Light Purple`, `Blue`, `Yellow`, `White`).
  * **Clan Perks:** Shared **Clan Base** teleport, **Clan Bank** deposits (`$5,000`), **Clan Friendly-Fire Protection** (prevents accidental PvP between clanmates), and one-tap **Clan Invite Popups**.
* **Overhead Nametag Stack & Privacy Settings:**
  * **Stacked Layout:**
    ```text
    [👑Owner]
    BitHealer599635
    [Clan Name]
     5,340
    ```
  * **3 Visibility Modes:** Switch between **`Always Show`**, **`When Looked At`** (reveals when another player looks at you within 14 blocks), and **`Always Hidden`**.
  * **Personal Hotbar Balance HUD:** Displays your live `` balance right above your hotbar so you can always see your cash without opening a menu.

---

## 6. Owner & Admin Controls (`BitHealer599635`)
* **Permanent Operator & `[👑Owner]` Role:** Pre-registered via XUID (`2535430875181596`) with a yellow `[👑Owner]` badge that can be toggled to **Animated Rainbow** inside `[Admin] Control Panel`.
* **`[Admin] Control Panel` (Compass Menu):**
  * Move `Shop_Merchant` NPC here (automatically removes old NPCs so no duplicates spawn)
  * Toggle Rainbow `[👑Owner]` Role
  * Trigger 25% Flash Discount (10m) or +30% Price Hike (10m)
  * Heal & Feed Everyone
  * Give Self `+$10,000`
  * Reroll New All-Biomes World
