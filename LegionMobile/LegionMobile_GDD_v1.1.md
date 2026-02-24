# Legion Mobile
## Game Design Document — v1.1

*A mobile tower defense game built on the Nexus Arena engine, inspired by the original Legion TD map by Lisk (WC3, v1.60c).*

**Whatwapp Entertainment S.r.l. — February 2026**

| Version | Changes |
|---------|---------|
| v0.1 | Initial draft with [TBD] placeholders |
| v0.2 | Full MVP design — all stats, economy, waves, King defined |
| v0.3 | Fighter stats updated from WC3 Legion TD Mega v3.41 Paladin reference. Sell value confirmed at 50%. Sell button added to fighter info panel. |
| v0.4 | Wave stats replaced with real data from WC3 Legion TD Mega v3.41 (levels 1–10). Fighter info panel simplified to name + sell button only, no overlay dim. |
| v0.5 | Added Appendix A (all 31 waves), Appendix B (all 16 races, every tower and upgrade with full stats), Appendix C (all 24 send units). Full reference data preserved for post-MVP development. |
| v0.6 | MVP send unit replaced: Shellback removed, Militia added (10 Lumber cost, +1 income bonus, stats from WC3 reference). Income rule updated to per-unit bonus rather than per-20-Lumber formula. |
| v0.7 | King HP corrected to 2000. Boss (Wave 10) bounty set to 100 Gold. Wisp lumber rate confirmed as 5 lumber per interval (no return trip). Send income rule corrected to +1 Gold per Militia sent (not per 20 Lumber). Added Appendix D: WC3 Engine Reference Stats. |
| v0.8 | Phase timing clarified: build phase = 10 seconds, combat phase ends when all creeps are dead or King dies. Leaked unit behavior defined: leaked units fight the King directly until one side dies. Wisp interval confirmed at 8 seconds (WC3 original; Reforged patched to 7s). Lumber cycle starts at game start and completes on schedule regardless of wave state. Build grid dimensions removed (technical, not design). |
| v0.9 | Victory/defeat popup defined. No tutorial. No audio in MVP. Fighter placement rules clarified: no move ability, fighters stay until sold. Wave 5 flying rule formalized. |
| v1.0 | Starting Gold set to 100. Gold income source confirmed: creep kill bounty and send income only — no base income per wave. Fighter combat behavior clarified: during combat phase fighters act as full units and may move to engage enemies; player has no control during combat. |
| v1.1 | No race selection screen — game auto-starts as Paladin (Human). Starting worker added: 1 free, untargetable, cannot die. Enemy/Ally lane view removed from MVP scope. Navigation bar reduced to 3 tabs. |

---

## Table of Contents

1. [Overview](#1-overview)
2. [Reference: Original Legion TD](#2-reference-original-legion-td)
3. [MVP Scope](#3-mvp-scope)
4. [Screen Layout & Navigation](#4-screen-layout--navigation)
5. [Views](#5-views)
6. [Economy](#6-economy)
7. [Wave Structure](#7-wave-structure)
8. [Fighters](#8-fighters)
9. [The King](#9-the-king)
10. [Wisps & Lumber](#10-wisps--lumber)
11. [Send System](#11-send-system)
12. [Supply System](#12-supply-system)
13. [Nexus Arena Engine Configuration](#13-nexus-arena-engine-configuration)

**Appendices**
- [Appendix A — All 31 Waves](#appendix-a--all-31-waves-wc3-legion-td-mega-v341)
- [Appendix B — All 16 Races](#appendix-b--races-reference-wc3-legion-td-mega-v341)
- [Appendix C — Send Units Reference](#appendix-c--send-units-reference-wc3-legion-td-mega-v341)
- [Appendix D — WC3 Engine Reference Stats](#appendix-d--wc3-engine-reference-stats)

---

## 1. Overview

Legion Mobile is a mobile tower defense game in the tradition of the original WC3 custom map Legion TD. Players build a formation of fighters in their lane to stop waves of creeps from reaching the King. Creeps that break through — called **leaks** — are teleported to the King area and fight him directly. The goal is to survive all 10 waves without the King dying.

**Core loop:**

1. Build phase (10 seconds) — place fighters in your lane using Gold
2. Combat phase — fighters animate and fight the incoming wave; ends when all creeps are dead or the King dies
3. Economy phase — earn Gold from kill bounty and send income; Lumber continues to tick from Wisps throughout all phases
4. Repeat — spend Gold on fighters, Wisps, and supply upgrades; spend Lumber on sends and King upgrades

---

## 2. Reference: Original Legion TD

The original Legion TD map (by Lisk, WC3 v1.60c) is the primary mechanical reference. Key mechanics preserved in Legion Mobile:

| Mechanic | Original | Legion Mobile |
|----------|----------|---------------|
| Two-resource economy | Gold + Lumber | Gold + Lumber |
| Fighters as buildings | Placed as buildings, animate on wave start | Same |
| Wisps harvest lumber | Passive per-round income | Same |
| King shared by team | Yes | Yes |
| King upgrades | Attack, HP, Regeneration | Attack, Armor, HP Regen |
| Send system | Spend lumber to attack enemy King | Same |
| Wave structure | 30 waves | 10 waves (MVP) |
| Supply system | Farm buildings provide food | Button upgrade, no buildings |

**Key departures from original:**

- The King is not physically connected to the player lane. Leaked units are teleported from the bottom of the lane to the King area.
- Supply is upgraded via a button purchase, not by building farms.
- No unit upgrades in MVP — one unit per tier.
- Single send unit in MVP.

---

## 3. MVP Scope

| Parameter | Value |
|-----------|-------|
| Player count | 1 (single player) |
| Wave count | 10 |
| Boss wave | Wave 10 (Ironlord) |
| Races | 1 (Human / Paladin — auto-selected, no race selection screen) |
| Fighters | 3 (one per tier, no upgrades) |
| Send units | 1 |
| Multiplayer | Not active in MVP |
| King abilities | None in MVP |
| Flying units | None in MVP |

---

## 4. Screen Layout & Navigation

### Structure

Every screen shares two persistent elements:

- **Meta Bar** — pinned at the top. Always visible regardless of active view.
- **Navigation Bar** — pinned at the bottom. Three tabs to switch between views.

### Meta Bar

| Element | Description |
|---------|-------------|
| Gold balance | Current Gold resource count |
| Lumber balance | Current Lumber resource count |
| Wave indicator | Current wave / total waves (e.g. Wave 3 / 10) |
| Timer | Time elapsed in current session |
| Menu button | Opens settings / pause menu |

### Navigation Bar

| Tab | Icon | View |
|-----|------|------|
| Lane | 🏰 | Player Lane |
| Base | 🌲 | Player Base |
| King | 👑 | King |

---

## 5. Views

### 5.1 Player Lane

The primary gameplay view. Shown by default.

**Layout:**
- Top: Spawn bar — visual indicator showing where creeps enter
- Middle: Build grid — 6 columns × 7 rows of placeable cells
- Left edge: Single column of trees (decorative border)
- Right edge: Single column of trees (decorative border)
- Bottom strip: Leak indicator — shows units leaked this wave and King HP lost

**Build grid:**
- 6 columns wide, 7 rows deep
- Each cell can hold one fighter
- Tap empty cell → opens fighter purchase/placement menu
- Tap occupied cell → opens fighter info panel showing stats and a **Sell button** (returns 50% of Gold cost)

### 5.2 Player Base

The economy and spending view. Four sections stacked vertically:

#### Wisps & Supply
- Shows all currently owned Wisps
- Displays current lumber income rate
- **Buy Wisp** button — costs 50 Gold, adds one Wisp, increases lumber income
- **Upgrade Supply** button — costs 50 Gold, increases food cap by 5

#### Send Units
- Grid of sendable unit cards
- Each card shows: unit icon, unit name, lumber cost
- Affordable cards highlighted; unaffordable cards dimmed
- Tap to send unit toward the enemy King
- No target selection in MVP

#### King Upgrades
- Three upgrade buttons: Attack, Armor, HP Regen
- Each shows current level (max 10) and lumber cost (100 Lumber per level)
- Upgrades are permanent

### 5.3 King View

Displays the shared King and his current state.

**Elements:**
- King character portrait
- HP bar with current / maximum values
- Current upgrade levels: Attack, Armor, HP Regen
- Control status bar — shows which teammate currently has control
- No abilities in MVP

---

## 6. Economy

### Resources

| Resource | Earned By | Spent On |
|----------|-----------|----------|
| Gold | Kill bounty, send income | Fighters, Wisps, supply upgrades |
| Lumber | Wisp harvest (5 lumber per interval per Wisp; no return trip needed) | Send units, King upgrades |

### Starting Resources

| Resource | Starting Amount |
|----------|----------------|
| Gold | 50 |
| Lumber | 10 |

### Gold Income

- **Kill bounty** — 1 Gold per creep killed by the player's fighters
- **Send income** — each Militia sent permanently increases Gold income by +1 Gold per wave
- **No round-end bonus** — there is no fixed Gold bonus at the end of each wave

### Lumber Income

- Each Wisp harvests Lumber per round at the Nexus Arena engine default rate
- Players start with 1 Wisp
- Additional Wisps purchased for 50 Gold each

### Starting Configuration

| Parameter | Value |
|-----------|-------|
| Starting Gold | 100 |
| Starting Lumber | 10 |
| Starting Wisps | 1 |
| Starting Worker | 1 (free, untargetable, cannot die) |
| Starting supply cap | 10 |

---

## 7. Wave Structure

### Build Phase

- Duration: **10 seconds** before each wave
- Player can place and sell fighters
- No building or selling during combat phase
- Selling a fighter during the build phase returns 50% of its Gold cost immediately

### Combat Phase

- Begins immediately after the build phase countdown ends
- Fighters animate and engage the incoming wave of creeps
- Ends when **all creeps are dead** (wave cleared) or the **King dies** (defeat)
- No fixed time limit — duration depends on fighter performance and wave strength

### Leak Mechanic

- Creeps that reach the end of the lane are teleported to the King area
- Leaked units fight the King directly as combat units — they attack the King and the King attacks them
- Combat continues until either the leaked unit dies or the King's HP reaches 0
- Leaked units are not cleaned up between waves — if the King survives, any remaining leaked units persist into the next build phase

### Wave Table

Stats sourced from WC3 Legion TD Mega v3.41 (levels 1–10). Creep names are original to Legion Mobile MVP.

| Wave | Creep Name | Original Reference | Count | HP | Armor Type | Damage | Atk Type | Atk Speed | Move | Notes |
|------|-----------|-------------------|-------|----|------------|--------|----------|-----------|------|-------|
| 1 | Shellback | Crab | 36 | 34 | Unarmored | 3–4 | Piercing | 1.25 | Slow | Melee |
| 2 | Tidecrawler | Murloc | 45 | 40 | Unarmored | 3–5 | Normal | 1.0 | Medium | Melee |
| 3 | Dustfang | Scorpion | 40 | 63 | Medium | 7–9 | Normal | 1.10 | Medium | Melee. Big HP jump from W2 |
| 4 | Spinehog | Quillbeast | 45 | 75 | Heavy | 4–7 | Piercing | 0.9 | Medium | **Ranged** |
| 5 | Skytalon | Hawk | 36 | 115 | Light | 8–10 | Magic | 0.8 | Medium | **Flying**. Magic dmg shreds heavy armor |
| 6 | Stonebound | Rock Golem | 36 | 138 | Fortified | 19–20 | Siege | 1.3 | **Slow** | Melee. Slow & large model, bugs easily |
| 7 | Thornwalker | Satyr | 30 | 213 | Light | 25–27 | Piercing | 1.2 | **Fast** | Melee. Aggressive, hard wave |
| 8 | Ashpriest | Acolyte | 36 | 178 | Medium | 13–17 | Magic | 1.0 | Medium | **Ranged** |
| 9 | Blightborn | Zombie | 45 | 210 | Heavy | 22–24 | Normal | 1.1 | Slow | Melee. Large count |
| 10 | Ironlord | Velen (boss) | **3** | 3000 | Light | 153–189 | Chaos | 0.7 | Slow | **Boss**. Melee. 1 base armor |

### Creep Bounty

| Wave | Bounty per Creep |
|------|-----------------|
| 1–9 | 1 Gold |
| 10 (boss) | 100 Gold (Ironlord boss bounty) |

### MVP Notes on Wave Stats

- Stats are taken directly from the WC3 reference; exact values may be tuned during playtesting against our fighter stats
- Wave 5 (Skytalon) is **flying** — in MVP, flying units are treated as ground units. All fighters engage them normally. The air unit mechanic (requiring ranged or anti-air fighters) is post-MVP.
- Wave 10 (Ironlord) count of 3 and HP of 3000 are from the original boss; these will need balancing against our 10-wave economy before implementation

### Leak Mechanic

See **Section 7 — Leak Mechanic** for full behavior. Summary: leaked units are teleported to the King area and fight the King directly as combat units. Leak count and King HP displayed in the Leak Indicator strip on the Player Lane view.

### Win / Lose Conditions

| Condition | Result |
|-----------|--------|
| Player survives wave 10 | Victory |
| King HP reaches 0 | Defeat |

### Victory / Defeat Popup

On either outcome, a modal popup is displayed over the game view:

- **Victory**: popup displays "Victory"
- **Defeat**: popup displays "Defeat"
- Both popups contain a single **OK** button
- Pressing OK closes the popup and returns to the pre-game state

No stats, no replay, no score screen in MVP.

---

## 8. Fighters

### Overview

- Placed on the build grid during the build phase
- One fighter per cell
- Fighters have no move ability — once placed, they remain in their cell permanently unless sold
- During the combat phase, fighters behave as full engine units: they animate, may move to engage nearby enemies, and fight autonomously. The player has no control over fighters during combat.
- Animate as combat units when the wave begins
- Surviving fighters are fully restored after each wave
- Can be sold at any time during the build phase for **50% of their Gold cost** (confirmed from original Legion TD)
- Each fighter costs Gold and consumes food supply
- No unit upgrades in MVP

### Human Race — Fighter Roster

#### Conscript (Tier 1)

*Reference: Paladin builder Peasant → Militia (WC3 Legion TD Mega v3.41)*
*Peasant: 75 LHP, 6–9 NDMG, 1.0 AS. Militia (upgrade): 535 MHP, 50–54 NDMG, 1.0 AS.*
*Conscript is the entry-level fighter — cheap, melee, low stats. Scaled to MVP economy.*

| Field | Value |
|-------|-------|
| Gold Cost | 10 |
| Sell Value | 5 Gold (50%) |
| Food Cost | 1 |
| HP | 75 |
| Damage | 6–9 |
| Attack Type | Normal |
| Attack Speed | 1.0 |
| Attack Range | 0 (melee) |
| Armor Value | 0 |
| Armor Type | Medium |
| Move Speed | 1 |
| Mana Capacity | 0 |
| Mana Regen | 0 |
| Ability | None |

#### Ranger (Tier 2)

*Reference: Paladin builder Archer → Elite Archer (WC3 Legion TD Mega v3.41)*
*Archer: 130 LHP, 12–13 PDMG, 0.52 AS. Elite Archer (upgrade): 650 LHP, 12–13 PDMG, 0.55 AS + Multishot x5.*
*Ranger is a ranged damage dealer. Faster attack speed than Conscript but lower HP. Light armor type makes it more vulnerable to Piercing damage.*

| Field | Value |
|-------|-------|
| Gold Cost | 20 |
| Sell Value | 10 Gold (50%) |
| Food Cost | 1 |
| HP | 130 |
| Damage | 12–13 |
| Attack Type | Piercing |
| Attack Speed | 0.52 |
| Attack Range | 2 |
| Armor Value | 0 |
| Armor Type | Light |
| Move Speed | 1 |
| Mana Capacity | 0 |
| Mana Regen | 0 |
| Ability | None |

#### Shieldbearer (Tier 3)

*Reference: Paladin builder Footman → Guard (WC3 Legion TD Mega v3.41)*
*Footman: 385 MHP, 55–59 NDMG, 1.5 AS. Guard (upgrade): 1150 MHP, 60–66 NDMG, 0.6 AS.*
*Shieldbearer is the front-line tank. High HP and Medium armor for durability. Slower attack speed, designed to absorb damage while Rangers deal damage from behind.*

| Field | Value |
|-------|-------|
| Gold Cost | 20 |
| Sell Value | 10 Gold (50%) |
| Food Cost | 2 |
| HP | 385 |
| Damage | 55–59 |
| Attack Type | Normal |
| Attack Speed | 1.5 |
| Attack Range | 0 (melee) |
| Armor Value | 0 |
| Armor Type | Medium |
| Move Speed | 1 |
| Mana Capacity | 0 |
| Mana Regen | 0 |
| Ability | None |

---

## 9. The King

The King is a stationary shared unit who acts as the team's win condition. If the King dies, the game is lost. The King does not generate Gold when killing leaked units — he is not owned by any player.

### Base Stats

| Field | Value |
|-------|-------|
| HP | 2000 |
| Damage | 50–60 |
| Attack Type | Normal |
| Attack Speed | 1.0 |
| Attack Range | 2 |
| Armor Value | 10 |
| Armor Type | Normal |
| Move Speed | 0 (stationary) |
| Mana Capacity | 100 |
| Mana Regen | 5 |
| Abilities | None in MVP |

### King Upgrades

Purchased in the Player Base view with Lumber. All upgrades cost 100 Lumber per level. Maximum level 10 per upgrade type.

| Upgrade | Effect per Level | Max Level |
|---------|-----------------|-----------|
| Attack | +10 to min and max damage | 10 |
| Armor | +1 armor | 10 |
| HP Regen | +1 HP regenerated per second | 10 |

### King Control (Multiplayer — Post-MVP)

- Any teammate can take control of the King
- Minimum hold time before another player can take control: 5 seconds

---

## 10. Wisps & Lumber

- Wisps are passive units that harvest Lumber continuously throughout the game
- Purchased with Gold (50 Gold per Wisp)
- Players start with 1 Wisp
- Lumber harvest rate per Wisp: **5 lumber per 8 seconds** (WC3 original; Reforged reduced this to 7s — we use 8s as the reference baseline)
- The lumber cycle begins at game start and runs independently of wave state — it does not pause or reset between build and combat phases; each 8-second tick completes on its natural schedule
- No physical position in the lane — displayed as a count in the Player Base view
- Wisps consume 1 food supply each

---

## 11. Send System

Sends are offensive units purchased with Lumber that walk toward the enemy King.

### MVP Send Roster

| Unit | Reference Name | Lumber Cost | Income Bonus | HP | Armor | Damage | Atk Type | AS | Notes |
|------|---------------|-------------|--------------|-----|-------|--------|----------|----|-------|
| Militia | Militia (WC3) | 10 | +1 | 50 | Light | 5–5 | Normal | 1.0 | Slow melee |

### Send Rules

- Purchased from the Player Base view
- Lumber deducted on purchase
- Unit immediately begins walking toward the opponent's King
- No target selection in MVP
- Send units have food cost 0 — they do not consume supply
- Each send permanently increases the player's Gold income by the unit's Income Bonus value

---

## 12. Supply System

Supply is a capacity system that limits how many units a player can own simultaneously.

### Rules

- **Supply capacity** = sum of all purchased supply upgrades
- **Supply used** = sum of food cost of all currently living units
- A new unit can only be placed if: supply used + new unit food cost ≤ supply capacity
- When a unit dies its food is freed immediately
- Send units have food cost 0 and never consume supply
- Wisps consume 1 food each

### Starting Values

| Parameter | Value |
|-----------|-------|
| Starting supply cap | 10 |
| Supply upgrade cost | 50 Gold |
| Supply per upgrade | +5 food cap |
| Maximum supply cap | 100 |

---

## 13. Nexus Arena Engine Configuration

> Engine terms are in *italics*. Game-specific terms are in plain text.

### Layer 2 — Session Configuration

| Parameter | Value |
|-----------|-------|
| *Resource Types* | Gold, Lumber |
| *Player Count* | 1 (MVP) |
| *Team Count* | 1 (MVP) |
| *Supply* | Active — capacity-based, upgraded via button |
| *Race* | Human / Paladin — auto-selected, no selection screen |
| *Starting Gold* | 100 |
| *Starting Lumber* | 10 |
| *Starting Supply Cap* | 10 |
| *Starting Wisps* | 1 (free) |
| *Starting Worker* | 1 (free, untargetable, cannot die) |

### Layer 3 — Data Definitions

| Game Concept | Nexus Arena Type | Sub-type |
|-------------|-----------------|----------|
| Fighter | *Unit Type* | Building |
| Creep | *Unit Type* | Standard, Neutral Aggressive |
| King | *Unit Type* | Hero |
| Wisp | *Unit Type* | Standard |
| Send unit | *Unit Type* | Standard, owned by sending player |
| King upgrade | *Upgrade* | Permanent, applies to King *Unit Type* |

### Layer 4 — Rule System

| Behavior | Trigger Type |
|----------|-------------|
| Wave spawning | *Timer Event* → create 20 creep *Unit Types* at spawn point |
| Build / combat phase switching | *Timer Event* → 10-second build phase, then combat begins; combat ends on last creep death or King death |
| Gold income (kill bounty) | *Unit Dies Event* → add 1 Gold to owning player |
| Send income | *Player Action* → per Militia sent, +1 permanent Gold income per wave |
| Lumber income | *Timer Event* → add Lumber per Wisp count at Nexus default rate |
| Leak detection | *Region Event* → unit enters King region → teleport + damage King |
| Send unit dispatch | *Player Action* → create Militia *Unit Type*, order toward enemy King |
| King upgrade purchase | *Player Action* → deduct 100 Lumber, apply *Upgrade* to King |
| Supply upgrade purchase | *Player Action* → deduct 50 Gold, increase supply cap by 5 |
| Wisp purchase | *Player Action* → deduct 50 Gold, increment Wisp count |
| Win condition | *Last Creep Dies on Wave 10* → show Victory popup |
| Lose condition | *Unit Dies Event* → King dies → show Defeat popup |

### Layer 5 — Engine Utilities

| Utility | Purpose |
|---------|---------|
| *Timer* | Build phase countdown, wave spawning, periodic Lumber income |
| *Region* | Leak detection zone at base of lane, King area boundary |
| *Unit Group* | Track active creeps per wave for wave-clear detection |
| *Floating Text* | Damage numbers, Gold earned popups |


---

## Appendix A — Full Wave Reference (WC3 Legion TD Mega v3.41)

All 30 regular waves plus special level, sourced from the Legion TD Mega Book by HighestIncome (v3.41). These stats serve as the canonical reference for all future wave design beyond the 10-wave MVP. Creep count is in X3 mode (the standard online mode). Armor notation follows WC3 conventions: UHP=Unarmored, MHP=Medium, HHP=Heavy, LHP=Light, FHP=Fortified.

| Wave | Creep Name | Count | HP | Armor | Damage | Atk Type | Atk Speed | Notes |
|------|-----------|-------|----|-------|--------|----------|-----------|-------|
| 1 | Crab | 36 | 34 | Unarmored | 3–4 | Piercing | 1.25 | Slow melee |
| 2 | Murloc | 45 | 40 | Unarmored | 3–5 | Normal | 1.0 | Melee, faster than W1 |
| 3 | Scorpion | 40 | 63 | Medium | 7–9 | Normal | 1.10 | Melee, big HP jump from W2 |
| 4 | Quillbeast | 45 | 75 | Heavy | 4–7 | Piercing | 0.9 | Ranged, low damage |
| 5 | Hawk | 36 | 115 | Light | 8–10 | Magic | 0.8 | Flying, magic dmg shreds heavy armor |
| 6 | Rock Golem | 36 | 138 | Fortified | 19–20 | Siege | 1.3 | Melee, slow & large model, bugs often |
| 7 | Satyr | 30 | 213 | Light | 25–27 | Piercing | 1.2 | Melee, very fast, aggressive |
| 8 | Acolyte | 36 | 178 | Medium | 13–17 | Magic | 1.0 | Ranged |
| 9 | Zombie | 45 | 210 | Heavy | 22–24 | Normal | 1.1 | Melee, slow, large count |
| 10 | Velen (boss) | 3 | 3000 | Light | 153–189 | Chaos | 0.7 | Boss, melee, 1 base armor |
| 11 | Clockwerk Goblin | 54 | 230 | Fortified | 15–17 | Siege | 0.8 | Melee, very slow, easy wave |
| 12 | Siren | 45 | 241 | Medium | 16–18 | Piercing | 0.8 | Ranged, low damage |
| 13 | Couatl | 45 | 285 | Light | 30–33 | Magic | 1.0 | Flying melee, very fast and aggressive |
| 14 | Tuskarr Warrior | 24 | 640 | Medium | 82–86 | Normal | 1.20 | Melee, insane HP and damage |
| 15 | Centaur | 36 | 515 | Heavy | 74–84 | Normal | 1.5 | Melee, slow attack speed |
| 16 | Salamander | 40 | 347 | Light | 34–40 | Magic | 1.0 | Ranged, fast, high damage output from numbers |
| 17 | Flash Golem | 35 | 699 | Fortified | 84–88 | Siege | 1.2 | Melee, insane damage |
| 18 | Sludge Flinger | 45 | 780 | Medium | 47–54 | Magic | 0.9 | Melee, very slow, large model |
| 19 | Giant Spider | 36 | 930 | Light | 70–73 | Piercing | 0.8 | Melee, fast, high damage |
| 20 | Maccabeus (boss) | 3 | 7100 | Heavy | 186–221 | Chaos | 0.51 | Boss, splash attack bounces once |
| 21 | Hyppogryph | 36 | 949 | Light | 53–63 | Piercing | 0.6 | Flying |
| 22 | Mammoth | 48 | 850 | Fortified | 99–108 | Siege | 1.40 | Melee |
| 23 | Wildkin | 36 | 1450 | Heavy | 102–114 | Normal | 1.10 | Melee |
| 24 | Revenant | 35 | 1350 | Medium | 89–99 | Magic | 1.20 | Ranged |
| 25 | Succubus | 45 | 1580 | Light | 80–86 | Piercing | 0.7 | Extremely fast movement |
| 26 | Myrmidon | 36 | 1932 | Heavy | 161–171 | Normal | 1.20 | Melee |
| 27 | Doom Guard | 36 | 2159 | Medium | 121–129 | Normal | 0.85 | Melee |
| 28 | Juggernaut | 18 | 3700 | Fortified | 182–202 | Siege | 0.9 | Melee, low count but massive HP |
| 29 | Frost Wyrm | 30 | 2732 | Heavy | 210–230 | Magic | 1.20 | Flying |
| 30 | Grom'thar (boss) | 3 | 17055 | Fortified | 736–802 | Chaos | 0.45 | Boss, has Shockwave ability (100 dmg in line) |
| 31 (Legion Lords) | Legion Lord | 15 | 3070 | Unarmored | 248–269 | Chaos | 1.0 | 20 base armor, equivalent to ~5500 HP unit |

---

## Appendix B — Full Tower Reference (WC3 Legion TD Mega v3.41)

All 16 races with every tower, upgrade path, and stats. Source: Legion TD Mega Book by HighestIncome (v3.41). HP notation: LHP=Light armor, MHP=Medium armor, HHP=Heavy armor, FHP=Fortified armor, UHP=Unarmored. Damage notation: PDMG=Piercing, MDMG=Magic, NDMG=Normal, SDMG=Siege, CDMG=Chaos.

### Arctic Builder

| Tower | HP | Armor | Damage | Atk Type | AS | Range | Ability |
|-------|-----|-------|--------|----------|----|-------|---------|
| Tuskarr (T1) | 95 | Medium | 16–17 | Piercing | 1.40 | Melee | — |
| → Tuskarr Spearman | 280 | Medium | 16–17+12 | Piercing | 0.6 | Ranged | Ice Spear: slows move 60% |
| Frost Wolf (T2) | 200 | Medium | 21–22 | Normal | 1.5 | Melee | Bleeding: <30% HP deals 5 dmg/s, slows AS 25% |
| → Pandaren | 800 | Medium | 49–52 | Normal | 0.6 | Melee | Frost Nova: 100 spell dmg + 10 AOE + slow |
| Ice Troll (T3) | 335 | Medium | 36–37 | Magic | 0.9 | Ranged | Frost Shield aura: 4% melee dmg return |
| → Ice Troll Shaman | 850 | Medium | 51–53 | Magic | 0.5 | Ranged | Ice Shield aura: 8% melee dmg return; Cold Attack: slows 50% move / 15% AS |
| Polar Bear (T4) | 600 | Medium | 45–47 | Siege | 0.8 | Melee | Bash: 25% stun 1s +25 dmg; Frost Aura: slows move 40% |
| → Magnataur | 1330 | Medium | 115–118 | Siege | 1.1 | Melee | Frost Aura 60%; Critical: 100% chance ×1.4 dmg |
| Wandigoo (T5) | 750 | Heavy | 90–100 | Normal | 1.20 | Melee | Evasion 7% |
| → Ancient Wandigoo | 1770 | Heavy | 173–187 | Normal | 1.0 | Melee | Evasion 12% |
| Young Frost Dragon (T6) | 1360 | Unarmored | 140–145 | Magic | 1.2 | Ranged | Breath of Frost: 11 dmg + 5 dmg/s for 6s AOE |
| → Azure Dragon | 2195 | Unarmored | 232–247 | Magic | 1.6 | Ranged/Flying | Azure Armor: +3 armor + slows attackers; Azure Breath: splash + slow |

### Ghost Builder

| Tower | HP | Armor | Damage | Atk Type | AS | Range | Ability |
|-------|-----|-------|--------|----------|----|-------|---------|
| Specter (T1) | 52 | Unarmored | 4–5 | Magic | 0.33 | Ranged | 15% evasion |
| → Wraith | 230 | Unarmored | 14–20 | Magic | 0.33 | Ranged | Disturb: slows 20% move + AS |
| → Mercurial | 440 | Unarmored | 35–40 | Magic | 0.33 | Ranged | Traumatize: slows 30% move + 40% AS |
| Wanderer (T2) | 285 | Medium | 16–20 | Normal | 0.9 | Melee | — |
| → Soul of Hero | 835 | Medium | 67–71 | Normal | 1.0 | Melee | Change Stance: less HP, more dmg |
| → Soul of Villain | 530 | Light | 74–80 | Magic | 1.2 | Ranged | Corruption: –4 armor for 15s |
| Phantom (T3) | 475 | Light | 0 | — | — | Ranged | Silent Scream: 30 spell dmg to 3 nearby units |
| → Hell Raiser | 580 | Light | 0 | — | — | Ranged | Silent Scream: 55 dmg to 3 units |
| Outcast (T4) | 1040 | Heavy | 73–80 | Normal | 0.85 | Melee | — |
| → Forsaken One | 1705 | Heavy | 105–119 | Siege | 0.75 | Melee | Insanity: 25% chance +10 armor +20% dmg for 7s |
| Apparition (T5) | 665 | Medium | 118–130 | Piercing | 1.0 | Ranged | Sickness aura: –5% enemy dmg |
| → Gravekeeper | 1025 | Medium | 209–219 | Piercing | 1.1 | Ranged | Despair aura: –10% enemy dmg (stacks with Sickness) |
| Dark Priest (T6) | 690 | Unarmored | 100–121 | Magic | 0.82 | Ranged | Haunting: 45 dmg/s + –25% AS for 8s |
| → Meridian | 1000 | Unarmored | 196–224 | Magic | 1.0 | Ranged | Catastrophe: 90 dmg/s + –50% AS for 8s, explodes on death; Ghost Essence: mana absorbs dmg (1 mana = 1 dmg, 96% coverage) |

### Elf Builder

| Tower | HP | Armor | Damage | Atk Type | AS | Range | Ability |
|-------|-----|-------|--------|----------|----|-------|---------|
| Colt (T1) | 19 | Unarmored | 10–12 | Piercing | 1.1 | Melee | — |
| → Raider | 400 | Unarmored | 66–70 | Piercing | 1.1 | Ranged | — |
| Novice (T2) | 210 | Light | 18–20 | Normal | 1.0 | Melee | — |
| → Crusader | 770 | Heavy | 52–60 | Normal | 0.8 | Melee | — |
| Sentry (T3) | 350 | Medium | 16–24+20 | Piercing | 1.0 | Ranged | Magic Missile: +20 spell dmg per attack |
| → Nightsaber | 850 | Medium | 50–54 | Piercing | 0.8 | Ranged | Moon Glaive: attack bounces |
| Prisoner (T4) | 550 | Fortified | 41–47 | Chaos | 0.80 | Ranged | — |
| → Maverick | 920 | Medium | 95–101 | Chaos | 1.0 | Ranged | Mirage: creates illusion (50% dmg, takes 200%) |
| Druid (T5) | 815 | Unarmored | 76–84 | Magic | 1.0 | Ranged | Wrath of Nature: 100 spell dmg bounces ×5 |
| → Ascendant | 1450 | Unarmored | 111–121 | Magic | 0.8 | Ranged | Faerie Fire: –6 armor on target |
| → Sword Mage | 1850 | Medium | 120–130+60 | Magic | 0.9 | Melee | Enchant Fire: +60 dmg for wave duration |
| Moon Guard (T6) | 1350 | Heavy | 79–89 | Normal | 0.6 | Melee | Fan of Knives: 60 dmg to 5 nearby |
| → Warden | 2670 | Heavy | 70–80 | Normal | 0.5 | Melee | Coup de Grace: 10% evasion + 100% double dmg (effective 140–160) |

### Orc Builder

| Tower | HP | Armor | Damage | Atk Type | AS | Range | Ability |
|-------|-----|-------|--------|----------|----|-------|---------|
| Orc Warrior (T1) | 100 | Unarmored | 10–10 | Normal | 1.0 | Melee | — |
| → Blood Orc Warrior | 500 | Unarmored | 50–50 | Normal | 1.0 | Melee | Frenzy: +30% AS, drains 5 HP/s |
| → Wolverine | 1050 | Unarmored | 54–66 | Chaos | 0.6 | Melee | Finishing Blow: 5% chance to one-shot (3800–4200 crit); Berserk: +40/60/80% AS at 60/40/20% HP |
| Orc Warlock (T2) | 260 | Light | 42–46 | Magic | 1.5 | Ranged | Cripple: –10% target dmg for 2s |
| → Blood Orc Warlock | 660 | Light | 116–124 | Magic | 1.5 | Ranged | Corruption: –4 armor for 4s |
| Raider (T3) | 350 | Heavy | 24–37 | Normal | 1.0 | Melee | Summons Wolf (145 HHP; 14–17 Chaos; 1.35 AS) |
| → Blood Raider | 740 | Heavy | 72–96 | Normal | 1.3 | Melee | Summons Blood Wolf (470 HHP; 40–47 Chaos; 1.35 AS) |
| Young Witch Doctor (T4) | 400 | Light | 40–40 | Magic | 1.0 | Ranged | Healing Aura: +5 HP/s to all nearby towers |
| → Elder Witch Doctor | 1100 | Light | 106–114 | Magic | 1.0 | Ranged | Greater Healing Aura: +10 HP/s to all nearby towers |
| Wyvern (T5) | 700 | Medium | 82–98 | Piercing | 1.0 | Ranged | — |
| → Wind Raider | 1200 | Medium | 104–120 | Piercing | 0.8 | Ranged | — |
| Orc Warchief (T6) | 1400 | Heavy | 190–200 | Normal | 1.5 | Near-melee | Pulverize: 20% chance 30 dmg AOE (ground only) |
| → Thrall | 2500 | Fortified | 252–268 | Chaos | 1.0 | Near-melee | Storm Bolt: 300 spell dmg + 3s stun (reduced on bosses) |

### Demi-Human Builder

| Tower | HP | Armor | Damage | Atk Type | AS | Range | Ability |
|-------|-----|-------|--------|----------|----|-------|---------|
| Goblin Scientist (T1) | 95 | Light | 10–11 | Siege | 1.0 | Ranged | — |
| → Dwarven Engineer | 265 | Light | 21–27 | Siege | 1.0 | Ranged | Mortar: small splash on ground units |
| → Mutant | 1600 | Heavy | 209–220 | Siege | 1.3 | Ranged | Inject Steroids: costs 50 Lumber, +25% dmg +20% HP |
| Servant (T2) | 200 | Medium | 25–35 | Normal | 1.5 | Melee | — |
| → Slavemaster | 770 | Medium | 65–75 | Normal | 1.0 | Melee | Slave Trade: +3 Gold/round if alive, +2 per surviving Servant |
| Tribesman (T3) | 385 | Medium | 26–35 | Piercing | 1.0 | Ranged | Throw Net: immobilizes target |
| → Alpha Male | 900 | Medium | 56–67 | Piercing | 1.0 | Ranged | Throw Net + Fury: 20% chance +60% AS |
| Medicine Man (T4) | 450 | Light | 39–55 | Magic | 1.4 | Ranged | Healing Wave: 90 HP heal bounces ×4 (–25% each) |
| → Oracle | — | — | — | — | — | Ranged | Guardian Spirit: –33% dmg to adjacent towers at wave start |
| Harlot (T5) | 835 | Heavy | 100–108 | Piercing | 1.05 | Melee | — |
| → Mistress | 1580 | Heavy | 153–169 | Piercing | 1.05 | Melee | Seduce: 15% miss chance to enemies in small AOE for 7s |
| Minotaur (T6) | 1415 | Heavy | 128–152 | Normal | 1.20 | Melee | Tremor: 20 spell dmg + –10% move/AS in AOE for 4s (ground only) |
| → Bigfoot | 2465 | Heavy | 233–257 | Normal | 1.2 | Melee | Fissure: 75 spell dmg + 1s stun AOE |

### Undead Builder

| Tower | HP | Armor | Damage | Atk Type | AS | Range | Ability |
|-------|-----|-------|--------|----------|----|-------|---------|
| Acolyte (T1) | 100 | Medium | 8–9 | Magic | 0.8 | Ranged | — |
| → Revenant | 380 | Light | 28–32 | Magic | 0.6 | Ranged | — |
| Ghoul (T2) | 280 | Unarmored | 24–30 | Normal | 1.0 | Melee | — |
| → Frenzy Ghoul | 660 | Unarmored | 51–53 | Chaos | 0.8 | Melee | Life Steal: 15% dmg as HP |
| Meat Wagon (T3) | 265 | Fortified | 31–37 | Siege | 1.0 | Ranged | Small Splash (ground only) |
| → War Machine | 600 | Fortified | 92–106 | Siege | 1.0 | Ranged | Small Splash (ground only) |
| Necromancer (T4) | 300 | Light | 31–42 | Piercing | 1.1 | Ranged | Raise Dead: summons Fire Archer (100 LHP; 10–10 PDMG; 0.33 AS) |
| → Necrolyte | 750 | Light | 77–88 | Piercing | 1.10 | Ranged | Mass Dead: summons 3 Fire Archers |
| → Ghost | 1100 | Light | 105–115 | Piercing | 1.10 | Ranged | Heartstopper aura: –1% max HP/s from all nearby enemies |
| Zombie (T5) | 880 | Medium | 59–64 | Normal | 0.8 | Melee | Infectious Diseases: –5% enemy dmg (melee AOE) |
| → The Butcher | 1770 | Medium | 237–275 | Normal | 1.6 | Melee | Plague: –10% enemy dmg; Life Steal 10% |
| Guardian of Death (T6) | 1550 | Heavy | 121–143 | Normal | 1.2 | Near-melee | Circle Splash (ground) |
| → Death Dragon | 2600 | Heavy | 313–328 | Normal | 1.6 | Ranged/Flying | — |

### Mech Builder

| Tower | HP | Armor | Damage | Atk Type | AS | Range | Ability |
|-------|-----|-------|--------|----------|----|-------|---------|
| Peewee (T1) | 125 | Medium | 17–19 | Normal | 1.5 | Melee | — |
| → Veteran | 740 | Medium | 83–94 | Normal | 1.3 | Melee | — |
| Infantry (T2) | 160 | Light | 16–20 | Piercing | 0.6 | Long range | — |
| → Zeus | 450 | Light | 16–18 | Piercing | 0.25 | Long range | Power Surge: +50 dmg per 10 attacks (costs 10 mana) |
| → Pyro | 1005 | Heavy | 48–52 | Chaos | 0.52 | Short range | — |
| Captain (T3) | 585 | Medium | 60–72+5 | Normal | 1.5 | Melee | Leadership aura: +7% dmg to all nearby towers |
| → Admiral | 1235 | Medium | 153–173+20 | Normal | 1.7 | Melee | Superiority aura: +12% dmg to all towers (stacks with Leadership) |
| Tempest (T4) | 600 | Heavy | 30–44 | Siege | 0.6 | Ranged | — |
| → Leviathan | 1420 | Heavy | 265–305 | Siege | 2.1 | Ranged | Shrapnel: 40% chance +50 dmg to 3 nearby |
| Cyborg (T5) | 1035 | Heavy | 121–135 | Normal | 1.3 | Melee | — |
| → Krogoth | 2200 | Heavy | 156–164 | Normal | 0.9 | Melee | Vital Slice: 15% chance double dmg |
| Neotank (T6) | 1420 | Fortified | 143–159 | Siege | 0.9 | Ranged | — |
| → Doomsday Machine | 3015 | Fortified | 303–353 | Siege | 0.9 | Ranged | — |

### Goblin Builder

| Tower | HP | Armor | Damage | Atk Type | AS | Range | Ability |
|-------|-----|-------|--------|----------|----|-------|---------|
| Land Mine (T1) | 20 | Unarmored | 1–1 | Normal | 0.52 | — | Kaboom: suicide 30 dmg 200 AOE |
| → Medium Land Mine | — | — | — | — | — | — | Kaboom: 60 dmg 300 AOE |
| → Ultra Land Mine | — | — | — | — | — | — | Kaboom: 90 dmg 400 AOE |
| Geomancer (T2) | 200 | Medium | 15–17 | Normal | 0.8 | Melee | — |
| → Clockwreck | 770 | Fortified | 76–84 | Normal | 1.0 | Melee | Cluster Rockets: stun in small AOE |
| Machine Turret (T3) | 380 | Light | 23–27 | Piercing | 1.0 | Ranged | Burst Shot: hits 2 additional targets |
| → Machine Robot | 900 | Light | 62–68 | Piercing | 1.0 | Ranged | Burst Shot |
| Flying Machine (T4) | 600 | Medium | 50–60 | Piercing | 1.0 | Ranged | Telescope aura: +8% dmg to all ranged towers |
| → Helicopter | 1200 | Medium | 100–140 | Magic | 1.0 | Ranged | Advanced Telescope aura: +16% dmg to ranged (doesn't stack with Telescope) |
| Alchemist (T5) | 900 | Light | 40–45 | Normal | 1.0 | Melee | Chemical Rage: +100% AS for wave duration |
| → Goblin Blaster | 1850 | Heavy | 140–160 | Normal | 1.0 | Melee | Overlocking: +40% move speed, +20% AS |
| Steamroller (T6) | 1350 | Fortified | 130–150 | Siege | 1.0 | Near-ranged | Goblin Driver: spawns Geomancer on death |
| → Assault Tank | 2300 | Fortified | 252–268 | Siege | 1.0 | Ranged | Goblin Driver: spawns Clockwreck on death |

### Marine Builder

| Tower | HP | Armor | Damage | Atk Type | AS | Range | Ability |
|-------|-----|-------|--------|----------|----|-------|---------|
| Hatchling (T1) | 55 | Unarmored | 7–10 | Magic | 1.7 | Melee | — |
| → Swamprunner | 280 | Unarmored | 24–30 | Magic | 1.0 | Melee | — |
| → Fangtooth | 660 | Unarmored | 51–57 | Magic | 0.8 | Melee | Feast: +25 HP per 5 attacks |
| → Defiler | 690 | Unarmored | 65–69 | Chaos | 1.1 | Melee | Biotoxin: –20% move + AS per attack (stacks) |
| Egg Sack (T2) | 260 | Fortified | 16–18 | Magic | 1.0 | Ranged | Withdraw: <10% HP → invulnerable 1.5s |
| → Sky Dragon | 635 | Medium | 62–72 | Magic | 1.0 | Ranged | Brawl: bonus dmg vs air units |
| Bottom Feeder (T3) | 400 | Heavy | 41–46 | Siege | 1.2 | Melee | Delicacy: sells for 90% instead of 50% |
| → King Claw | 1000 | Heavy | 102–118 | Siege | 1.2 | Melee | Delicacy: sells for 90% |
| Mermaid (T4) | 505 | Light | 43–54 | Piercing | 1.1 | Ranged | Sphere: +5 armor to one tower, slows melee attackers |
| → Highbourne | 930 | Light | 90–103 | Piercing | 1.1 | Ranged | Sphere (shorter CD) + Storm Geyser: heals 10 HP/s, shocks 3 enemies for 40 dmg every 7s |
| Komodo (T5) | 880 | Medium | 63–74 | Normal | 0.8 | Melee | Submerge: invulnerable 1.5s on first hit, then +25% AS |
| → Trident | 1770 | Medium | 140–160 | Normal | 1.0 | Melee | Concussion: 20% double dmg + 2s stun |
| Sea Giant (T6) | 1380 | Heavy | 119–131 | Normal | 0.95 | Melee | — |
| → Hydra | 1660 | Heavy | 178–205 | Magic | 1.05 | Ranged | Triple Attack: hits 3 targets at 80% dmg every 3rd attack; Mitosis: splits into 3 Mini-Hydras (800 UHP; 55–65 MDMG; 1.0 AS) on death |

### Paladin Builder

| Tower | HP | Armor | Damage | Atk Type | AS | Range | Ability |
|-------|-----|-------|--------|----------|----|-------|---------|
| Peasant (T1) | 75 | Light | 6–9 | Normal | 1.0 | Melee | — |
| → Militia | 535 | Medium | 50–54 | Normal | 1.0 | Melee | — |
| Archer (T2) | 130 | Light | 12–13 | Piercing | 0.52 | Ranged | — |
| → Elite Archer | 650 | Light | 12–13 | Piercing | 0.55 | Ranged | Multishot: attacks 5 targets simultaneously |
| Footman (T3) | 385 | Medium | 55–59 | Normal | 1.5 | Melee | — |
| → Guard | 1150 | Medium | 60–66 | Normal | 0.6 | Melee | Defend: takes 85% piercing dmg (always active) |
| Priest (T4) | 420 | Light | 53–63 | Magic | 1.0 | Ranged | Heal: restores 130 HP to one tower |
| → High Priest | 840 | Light | 118–136 | Magic | 1.0 | Ranged | Greater Heal: restores 300 HP to one tower |
| Knight (T5) | 880 | Heavy | 70–80 | Normal | 0.9 | Melee | — |
| → Cavalier | 1770 | Heavy | 181–190 | Normal | 1.0 | Melee | Harden Armor: 30% chance –50 dmg per hit |
| Dragon Hawk (T6) | 1480 | Medium | 120–128 | Magic | 0.8 | Ranged | — |
| → Royal Griffin | 2675 | Medium | 300–300 | Magic | 1.5 | Ranged | Storm Hammers: attack bounces ×2 with reduced dmg |

### Beast Builder

| Tower | HP | Armor | Damage | Atk Type | AS | Range | Ability |
|-------|-----|-------|--------|----------|----|-------|---------|
| Gnoll Warrior (T1) | 60 | Light | 6–8 | Magic | 1.2 | Melee | Gnoll Poison: –25% AS, –50% move on targets |
| → Gnoll Savage | 430 | — | 34–38 | Magic | 1.0 | Melee | — |
| Ogre Basher (T2) | 175 | Heavy | 11–13 | Siege | 1.0 | Melee | Club Smash: 25% chance +25 dmg + 1.5s stun |
| → Ogre Pulverizer | 630 | Heavy | 41–61 | Siege | 1.0 | Melee | Knock Out: 35% chance +45 dmg + 2s stun |
| Harpy (T3) | 325 | Light | 25–28 | Magic | 1.1 | Ranged | Envenom: 3 dmg/s + –25% move –15% AS for 5s (can't kill) |
| → Medusa | 820 | Light | 56–63 | Magic | 1.0 | Ranged | Enchanted Poison: 11 dmg/s + –35% move –25% AS for 5s |
| Troll Fighter (T4) | 470 | Medium | 63–73 | Normal | 1.5 | Ranged | — |
| → Troll Champion | 810 | Medium | 105–117 | Normal | 1.31 | Ranged | Adrenaline Rush aura: +8% AS and move to all towers |
| Grizzly (T5) | 925 | Heavy | 99–115 | Siege | 1.2 | Melee | — |
| → Greymane | 1585 | Heavy | 142–158 | Siege | 0.8 | Melee | Battle Cry: +5 armor +20% dmg for 25s (activates on contact) |
| Spawn of Dragon (T6) | 1360 | Heavy | 141–159 | Normal | 1.5 | Melee | Circle Splash (ground) |
| → Dragon Aspect | 2195 | Heavy | 232–247 | Normal | 1.6 | Ranged | WhiteFire: splash dmg to ground and flying |

### Nature Builder

| Tower | HP | Armor | Damage | Atk Type | AS | Range | Ability |
|-------|-----|-------|--------|----------|----|-------|---------|
| Ent (T1) | 115 | Heavy | 11–13 | Normal | 1.4 | Melee | — |
| → Guardian | 665 | Heavy | 53–64 | Normal | 1.40 | Melee | Entangle: immobilizes + 10 dmg/s for 4s |
| Ranger (T2) | 110 | Medium | 15–18 | Piercing | 0.9 | Long range | Vulture Eye: 33% chance ×1.6 dmg vs flying |
| → Meliai | 335 | Medium | 40–44 | Piercing | 0.9 | Long range | Precision: 33% ×1.6 dmg; Mark Target: +25% piercing dmg taken |
| Sprite (T3) | 380 | Light | 22–27 | Magic | 0.66 | Ranged | Faerie Luck: 15% evasion |
| → Thunderbird | 995 | Heavy | 120–132 | Magic | 1.8 | Ranged | Aftershock: +40 dmg to additional enemy per attack |
| Tree of Travel (T4) | 750 | Medium | 74–82 | Normal | 1.5 | Melee | Helping Hand aura: +30% move speed to all towers |
| → Tree of Time | 1395 | Medium | 138–144 | Normal | 1.5 | Melee | Chrono Trigger: slows enemy move 50% in large AOE |
| Halfbreed (T5) | 1005 | Heavy | 86–90 | Normal | 0.9 | Melee | — |
| → Goliath | 1665 | Heavy | 246–278 | Siege | 1.6 | Melee | Natural Armor: 30% chance –50 dmg per hit; Reassurance: +3 armor to nearby towers |
| Yggdrasil (T6) | 1250 | Fortified | 91–101 | Magic | 0.8 | Melee | Sacred Blessing: heals 4 nearby towers for 40 HP every 5s |
| → Tree of Life | 2350 | Fortified | 301–334 | Magic | 1.8 | Melee | Water of Life: heals 6 towers for 40 HP every 4s; on death heals 5 towers for 150 HP |
| → Tree of Knowledge | 2570 | Fortified | 201–221 | Chaos | 1.2 | Melee | Forbidden Fruit: returns 24% of melee dmg; on death deals 200 dmg to 15 units in large AOE |

### Shadow Builder

| Tower | HP | Armor | Damage | Atk Type | AS | Range | Ability |
|-------|-----|-------|--------|----------|----|-------|---------|
| Bone Warrior (T1) | 70 | Medium | 5–7 | Normal | 0.6 | Melee | Frenzy: bonus HP regen + move speed |
| → Skeletor | 485 | Medium | 33–39 | Normal | 0.9 | Melee | Killing Spree: 30% chance +33% dmg for 4s (100% if kills) |
| → Fire Archer | 275 | Light | 12–14 | Piercing | 0.52 | Ranged | Flaming Arrows: +20 dmg per attack (costs 4 mana, pool 20) |
| → Dark Mage | 375 | Light | 27–31 | Magic | 1.0 | Ranged | Mind Warp: +30% AS to one random friendly tower |
| Carrion Spitter (T2) | 115 | Medium | 11–17 | Piercing | 0.8 | Ranged | — |
| → Nightcrawler | 425 | Medium | 28–34 | Piercing | 0.45 | Ranged | Sticky Webs: –15% AS –20% move to air units for 6s |
| Gateguard (T3) | 350 | Heavy | 24–37 | Normal | 1.0 | Melee | Summons Fiend (145 HHP; 14–17 Chaos; 1.35 AS) |
| → Harbinger | 740 | Heavy | 72–96 | Normal | 1.3 | Melee | Summons Fanatic (470 HHP; 40–47 Chaos; 1.35 AS) |
| Overseer (T4) | 625 | Medium | 64–76 | Magic | 1.5 | Ranged | Blood Thirst aura: 8% lifesteal to all melee towers |
| → Keeper of Souls | 1080 | Medium | 120–132 | Magic | 1.4 | Ranged | Sound of Madness aura: 16% lifesteal to melee (stacks with Blood Thirst) |
| Nightmare (T5) | 995 | Unarmored | 15–45 | Normal | 0.30 | Melee | Fatality: 10% evasion + 10% double dmg |
| → Doppelganger | 1685 | Unarmored | 15–37 | Normal | 0.15 | Melee | Fatality: 15% evasion + 10% triple dmg (fastest AS in game) |
| Lord of Death (T6) | 845 | Medium | 35–45 | Chaos | 0.52 | Ranged | Invoke Inferno: summons Infernal (850 FHP; 55–66 CDMG; 1.35 AS) |
| → Hades | 1475 | Medium | 70–80 | Chaos | 0.52 | Ranged | Diablo: summons Diablo (1200 LHP; 51–58 PDMG; 1.35 AS) → which summons 4 Imps (350 UHP; 30–33 CDMG; 0.8 AS) |

### Element Builder

| Tower | HP | Armor | Damage | Atk Type | AS | Range | Ability |
|-------|-----|-------|--------|----------|----|-------|---------|
| Proton (T1) | 100 | Light | 13–13 | Chaos | 1.25 | Near-ranged | — |
| → Adept | 560 | Light | 100–100 | Chaos | 1.45 | Near-ranged | — |
| Aqua Spirit (T2) | 200 | Medium | 13–18 | Normal | 0.8 | Ranged | Water Splash: hits 1 additional target |
| → Oceanus | 595 | Medium | 49–54 | Normal | 0.9 | Ranged | Deluge: hits 2 additional targets |
| Watcher (T3) | 335 | Light | 36–42 | Magic | 0.9 | Ranged | — |
| → Violet | 850 | Medium | 51–61 | Magic | 0.8 | Ranged | Gusts of Wind: 3 gusts × 10 dmg/s |
| Mudman (T4) | 735 | Heavy | 75–81 | Normal | 1.35 | Melee | — |
| → Golem | 1490 | Heavy | 166–180 | Siege | 1.3 | Melee | — |
| Disciple (T5) | 670 | Light | 57–71 | Piercing | 1.0 | Long range | Mana Burst: +60 dmg for 10 mana (pool 50) |
| → Messiah | 1085 | Light | 119–125 | Magic | 0.9 | Ranged | Amplify Magic aura: +4% mana regen/s to all friendly units (% of max mana) |
| Seer of Darkness (T6) | 1050 | Medium | 142–156 | Magic | 1.0 | Ranged | Energy Shield: 4 dmg per mana absorbed (90% coverage, 160 mana pool) |
| → Fenix | 1700 | Medium | 193–205 | Magic | 0.98 | Ranged | Energy Shield (350 mana pool); Focus Energy: +1 dmg per 3 remaining mana |

### Prophet Builder

*Prophet is a special builder with no unique towers of its own. The Prophet picks 6 towers randomly from all other races. The player can reroll the selection a limited number of times.*

### Hybrid Builder

*Hybrid is a special builder with no unique towers of its own. The Hybrid uses a combination of towers from multiple races, assigned at game start. Cannot be rerolled.*

---

## Appendix C — Send Units Reference (WC3 Legion TD Mega v3.41)

Send units (Barracks units 1–12 available from game start; 13–20 require level 11+; 21–24 require level 15+). All sends have 0 base armor. Full income = 1 income per send. (Note: Appendix C preserves original WC3 reference data. MVP uses Militia only at 10 Lumber / +1 income.)

| # | Name | HP | Armor | Damage | Atk Type | AS | Income | Notes |
|---|------|----|-------|--------|----------|----|--------|-------|
| 1 | Militia | 50 | Light | 5–5 | Normal | 1.0 | Full | Melee, slow |
| 2 | Bowman | 70 | Light | 8–10 | Piercing | 0.9 | Full | Ranged |
| 3 | Ghoul | 105 | Medium | 10–14 | Normal | 1.0 | Full | Fast melee |
| 4 | Warrior | 155 | Heavy | 21–23 | Normal | 1.30 | Non-full | Melee, Bash: 20% 1s stun |
| 5 | Whelp | 260 | Light | 37–41 | Piercing | 1.40 | Full | Flying melee |
| 6 | Hermit | 230 | Light | 25–27 | Magic | 1.1 | Non-full | Ranged, Healing Aura |
| 7 | Dino | 275 | Medium | 31–35 | Piercing | 1.0 | Full | Ranged, very slow movement |
| 8 | Commander | 260 | Fortified | 30–32+1 | Piercing | 1.2 | Non-full | Ranged, Battle Drums aura: +4% dmg to nearby |
| 9 | Furbolg | 390 | Medium | 36–50 | Normal | 1.0 | Non-full | Fast melee, Resilience aura: +3 armor to nearby |
| 10 | Wyvern | 390 | Light | 41–47 | Piercing | 1.0 | Full | Ranged, flying |
| 11 | Chariot | 260 | Fortified | 43–47 | Siege | 1.8 | Full | Long range, Regicide: double dmg to King |
| 12 | Blood Orc | 515 | Heavy | 66–72 | Normal | 1.2 | Full | Fastest moving unit in game |
| 13 | Frost Wolf | 650 | Medium | 46–54 | Normal | 0.7 | Full | Melee, Frost Aura: ~17% slow |
| 14 | Ice Troll | 545 | Medium | 54–62 | Piercing | 1.2 | Full | Ranged, Cold Attack: slows move + AS |
| 15 | Warlock | 585 | Light | 59–67 | Magic | 1.25 | Non-full | Ranged, Corruption: –4 armor |
| 16 | Pandaren | 775 | Heavy | 82–90 | Normal | 1.0 | Full | Melee, Hotblood: HP regen |
| 17 | Ballista | 530 | Medium | 88–98 | Siege | 1.6 | Full | Long range, Regicide: double dmg to King |
| 18 | Shaman | 770 | Light | 65–73 | Magic | 0.9 | Non-full | Ranged, Blood Rush: +20% AS + move to one unit |
| 19 | Pudge | 1050 | Heavy | 141–159 | Normal | 1.3 | Non-full | Melee, Fresh Meat aura: lifesteal to nearby melee |
| 20 | Gargoyle | 920 | Light | 106–116 | Normal | 1.0 | Full | Flying, slightly ranged |
| 21 | Behemoth | 1420 | Fortified | 145–155 | Siege | 1.3 | Full | Melee, magic immune, Resilience aura: +3 armor |
| 22 | Kraken | 1285 | Heavy | 131–145 | Piercing | 1.20 | Full | Ranged, magic immune; Kraken Poison: –20% move/AS + 20 dmg/s; Healing aura: +10 HP/s |
| 23 | Infernal | 2500 | Fortified | 155–173 | Chaos | 0.8 | Full | Melee, Bash: 25% +120 dmg + 1s stun |
| 24 | Demon | 3000 | Unarmored | 221–257+24 | Chaos | 0.8 | Non-full (–5 income) | Ranged, Swiftness aura: +15% move; Command aura: +dmg |

---

## Appendix D — WC3 Engine Reference Stats

*Sourced from Wowpedia, WoWWiki, Liquipedia, and Blizzard official documentation. Intended as a reference library for the Nexus Arena engine configuration and future mini-game design.*

---

### Starting Resources

| Resource | Default Starting Amount |
|----------|------------------------|
| Gold | 500 |
| Lumber | 150 |

---

### Gold Mining

| Parameter | Value |
|-----------|-------|
| Gold mine capacity | 12,500 |
| Low-gold warning threshold | 1,500 remaining |
| Workers per mine (optimal) | 5 (all races) |
| Gold per trip — Peasant / Peon | 10 |
| Max workers in mine — Wisp / Acolyte | 5 (passive; no return trip) |

**Upkeep tax on gold income:**

| Upkeep Level | Food Range | Gold Income Multiplier | Gold per trip (Peasant) |
|--------------|------------|------------------------|--------------------------|
| No Upkeep | 0–50 food | 100% | 10 |
| Low Upkeep | 51–80 food | 70% | 7 |
| High Upkeep | 81–100 food | 40% | 4 |

- Lumber income is **not** taxed by upkeep
- Upkeep applies to all gold sources (mining, creep kills, item sales, etc.)
- Max food cap: **100** (configurable in custom maps)

---

### Lumber Harvesting

| Worker | Lumber per Trip | Notes |
|--------|----------------|-------|
| Peasant (base) | 10 | Must return to mill to deposit |
| Peasant (Improved Lumber) | 20 | +10 via upgrade |
| Peasant (Advanced Lumber) | 30 | +10 via second upgrade |
| Peon | 10 | Same as base Peasant; no upgrade |
| Ghoul | 20 | No upgrade needed; kills trees |
| Wisp | 5 per 8s interval | **No return trip.** Siphons from tree in place. Does not kill trees. Reforged reduced interval to 7s. |
| Goblin Shredder | ~200+ per trip | Neutral unit; consumes trees; far faster than any worker |

---

### Hero System

| Parameter | Value |
|-----------|-------|
| Max hero level | 10 (configurable) |
| Max heroes per player | 3 |
| Hero 1 cost | 5 food only |
| Hero 2–3 cost | food + gold + lumber |
| Ability points per level | 1 |
| Hero level cap for creep XP | Level 5 (Frozen Throne only; no creep XP beyond this) |
| Summoned unit XP yield | 50% of normal |
| Single-hero tier bonus (Tier 2) | +15% all XP |
| Single-hero tier bonus (Tier 3) | +30% all XP |

**Attribute scaling (per point):**

| Attribute | HP | HP Regen | Mana | Mana Regen | Armor | Attack Cooldown | Damage |
|-----------|-----|----------|------|------------|-------|-----------------|--------|
| Strength | +25 | +0.05/s | — | — | — | — | +1 (if primary) |
| Agility | — | — | — | — | +0.30 | −0.02 | +1 (if primary) |
| Intelligence | — | — | +15 | +0.05/s | — | — | +1 (if primary) |

---

### Food / Supply

| Parameter | Value |
|-----------|-------|
| Starting food (Town Hall) | 10 |
| Hard food cap | 100 |
| Food consumed | When unit is alive (not paid on training; refunded on death) |

---

### Creep System

| Parameter | Value |
|-----------|-------|
| Creep behavior | Hostile to all players; guard key areas |
| Creep drops | Gold bounty + XP + possible item drop on death |
| Night behavior | Most creeps sleep; nighttime scouting is safer |
| Creep XP range | Heroes must be nearby to receive XP from creep kills |

---

### Day/Night Cycle

| Parameter | Value |
|-----------|-------|
| Effect on creeps | Most sleep at night (reduced threat) |
| Effect on sight | Most units have reduced sight range at night |
| Night Elf bonus | Some units become invisible when stationary at night |
| Cycle duration | ~480 seconds per full cycle (community-measured; not officially published) |

---

### Terrain & Elevation

| Parameter | Value |
|-----------|-------|
| High ground attack bonus | Units on cliffs deal increased damage to units below |
| High ground vision | Units at lower elevation have reduced vision looking upward |

---

### Resource Sharing (Multiplayer)

- Players can trade gold/lumber via the Allies menu
- A **trading fee** is deducted from each transfer (net loss for both parties)
- Fee rate scales with upkeep level of the receiving player
