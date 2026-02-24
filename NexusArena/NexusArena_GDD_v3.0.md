# NEXUS ARENA
## Game Design Document — Engine Architecture Reference v3.0

*A configurable parameter-based game engine expressed as five architectural layers,
derived from and validated against the Warcraft III World Editor.*

**Whatwapp Entertainment S.r.l. — February 2026**

---

## Table of Contents

| Section | Title | Description |
|---------|-------|-------------|
| 1 | Overview & Architecture | The five-layer model, design philosophy, and reference architecture |
| 2 | Layer 1: World Objects | Units, Items, Destructables, and Doodads |
| 3 | Layer 2: Game Constructs | Players, Teams, and Session Configuration |
| 4 | Layer 3: Data Definitions | Unit Types, Abilities, Effects, and Upgrades |
| 5 | Layer 4: The Rule System | Triggers, Events, Conditions, and Actions |
| 6 | Layer 5: Engine Utilities | Time, Space, Collections, UI, FX, Camera, Sound, Persistence |
| Appendix A | Complete Rule System Vocabulary | Full event, condition, and action reference lists |

---

# 1. Overview & Architecture

## 1.1 What Nexus Arena Is

Nexus Arena is not a game. It is a configurable parameter-based engine capable of expressing different game types through configuration rather than separate codebases. A single Nexus Arena deployment can run a tower defense game, a card game, a real-time strategy game, or a multiplayer arena — each expressed as a configuration of the same five-layer architecture.

> **Note:** The engine is mobile-first. All architectural decisions are made with touch input and mobile screen constraints in mind. Input and UI presentation are mobile-first concerns — they do not affect the underlying architecture.

## 1.2 The Five-Layer Model

The architecture is organized into five layers. Each layer has a distinct role and a clear relationship to the others. The layers were derived from and validated against the Warcraft III World Editor — a proven reference system that has expressed thousands of different games from a single configurable engine.

| Layer | Name | Role |
|-------|------|------|
| 1 | World Objects | The physical game world. Things that exist in space, have properties, and can be interacted with. |
| 2 | Game Constructs | Session-level organizational units. Players, teams, economy, and alliance — no world presence. |
| 3 | Data Definitions | Design-time blueprints. Templates from which runtime objects are created. |
| 4 | The Rule System | Behavioral layer. Every aspect of game behavior not expressed as a static property is authored here as rules. |
| 5 | Engine Utilities | Internal machinery. Tools the Rule System operates to manage time, space, collections, UI, effects, and data. |

## 1.3 Reference Architecture: Warcraft III

The Nexus Arena architecture is modeled directly on the Warcraft III World Editor (JASS engine). WC3 is chosen as the reference system because it has been used to create thousands of distinct game types — tower defense, card games, RPGs, sports simulations, puzzle games — from a single configurable engine. It is the most thoroughly validated proof of concept for the parameter-based engine model.

> **Where Nexus Arena diverges from WC3:** AI is not part of the engine architecture. AI is game-specific and belongs to individual game implementations. Data persistence is an optional, configurable feature rather than a fixed campaign-level mechanism. Input and UI are mobile-first.

## 1.4 How the Layers Relate

| Relationship | Description |
|-------------|-------------|
| Layer 3 defines → Layer 1 instantiates | Unit Types (Layer 3) are blueprints. Units (Layer 1) are runtime instances created from those blueprints. |
| Layer 2 owns → Layer 1 objects | Every unit, item, and destructable is owned by a player (Layer 2) or by a neutral slot. |
| Layer 4 reads and writes → all other layers | The Rule System is the connective tissue. It creates, destroys, and modifies objects across every other layer. |
| Layer 5 serves → Layer 4 | Engine Utilities exist to give the Rule System the tools it needs: timers, regions, groups, effects, UI elements. |
| Layer 3 is design-time | Data Definitions are authored before the session begins. Rules reference definitions but do not modify them at runtime. |

---

# 2. Layer 1: World Objects

World Objects are things with physical presence in the game world. They occupy a position, participate in events, can be targeted, and have properties that can be read and written by rules. There are four types of world object.

| Type | Role | Has Health | Moves | Participates in Events |
|------|------|-----------|-------|----------------------|
| Unit | The primary interactive agent. Moves, attacks, casts abilities, holds items, owned by a player. | Yes | Yes | Yes |
| Item | A pickup that grants abilities or charges when held by a unit. | No | No | Yes |
| Destructable | A world obstacle or resource node. Can be damaged and destroyed. | Yes | No | Yes |
| Doodad | A purely decorative world element. No health, no events, no interaction. | No | No | No |

## 2.1 Unit

A Unit is the primary interactive agent of the game world. Buildings are units. Heroes are units. Workers, soldiers, creeps, and summoned creatures are all units. The Unit type has three sub-types: Standard, Hero, and Building. All share a base property set; sub-types extend it.

### Identity

| Property | Description |
|----------|-------------|
| Unit Type | Reference to the Unit Type definition (Layer 3) this unit was created from. |
| Name | Display name shown in the UI when this unit is selected. |
| Owner | The player slot that owns this unit. Determines team affiliation, control, and bounty. |
| Classification Flags | A set of boolean tags: Hero / Building / Mechanical / Undead / Summoned / Ancient / Worker / Flying / etc. Used by abilities and rules to filter or target groups of units. |

### Stats — Health

| Property | Description |
|----------|-------------|
| HP (Current) | The unit's current hit points. When this reaches zero the unit dies. |
| HP (Maximum) | The upper limit of this unit's hit points. |
| HP Regeneration Rate | HP restored per second while the unit is alive. |
| HP Regeneration Type | The condition under which regeneration applies: Always / Combat / Out of Combat / Never. |

### Stats — Mana

| Property | Description |
|----------|-------------|
| Mana (Current) | The unit's current mana pool. Consumed by active abilities. |
| Mana (Maximum) | The upper limit of the unit's mana pool. |
| Mana Regeneration Rate | Mana restored per second. |

### Combat

| Property | Description |
|----------|-------------|
| Damage (Base) | The base damage value dealt per attack. |
| Damage (Dice) | Optional random component added to each attack: number of dice and sides. |
| Attack Type | The damage category for armor interaction: Normal / Pierce / Siege / Magic / Chaos / Spells / Hero. |
| Attack Range | The maximum distance at which this unit can initiate an attack. |
| Attack Speed (Cooldown) | Time between attacks in seconds. |
| Projectile | Whether attacks are instant or use a projectile. If projectile: art asset, speed, and arc. |
| Armor (Base) | The base damage reduction value. |
| Armor Type | The defense category: Light / Medium / Heavy / Fortified / Hero / Divine / Unarmored. |
| Acquisition Range | The radius within which the unit will automatically acquire attack targets. |
| Attack Ground Flag | Whether this unit can attack ground (affects AOE targeting). |

### Movement

| Property | Description |
|----------|-------------|
| Move Speed (Base) | The unit's movement speed in world units per second. |
| Move Speed (Minimum) | The lower bound after speed reduction effects are applied. |
| Move Speed (Maximum) | The upper bound after speed increase effects are applied. |
| Movement Type | How the unit navigates the world: Foot / Fly / Horse / Hover / Float / Amphibious / Deep Water. |
| Collision Size | The radius of this unit's pathfinding footprint. |
| Pathfinding Flag | Whether this unit contributes to pathfinding blockage for other units. |
| Turn Rate | How quickly the unit rotates to face a new direction. |

### Abilities

| Property | Description |
|----------|-------------|
| Ability List | The ordered list of Ability definitions (Layer 3) attached to this unit. Can be modified at runtime. |
| Auto-cast Abilities | Abilities flagged for auto-cast: the unit will use these automatically when conditions are met. |

### Sight

| Property | Description |
|----------|-------------|
| Sight Range (Day) | The vision radius during daytime. |
| Sight Range (Night) | The vision radius during nighttime. |
| Has Permanent Truesight | Whether this unit always sees invisible units within its sight range. |

### Costs & Tech Tree

| Property | Description |
|----------|-------------|
| Gold Cost | Resource cost of type Gold required to train this unit. |
| Lumber Cost | Resource cost of type Lumber required to train this unit. |
| Food Cost | Supply consumed by this unit when trained. |
| Training Time | Time in seconds to produce this unit. |
| Prerequisites | List of upgrades that must be researched before this unit type can be trained. |
| Requires Tier | Whether this unit requires a specific tech tier to be available. |

### Appearance & Sound

| Property | Description |
|----------|-------------|
| Model Path | The 3D model asset displayed in the game world. |
| Icon Path | The portrait thumbnail shown when this unit is selected. |
| Scale | The size multiplier applied to the model. |
| Team Color Index | Which of the player's team colors to apply to this unit's tinting. |
| Shadow | Whether this unit casts a ground shadow, and its shape. |
| Death Sound | Audio asset played when the unit dies. |
| Move Sound | Audio asset played when the unit is moving. |
| Attack Sound | Audio asset played when the unit attacks. |

### Death Behavior

| Property | Description |
|----------|-------------|
| Death Type | How the unit's corpse is handled: Permanent / Decay / Instant. |
| Decay Time | If Death Type is Decay: the duration in seconds before the corpse is removed. |
| Can Be Raised | Whether this unit's corpse can be resurrected by abilities. |
| Drop Items On Death | Whether items in inventory drop to the ground when the unit dies. |

### Hero Sub-type (extends Unit)

> A Hero is a Unit with experience progression, named attributes, personal inventory, and revive behavior.

| Property | Description |
|----------|-------------|
| Proper Name | A unique personal name shown in addition to the unit type name. |
| Primary Attribute | The core stat that determines base damage scaling: Strength / Agility / Intelligence. |
| Strength (Base) | Starting Strength value. Adds HP and HP regen. |
| Agility (Base) | Starting Agility value. Adds attack speed and armor. |
| Intelligence (Base) | Starting Intelligence value. Adds mana and mana regen. |
| Strength Per Level | How much Strength increases per hero level. |
| Agility Per Level | How much Agility increases per hero level. |
| Intelligence Per Level | How much Intelligence increases per hero level. |
| Starting Level | The level this hero begins at when created. |
| Maximum Level | The highest level this hero can reach. |
| Ability Points (per level) | How many ability upgrade points are granted per level gained. |
| XP Gain Flag | Whether this hero gains experience from nearby enemy unit deaths. |
| Revive Time | Time in seconds to revive this hero after death. |
| Revive Location | Where the hero is revived: Altar / Home / Custom Location. |
| Inventory Slots | Number of item slots in this hero's inventory. |

### Building Sub-type (extends Unit)

> A Building is an immobile Unit that is constructed by a worker.

| Property | Description |
|----------|-------------|
| Is Immobile | True for all buildings. Buildings cannot be given move orders. |
| Construction Time | Time in seconds for a worker to complete this building. |
| Requires Worker | Whether a worker unit must be present during construction. |
| Food (Provided) | How many supply slots this building adds to the owning player's supply cap. |
| Repair Cost | Resources required to repair this building to full HP. |
| Repair Time | Seconds required to fully repair this building from zero HP. |
| Upgrade To | An optional reference to another Unit Type this building can morph into. |
| Rally Point | Whether this building has a configurable rally point for newly trained units. |
| Training Queue Size | Maximum number of units that can be queued for training simultaneously. |

## 2.2 Item

An Item is an object that exists either on the ground in the game world or inside a unit's inventory. Items grant abilities, provide charges of a usable effect, or apply a permanent bonus when held.

| Property | Description |
|----------|-------------|
| Item Type | Reference to the Item Type definition this item was instantiated from. |
| Name | Display name shown in the inventory and tooltip. |
| Classification | Item category: Consumable / Charged / Permanent / Powerup / Artifact / Tome. |
| Charges (Current) | The remaining number of uses for Consumable and Charged items. |
| Charges (Maximum) | The maximum charge count when the item is at full capacity. |
| Ability Granted | The Ability definition applied to the owning unit while this item is held. |
| Is Droppable | Whether the owning unit can drop this item voluntarily. |
| Is Tradeable | Whether this item can be moved between unit inventories. |
| Is Sellable | Whether this item can be sold at a shop. |
| Sell Price | The resource amount returned to the player when this item is sold. |
| Shop Purchase Price | The resource cost to buy this item from a shop. |
| Restrictions | Which unit types or classifications can pick up or use this item. |
| Level | An optional numeric level used to filter shop stock and set cost scaling. |
| Is Perishable | Whether this item is destroyed when its charges reach zero. |
| Model Path | The 3D art displayed when the item is on the ground. |
| Icon Path | The thumbnail shown in the inventory slot. |

## 2.3 Destructable

A Destructable is a world object that can be damaged and destroyed, but cannot move or attack. It provides terrain features, barriers, and resource nodes.

| Property | Description |
|----------|-------------|
| Destructable Type | Reference to the Destructable Type definition this instance was created from. |
| Name | Display name shown when selected. |
| HP (Current) | Current hit points. When this reaches zero the destructable dies. |
| HP (Maximum) | Maximum hit points. |
| Armor | Damage reduction value. |
| Is Invulnerable | Whether this destructable can currently take damage. |
| Regenerates | Whether this destructable slowly recovers HP over time. |
| Regeneration Rate | HP restored per second if regeneration is enabled. |
| Blocks Pathing | Whether this destructable blocks unit movement when intact. |
| Blocks Placement | Whether this destructable prevents buildings from being placed on top of it. |
| Can Be Selected | Whether players can click on this destructable. |
| Death Type | What happens when HP reaches zero. |
| Can Be Repaired | Whether a worker unit can restore this destructable's HP. |
| Repair Cost | Resources required to fully repair this destructable. |
| Model Path | The 3D art displayed in the world. |
| Variation | Which visual variation of the model to use. |
| Scale | Size multiplier applied to the model. |
| Facing | The initial rotation of the model. |
| Death Animation | Which death animation variant to play. |

## 2.4 Doodad

A Doodad is a purely decorative world element. It has no health, no events, no selection, and no interaction.

| Property | Description |
|----------|-------------|
| Model Path | The 3D or 2D art asset displayed in the world. |
| Position | World coordinates where the doodad is placed. |
| Facing | Rotation angle of the model. |
| Scale | Size multiplier. |
| Variation | Visual variation index. |
| Blocks Pathing | Whether this doodad's footprint prevents unit movement through it. |
| Blocks Placement | Whether this doodad prevents buildings from being placed on top of it. |

---

# 3. Layer 2: Game Constructs

Game Constructs are session-level organizational units. They have no physical presence in the game world. They are the administrative structure of the game session: who is playing, what team they are on, what resources they have, and what the rules of alliance are.

## 3.1 Player

A Player is a session participant slot. It may be controlled by a human, by an AI, or reserved as a neutral slot. All units in the game are owned by a player. All economy states are tracked on the player.

### Identity & Control

| Property | Description |
|----------|-------------|
| Index | Unique numeric identifier for this player slot in the session. |
| Name | Display name shown in the UI and on leaderboards. |
| Color | The visual team color assigned to this player's units and UI elements. |
| Controller Type | Human / Computer / Neutral. |
| Slot State | Active / Empty / Left. |
| Start Location | The map location where this player's initial units and buildings are placed. |
| Race / Faction | Which faction template this player uses. |
| Team Membership | Which team this player belongs to. |

### Economy — Resource Balances

> Resources are not world objects. They are named integer values tracked on the player. The set of resource types is configured per game.

| Property | Description |
|----------|-------------|
| Resource Balances | A set of N named integer values, one per resource type defined by the game configuration. |
| Income Rate | Amount of each resource added to the player's balance per income tick. |
| Resource Cap | Optional maximum balance for a resource type. |

### Economy — Supply

| Property | Description |
|----------|-------------|
| Supply Used | The total supply cost of all units currently owned by this player. |
| Supply Cap | The current maximum supply this player can support. |
| Supply Cap Ceiling | The hard maximum supply cap that cannot be exceeded regardless of buildings. |
| Supply Name | The display label for supply in this game's UI. |

### Economy — Upkeep

| Property | Description |
|----------|-------------|
| Upkeep Enabled | Whether upkeep (income tax) is active for this game. |
| Upkeep Thresholds | The supply tiers at which upkeep tax rates change. |
| Upkeep Tax Rates | The income reduction percentage applied at each tier. |
| Current Upkeep Tier | The tier this player is currently in. Read-only, computed by engine. |

### Economy — Bounty

| Property | Description |
|----------|-------------|
| Gives Bounty | Whether kills on this player's units reward the killing player with resources. |
| Bounty Resource Type | Which resource is awarded as bounty. |
| Bounty Amount | The amount awarded per kill. |

### Alliance State

> Alliance is per-pair and per-direction. Player A can share vision with Player B without B sharing vision with A.

| Property | Description |
|----------|-------------|
| Passive Alliance | Whether this player treats the other as an ally for unit pathing and targeting. |
| Shared Vision | Whether this player shares their fog-of-war vision with the other player. |
| Shared Control | Whether this player grants the other player the ability to issue orders to their units. |
| Shared Advanced Control | Whether this player grants the other player full control. |
| Shared Resources | Whether this player allows the other player to transfer resources. |
| Allied Victory | Whether a victory condition for one player counts as a victory for the other. |

### Scoring

| Property | Description |
|----------|-------------|
| Units Trained | Count of units produced by this player. |
| Units Killed | Count of enemy units killed. |
| Units Lost | Count of own units that have died. |
| Buildings Constructed | Count of buildings built. |
| Buildings Razed | Count of enemy buildings destroyed. |
| Resources Harvested | Total resources collected over the session. |
| Resources Spent | Total resources spent on training, research, and construction. |
| Resources Traded | Total resources transferred to allies. |
| Tech Percent | Percentage of available upgrades researched. Read-only, computed. |

### Reserved Slots

| Slot | Description |
|------|-------------|
| Neutral Passive | Owns shops, critters, ambient wildlife, and other non-hostile interactive world objects. |
| Neutral Aggressive | Owns hostile creeps and enemy spawns. Units auto-attack nearby player units. |

## 3.2 Team

A Team is a named group of players who share a win/loss condition.

| Property | Description |
|----------|-------------|
| Name | Display name shown in team-based UI elements. |
| Members | The list of player slots assigned to this team. |
| Default Alliance Flags | The initial alliance flag values applied between all members at session start. |

## 3.3 Session Configuration

Session Configuration is the top-level set of parameters that define the rules of the game session before it begins.

| Property | Description |
|----------|-------------|
| Player Count | The number of active player slots in this session. |
| Team Count | The number of teams. |
| Resource Types | The named list of resources used in this game. |
| Supply Settings | Supply cap ceiling value, supply name label. |
| Upkeep Configuration | Upkeep enabled flag, threshold values, tax rates per tier. |
| Bounty Configuration | Gives Bounty flag, bounty resource type. |
| Start Locations | One map position per player slot. |
| Player Placement | How players are assigned to start locations: Fixed / Random / Balanced. |
| Default Alliance Flags | The initial alliance state applied between all players at session start. |
| Game Speed | The time scale multiplier: Slowest / Slow / Normal / Fast / Fastest. |

---

# 4. Layer 3: Data Definitions

Data Definitions are design-time blueprints authored before the session begins and do not change at runtime. World objects (Layer 1) are created as instances of these definitions.

| Definition Type | Creates | Description |
|----------------|---------|-------------|
| Unit Type | Unit instances (Layer 1) | Complete stat template for a unit. |
| Ability | Capability attached to units | Active, passive, aura, or autocasted behavior. |
| Effect (Buff/Debuff) | Status states on units | Applied to units by abilities. Carries stat modifiers and periodic ticks. |
| Upgrade | Persistent tech tree improvement | Researched by a player, applies permanent changes. |

## 4.1 Unit Type

A Unit Type is the complete design-time specification for a class of unit.

| Property | Description |
|----------|-------------|
| All Layer 1 Unit Properties | See Section 2.1. Every property defined on the Unit, Hero sub-type, and Building sub-type. |
| Base Type | Whether this Unit Type's base is Standard / Hero / Building. |
| Editor Name Suffix | An optional suffix shown in the editor to distinguish variants. |
| Available To Player Slot | Which player slots can train this unit type. |
| Requires Tech | List of upgrades that must be researched before instances of this type can be created. |

## 4.2 Ability

An Ability is a capability that can be attached to a unit. Types: Active / Passive / Aura / Autocast.

### Identity

| Property | Description |
|----------|-------------|
| Name | Display name shown in the ability bar and tooltip. |
| Base Ability | The core behavior pattern this ability is built on. |
| Ability Type | Active / Passive / Aura / Autocast. |
| Number of Levels | How many upgrade levels this ability has. |

### Targeting

| Property | Description |
|----------|-------------|
| Target Type | Unit / Point / Instant / Passive. |
| Target Allowed Flags | Which unit classifications can be targeted. |
| Range | The maximum distance at which this ability can be activated. Per level. |
| Area of Effect | The radius of effect around the target point or unit. Per level. |
| AOE Targets | Which units within the AOE are affected: All / Enemy / Ally / Self. |

### Cost & Timing

| Property | Description |
|----------|-------------|
| Mana Cost | Mana consumed when this ability is activated. Per level. |
| Cooldown | Time in seconds before this ability can be activated again after use. Per level. |
| Cast Time | Delay between activation and effect. |
| Channel Duration | For channeled abilities: how long the unit must maintain the cast. Per level. |
| Autocast Acquisition Range | For autocast abilities: the range within which the ability will auto-activate. |

### Effect

| Property | Description |
|----------|-------------|
| Effect Type | What this ability does: Damage / Heal / Summon / Apply Effect / Modify Stat / etc. |
| Effect Value | The numeric magnitude of the effect. Per level. |
| Effect Duration | How long the effect persists on the target. Per level. |
| Damage Type | For damage effects: the damage category for armor interaction. |
| Effect Applied | For effect-applying abilities: the Effect definition applied to the target. |
| Unit Summoned | For summon abilities: the Unit Type definition of the summoned unit. |

### Appearance & Sound

| Property | Description |
|----------|-------------|
| Icon | The thumbnail shown in the ability bar. |
| Cast Animation | Which unit animation plays when this ability is activated. |
| Missile Art | Art asset for projectile-based abilities. |
| Missile Speed | Travel speed of the projectile. |
| Missile Arc | The height arc of the projectile's trajectory. |
| Effect Art (Source) | Visual effect played at the casting unit. |
| Effect Art (Target) | Visual effect played at the target. |
| Effect Art (Area) | Visual effect played at the area of effect center. |
| Cast Sound | Audio played when the ability is activated. |
| Effect Sound | Audio played when the effect lands. |

### Hero Ability Additions

| Property | Description |
|----------|-------------|
| Max Level | The maximum number of times this ability can be upgraded on a hero. |
| Required Hero Level | The minimum hero level required to learn or upgrade this ability. |
| Learn Cost | The number of ability points required to learn or upgrade this ability. |
| Learn Description | The tooltip text shown in the hero's level-up interface. |

## 4.3 Effect (Buff / Debuff)

An Effect is a status state applied to a unit by an ability.

### Identity

| Property | Description |
|----------|-------------|
| Name | Display name shown in the unit's status bar. |
| Classification | Buff / Debuff. |
| Is Dispellable | Whether this effect can be removed by a dispel ability. |
| Is Positive | Whether this effect is treated as beneficial. |
| Stack Behavior | Refresh Duration / Add Stack / Replace / Ignore if Present. |
| Max Stacks | Maximum number of simultaneous stacks if Stack Behavior is Add Stack. |

### Duration & Expiry

| Property | Description |
|----------|-------------|
| Duration | Time in seconds this effect lasts on a standard unit. |
| Duration (Hero) | Time in seconds this effect lasts on a hero unit. |
| Expires On Death | Whether this effect is automatically removed when the target unit dies. |
| Effect On Expiry | An optional action that fires when this effect naturally expires. |

### Stat Modifiers

| Property | Description |
|----------|-------------|
| Modifier Type | Which stat is modified: HP Max / Mana Max / Move Speed / Attack Speed / Armor / Damage / etc. |
| Modifier Value | The magnitude of the modification. |
| Modifier Operation | Flat (add/subtract a fixed value) / Percentage (multiply the stat by a factor). |

### Periodic Tick

| Property | Description |
|----------|-------------|
| Tick Interval | How often the periodic effect fires, in seconds. |
| Tick Effect Type | What happens each tick: Deal Damage / Heal / Apply Effect / etc. |
| Tick Value | The numeric magnitude of the tick effect. |
| Tick Damage Type | For damage ticks: the damage category. |

### Appearance

| Property | Description |
|----------|-------------|
| Icon | The thumbnail displayed in the unit's status bar. |
| Particle Effect | The visual effect attached to the unit while this effect is active. |
| Attachment Point | Where on the unit model the particle effect is anchored. |
| Tint Color | An RGBA color applied to the unit's model while this effect is active. |
| Apply Sound | Audio played when this effect is applied. |
| Expire Sound | Audio played when this effect expires. |

## 4.4 Upgrade

An Upgrade is a technology that a player researches at a building.

### Identity

| Property | Description |
|----------|-------------|
| Name | Display name shown in the research UI. |
| Number of Levels | How many times this upgrade can be researched. |
| Affects Unit Types | The list of Unit Type classifications or specific types that receive the upgrade's effect. |

### Cost & Timing

| Property | Description |
|----------|-------------|
| Gold Cost | Gold required to research each level. |
| Lumber Cost | Lumber required to research each level. |
| Research Time | Time in seconds to complete each level. |
| Prerequisites | List of other upgrades that must be completed before this upgrade becomes available. |

### Effect

| Property | Description |
|----------|-------------|
| Modifier Target | Which stat is modified: Damage / Armor / HP / Move Speed / Sight Range / etc. |
| Modifier Value | The magnitude of the improvement applied per level researched. |
| Modifier Operation | Flat / Percentage. |
| Ability Granted | An optional Ability definition added to all qualifying units when completed. |
| Ability Replaced | An optional Ability definition removed from qualifying units. |

### Appearance

| Property | Description |
|----------|-------------|
| Icon | Thumbnail shown in the research UI. |
| Description | Tooltip text explaining the upgrade's effect. |
| Effect Art | Visual effect played at the researching building when research completes. |
| Research Sound | Audio played when research completes. |

---

# 5. Layer 4: The Rule System

The Rule System is the behavioral layer of the engine. Every aspect of game behavior that is not a static property is expressed here. Economy logic, win conditions, wave spawning, ability interactions, and UI updates are all authored as rules.

> **The Rule System is not a separate system sitting on top of the engine. It IS the engine's behavioral layer.** There is no game behavior that cannot be expressed through rules, and there is no game behavior that happens outside of rules. This is what makes Nexus Arena a configurable engine rather than a fixed game.

## 5.1 The Trigger

The fundamental unit of the Rule System is the Trigger — a named, self-contained rule that listens for events, evaluates conditions, and executes actions.

| Part | Role | Description |
|------|------|-------------|
| Event | What causes this trigger to evaluate | One or more event registrations. When any registered event fires, the trigger wakes up and evaluates its conditions. |
| Condition | What must be true for actions to execute | Zero or more boolean checks. All conditions must pass for actions to run. |
| Action | What happens when the trigger fires | An ordered list of operations executed in sequence. |

### Trigger Properties

| Property | Description |
|----------|-------------|
| Name | A designer-assigned label. Used for organization and for referencing from other triggers. |
| Enabled | Whether this trigger currently responds to events. Can be toggled at runtime. |
| Initially On | Whether the trigger starts enabled when the game session begins. |
| Run On Map Init | Whether this trigger executes once at session start, before any player input. |

## 5.2 How Triggers Interact

| Interaction Pattern | Description |
|--------------------|-------------|
| Multiple triggers per event | Multiple triggers can register for the same event. Each evaluates independently. |
| Trigger actions fire other triggers | A trigger action can explicitly run another trigger by name. |
| Trigger actions modify trigger state | A trigger can enable, disable, or destroy other triggers. |
| Periodic triggers | A trigger registers a repeating timer event to execute logic at a fixed interval. |
| Trigger variables | Typed values that persist for the session. The mechanism for passing state between triggers. |

## 5.3 Economy in the Rule System

Economy is entirely rule-driven. Resources are numeric states on the Player construct (Layer 2). There is no automatic economy.

| Economy Concept | How It Is Implemented |
|----------------|----------------------|
| Resource income | A timer trigger fires at a configured interval and adds a fixed amount to each player's resource balance. |
| Resource cost | A condition checks whether the player has sufficient balance. An action deducts the cost if it passes. |
| Harvesting | A unit arrives at a resource source. An event fires. An action adds resources to the owning player's balance. |
| Upkeep | A timer trigger checks each player's supply used vs supply cap and applies the configured tax rate. |
| Bounty | A unit-death event fires. A condition checks the Gives Bounty flag. An action awards the bounty amount. |
| Resource sharing | A trigger reads one player's balance, deducts the amount, and adds it to another player's balance. |
| Win condition based on resources | A timer trigger checks whether a player's resource balance meets a threshold. |

## 5.4 Event Categories

| Category | What Triggers These Events | Examples |
|----------|---------------------------|---------|
| Unit Events | Anything that happens to or is done by any unit. | Unit enters map, unit dies, unit is attacked, unit begins casting. |
| Player-Unit Events | A specific player's unit does something. | Player 1's unit dies, Player 2's unit casts a spell. |
| Player Events | Anything at the player level. | Player leaves, player types a chat message. |
| Timer Events | A configured timer expires. | Wave spawn timer fires, match countdown reaches zero. |
| Region Events | A unit crosses a region boundary. | Unit enters base region, unit leaves combat zone. |
| Game Events | Session-level state changes. | Game starts, victory condition met. |
| Destructable Events | Anything that happens to a destructable. | Destructable damaged, destructable dies. |
| Item Events | Anything that happens to an item. | Item picked up, item used, item sold. |
| Dialog Events | A player interacts with a dialog element. | Player clicks a dialog button. |

## 5.5 Condition Types

| Condition Type | What It Checks |
|---------------|----------------|
| Unit Condition | Properties of a unit: owner, type, classification, HP, mana, level, position, state. |
| Player Condition | Properties of a player: resource balance, supply state, upkeep tier, alliance flags. |
| Comparison | Whether a numeric value meets a threshold: equal, greater, less, etc. |
| Boolean | Whether a boolean variable or flag is true or false. |
| String Match | Whether a string value matches or contains a configured string. |
| Game State | Whether a session-level state flag is active. |
| Region Check | Whether a unit or point is currently inside a defined region. |
| Random Chance | A percentage roll: evaluates true N% of the time. |

## 5.6 Action Categories

| Category | What These Actions Do |
|----------|----------------------|
| Unit Actions | Create, destroy, move, order, modify, damage, heal, kill, resurrect, add/remove abilities, apply/remove effects, change owner, change stats. |
| Player Actions | Modify resource balances, set supply values, set alliance flags, defeat or victory a player, set tech researched. |
| Item Actions | Create items, destroy items, move items between inventories, modify item charges. |
| Destructable Actions | Damage, kill, heal, show/hide, set invulnerability. |
| Region Actions | Create, move, and resize regions at runtime. |
| Trigger Actions | Enable, disable, destroy, or run a named trigger. |
| Timer Actions | Start, pause, reset, or destroy a timer. Create timer dialogs. |
| Camera Actions | Set position, angle, distance, and field of view for a player. Pan and shake. |
| Sound Actions | Play, stop, pause, and control volume and pitch of sounds and music. |
| Visual Effect Actions | Create particle effects, weather effects, lightning, terrain deformations, and world images. |
| UI Actions | Create and manage leaderboards, multiboards, dialogs, quests, and floating text. |
| Game Actions | End the session. Set game speed. Display cinematic sequences. |
| Variable Actions | Set, increment, decrement, and randomize variable values. |

## 5.7 The Rule System and Other Layers

| Relationship | Description |
|-------------|-------------|
| Rule System ↔ Layer 1 | Triggers read and write every property of every unit, item, and destructable. |
| Rule System ↔ Layer 2 | Triggers read and write every player economy state. They set alliance flags. They defeat and victory players. |
| Rule System ↔ Layer 3 | Triggers reference unit type definitions to create instances. They check and modify tech tree state. They do not modify definitions themselves. |
| Rule System ↔ Layer 5 | Triggers create and destroy timers, regions, groups, effects, and UI elements. Layer 5 exists to serve the Rule System. |

---

# 6. Layer 5: Engine Utilities

Engine Utilities are the internal machinery the Rule System operates. They are not game objects — they have no position in the world, no health, and cannot be targeted by players.

| Category | Types Included |
|----------|---------------|
| Time | Timer, Timer Dialog |
| Space | Location, Rect, Region |
| Collections | Unit Group, Player Group, Unit Pool, Item Pool |
| Logic | Trigger Handle, Condition Handle, Action Handle, Event Handle, Boolean Expression |
| UI | Leaderboard, Multiboard, Dialog, Quest, Defeat Condition, Floating Text |
| Visual Effects | Particle Effect, Weather Effect, Fog Modifier, Lightning Effect, Terrain Deformation, Image, Ubersplat |
| Camera | Camera Setup |
| Sound | Sound |
| Data Persistence | Persistence Configuration, Persistence Store |

## 6.1 Time

### Timer

| Property | Description |
|----------|-------------|
| Duration | Countdown length in seconds. |
| Is Repeating | Whether the timer auto-resets and fires again after expiring. |
| Is Running | Whether the timer is currently counting down. |
| Elapsed Time | Time passed since start or last reset. Read-only. |
| Remaining Time | Time remaining until expiry. Read-only. |

### Timer Dialog

| Property | Description |
|----------|-------------|
| Linked Timer | The timer whose remaining time is displayed. |
| Title | Label shown above the countdown. |
| Is Visible | Whether currently shown to players. |
| Visible To | The set of players who see this timer dialog. |

## 6.2 Space

### Location

| Property | Description |
|----------|-------------|
| X | Horizontal world coordinate. |
| Y | Vertical world coordinate. |
| Z | Height at this point, sampled from terrain. Read-only. |

### Rect

| Property | Description |
|----------|-------------|
| Min X / Min Y | Bottom-left corner. |
| Max X / Max Y | Top-right corner. |
| Center | Computed center point. Read-only. |

### Region

> Regions are the primary spatial tool for game logic: base boundaries, spawn zones, trigger areas, dungeon entrances, and capture points.

| Property | Description |
|----------|-------------|
| Name | Designer-assigned label for rule reference. |
| Shape | Rectangle / Circle / Polygon. |
| Position | World coordinates of the anchor point. |
| Size | Dimensions (width/height or radius). |
| Is Active | Whether currently firing entry/exit events. |

## 6.3 Collections

### Unit Group

| Property | Description |
|----------|-------------|
| Members | The set of unit references in this group. |
| Count | Number of units. Read-only. |
| Filter | The condition used to populate the group. |

### Player Group

| Property | Description |
|----------|-------------|
| Members | Set of player references. |
| Count | Number of players. Read-only. |

### Unit Pool

| Property | Description |
|----------|-------------|
| Entries | List of Unit Types each with a probability weight. |
| Total Weight | Sum of all weights. Read-only. |

### Item Pool

| Property | Description |
|----------|-------------|
| Entries | List of Item Types each with a probability weight. |
| Total Weight | Sum of all weights. Read-only. |

## 6.4 Logic

| Type | Description |
|------|-------------|
| Trigger Handle | A reference to a named trigger. Used to enable, disable, destroy, or run it from another trigger. |
| Trigger Condition Handle | A reference to a condition registered on a trigger. Can be added or removed at runtime. |
| Trigger Action Handle | A reference to an action registered on a trigger. Can be added or removed at runtime. |
| Event Handle | A reference to an event listener on a trigger. Can be added or removed at runtime. |
| Boolean Expression | A composable boolean value built from conditions combined with AND/OR/NOT. |

## 6.5 UI

### Leaderboard

| Property | Description |
|----------|-------------|
| Title | Header text above the leaderboard. |
| Entries | Player entries, each with label, numeric value, and optional icon. |
| Sort Order | By value ascending/descending, label, or player index. |
| Is Visible / Visible To | Visibility control per player. |

### Multiboard

| Property | Description |
|----------|-------------|
| Title | Header text. |
| Rows / Columns | Grid dimensions. |
| Cells | Grid of text/icon values with per-cell width. |
| Is Visible / Is Minimized | Visibility and collapse state. |

### Dialog

| Property | Description |
|----------|-------------|
| Title | Heading text. |
| Buttons | List of buttons with labels and optional hotkeys. |
| Is Visible / Visible To | Visibility per player. |

### Quest & Quest Item

| Property | Description |
|----------|-------------|
| Title / Description / Icon | Quest log content. |
| State | Undiscovered / Discovered / Completed / Failed. |
| Is Required | Whether this is a required or optional objective. |
| Quest Items | List of sub-objectives, each with description and completed flag. |

### Defeat Condition

| Property | Description |
|----------|-------------|
| Description | Text explaining the defeat condition. |
| Is Active | Whether currently in effect. |

### Floating Text

| Property | Description |
|----------|-------------|
| Text / Position / Size / Color | Content and appearance. |
| Velocity | Drift direction and speed. |
| Fade Point / Lifespan | When fading begins and total duration. |
| Is Visible / Visible To | Visibility per player. |

## 6.6 Visual Effects

### Particle Effect

| Property | Description |
|----------|-------------|
| Effect Type | Visual asset definition. |
| Position / Attached Unit / Attachment Point | World placement or unit anchoring. |
| Scale / Facing | Size and orientation. |

### Weather Effect

| Property | Description |
|----------|-------------|
| Effect Type | Rain / Snow / Blizzard / Wind / Leaves / Fire Rain / etc. |
| Area | Rectangular map area the effect covers. |
| Is Visible | Whether currently active. |

### Fog Modifier

| Property | Description |
|----------|-------------|
| Area | Region or rect this modifier applies to. |
| Visibility State | Reveals or hides the area. |
| Fog State | Never Seen / Fogged / Visible. |
| Applies To / Is Active | Player filter and active state. |

### Lightning Effect

| Property | Description |
|----------|-------------|
| Effect Type | Visual style. |
| Source Point / Target Point | Bolt endpoints, updatable at runtime. |
| Alpha | Opacity. |

### Terrain Deformation

| Property | Description |
|----------|-------------|
| Type | Crater / Ripple / Wave / Updraft. |
| Position / Radius | Center and affected area. |
| Depth / Height / Duration | Shape magnitude and persistence. |

### Image

| Property | Description |
|----------|-------------|
| Texture Path | Image asset. |
| Position / Size | World placement and dimensions. |
| Render Layer | Below Terrain / Above Terrain / Above Water / Above Units. |
| Color / Is Visible | Tint and visibility. |

### Ubersplat

| Property | Description |
|----------|-------------|
| Texture Path | Decal asset. |
| Position / Size / Color | Placement, scale, and tint. |
| Is Visible / Permanent | Visibility and persistence. |

## 6.7 Camera

### Camera Setup

| Property | Description |
|----------|-------------|
| Name | Designer label for rule reference. |
| Target Position / Distance / Angle of Attack | Core viewport parameters. |
| Rotation / Roll / Field of View / Far Clipping | Additional viewport parameters. |

## 6.8 Sound

| Property | Description |
|----------|-------------|
| Asset Path | Audio file. |
| Volume / Pitch | Playback levels. |
| Is 3D / Position | Whether positionally placed in the world. |
| Minimum / Maximum Distance | For 3D sounds: volume falloff range. |
| Channel | Music / SFX / UI / Ambient. |
| Is Looping | Whether the sound repeats. |

## 6.9 Data Persistence

Data Persistence is an optional, opt-in engine feature for state that must survive between play sessions.

### Persistence Configuration

| Property | Description |
|----------|-------------|
| Is Enabled | Boolean. Set per game implementation. |
| Scope | Per Player / Per Session / Global. |
| Persistent Parameters | Named list of values to save. Each has a name, data type, and default value. |
| Save Trigger | The rule event that causes the engine to write current values to storage. |
| Load Trigger | The rule event that causes the engine to read saved values into the session. |
| Reset Condition | Optional rule condition that clears all saved data and restores defaults. |

### Persistence Store

| Property | Description |
|----------|-------------|
| Key | The parameter name being read or written. |
| Value | The current value. Type must match the declared type for this key. |
| Is Loaded | Whether a saved value exists. If false, the default value is used. |

## 6.10 Engine Utility Lifecycle

| Utility | Typical Lifetime | Destroyed By |
|---------|-----------------|--------------|
| Timer | Duration of its purpose | Rule action or session end |
| Timer Dialog | Duration of countdown display | Rule action or session end |
| Location | Single rule execution | Rule action immediately after use |
| Rect | Single execution or session-long | Rule action or session end |
| Region | Session-long | Rule action or session end |
| Unit Group / Player Group | Single execution | Rule action immediately after use |
| Unit Pool / Item Pool | Session-long or per-wave | Rule action or session end |
| Particle Effect | Visual duration | Rule action on completion or session end |
| Weather Effect | Game phase or session-long | Rule action or session end |
| Fog Modifier | Game phase or session-long | Rule action or session end |
| Lightning Effect | Ability duration | Rule action when no longer needed |
| Terrain Deformation | Permanent or configured duration | Duration expiry or session end |
| Image / Ubersplat | Event-based or session-long | Rule action or session end |
| Leaderboard / Multiboard | Session-long | Rule action or session end |
| Dialog | Until dismissed | Rule action after player responds |
| Quest | Session-long | Rule action or session end |
| Floating Text | Configured lifespan | Automatic expiry or rule action |
| Sound | Playback duration | Completion, rule action, or session end |
| Camera Setup | Session-long reference | Session end |
| Persistence Store | Cross-session | Reset condition or explicit rule action |

---

# Appendix A: Complete Rule System Vocabulary

> This appendix is a reference list, not a design document. It catalogs the complete vocabulary of events, conditions, and actions available in the rule system. This list is open — new entries can be added as game-specific needs are identified.

---

## A.1 Events

### Unit Events

| Event | Description |
|-------|-------------|
| A unit enters the map | Fires when any unit is created or placed in the game world. |
| A unit leaves the map | Fires when any unit is removed from the game world. |
| A unit dies | Fires when a unit's HP reaches zero. |
| A unit is attacked | Fires when a unit is targeted by an attack. |
| A unit is damaged | Fires when a unit takes damage from any source. |
| A unit is healed | Fires when a unit regains HP. |
| A unit begins casting an ability | Fires at the start of a cast animation. |
| A unit finishes casting an ability | Fires when a cast completes and the effect triggers. |
| A unit's ability is interrupted | Fires when a channel or cast is cancelled. |
| A unit acquires an item | Fires when a unit picks up or is given an item. |
| A unit loses an item | Fires when a unit drops or has an item removed. |
| A unit uses an item | Fires when a unit activates a consumable or charged item. |
| A unit changes owner | Fires when ownership is transferred to a different player. |
| A unit is selected / deselected | Fires when a player's selection changes. |
| A unit is ordered to move / attack | Fires when a unit receives a move or attack command. |
| A unit begins / finishes training another unit | Fires at the start or completion of unit production. |
| A unit begins / finishes constructing a building | Fires at the start or completion of building construction. |
| A unit begins / finishes researching an upgrade | Fires at the start or completion of research. |
| A unit is revived | Fires when a hero returns after death. |
| A unit gains a level / gains experience | Fires when a hero levels up or receives XP. |
| A unit learns an ability | Fires when a hero spends an ability point. |
| A unit is summoned | Fires when a unit is created by a summon ability. |
| A unit is loaded / unloaded from a transport | Fires when a unit boards or exits a transport. |
| A unit enters / leaves range of a point | Fires when a unit crosses a configured distance threshold. |
| A unit is hidden / shown | Fires when a unit's visibility state changes. |
| A unit is paused / unpaused | Fires when a unit's pause state changes. |

### Player Events

| Event | Description |
|-------|-------------|
| A player leaves the game | Fires when a player disconnects or surrenders. |
| A player types a chat message | Fires when a player sends chat. Can filter by text content. |
| A player earns / spends resources | Fires when a player's resource balance changes. |
| A player's supply changes | Fires when supply used or supply cap changes. |
| A player selects / deselects a unit | Fires when a player's selection changes. |
| A player clicks on the map | Fires when a player issues a right-click move order on terrain. |
| A player presses a key | Fires when a player presses a configured hotkey. |
| A player's alliance changes | Fires when an alliance flag between two players is modified. |
| A player is defeated / wins | Fires when a player's defeat or victory condition triggers. |

### Timer Events

| Event | Description |
|-------|-------------|
| A timer expires | Fires when a specific timer counts to zero. |
| Every N seconds (periodic) | A repeating timer that fires at a fixed interval. |

### Region Events

| Event | Description |
|-------|-------------|
| A unit enters a region | Fires when any unit crosses into a region boundary. |
| A unit leaves a region | Fires when any unit crosses out of a region boundary. |

### Game Events

| Event | Description |
|-------|-------------|
| The game starts | Fires once at session start, after all initialization. |
| Map initialization | Fires during setup before the game starts. |
| A player wins / loses the game | Fires when a victory or defeat is declared. |
| Game state changes | Fires when a global game state flag is modified. |

### Destructable Events

| Event | Description |
|-------|-------------|
| A destructable is damaged | Fires when any destructable takes damage. |
| A destructable dies | Fires when a destructable's HP reaches zero. |
| A destructable is targeted | Fires when a destructable is targeted by an attack or ability. |

### Item Events

| Event | Description |
|-------|-------------|
| An item is picked up / dropped | Fires when a unit acquires or drops an item. |
| An item is used | Fires when a unit activates a consumable or charged item. |
| An item is sold / purchased | Fires when a unit sells or buys an item at a shop. |
| An item stack is depleted | Fires when the last charge of a charged item is consumed. |

### Dialog Events

| Event | Description |
|-------|-------------|
| A player clicks a dialog button | Fires when a player clicks any button in a dialog popup. |

---

## A.2 Conditions

### Unit Conditions

| Condition | Description |
|-----------|-------------|
| Unit is alive / dead | Whether the unit is currently alive or dead. |
| Unit is of type | Whether the unit matches a specific Unit Type definition. |
| Unit has classification | Whether the unit has a specific classification flag. |
| Unit is owned by player / ally / enemy | Ownership and team relationship checks. |
| Unit has ability / effect / item of type | Presence checks for attached capabilities or items. |
| Unit HP / mana / level comparison | Whether a stat meets a numeric threshold. |
| Unit is in region / within range | Spatial position checks. |
| Unit is visible to player | Whether the unit is visible through fog of war. |
| Unit is paused / hidden / summoned | State flag checks. |
| Unit is a hero / building | Sub-type checks. |

### Player Conditions

| Condition | Description |
|-----------|-------------|
| Player resource balance comparison | Whether a resource balance meets a threshold. |
| Player has enough resources | Whether a player can afford a cost across multiple resources. |
| Player supply used / cap comparison | Supply state threshold checks. |
| Player alliance flag checks | Whether specific alliance flags are set between two players. |
| Player slot state / controller type | Whether a slot is active, human, or computer. |
| Player has researched upgrade | Whether a specific upgrade is complete at a specific level. |
| Player has tech available | Whether a unit type or upgrade is currently unlocked. |
| Player is on team | Whether a player belongs to a specified team. |

### Comparison & Logical Conditions

| Condition | Description |
|-----------|-------------|
| Integer / real comparison | Numeric comparison: equal, not equal, greater, less, etc. |
| String comparison | Whether two strings are equal or one contains the other. |
| Boolean check | Whether a boolean variable or flag is true or false. |
| Random chance | Evaluates true with a configured percentage probability. |
| Point in region / unit in region | Spatial containment checks. |
| Distance between two points | Whether a distance meets a numeric threshold. |
| Terrain is pathable | Whether a location is traversable by a movement type. |

---

## A.3 Actions

### Unit Actions

| Action | Description |
|--------|-------------|
| Create unit at point | Instantiate a unit of a specified type at a location, owned by a player. |
| Remove / kill unit | Remove without events, or kill by setting HP to zero. |
| Damage / heal unit | Deal damage of a specified type or restore HP. |
| Set unit HP / mana / max HP / max mana | Direct stat assignments. |
| Set unit move speed / attack speed / armor | Combat stat overrides. |
| Move unit to point (instant) | Reposition without movement. |
| Order unit to move / attack / cast / stop / hold | Issue movement and command orders. |
| Pause / unpause unit | Toggle a unit's ability to act. |
| Hide / show unit | Toggle world presence without destroying. |
| Change unit owner | Transfer ownership to a different player. |
| Add / remove ability | Attach or detach an ability definition at runtime. |
| Set ability level | Set the current level of an ability on a unit. |
| Apply / remove effect | Apply or remove a buff/debuff definition. |
| Add / remove / drop item | Inventory management for a unit. |
| Set unit invulnerable / vulnerable | Toggle damage immunity. |
| Revive hero at point | Bring a dead hero back to life. |
| Set hero level / add XP / set attribute | Hero progression controls. |
| Select / deselect unit for player | Force selection state for a player. |
| Play unit animation / set facing / set scale / set color | Visual property overrides. |

### Player Actions

| Action | Description |
|--------|-------------|
| Add / remove / set resource balance | Modify a player's balance of any named resource. |
| Set supply cap / supply cap ceiling | Override supply capacity values. |
| Set alliance flag | Set a specific alliance flag between two players. |
| Set player color / name | Change player display properties. |
| Defeat / victory / remove player | Change a player's session state. |
| Set tech researched / tech available | Override tech tree state. |
| Set player controller | Change between human, computer, and neutral. |
| Set gives bounty / set handicap | Economy and balance modifiers. |

### Item & Destructable Actions

| Action | Description |
|--------|-------------|
| Create / remove / move item | Place, destroy, or relocate items. |
| Set item charges / invulnerable / visible | Item state overrides. |
| Create / kill / remove destructable | Place, kill, or remove destructables. |
| Damage / heal / set invulnerable destructable | Destructable state overrides. |
| Show / hide destructable / play animation | Visual and state controls. |

### Trigger & Flow Actions

| Action | Description |
|--------|-------------|
| Run / enable / disable / destroy trigger | Trigger lifecycle management. |
| Skip remaining actions | Stop the current trigger's action list. |
| Wait N seconds | Pause execution before continuing. |
| For each unit in group | Iterate over a unit group. |
| For each player in force | Iterate over a player group. |
| If / Then / Else | Inline conditional branching. |

### Timer, Camera, Sound, and Visual Effect Actions

| Action | Description |
|--------|-------------|
| Start / pause / reset / destroy timer | Timer lifecycle controls. |
| Create / show / hide / destroy timer dialog | Timer display management. |
| Set camera position / angle / pan / shake / lock to unit | Camera control per player. |
| Play / stop / pause / set volume sound / music | Audio control. |
| Create / destroy particle effect | World visual effects. |
| Create / remove weather effect | Environmental atmosphere. |
| Set / remove fog modifier | Fog of war overrides. |
| Create / move / destroy lightning effect | Beam visuals. |
| Create terrain deformation | Runtime terrain modification. |
| Create / destroy image / ubersplat | World decals and overlays. |

### UI Actions

| Action | Description |
|--------|-------------|
| Display message to player / all players / timed | Chat and notification messages. |
| Create / update / show / hide / destroy leaderboard | Ranked score display. |
| Add / remove / set player entry on leaderboard | Leaderboard data management. |
| Create / set / show / hide / destroy multiboard | Grid panel management. |
| Create / add button / show / hide / destroy dialog | Modal popup management. |
| Create / update / complete / fail quest | Quest log management. |
| Add / complete quest requirement | Sub-objective management. |
| Create defeat condition / set active | Defeat conditions panel. |
| Create / set / destroy floating text | World-space text labels. |

### Variable Actions

| Action | Description |
|--------|-------------|
| Set variable | Assign a value to any typed variable. |
| Increment / decrement integer variable | Numeric variable arithmetic. |
| Set random integer / real / boolean | Randomized variable assignment. |
| Pick random unit from group | Select a random unit from a unit group. |
| Pick random item from pool | Select a random item type from an item pool. |
