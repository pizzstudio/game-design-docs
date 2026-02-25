# Game Design Documents

**Product team repository** for all Nexus project Game Design Documents (GDDs).

This repository contains **product-level** game design documentation. For **technical documentation** (API references, architecture guides, tutorials), see the individual code repositories.

---

## Repository Structure

```
game-design-docs/
├── NexusArena/                        # Full RTS/MOBA engine
│   └── GDD_NexusArena_v3.0.md
├── LegionMobile/                      # Tower defense MVP game
│   └── GDD_LegionMobile_v1.1.md
├── TECHNICAL_IMPLEMENTATION_PLAN.md   # 8-week engineering plan
└── README.md
```

---

## Games

### Nexus Arena (Full Engine)

**Document**: [NexusArena/GDD_NexusArena_v3.0.md](NexusArena/GDD_NexusArena_v3.0.md)

Nexus Arena is the flagship configurable mobile RTS/MOBA/TD engine. It demonstrates the full 5-layer architecture and supports multiple game types through configuration rather than separate codebases.

**Key Features**:
- Configurable game engine (RTS, MOBA, Tower Defense, Card Games)
- 5-layer architecture (World Objects → Game Constructs → Data Definitions → Rule System → Engine Utilities)
- Hybrid YAML → JSON config pipeline
- Backend-integrated multiplayer (Phase 4+)

**Status**: Design Complete, Implementation Planned

---

### Legion Mobile (MVP Game)

**Document**: [LegionMobile/GDD_LegionMobile_v1.1.md](LegionMobile/GDD_LegionMobile_v1.1.md)

Legion Mobile is the first game built on Nexus Engine - a single-player tower defense game that validates the engine architecture.

**Key Features**:
- 10 waves + boss
- 3 fighter types (Conscript, Ranger, Shieldbearer)
- King with 3 active abilities + 3 upgrades
- Full economy system (Gold + Lumber + Wisps + Sends)
- Portrait touch UI (4-tab navigation)

**Status**: In Active Development (8-week MVP timeline)

---

### Technical Implementation Plan

**Document**: [TECHNICAL_IMPLEMENTATION_PLAN.md](TECHNICAL_IMPLEMENTATION_PLAN.md)

The 8-week engineering roadmap for implementing Nexus Engine Layer 3-5 and delivering the Legion Mobile MVP. This bridges product requirements (from GDDs) with technical execution.

**Key Sections**:
- Phase 1 (Weeks 1-3): Engine Critical Path - Layer 3-5 foundation
- Phase 2 (Weeks 4-7): Legion Mobile MVP - Playable 10-wave game
- Phase 3 (Week 8): Multi-repo separation - Clean repository structure

**Status**: Active Plan (Updated Feb 2026)

---

## Document Versioning

GDD files follow semantic versioning:

- **v1.0** - Initial design
- **v1.1** - Minor updates (mechanics tweaks, clarifications)
- **v2.0** - Major redesign (new systems, scope changes)
- **v3.0** - Complete overhaul

Version history is tracked via Git commits.

---

## Ownership

**Product Team** owns this repository:
- Game designers create and update GDD files
- Product managers review and approve changes
- Engineering team references for implementation

**Engineering teams** maintain technical documentation in code repositories:
- `nexus-engine` - Engine API docs, architecture guides, tutorials
- `legion-mobile` - Game-specific technical docs (mechanics implementation, wave progression)
- `nexus-backend` - Backend API docs, database schemas, deployment guides
- `nexus-tools` - Tooling documentation (config validator, asset pipeline)

---

## Document Locations

### Product Docs (This Repo)
- Game Design Documents (GDDs)
- Game mechanics specifications
- Content design (waves, units, abilities)
- Balancing targets
- User experience flows

### Technical Docs (Code Repos)
- API reference documentation
- Architecture diagrams
- Implementation guides
- Code tutorials
- Configuration schemas
- Deployment procedures

**Principle**: Product defines **what** and **why**. Engineering defines **how**.

---

## Contributing

### Updating a GDD

1. Create a feature branch:
   ```bash
   git checkout -b update-legion-mobile-mechanics
   ```

2. Update the GDD file (use descriptive commit messages):
   ```bash
   git add LegionMobile/LegionMobile_GDD_v1.1.md
   git commit -m "Update fighter balance: reduce Ranger damage 30→25"
   ```

3. Push and create PR:
   ```bash
   git push origin update-legion-mobile-mechanics
   gh pr create --title "Legion Mobile: Adjust fighter balance" --body "Reduces Ranger damage for better game balance"
   ```

4. Product team reviews and approves PR

### Creating a New GDD

1. Create new directory for the game:
   ```bash
   mkdir NewGame
   ```

2. Create GDD file with version number:
   ```bash
   touch NewGame/GDD_NewGame_v1.0.md
   ```

3. Follow existing GDD structure (see NexusArena or LegionMobile as templates)

4. Commit and create PR for review

---

## GDD Template Structure

A complete GDD should include:

1. **Overview**
   - Game concept
   - Target audience
   - Platform(s)
   - Genre

2. **Core Gameplay Loop**
   - Moment-to-moment gameplay
   - Session structure
   - Progression systems

3. **Game Mechanics**
   - Detailed mechanics breakdown
   - Systems interaction
   - Economy design

4. **Content Design**
   - Units/Characters
   - Abilities/Items
   - Levels/Waves
   - Progression

5. **User Experience**
   - UI/UX flow
   - Controls
   - Tutorial/Onboarding

6. **Technical Requirements**
   - Platform constraints
   - Performance targets
   - Monetization (if applicable)

7. **Success Metrics**
   - KPIs
   - Balancing targets
   - Player retention goals

---

## Related Repositories

- **[nexus-engine](https://github.com/pizzstudio/nexus-engine)** - Unity game engine
- **[nexus-backend](https://github.com/pizzstudio/nexus-backend)** - Go backend services
- **[nexus-tools](https://github.com/pizzstudio/nexus-tools)** - Development tools
- **[legion-mobile](https://github.com/pizzstudio/legion-mobile)** - Legion Mobile game project (TBD)

---

## License

Proprietary - Pizz Studio

---

## Contact

For questions about game design or this repository:
- Product Team Lead: [Contact Info]
- Engineering CTO: [Contact Info]

**Last Updated**: 2026-02-24
