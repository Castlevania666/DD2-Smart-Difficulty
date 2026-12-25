# Smart Difficulty — Dragon's Dogma 2 Modular Difficulty Overhaul (REFramework Mod)

<p align="center">
  <img src="media/cover.png" alt="Smart Difficulty — Dragon's Dogma 2 Modular Difficulty Overhaul" width="100%" />
</p>

**Smart Difficulty (v1.4.8)** is a modular difficulty overhaul for **Dragon's Dogma 2** powered by **REFramework** that keeps combat dangerous as your Arisen grows stronger, without replacing the game's core combat system.

All features are optional and configurable in the **REFramework > Smart Difficulty** menu. Settings are saved automatically.

**Download:** Grab `Smart_Difficulty_1.4.8_Fluffy.7z` and verify integrity with `MANIFEST_v1.4.8_SHA256.json` in the **Releases → `v1.4.8`** section.

---

<p align="center">
  <img src="media/quick_guide.png" alt="Smart Difficulty Quick Guide & Bestiary Compatibility Reference" width="85%" />
</p>

---

## Core Features

### 1. Dynamic Enemy Health
- **Dynamic minimum HP scaling:** Smart HP uses its own nonlinear, Arisen-level-based formula to establish minimum health thresholds: **2× for normal enemies, 40× for minibosses, 80× for bosses, and 76× for Golems**, with natural variation among regular enemies. Only enemies falling below their calculated threshold receive additional HP. Those already offering a sufficient challenge remain unchanged. The goal is to make weaker enemies meaningful opponents, not turn everything into a damage sponge.
- **Vanilla mechanics preserved:** Native boss health bars remain intact, existing wounds are respected, and passive wildlife retains vanilla HP.

### 2. Smart Damage & Armor
- **Progressive minimum enemy damage:** **5–10% for normal enemies and 10–20% for bosses**, based on Arisen level, with stronger head hits.
- Physical and magical defenses mitigate damage floors by up to **64%**. Native hits above the minimum retain their original strength; grabs and multi-hit spells receive dedicated handling.

### 3. Boss Physical Impacts & Knockdown
- Large monsters have believable physical presence: falling bodies, stomps, violent turns, swipes, and evasive movements can stagger nearby characters when the native game does not already react.
- One **3-position control under Knockdown:** **0 - Off | 1 - Falls Only | 2 - Realistic Physics**. Actual boss falls can also cause contact damage; native knockdowns and reactions always take priority.
- **DISCLAIMER:** *You will definitely notice the difference with `2`, be sure you are ready for relentless & unforgiving boss fights.*

### 4. Smart Aggression, Defense & Bestiary AI Delegation
- Alpha, Veteran, and Grunt roles, coordinated packs, adaptive defenses, and knockdown resistance. Boss Rage and Exhaustion states add pressure without constant AI rewrites.
- **Standard Smart Aggression** works without Bestiary, retaining Smart Difficulty's native AI aggression mechanics and boss state handling.
- **Smart Aggression + Bestiary** is an optional separate mode: Smart Difficulty retains its difficulty mechanics while Bestiary controls its own enemy AI and movesets, avoiding overlapping behavior modifications.

> **Bestiary is a separate mod and is NOT included.** Download and install it separately: [Bestiary on Nexus Mods](https://www.nexusmods.com/dragonsdogma2/mods/1196).  
> **Special thanks to the Bestiary authors for their excellent work.** If you enjoy their mod, please visit their page and give them an endorsement!

### 5. Smart Pawn Defense
- Pawns make better defensive choices: exhausted Pawns retreat, Fighters and Warriors guard more readily, and ranged vocations favor evasive movement.

### 6. Smart Progression
- Logarithmic EXP/DCP scaling based on enemy deduced level: full rewards for appropriate challenges, reduced farming rewards when overleveled, and a **25% minimum reward for bosses and minibosses**. Quest EXP is doubled; rental Pawns are untouched.

### 7. Smart Debilitations
- Status buildup responds to level differences. Stronger enemies apply conditions faster, formidable bosses remain dangerous, and civilian/quest NPCs are unaffected.

### 8. Smart Consumables
- Timed item use prevents instant potion spam. Food grants additional **10-minute HP or stamina buffs** outside combat, while medicines retain their original effects. Active bonuses are displayed on the HUD.

### 9. Smart Camp Supplies
- Camping requires **80 ration points** from party inventories or storage. The planner uses low-value food first, consumes reserved supplies only when you rest, and refunds them if you abandon camp.
- You may choose between **warehouse supplies with inventory fallback** OR **inventory only**, meant for a full survival experience.

### 10. Smart Hidden Healthbar
- Allows you to hide enemy health bars for an old-school RPG feel and a more immersive, realistic experience (`0` = normal HUD, `1` = hides enemy HP bars, `2` = hides enemy HP bars + bosses show only their remaining diamonds).

---

## Latest Changelog (`v1.4.8`)
- **Smart Healthbar (new, `0–2`):** `0` = normal HUD, `1` = hides enemy HP bars for a more RPG feel, `2` = same plus bosses show only their remaining diamonds (HP bar hidden).
- **Boss & Miniboss Defense:** Bosses and minibosses now gain scaled DEF/MDEF (up to `500`) following the level curve, without affecting their existing Bestiary damage modifiers.

---

## Requirements
- **REFramework** for *Dragon's Dogma 2* — **required.**
- **Bestiary - Aggressive Enemies and Variants** *(optional)* — NOT included; only needed if you choose **Smart Aggression + Bestiary** AI delegation.

---

## Installation

### Fluffy Mod Manager (Recommended)
1. Download `Smart_Difficulty_1.4.8_Fluffy.7z` from **Releases → `v1.4.8`**.
2. Drop it into your Fluffy Mod Manager `Games/DragonsDogma2/Mods/` folder, disable any previous version, and enable **Smart Difficulty**.
3. Launch *Dragon's Dogma 2*.

### Manual Installation
Extract the included `reframework/` folder directly into your *Dragon's Dogma 2* directory beside `DD2.exe`, then restart the game after installing or updating.

---

## My Other Mods for Dragon's Dogma 2
- **[Quest Marker (Side Quest Map Markers)](https://github.com/Castlevania666/DD2-Quest-Marker)** — Dynamic map markers for undiscovered and available side quests.
- **[Rift's Promise — Main Pawn Romance & Narrative Expansion](https://github.com/Castlevania666/DD2-Rifts-Promise)** — Dynamic Main Pawn affinity, multi-chapter branching romance/friendship questline, 41 moral reflections, and Standalone Pawn Chronicle (`F7`).

---

## Permissions & License

**Copyright © 2026 Castlevania666 — All Rights Reserved.**

- Uploading, mirroring, or redistributing these files elsewhere is **not permitted** under any circumstances.
- Modification, conversions, code/asset reuse, commercial use, Donation Points, AI training/modification, and forks/parallel versions require **explicit prior written permission**.
- See [`LICENSE`](LICENSE) for full terms.
