# Six-Feet-Under-Leveled
Game Design Document &amp; architecture roadmap for Six Feet Under Leveled — a 3D open-world medieval fantasy action RPG by Inner Compass Interactive.


# ⚔️ Six Feet Under Leveled — Game Design Document
**Studio:** Inner Compass Interactive  
**Lead Developer:** Brandon Merrell  
**Engine & Stack:** Unreal Engine 5 (C++ / Blueprints)  
**Target Platform:** PC (Windows — Steam)  

---

## 📖 Overview

### Theme / Setting / Genre
*Six Feet Under Leveled* is a compact, third-person open-world medieval fantasy action RPG evolved directly from a custom-built Python text-based RPG. Set in the broken world of **Haelstrom**, players start at Level 1 in the walled hub city of **Mallow Wind** (*"The Fourfold City"*)—the last surviving city—and venture out through its four gates into surrounding wildlands to complete Adventurers Guild contracts, slay monsters, level up to Level 10, and defeat the boss threatening the realm.

### Core Gameplay Mechanics (Brief)
* **WoW-Inspired Class & Resource Combat:** Real-time third-person combat featuring three distinct classes—**Warrior** (Rage), **Mage** (Mana), and **Rogue** (Energy)—with basic attacks and a hotbar of active cooldown abilities.
* **Level-Gated Skill Unlocks (Levels 1–10):** Leveling from 1 to 10 scales core stats and unlocks signature class abilities at **Level 3**, **Level 6**, and **Level 9**.
* **Fourfold Hub-and-Spoke Open World:** Mallow Wind acts as the central safe hub with North, East, South, and West gates opening directly into **Frostfang Mountains**, **Whisperwood Forest**, **The Lanternfen**, and **The Shattered Crown Ruins** with *Breath of the Wild*-style freedom.
* **Adventurers Guild Questing & JSON Persistence:** Contracts from the Adventurers Guild quest board, district merchants, day/night cycles, random events, and JSON save states.

### Targeted Platforms
* **PC (Windows — Steam):** Primary target platform built in Unreal Engine 5.
* **Steam Deck / Linux:** Secondary handheld target via controller-friendly UI scaling and Steam Proton.

### Monetization Model
* **Model:** Premium One-Time Purchase (Buy-to-Play on Steam).
* **Player-First Commitment:** Strictly **zero microtransactions, zero battle passes, zero randomized loot boxes, and zero pay-to-win mechanics**.

### Influences
* **World of Warcraft:** Drives class resource mechanics (**Rage**, **Mana**, **Energy**), hotbar cooldown rotations, cast times, buffs, and damage-over-time effects (bleed, burn, poison).
* **The Legend of Zelda: Breath of the Wild:** Inspires unrestricted "go anywhere" open-world exploration outside Mallow Wind's four gates without artificial invisible walls.
* **Legend of the Red Dragon (LORD) & Classic Text RPGs:** Carries forward the focused, addictive loop of the original Python RPG—starting at Level 1 in town, taking guild contracts, upgrading gear, and climbing toward a decisive boss fight.
* **Dungeons & Dragons:** Provides light medieval fantasy world-building flavor and classic adventurer guild archetypes.

---

## 🎯 The Elevator Pitch
*Six Feet Under Leveled* is a compact, 3D open-world medieval fantasy action RPG—evolved from a custom Python RPG—where you start at Level 1 in the walled hub city of Mallow Wind and roam freely across a broken world using *World of Warcraft*-style class combat to reach Level 10 and defeat the boss threatening humanity’s last stronghold.

---

## 🗺️ World & Map Concept: Mallow Wind ("The Fourfold City")
![Mallow Wind and Surrounding Regions]

* **Central Hub — Mallow Wind:** Bisected by a north-south river with the **Adventurers Guild and Pub** at the center, surrounded by the **Iron District** (Grand Smithy), **Trade District** (Market), **Magic District** (Arcane Tower), and **Alchemy District** (Herbalist & Alchemy Shop).
* **Four Cardinal Wild Regions:**
  * **North Gate:** Frostfang Mountains
  * **East Gate:** Whisperwood Forest
  * **South Gate:** The Lanternfen
  * **West Gate:** The Shattered Crown Ruins

---

## ⭐ What Sets This Project Apart?
* **Fourfold Hub-and-Spoke World Design:** Intuitive four-district city hub feeding directly into four distinct surrounding biomes.
* **WoW-Style Class Depth in a Focused Single-Player Loop:** Distinct class resources (**Rage**, **Mana**, **Energy**) and level-gated skill unlocks at Levels 3, 6, and 9.
* **Tight Level 1–10 Progression:** Every level-up carries weight with zero 100-hour filler grind.
* **True "Go Anywhere" Exploration:** No invisible walls or forced linear quest rails outside the city gates.
* **Zero Predatory Monetization:** A complete, self-contained indie RPG with no cash shops or loot boxes.

---

## 🚧 Sections In Progress (To Be Expanded)
- [ ] **Core Gameplay Mechanics (Detailed):** Full breakdown of Level 3, 6, and 9 class skill trees (Warrior, Mage, Rogue) and combat flow.
- [ ] **Story & Dialogue Flow:** Full Haelstrom lore, main boss arc, and NPC/enemy dialogue systems.
- [ ] **Assets Needed:** 2D UI/heightmaps, 3D character/environment kits, audio lists, C++/Blueprint architecture, and animations.
- [ ] **Development Schedule:** Phase-by-phase production milestones toward Steam release.
