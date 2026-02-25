# Technical Implementation Plan: Nexus Engine Layer 3-5 + Legion Mobile MVP

## Executive Summary

**Goal:** Complete missing engine layers (3-5) and deliver playable Legion Mobile MVP to validate the configurable architecture.

**Timeline:** 8 weeks to playable Legion Mobile MVP with separate repositories

**Strategy:** Incremental implementation - build only what Legion needs first, complete full engine later

**Tech Stack:**
- **Client**: Unity 6.3 LTS, .NET 8.0, C# 10+
- **Backend** (Phase 4+): Go 1.26, PostgreSQL, Redis
- **Containers**: Podman (not Docker)
- **CI/CD**: GitHub Actions
- **Config Format**: Hybrid YAML → JSON

**Repository Approach:**
- **nexus-engine**: Unity Package (UPM) with API/architecture docs
- **legion-mobile**: Unity Project importing engine package, game-specific docs
- **nexus-backend**: Go services with backend docs (Phase 4+)
- **nexus-tools**: Dev tooling with tool docs (Phase 3+)
- **game-design-docs**: Product team's GDD files ONLY (separate from technical docs)

---

## Current State Assessment

### ✅ Complete (95%+ test coverage)
- **Core**: EventBus, GameSession, ConfigLoader
- **Layer 1**: Unit, Hero, Building base classes
- **Layer 2**: Player, Economy systems
- **Architecture**: Clean 5-layer structure, proper assembly definitions
- **Development Workflow**: Auto-finding references pattern, extensive logging

### ❌ Missing (Blocks Legion Mobile MVP)
- **Layer 3**: UnitType configs (YAML), Abilities, Effects
- **Layer 4**: Trigger system for win/lose conditions
- **Layer 5**: Timer system, Region system for leak detection
- **Building.ApplyUpgradeStats**: Not implemented (lines 119-129)
- **Damage modifiers**: 6×6 matrix not calculated
- **Game content**: No waves, fighters, King, UI
- **Config pipeline**: YAML → JSON validator (Go tool)
- **Scene automation**: Editor menu items for scene setup
- **Debug system**: Keyboard cheat codes for testing

---

## Implementation Roadmap

### Phase 1: Engine Critical Path (Weeks 1-3)
**Deliverable:** Minimal viable engine features for Legion Mobile

#### Week 1: Data Foundation + Damage System + Config Pipeline

**1. Create Config Pipeline (Go Tool)**
- YAML schema for unit types
- Go validator: `nexus-tools/config-validator/`
- Convert YAML → JSON at build time
- Schema validation catches errors before runtime

**2. Create UnitType YAML Configs** (Layer 3)
```yaml
# configs/units/fighter_conscript.yaml
unitType: fighter_conscript
displayName: "Conscript"
baseType: building  # Buildings can attack
maxHP: 500
damage: 25
attackSpeed: 1.0
attackRange: 600
moveSpeed: 0  # Buildings don't move
armorType: medium
attackType: normal
cost:
  gold: 100
  lumber: 0
abilities: []
```

**3. Create ConfigLoader for Unit Types** (Layer 3)
- Load JSON at runtime from Resources/
- Deserialize to C# `UnitTypeConfig` class
- Cache loaded configs

**4. Create DamageCalculator.cs** (Layer 1)
- Static utility class with 6×6 damage modifier matrix
- `CalculateDamage(baseDamage, attackType, armorType)` method
- Integrate into `Unit.TakeDamage()`

**5. Fix Building.ApplyUpgradeStats** (Layer 1)
- Add protected setters to Unit.cs: `ModifyMaxHP()`, `ModifyDamage()`, `ModifyAttackSpeed()`
- Implement stat modification in Building.cs
- Track total investment for accurate sell refunds

**6. Create Editor Automation Scripts**
- `Tools/Nexus Arena/Setup Scene` - Auto-create GameSession, EventBus, etc.
- `Tools/Nexus Arena/Validate Scene Setup` - Check scene has required objects
- `Tools/Nexus Arena/Create Fighter Prefab` - Auto-generate fighter with components

**7. Create Debug Controller**
- Keyboard cheats: G = add gold, L = add lumber, N = next wave, K = kill all creeps
- H = show help menu
- 1/2/3 = spawn fighters, R = reset, P = pause

**Files to create/modify:**
- **Go Tool**: `/nexus-tools/config-validator/cmd/main.go` (NEW)
- **Configs**: `/Assets/GameConfigs/Units/fighter_conscript.yaml` (NEW, YAML source)
- **Configs**: `/Assets/Resources/Configs/Units/fighter_conscript.json` (GENERATED at build)
- **Layer 3**: `/Assets/NexusEngine/Layer3_DataDefinitions/UnitTypes/UnitTypeConfig.cs` (NEW, C# class)
- **Layer 3**: `/Assets/NexusEngine/Layer3_DataDefinitions/UnitTypes/UnitTypeLoader.cs` (NEW, loads JSON)
- **Layer 1**: `/Assets/NexusEngine/Layer1_WorldObjects/Utilities/DamageCalculator.cs` (NEW)
- **Layer 1**: `/Assets/NexusEngine/Layer1_WorldObjects/Units/Unit.cs` (MODIFY - add protected setters)
- **Layer 1**: `/Assets/NexusEngine/Layer1_WorldObjects/Buildings/Building.cs` (MODIFY - implement ApplyUpgradeStats)
- **Editor**: `/Assets/NexusEngine/Editor/SceneSetupTools.cs` (NEW)
- **Debug**: `/Assets/NexusEngine/Debug/DebugController.cs` (NEW)

#### Week 2: Core Utilities + Scene Setup

**1. Create GameTimer.cs** (Layer 5)
- Countdown timer with OnComplete callback
- Pause/Resume functionality
- UI integration hooks (events, no actual UI)

**2. Create Region.cs** (Layer 5)
- Spatial trigger system (bounds-based)
- OnUnitEnter/OnUnitExit events
- Auto-detects units via Physics.OverlapBox
- Used for leak detection (units past King position)

**3. Create UIEventBridge.cs** (Layer 5)
- Translates EventBus events to UI-friendly events
- No actual UI implementation, just event translation layer
- Example: `UnitDiedEvent` → `OnUnitDiedForUI(unitName, killerName)`

**4. Create Legion Mobile Scene (Automated)**
- Run `Tools > Nexus Arena > Setup Legion Mobile Scene`
- Auto-creates: GameSession, BuildGrid (6×7), Lane pathfinding, King area, UI navigation
- Portrait orientation, touch-optimized camera
- 3D geometric art setup (cubes for fighters, spheres for creeps, cylinder for King)

**5. Create 3D Geometric Prefabs**
- Fighter Tier 1: Green cube (1x1x1)
- Fighter Tier 2: Yellow cube (1x1x1.2)
- Fighter Tier 3: Orange cube (1x1x1.5)
- Creep: Red sphere (radius 0.5)
- King: Golden cylinder (radius 1, height 2) with crown decoration (yellow cone on top)

**Files to create:**
- `/Assets/NexusEngine/Layer5_EngineUtilities/Timers/GameTimer.cs` (NEW)
- `/Assets/NexusEngine/Layer5_EngineUtilities/Regions/Region.cs` (NEW)
- `/Assets/NexusEngine/Layer5_EngineUtilities/UI/UIEventBridge.cs` (NEW)
- `/Assets/NexusEngine/Editor/LegionMobileSceneSetup.cs` (NEW - MenuItem tools)
- `/Assets/Prefabs/Fighters/FighterTier1.prefab` (NEW - green cube)
- `/Assets/Prefabs/Fighters/FighterTier2.prefab` (NEW - yellow cube)
- `/Assets/Prefabs/Fighters/FighterTier3.prefab` (NEW - orange cube)
- `/Assets/Prefabs/Creeps/CreepBasic.prefab` (NEW - red sphere)
- `/Assets/Prefabs/King/King.prefab` (NEW - golden cylinder + crown)

#### Week 3: Minimal Rule System

**1. Create Trigger.cs** (Layer 4)
- Base class for all triggers
- Event-Condition-Action pattern
- Subscribe to EventBus events
- Execute actions when conditions met

**2. Create OnEventTrigger.cs** (Layer 4)
- Fires when specific event occurs
- Example: OnWaveComplete, OnKingDied, OnAllWavesComplete

**3. Create Condition.cs** (Layer 4)
- Base class for conditions
- Example: CheckUnitType, CheckResourceAmount, CheckWaveNumber

**4. Create Action.cs** (Layer 4)
- Base class for all actions
- Implement 5 actions:
  - `SpawnUnitAction` - Spawn unit from config
  - `ChangeGameStateAction` - Transition game state
  - `EndGameAction` - Victory or defeat
  - `TeleportUnitAction` - Move unit to position (leak mechanic)
  - `AddResourcesAction` - Award gold/lumber

**5. Create RuleEngine.cs** (Layer 4)
- Manages trigger lifecycle
- Registers triggers with EventBus
- Executes actions in order

**Files to create:**
- `/Assets/NexusEngine/Layer4_RuleSystem/Triggers/Trigger.cs` (NEW)
- `/Assets/NexusEngine/Layer4_RuleSystem/Triggers/OnEventTrigger.cs` (NEW)
- `/Assets/NexusEngine/Layer4_RuleSystem/Conditions/Condition.cs` (NEW)
- `/Assets/NexusEngine/Layer4_RuleSystem/Conditions/CheckUnitType.cs` (NEW)
- `/Assets/NexusEngine/Layer4_RuleSystem/Actions/Action.cs` (NEW)
- `/Assets/NexusEngine/Layer4_RuleSystem/Actions/SpawnUnitAction.cs` (NEW)
- `/Assets/NexusEngine/Layer4_RuleSystem/Actions/ChangeGameStateAction.cs` (NEW)
- `/Assets/NexusEngine/Layer4_RuleSystem/Actions/EndGameAction.cs` (NEW)
- `/Assets/NexusEngine/Layer4_RuleSystem/Actions/TeleportUnitAction.cs` (NEW)
- `/Assets/NexusEngine/Layer4_RuleSystem/Actions/AddResourcesAction.cs` (NEW)
- `/Assets/NexusEngine/Layer4_RuleSystem/RuleEngine.cs` (NEW)

**Phase 1 Exit Criteria:**
- ✅ YAML configs convert to JSON correctly
- ✅ Units spawn from JSON configs
- ✅ Damage calculation includes armor/attack type modifiers
- ✅ Building upgrades apply stat increases correctly
- ✅ Timers countdown and fire callbacks
- ✅ Regions detect unit entry/exit
- ✅ Triggers fire on game events (win/lose conditions work)
- ✅ Scene setup via menu items (no manual Inspector work)
- ✅ Debug cheats work (press H for help)

---

### Phase 2: Legion Mobile MVP (Weeks 4-7)
**Deliverable:** Playable 10-wave tower defense game

**NOTE:** All Legion Mobile code will be in the current repo until Phase 3 separation.

#### Week 4: Wave & Phase System

**1. Create WaveSpawner.cs**
- Spawn waves from JSON configs
- Each wave defined in YAML (convert to JSON)
- Example wave config:
```yaml
# configs/waves/wave_1.yaml
waveNumber: 1
creepCount: 10
creepType: creep_basic
spawnInterval: 1.0  # seconds between spawns
goldReward: 100
lumberReward: 0
```

**2. Create PhaseManager.cs**
- Build phase → Combat phase switching
- Build phase: 10-second timer
- Combat phase: until all creeps dead or leaked
- Integrates with GameSession.SetState()

**3. Create BuildGrid.cs**
- 6×7 grid for fighter placement
- Touch input: tap cell to place fighter
- Placement validation (cell empty, has resources)
- Auto-finds Economy system to deduct costs
- **CRITICAL**: Uses auto-finding pattern (no Inspector assignment)

**4. Create CombatController.cs**
- Auto-attack loop for fighters
- Target selection (nearest enemy in range)
- Attack animation triggers
- Damage application via DamageCalculator

**Files to create:**
- `/Assets/GameConfigs/Waves/wave_1.yaml` → `wave_10.yaml` (NEW, YAML source)
- `/Assets/Resources/Configs/Waves/wave_1.json` → `wave_10.json` (GENERATED)
- `/Assets/LegionMobile/Scripts/WaveSpawner.cs` (NEW)
- `/Assets/LegionMobile/Scripts/PhaseManager.cs` (NEW)
- `/Assets/LegionMobile/Scripts/BuildGrid.cs` (NEW)
- `/Assets/LegionMobile/Scripts/CombatController.cs` (NEW)

#### Week 5: Fighter & King

**1. Create 3 Fighter Unit Configs (YAML)**
```yaml
# fighter_conscript.yaml - Tier 1
unitType: fighter_conscript
displayName: "Conscript"
maxHP: 500
damage: 25
attackSpeed: 1.0
attackRange: 600
armorType: medium
attackType: normal
cost: {gold: 100, lumber: 0}
prefabPath: "Prefabs/Fighters/FighterTier1"
```

```yaml
# fighter_ranger.yaml - Tier 2 (ranged, pierce damage)
unitType: fighter_ranger
displayName: "Ranger"
maxHP: 400
damage: 30
attackSpeed: 1.5
attackRange: 800
armorType: light
attackType: pierce
cost: {gold: 150, lumber: 0}
prefabPath: "Prefabs/Fighters/FighterTier2"
```

```yaml
# fighter_shieldbearer.yaml - Tier 3 (tank)
unitType: fighter_shieldbearer
displayName: "Shieldbearer"
maxHP: 800
damage: 20
attackSpeed: 0.8
attackRange: 400
armorType: heavy
attackType: normal
cost: {gold: 200, lumber: 0}
prefabPath: "Prefabs/Fighters/FighterTier3"
```

**2. Create King.cs** (extends Hero)
- 3 active abilities: Stomp, Shockwave, Immolation
- 3 upgradeable stats: Attack, Armor, HP Regen
- Abilities use Lumber cost
- **Auto-finds** itself (singleton pattern or tag-based)

**3. Create Ability System** (Layer 3/4)
- AbilityConfig (YAML → JSON)
- Ability.cs base class
- CooldownManager.cs
- Effects (damage, heal, buff)

**Files to create:**
- `/Assets/GameConfigs/Units/fighter_conscript.yaml` (NEW)
- `/Assets/GameConfigs/Units/fighter_ranger.yaml` (NEW)
- `/Assets/GameConfigs/Units/fighter_shieldbearer.yaml` (NEW)
- `/Assets/GameConfigs/Units/king.yaml` (NEW)
- `/Assets/LegionMobile/Scripts/King.cs` (NEW)
- `/Assets/NexusEngine/Layer3_DataDefinitions/Abilities/AbilityConfig.cs` (NEW)
- `/Assets/NexusEngine/Layer3_DataDefinitions/Abilities/Ability.cs` (NEW)
- `/Assets/NexusEngine/Layer3_DataDefinitions/Abilities/CooldownManager.cs` (NEW)

#### Week 6-7: Economy, Leak, Win/Lose + Minimal UI

**1. Integrate Economy System**
- Connect to BuildGrid for fighter placement costs
- Award gold on creep kill (via EventBus)
- Award gold/lumber on wave complete
- Lumber from Wisps (passive income system)

**2. Create LeakDetector.cs**
- Uses Region system to detect units past lane end
- Teleports leaked creeps to King area
- King takes damage from leaked units
- Fires `CreepLeakedEvent`

**3. Create Win/Lose Triggers**
- `OnAllWavesComplete` → Victory
- `OnKingDied` → Defeat
- Uses RuleEngine to manage

**4. Create Minimal UI (Code-Driven)**
- **CRITICAL CONSTRAINT**: Zero manual Unity UI work
- All UI elements created via code
- UI auto-finds game systems (no Inspector assignment)
- Components:
  - ResourceDisplay (Gold/Lumber balance)
  - WaveCounter (Wave X/10)
  - PhaseIndicator (Build Phase / Combat Phase)
  - Timer display
  - Victory/Defeat screens

**5. Create Wisp System**
- Buy Wisps with Gold
- Wisps generate Lumber per wave
- Max 10 Wisps

**6. Create Send System** (stretch goal)
- Buy offensive units with Lumber
- Sends attack enemy (single player: damage King directly)

**Files to create:**
- `/Assets/LegionMobile/Scripts/LeakDetector.cs` (NEW)
- `/Assets/LegionMobile/Scripts/EconomyIntegration.cs` (NEW - connects events)
- `/Assets/LegionMobile/Scripts/WispManager.cs` (NEW)
- `/Assets/LegionMobile/Scripts/SendManager.cs` (NEW)
- `/Assets/LegionMobile/Scripts/UI/ResourceDisplay.cs` (NEW - code-generated UI)
- `/Assets/LegionMobile/Scripts/UI/WaveCounter.cs` (NEW)
- `/Assets/LegionMobile/Scripts/UI/PhaseIndicator.cs` (NEW)
- `/Assets/LegionMobile/Scripts/UI/VictoryDefeatScreen.cs` (NEW)
- `/Assets/LegionMobile/Scripts/Triggers/WinLoseTriggers.cs` (NEW)

**Phase 2 Exit Criteria:**
- ✅ 10 waves playable start to finish
- ✅ Fighters place on 6×7 grid, attack enemies, upgrade
- ✅ King takes damage from leaked units
- ✅ Victory at wave 10 completion
- ✅ Defeat when King dies
- ✅ Economy loop functional (earn gold, spend on fighters)
- ✅ Wisp/Lumber system works
- ✅ All via keyboard (no Inspector assignment needed)
- ✅ 60 FPS on Android device

---

### Phase 3: Multi-Repo Separation + Tooling (Week 8)
**Deliverable:** 4 code repos + 1 docs repo with clean dependency structure

#### Repository Structure

**Repo 1: `nexus-engine` (Unity Package)**
```
nexus-engine/
├── package.json              # Unity package manifest
├── Runtime/
│   ├── Core/
│   ├── Layer1_WorldObjects/
│   ├── Layer2_GameConstructs/
│   ├── Layer3_DataDefinitions/
│   ├── Layer4_RuleSystem/
│   └── Layer5_EngineUtilities/
├── Editor/                   # Editor automation scripts
│   ├── SceneSetupTools.cs
│   └── ConfigImporter.cs
├── Debug/                    # Debug/cheat system
│   └── DebugController.cs
├── Tests/Runtime/            # Unit tests
├── docs/                     # Technical documentation
│   ├── api/                  # API reference (Layer 1-5)
│   ├── architecture/         # Architecture docs
│   └── tutorials/            # Engine usage tutorials
└── README.md                 # Quick start, setup
```

**package.json:**
```json
{
  "name": "com.pizzstudio.nexus-engine",
  "version": "0.2.0",
  "displayName": "Nexus Engine",
  "description": "Configurable mobile RTS/MOBA/TD engine",
  "unity": "6000.0",
  "dependencies": {}
}
```

**Repo 2: `legion-mobile` (Unity Project)**
```
legion-mobile/
├── .github/workflows/        # CI/CD
├── Assets/LegionMobile/
│   ├── Scripts/
│   ├── Prefabs/
│   ├── UI/
│   └── Scenes/
├── Assets/GameConfigs/       # YAML source configs
│   ├── Units/
│   ├── Waves/
│   └── Abilities/
├── Assets/Resources/Configs/ # Generated JSON (git ignored)
├── Packages/manifest.json    # References nexus-engine
├── ProjectSettings/
├── docs/                     # Game-specific docs
│   ├── game-mechanics.md
│   ├── wave-progression.md
│   └── fighter-stats.md
├── Makefile                  # Build automation
├── .editorconfig
├── .env.example
└── README.md
```

**Packages/manifest.json:**
```json
{
  "dependencies": {
    "com.pizzstudio.nexus-engine": "https://github.com/pizzstudio/nexus-engine.git#v0.2.0"
  }
}
```

**Repo 3: `nexus-backend` (Go Services - Phase 4+)**
```
nexus-backend/
├── cmd/
│   ├── api-server/
│   └── game-server/
├── internal/
├── pkg/
├── migrations/
├── deployments/
│   ├── Containerfile          # Podman
│   └── openshift/
├── docs/                      # Backend technical docs
│   ├── api/
│   ├── database/
│   └── deployment/
├── Makefile
├── .golangci.yml
├── .env.example
└── README.md
```

**Repo 4: `nexus-tools` (Development Tools)**
```
nexus-tools/
├── config-validator/          # YAML → JSON + validation
│   ├── cmd/
│   ├── internal/
│   └── schemas/
├── asset-pipeline/            # Asset processing
├── docs/                      # Tooling documentation
│   ├── config-validator.md
│   └── asset-pipeline.md
├── Makefile
└── README.md
```

**Repo 5: `game-design-docs` (Product Team - GDDs ONLY)**
```
game-design-docs/
├── NexusArena/
│   └── GDD_NexusArena_v3.0.md
├── LegionMobile/
│   └── GDD_LegionMobile_v1.1.md
└── README.md                  # Overview of all games
```

**Key Principle:** Technical/API docs stay in code repos. GDD/product docs in separate repo.

#### Migration Steps

**1. Create nexus-engine package:**
- Copy `/Assets/NexusEngine/` to new repo's `/Runtime/`
- Move `/Assets/NexusEngine/Editor/` to `/Editor/`
- Move `/Assets/NexusEngine/Debug/` to `/Debug/`
- Move tests to `/Tests/Runtime/`
- Create `package.json` with version 0.2.0
- Update .asmdef files for new paths
- Create `docs/` with API reference, architecture, tutorials
- Test package builds correctly

**2. Create legion-mobile project:**
- Create fresh Unity 6.3 LTS project
- Update `Packages/manifest.json` to reference nexus-engine
- Copy `/Assets/LegionMobile/` from old repo
- Copy `/Assets/GameConfigs/` (YAML sources)
- Set up Makefile, .editorconfig, .env.example
- Create `docs/` with game-specific documentation
- Test import and build

**3. Create nexus-tools repo:**
- Implement Go config validator (YAML → JSON)
- JSON schema validation
- Create Makefile, .golangci.yml
- Add docs/ for tooling

**4. Create game-design-docs repo:**
- Move GDD files from `/plans/`
- Add README overview
- Product team owns this repo

**5. Set up CI/CD:**
- nexus-engine: Run tests on every commit, build package
- legion-mobile: Import engine, run tests, build Android APK
- Cross-repo integration test (engine + game together)

**Phase 3 Exit Criteria:**
- ✅ 5 repos created and tested
- ✅ Engine imports as package into Legion
- ✅ All tests passing in both repos
- ✅ Config validator works (YAML → JSON)
- ✅ Android build successful
- ✅ Documentation complete and published
- ✅ CI/CD pipelines working

---

## Critical Path Dependencies

**Must implement in order:**

```
1. Config pipeline (YAML → JSON) + UnitTypeConfig
   ↓ (blocks)
2. DamageCalculator + Building.ApplyUpgradeStats
   ↓ (blocks)
3. Fighter unit definitions (YAML configs)
   ↓ (blocks)
4. Timer + Region + Trigger systems
   ↓ (blocks)
5. Wave spawning system
   ↓ (blocks)
6. Combat/attack system
   ↓ (blocks)
7. Leak detection
   ↓ (blocks)
8. Win/Lose conditions
   = PLAYABLE MVP
```

**Parallel tracks (can implement simultaneously):**
- Editor automation scripts (Week 1)
- Debug controller (Week 1)
- Build grid system (Week 4)
- Economy integration (Week 6)
- Wisp/Send systems (Week 6)
- UI components (Week 7)

---

## Key Architecture Decisions

### 1. Config Format: Hybrid YAML → JSON

**Pipeline:**
```
Designer edits → YAML (readable, comments)
     ↓
Build process → Go validator converts to JSON
     ↓
Unity runtime → Fast JSON deserialization to C# objects
```

**YAML Example:**
```yaml
# configs/units/fighter_conscript.yaml
unitType: fighter_conscript
displayName: "Conscript"
maxHP: 500
damage: 25
attackSpeed: 1.0
cost:
  gold: 100
  lumber: 0
```

**Converted JSON** (auto-generated, git ignored):
```json
{
  "unitType": "fighter_conscript",
  "displayName": "Conscript",
  "maxHP": 500,
  "damage": 25,
  "attackSpeed": 1.0,
  "cost": {"gold": 100, "lumber": 0}
}
```

**C# Class:**
```csharp
[Serializable]
public class UnitTypeConfig
{
    public string unitType;
    public string displayName;
    public int maxHP;
    public int damage;
    public float attackSpeed;
    public ResourceCost cost;
}
```

**Loader:**
```csharp
// Load from Resources/Configs/Units/fighter_conscript.json
var config = UnitTypeLoader.Load("fighter_conscript");
```

**Rationale:**
- Designers edit readable YAML with comments
- Build-time validation catches errors
- Fast JSON parsing at runtime
- Backend-compatible (can deliver JSON from server)
- Version control friendly (YAML diffs readable)

### 2. Damage Calculation - Centralized Utility Class

**Implementation:**
```csharp
public static class DamageCalculator
{
    private static readonly float[,] DAMAGE_MATRIX = new float[6, 6]
    {
        //         Unarmored, Light, Medium, Heavy, Fortified, Hero
        /* Normal */    { 1.0f,  1.0f,  1.0f,   1.0f,  0.7f,     1.0f },
        /* Pierce */    { 1.5f,  1.5f,  1.0f,   0.75f, 0.35f,    0.75f },
        /* Siege */     { 1.0f,  0.5f,  0.5f,   0.5f,  1.5f,     0.5f },
        /* Magic */     { 1.25f, 0.75f, 1.0f,   1.75f, 0.35f,    0.5f },
        /* Chaos */     { 1.0f,  1.0f,  1.0f,   1.0f,  1.0f,     1.0f },
        /* Hero */      { 1.1f,  1.1f,  1.1f,   1.1f,  0.85f,    1.0f }
    };

    public static int CalculateDamage(int baseDamage, AttackType attackType, ArmorType armorType)
    {
        float modifier = DAMAGE_MATRIX[(int)attackType, (int)armorType];
        return Mathf.RoundToInt(baseDamage * modifier);
    }
}

// Modified Unit.TakeDamage()
public void TakeDamage(int baseDamage, AttackType attackerType)
{
    int finalDamage = DamageCalculator.CalculateDamage(baseDamage, attackerType, _armorType);
    // ... rest of damage logic
}
```

### 3. Building.ApplyUpgradeStats - Protected Setters

**Implementation:**
```csharp
// Unit.cs
protected void ModifyMaxHP(int amount)
{
    int previous = _maxHp;
    _maxHp = Mathf.Max(1, _maxHp + amount);
    _currentHp = Mathf.Min(_currentHp + amount, _maxHp);
    Debug.Log($"[Unit] MaxHP modified: {previous} -> {_maxHp}");
}

protected void ModifyDamage(int amount) { /* similar */ }
protected void ModifyAttackSpeed(float amount) { /* similar */ }

// Building.cs
private void ApplyUpgradeStats(int hpIncrease, int damageIncrease, float attackSpeedIncrease)
{
    if (hpIncrease != 0) ModifyMaxHP(hpIncrease);
    if (damageIncrease != 0) ModifyDamage(damageIncrease);
    if (attackSpeedIncrease != 0) ModifyAttackSpeed(attackSpeedIncrease);
}
```

### 4. Zero Unity UI Work - Auto-Finding Pattern

**MANDATORY REQUIREMENT:** All components auto-find dependencies. NO manual Inspector assignment.

**❌ WRONG - Requires Inspector work:**
```csharp
public class BuildGrid : MonoBehaviour
{
    [SerializeField] private EconomyManager economy; // User must drag this!
}
```

**✅ CORRECT - Auto-finds:**
```csharp
public class BuildGrid : MonoBehaviour
{
    private EconomyManager _economy;

    private void Awake()
    {
        // Auto-find via singleton or FindFirstObjectByType
        _economy = GameManager.Instance.Economy;

        if (_economy == null)
        {
            Debug.LogError("[BuildGrid] EconomyManager not found!");
            enabled = false;
        }
    }
}
```

**Use:**
- `FindFirstObjectByType<T>()` (Unity 6.x)
- `GameObject.Find("ObjectName")`
- `GameObject.FindGameObjectWithTag("TagName")`
- Singleton patterns: `GameManager.Instance`

### 5. Editor Automation - MenuItem Tools

**All scene setup via menu items:**
```csharp
[MenuItem("Tools/Nexus Arena/Setup Legion Mobile Scene")]
public static void SetupLegionMobileScene()
{
    Debug.Log("[Setup] Creating Legion Mobile scene...");

    // Auto-create all required objects
    CreateGameSession();
    CreateBuildGrid(6, 7);  // 6×7 grid
    CreateLanePathfinding();
    CreateKingArea();

    Debug.Log("[Setup] Legion Mobile scene ready!");
}

private static void CreateBuildGrid(int width, int height)
{
    GameObject gridObj = new GameObject("BuildGrid");
    var grid = gridObj.AddComponent<BuildGrid>();
    grid.InitializeGrid(width, height);  // Creates cells programmatically
}
```

### 6. Keyboard Debug System

**Comprehensive cheat system:**
```csharp
public class DebugController : MonoBehaviour
{
    private void Update()
    {
        if (Input.GetKeyDown(KeyCode.H)) ShowHelp();
        if (Input.GetKeyDown(KeyCode.G)) AddGold(1000);
        if (Input.GetKeyDown(KeyCode.L)) AddLumber(100);
        if (Input.GetKeyDown(KeyCode.N)) StartNextWave();
        if (Input.GetKeyDown(KeyCode.K)) KillAllCreeps();
        if (Input.GetKeyDown(KeyCode.Alpha1)) SpawnFighter(1);
        if (Input.GetKeyDown(KeyCode.Alpha2)) SpawnFighter(2);
        if (Input.GetKeyDown(KeyCode.Alpha3)) SpawnFighter(3);
        if (Input.GetKeyDown(KeyCode.R)) ResetGame();
        if (Input.GetKeyDown(KeyCode.P)) TogglePause();
    }
}
```

**Help menu (press H):**
```
╔══════════════════════════════════════════════╗
║       NEXUS ARENA - DEBUG CONTROLS          ║
╠══════════════════════════════════════════════╣
║ H     - Toggle this help menu               ║
║ G     - Add 1000 Gold                       ║
║ L     - Add 100 Lumber                      ║
║ N     - Start next wave                     ║
║ K     - Kill all creeps                     ║
║ 1/2/3 - Spawn Tier 1/2/3 Fighter           ║
║ R     - Reset game                          ║
║ P     - Toggle pause                        ║
╚══════════════════════════════════════════════╝
```

### 7. 3D Geometric Art Style

**Simple, mobile-optimized shapes:**
- **Fighters**: Colored cubes (green/yellow/orange by tier)
- **Creeps**: Red spheres (size varies by wave)
- **King**: Golden cylinder with crown (yellow cone)
- **All**: Low poly count, color-coded, easily replaceable

**Benefits:**
- Fast to create (Unity primitives)
- Easy to differentiate (shape + color)
- Excellent mobile performance
- Can replace with proper models later without code changes

---

## Development Workflow & Automation

### Makefiles

**Unity Project** - `Makefile`:
```makefile
-include .env
export

SOLUTION_FILE ?= Assets/NexusEngine.sln
BUILD_DIR ?= builds

.PHONY: help format lint test build-android validate-configs

help:
	@echo "Available targets:"
	@echo "  format           - Format C# code"
	@echo "  lint             - Run linters"
	@echo "  test             - Run unit tests"
	@echo "  build-android    - Build Android APK"
	@echo "  validate-configs - Validate YAML configs"

format:
	dotnet format $(SOLUTION_FILE)

lint:
	dotnet format --verify-no-changes $(SOLUTION_FILE)
	dotnet build $(SOLUTION_FILE) /warnaserror

test:
	dotnet test --configuration Release

validate-configs:
	cd ../nexus-tools/config-validator && go run cmd/main.go \
		--input ../../legion-mobile/Assets/GameConfigs \
		--output ../../legion-mobile/Assets/Resources/Configs

build-android:
	unity-builder build --target Android --output $(BUILD_DIR)/android/
```

**Go Backend** - `Makefile`:
```makefile
-include .env
export

APP_NAME ?= nexus-backend
GO_CMD ?= go

.PHONY: help deps format lint test build podman-build

help:
	@echo "Available targets:"
	@echo "  deps         - Install dependencies"
	@echo "  format       - Format Go code"
	@echo "  lint         - Run linters"
	@echo "  test         - Run tests"
	@echo "  build        - Build binaries"
	@echo "  podman-build - Build container"

deps:
	$(GO_CMD) mod download
	$(GO_CMD) install github.com/golangci/golangci-lint/cmd/golangci-lint@latest

format:
	gofmt -w .
	goimports -w .

lint:
	golangci-lint run --timeout 5m ./...

test:
	$(GO_CMD) test -v -race -coverprofile=coverage.out ./...

build:
	$(GO_CMD) build -o bin/api-server cmd/api-server/main.go

podman-build:
	podman build -t $(APP_NAME):latest -f deployments/Containerfile .
```

### Pre-Commit Hooks

**Unity** - `.pre-commit-config.yaml`:
```yaml
repos:
  - repo: local
    hooks:
      - id: dotnet-format
        name: Format C# code
        entry: dotnet format
        language: system
        files: \.cs$
        pass_filenames: false

      - id: validate-configs
        name: Validate YAML configs
        entry: make validate-configs
        language: system
        pass_filenames: false
        files: \.yaml$

  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.5.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
      - id: check-merge-conflict
```

**Go** - `.pre-commit-config.yaml`:
```yaml
repos:
  - repo: local
    hooks:
      - id: go-fmt
        name: Go Format
        entry: gofmt -w
        language: system
        files: \.go$

      - id: golangci-lint
        name: GolangCI Lint
        entry: golangci-lint run
        language: system
        files: \.go$

      - id: go-test
        name: Go Test
        entry: go test -short ./...
        language: system
        pass_filenames: false
```

### CI/CD GitHub Actions

**nexus-engine** - `.github/workflows/test.yml`:
```yaml
name: Test Engine Package

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup .NET
        uses: actions/setup-dotnet@v4
        with:
          dotnet-version: '8.0.x'

      - name: Run tests
        run: dotnet test Tests/Runtime/
```

**legion-mobile** - `.github/workflows/build.yml`:
```yaml
name: Build Legion Mobile

on: [push, pull_request]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Validate configs
        run: make validate-configs

      - name: Build Android
        uses: game-ci/unity-builder@v4
        with:
          targetPlatform: Android

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: android-build
          path: builds/android/*.apk
```

---

## Testing Strategy

### Coverage Targets

| Component | Coverage | Rationale |
|-----------|----------|-----------|
| Core Layer | 98%+ | Foundation, zero tolerance |
| Layer 1-2 | 95%+ | Critical path |
| Layer 3 | 90%+ | Data classes, less logic |
| Layer 4-5 | 80-85%+ | Complex systems, some manual |
| Legion Code | 80%+ | More manual playtesting |

### Unit Testing

**Engine Tests:**
- DamageCalculator: All 36 combinations (6×6 matrix)
- UnitTypeLoader: Load from JSON, cache, invalid configs
- GameTimer: Countdown, callbacks, pause/resume
- Region: Unit enter/exit detection
- Trigger: Event-Condition-Action execution

**Game Tests:**
- WaveSpawner: Spawn counts, intervals, rewards
- BuildGrid: Placement validation, cost deduction
- LeakDetector: Unit detection, teleport, damage

### Integration Testing

**Cross-Layer Tests:**
- Unit spawns from config → takes damage → dies → event fires
- Wave completes → resources awarded → next wave starts
- Fighter placed → deducts resources → attacks creep → kills → gold awarded

### Performance Testing

**Mobile Profiling:**
- CPU: Main thread < 16ms per frame @ 60 FPS
- GPU: < 16ms render time
- Memory: < 1GB total allocation
- GC spikes: < 5ms

**Stress Tests:**
- 100+ units active simultaneously
- 50+ triggers active
- Full 10-wave run without performance degradation

### Manual QA

**Device Testing:**
- Test on 3-4 Android devices (Samsung, Pixel, OnePlus)
- Portrait orientation
- Touch responsiveness
- Battery usage

**Gameplay Testing:**
- Can complete 10 waves
- Balance feels fair
- UI readable and responsive
- No game-breaking bugs

---

## Risk Analysis & Mitigation

### Risk 1: Config Pipeline Complexity
**Probability:** Medium | **Impact:** High

**Mitigation:**
1. Start with simple JSON (skip YAML) for Week 1 prototyping
2. Add Go validator in Week 2
3. Migrate to YAML in Week 3 when validated
4. Comprehensive error messages in validator
5. Example configs + schema documentation

**Early warnings:**
- Config validation errors hard to understand
- Designer repeatedly breaking configs
- Long iteration cycles (change config → validate → test)

### Risk 2: Multi-Repo Synchronization
**Probability:** Medium | **Impact:** High

**Mitigation:**
1. Version pinning (engine v0.2.0, not `#main`)
2. Local package development: `"file:../nexus-engine"`
3. Cross-repo CI tests (engine + game together)
4. Changelog for engine version updates
5. Fallback: Can merge repos if too complex

**Early warnings:**
- Game broken by engine update
- Test failures only in CI, not locally
- Version mismatch issues

### Risk 3: Performance on Low-End Android
**Probability:** Medium | **Impact:** High

**Mitigation:**
1. Profile early (Week 4) on mid-range device
2. Object pooling for units/projectiles
3. Spatial hashing for combat
4. Texture atlasing for UI
5. LOD for distant units
6. Strict 16ms frame budget

**Early warnings:**
- FPS drops below 60 during combat
- GC spikes > 10ms
- Memory usage > 800MB
- Battery drains quickly

### Risk 4: Wave Balance
**Probability:** Medium | **Impact:** Medium

**Mitigation:**
1. Data-driven waves (easy to tweak JSON)
2. Debug cheats: skip wave, kill all, add resources
3. Playtesting sprint Week 6
4. Track win rate per wave
5. Auto-balance algorithm (optional)

**Early warnings:**
- Win rate < 20% on wave 3 (too hard)
- Win rate > 90% on wave 10 (too easy)
- Players use same strategy every time

---

## What Belongs Where?

### 70% Engine (Reusable) / 30% Game (Legion-Specific)

**Engine (70%):**
- Unit, Building, Hero base classes
- EventBus, GameSession, Economy
- Trigger system, Region system, Timer system
- UnitTypeConfig, AbilityConfig definitions
- DamageCalculator
- Editor automation tools
- Debug controller

**Game (30%):**
- Wave spawning algorithm
- 6×7 build grid layout
- King mechanics (3 specific abilities)
- Leak detection logic
- 10-wave progression configs
- UI implementation
- Wisp/Send systems

**Decision rule:** If feature applies to any RTS/MOBA/TD game → engine. If specific to Legion → game.

---

## Critical Files Summary

### Engine Files (nexus-engine)

**Week 1:**
- `Runtime/Layer3_DataDefinitions/UnitTypes/UnitTypeConfig.cs` (NEW)
- `Runtime/Layer3_DataDefinitions/UnitTypes/UnitTypeLoader.cs` (NEW)
- `Runtime/Layer1_WorldObjects/Utilities/DamageCalculator.cs` (NEW)
- `Runtime/Layer1_WorldObjects/Units/Unit.cs` (MODIFY - protected setters)
- `Runtime/Layer1_WorldObjects/Buildings/Building.cs` (MODIFY - ApplyUpgradeStats)
- `Editor/SceneSetupTools.cs` (NEW)
- `Debug/DebugController.cs` (NEW)

**Week 2:**
- `Runtime/Layer5_EngineUtilities/Timers/GameTimer.cs` (NEW)
- `Runtime/Layer5_EngineUtilities/Regions/Region.cs` (NEW)
- `Runtime/Layer5_EngineUtilities/UI/UIEventBridge.cs` (NEW)

**Week 3:**
- `Runtime/Layer4_RuleSystem/Triggers/Trigger.cs` (NEW)
- `Runtime/Layer4_RuleSystem/Triggers/OnEventTrigger.cs` (NEW)
- `Runtime/Layer4_RuleSystem/Conditions/Condition.cs` (NEW)
- `Runtime/Layer4_RuleSystem/Actions/Action.cs` (NEW)
- `Runtime/Layer4_RuleSystem/Actions/SpawnUnitAction.cs` (NEW)
- `Runtime/Layer4_RuleSystem/RuleEngine.cs` (NEW)

### Tool Files (nexus-tools)

**Week 1-2:**
- `config-validator/cmd/main.go` (NEW - YAML → JSON converter)
- `config-validator/schemas/unit_type.json` (NEW - JSON schema)

### Game Files (legion-mobile - before separation, then moved)

**Week 4:**
- `Assets/LegionMobile/Scripts/WaveSpawner.cs` (NEW)
- `Assets/LegionMobile/Scripts/PhaseManager.cs` (NEW)
- `Assets/LegionMobile/Scripts/BuildGrid.cs` (NEW)
- `Assets/LegionMobile/Scripts/CombatController.cs` (NEW)
- `Assets/GameConfigs/Waves/wave_1.yaml` → `wave_10.yaml` (NEW)

**Week 5:**
- `Assets/LegionMobile/Scripts/King.cs` (NEW)
- `Assets/GameConfigs/Units/fighter_conscript.yaml` (NEW)
- `Assets/GameConfigs/Units/fighter_ranger.yaml` (NEW)
- `Assets/GameConfigs/Units/fighter_shieldbearer.yaml` (NEW)
- `Assets/GameConfigs/Units/king.yaml` (NEW)

**Week 6-7:**
- `Assets/LegionMobile/Scripts/LeakDetector.cs` (NEW)
- `Assets/LegionMobile/Scripts/WispManager.cs` (NEW)
- `Assets/LegionMobile/Scripts/SendManager.cs` (NEW)
- `Assets/LegionMobile/Scripts/UI/ResourceDisplay.cs` (NEW)
- `Assets/LegionMobile/Scripts/UI/WaveCounter.cs` (NEW)
- `Assets/LegionMobile/Scripts/Triggers/WinLoseTriggers.cs` (NEW)

---

## Verification Plan

### Phase 1 Verification (Week 3):
1. ✅ Create 3 unit configs in YAML
2. ✅ Run Go validator: `make validate-configs`
3. ✅ Verify JSON generated correctly
4. ✅ Load unit via `UnitTypeLoader.Load("fighter_conscript")`
5. ✅ Verify damage calculation: Pierce vs Heavy = 0.75x
6. ✅ Upgrade Building, verify stats increase
7. ✅ Create 10s timer, verify callback fires
8. ✅ Create Region, verify OnUnitEnter event
9. ✅ Create trigger, verify fires on event
10. ✅ Press H, verify debug help shows
11. ✅ Press G, verify gold added
12. ✅ Run `Tools > Setup Scene`, verify auto-created objects

### Phase 2 Verification (Week 7):
1. ✅ Start game, verify Build phase (10s timer)
2. ✅ Press 1/2/3, verify fighters spawn
3. ✅ Verify Combat phase starts after timer
4. ✅ Verify wave 1 spawns creeps
5. ✅ Verify fighters auto-attack creeps
6. ✅ Verify leaked creeps teleport to King
7. ✅ Press N 10 times, verify Victory
8. ✅ Let King die, verify Defeat
9. ✅ Verify 60 FPS on Android device
10. ✅ Verify all via keyboard (no Inspector needed)

### Phase 3 Verification (Week 8):
1. ✅ Create fresh Unity project
2. ✅ Add engine to manifest.json
3. ✅ Verify package imports
4. ✅ Verify all tests pass
5. ✅ Run `make validate-configs` in legion-mobile
6. ✅ Build Android APK
7. ✅ Verify docs published to repos

---

## Timeline Summary

**Week 1:** Config pipeline + Damage + Building upgrades + Editor tools + Debug
**Week 2:** Timer + Region + UIEventBridge + Scene setup + Prefabs
**Week 3:** Trigger system + RuleEngine + Actions
**Week 4:** WaveSpawner + PhaseManager + BuildGrid + CombatController
**Week 5:** Fighter configs + King + Abilities
**Week 6:** Economy + Leak + Wisps
**Week 7:** Win/Lose + Minimal UI + Polish
**Week 8:** Multi-repo separation + CI/CD + Docs

**Total: 8 weeks to separated repos with playable Legion Mobile MVP**

---

## Next Steps

1. **Review and approve this plan** - Any questions or changes?
2. **Set up repositories** - Create nexus-engine, legion-mobile, nexus-tools, nexus-backend (skeleton), game-design-docs
3. **Week 1 begins** - Implement config pipeline + DamageCalculator + Editor tools
4. **Daily standups** - Track progress, unblock issues
5. **Weekly demos** - Show working features each Friday

**Post-MVP:**
- Iterate on Legion Mobile (v1.1: multiplayer, v1.2: more fighters)
- Complete full engine Layer 3-5 (all 90 events/actions/conditions)
- Build second game to prove engine flexibility
- Backend integration (Phase 4)
