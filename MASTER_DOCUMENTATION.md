# H-Town Combat 67: Complete Project Handbook

## Project Overview

**H-Town Combat 67** is a **high-speed, 2v2 PvPvE Vehicle Extraction Roguelite** combining chaotic power-scaling "Bullet Heaven" mechanics with the high-stakes risk/reward of extraction shooters. It features a **20-hour single-player campaign** (Scherbenhimmel) intertwined with competitive multiplayer progression.

**Core Tagline:** Fast-paced vehicle combat. Build synergies. Extract alive. Keep the loot.

**Tech Stack:** TypeScript + Next.js + Three.js + Zustand + Socket.io (web-native, no Unity editor required)

**Quick Start:**
```bash
npm install
npm run dev
# Open http://localhost:3000
```

---

## 1. Game Vision & Design

### Genre & Pillars

| Pillar | Description |
|--------|-------------|
| **Clarity First** | Fixed top-down 3D camera for instant readability. All entities unambiguous. |
| **Team Synergy** | Designed for 2v2 coordinated tactics (Tank/DPS loops, duo combos). |
| **Risk-Reward** | You only keep the best loot (**Tech**) if you extract alive. Defeat = 50% scrap, 0% tech. |
| **The Garage** | Deep meta-progression using salvaged scrap and blueprints. Permanent skill tree advancement. |

**Genre:** Roguelite / Survival / Extraction / Vehicle Combat

### Core Gameplay Loop: The Match

A typical match lasts **5–8 minutes**:

1. **The Drop** — Players spawn in the Arena with chosen vehicle and starting weapon.
2. **Survive & Scale**
   - **Waves:** Enemies spawn in escalating intensity (4 base waves + endless scaling).
   - **Loot:** Defeated enemies drop **Scrap** (common) and **Relic Tech** (rare).
   - **Level Up:** Collecting scrap grants XP. Level-ups offer 3 random run-upgrades (synergy-driven).
3. **The Boss & Extraction**
   - At Wave 4, a Boss or Elite horde spawns.
   - Upon defeat, the **Extraction Zone** appears.
   - **Hold the Line:** Players must stay in zone for 30 seconds while waves intensify.
4. **Conclusion**
   - **Victory:** Successful extraction (Keep all Scrap + Tech).
   - **Defeat:** Wiped (Keep 50% Scrap, Lose 100% Tech).

### Game Currencies

| Currency | Rarity | Purpose |
|----------|--------|---------|
| **Scrap (🔩)** | Common | "Bread and butter" currency. High volume. Spend in Shop for vehicles/weapons. |
| **Relic Tech (💠)** | Rare | High-rarity. Primary extraction tension driver. Required for late-game skill tree nodes. |

### Persistent Systems

**The Garage (Hub):**
- Central home between runs.
- **The Shop:** Spend Scrap to unlock new Vehicles, Weapons, and Bounties.
- **The Tech-Lab:** Spend Tech to unlock permanent nodes in Character Skill Trees.

**Skill Trees (2 Characters):**
- **Rixa "Chromlilie" Voss** (Speed / Alchemist)
  - **Passive:** Chromrausch (Stacking damage buff from any active status effects)
  - **Branches:** Chrom-Alchemie (burst), Secco & Chaos (control), Herzbrecherin (lifesteal)

- **Marek "Schrottanker" Graul** (Tank / Engineer)
  - **Passive:** Schrottkern (Pickups generate temporary shields)
  - **Branches:** Magnetik (loot pull), Drohnenwerk (drones), Bollwerk (damage reduction)

---

## 2. Character & Mechanics Roster

### Playable Characters (14 Total)

| Character | Role | Vehicle | Weapon | Special |
|-----------|------|---------|--------|---------|
| **Rixa Voss** | Alchemist/DPS | Dornwolf | Funkenpistole | Status effect stacking (Mondbrand) |
| **Marek Graul** | Tank/Engineer | Riffbrecher | Kettenramme | Drone deployment, shield generation |
| **Lyra Dorn** | Duelist/Interceptor | Dornwolf | Doppelklinge | Fencing mechanics, crit synergy |
| **Mira Voss** | Runebringer/Controller | Archivspinne | Runenklingen | Seal mechanics, rune management |
| **Tarek Al-Sahir** | Deceiver/Skirmisher | Glasfuchs | Speer | Mirror/reflection abilities |
| **Siofra Nhal** | Trapbinder/Ranger | Moorkäfer | Harzbogen | Trap deployment, hazard control |
| **Brannok Reef** | Harpooner/Bruiser | Riffbrecher | Ankerklinge | Drag/pull mechanics, crowd control |
| **Edda Falkenlicht** | Banner-Knight/Tank | Eidpanzer | Grossschwert | Banner buffs, team support |
| **Kael Nhar** | Poison-Rogue/Assassin | Schachtmaus | Dolche | Poison stacking, debuff mastery |
| **Oren Vale** | Healer/Support-Monk | Pilgerglocke | Kettenstab | Healing, protective wards |
| **Yara Kest** | Drone-Core/Engineer | Kranhexe | Schmiedehammer | Repair/construction, drones |
| **Neris Vael** | Echo-Mage/Sacrifice | Traumsäge | Sichel | Echo cloning, sacrifice mechanics |
| **Velka Sturmtritt** | Lancer/Pursuer | Sturmwidder | Lanze | Charge attacks, momentum |
| **Cyr Ohne Gestern** | Shapeshifter/Adaptive | Namenloser Kern | Resonanzwaffe | Transform abilities |

### Vehicle Classes (12 Total)

| Vehicle | Class | Speed | Handling | Armor | Character |
|---------|-------|-------|----------|-------|-----------|
| **Dornwolf** | Light Ripper | 120 | 90 | 40 | Lyra/Rixa |
| **Archivspinne** | Sigil-Carrier | 80 | 100 | 60 | Mira |
| **Glasfuchs** | Sand-Sailor | 130 | 110 | 30 | Tarek |
| **Moorkäfer** | Bio-Crawler | 90 | 80 | 70 | Siofra |
| **Riffbrecher** | Ram-Bastion | 70 | 60 | 150 | Brannok/Marek |
| **Eidpanzer** | Convoy-Shield | 85 | 70 | 120 | Edda |
| **Schachtmaus** | Tunnel-Sprinter | 140 | 120 | 20 | Kael |
| **Pilgerglocke** | Support-Coach | 95 | 85 | 80 | Oren |
| **Kranhexe** | Workshop-Rig | 75 | 65 | 100 | Yara |
| **Traumsäge** | Echo-Ripper | 110 | 95 | 50 | Neris |
| **Sturmwidder** | Hunt-Rig | 125 | 105 | 90 | Velka |
| **Namenloser Kern** | Transform-Rig | 100 | 100 | 80 | Cyr |

### Skills System (28+ Abilities)

**Skill Types:**
- **Basic:** First attack, rapid-fire, entry damage
- **Technique (Q-key):** Medium cooldown, status application, area control
- **Ultimate:** Long cooldown, high impact, team synergy
- **Vehicle:** Mount-specific abilities
- **Passive:** Always-on bonuses
- **Combo:** Triggered by duos (Lyra + Mira, Lyra + Tarek, etc.)

**Example Character (Lyra Dorn):**
1. **Grundkette** (Basic) — Rapid sword slashes, builds Mondbrand
2. **Brecher** (Heavy) — Heavy strike, AOE knockback, Mondbrand
3. **Funkenstoss** (Q-Technique) — Electric dash, stuns enemies, Mondbrand
4. **Hausbrand** (Ultimate) — Massive fire explosion, clears waves, Mondbrand

### Vehicle Modules (18 Total)

Upgrade vehicles with modules in 6 slot types:

| Category | Module | Effect |
|----------|--------|--------|
| **Chassis** | Moorläufer-Rahmen | Swamp mobility boost |
| **Chassis** | Rissjäger-Rahmen | Drift & jump enhancement |
| **Chassis** | Eidpanzer-Rahmen | Shield generation on pickup |
| **Core** | Mondglas-Kern | Stable heat scaling |
| **Core** | Salzspiegel-Kern | Speed-based damage |
| **Weapon (Front)** | Kettenramme | Short-range heavy hitter |
| **Weapon (Front)** | Funkenkanone | Medium-range fire dealer |
| **Weapon (Front)** | Harpunenlanze | Pull & drag mechanics |
| **Weapon (Side)** | Seitensense | Cut-through attacks |
| **Weapon (Side)** | Wurzelwerfer | Organic mine placement |
| **Utility** | Rauchfass | Targeting break on use |
| **Utility** | Reparaturkran | Healing support |
| **Mobility** | Risssprung-Düse | Gap-jump ability |
| **Mobility** | Kletterkette | Wall-climb movement |
| **Armor** | Laternenpanzer | Shield regeneration |

### Status Effects (15 Total)

| Effect | Source | Duration | Stacking |
|--------|--------|----------|----------|
| **Mondbrand** | Lyra abilities | 8s | Yes (Chromrausch bonus per stack) |
| **Siegelriss** | Mira abilities | 6s | Yes (Seal bonuses) |
| **Schuldmarke** | Tarek abilities | 10s | Yes (Debt accumulation) |
| **Harzbindung** | Siofra traps | 12s | Yes (Trap synergy) |
| **Tiefenruf** | Brannok harpoon | 5s | Yes (Pull stacking) |
| **Eidmarke** | Edda banner | Infinite | Party-wide buff |
| **Rostbruch** | Kael poison | 15s | Yes (Poison stack damage) |

### Loot System (100+ Items)

**Categories:**
- **Character Gear:** Per-character weapon sets at tiers common → mythic
- **Vehicle Modules:** Chassis, cores, weapons (listed above)
- **Materials:** Mondglasstaub, Torfharz, Salzsplitter (crafting ingredients)
- **Cosmetics:** Lampenlack colors, banner skins
- **Housing:** Furniture for hub

**Rarity Tiers:** Common < Refined < Rare < Signature < Relic < Mythic

### Boss Encounters (10 Total)

| Boss | Region | Phases | Mechanic |
|------|--------|--------|----------|
| **Der Nasse Fähnrich** | Graumarsch | 3 | Fallen Lantern Officer, smash attacks |
| **Mutter der Laternenwürmer** | Graumarsch | 2 | Swamp Queen, spawn mechanics |
| **Noret (Schuldbuchhalter)** | Sonnenglasweite | 3 | Glass Accountant, seal mechanics |
| **Der Namenlose Garten** | Wurzelwald Nhal | 2 | Echo of Forgotten, phase shifts |
| **Malrec & Tiefenglocke** | Eisenbrandküste | 3 | Abyss Preacher, depth mechanics |
| **Fall der Falkenlinie** | Hochkamm | 1 | Honor Duel, escalation |
| **Sankt Ival (Maschinenheiliger)** | Dunkelgrund | 2 | Machine Saint, automation |
| **Sereths Hand** | Scherbenkrone | 3 | Glass Regent, control mechanics |
| **Der Schrottkönig** | Rußmarkt | 2 | Scrap King, arena champion |
| **Glasrochen Alpha** | Sonnenglasweite | 2 | Wild Ripper, mobility-based |

### Wave Progression

**4 Base Waves + Endless Scaling:**

| Wave | Max Alive | Enemy Count | Interval | HP Modifier | Speed | Heavy Ratio |
|------|-----------|-------------|----------|-------------|-------|------------|
| **Wave 1** | 8 | 10 | 2.0s | 1.0x | 0.6x | 0% |
| **Wave 2** | 15 | 25 | 1.5s | 1.1x | 0.8x | 5% |
| **Wave 3** | 25 | 50 | 1.0s | 1.4x | 1.0x | 15% |
| **Wave 4** | 30 | 80 | 0.8s | 1.8x | 1.2x | 25% |
| **Endless+1** | +5 | +20 | -0.1s | +0.5x | +0.1x | +5% |

---

## 3. Story & Narrative

### Scherbenhimmel: The 20-Hour Campaign

**World Concept:** A post-cataclysm fantasy realm where glass shards, salt deserts, and ancient lantern magic define survival. The story follows 42 NPCs across 7 chapters, unlocking regions, NPCs, loot, and story progression through combat.

### Chapter Progression

| Chapter | Title | Completion | Key Quests | NPCs Recruited |
|---------|-------|------------|-----------|-----------------|
| **Kapitel 1** | Die Asche von Fackelruh | ✅ Complete | MQ-01 through MQ-05 | Mara Esch, Mira Voss |
| **Kapitel 2** | Salzschuld | 🔄 In Progress | MQ-06 through MQ-10 | TBD |
| **Kapitel 3-7** | (TBD) | 📋 Planned | Story arcs | 38+ NPCs |

### Key NPCs & Bonuses (4 Active)

| NPC | Role | Region | Bonus | Status |
|-----|------|--------|-------|--------|
| **Lyra Dorn** | Hunter | Graumarsch | +5% Crit Chance | Recruited (Ch.1) |
| **Mara Esch** | Shipper | Graumarsch | +5% Speed | Recruited (Ch.1) |
| **Mira Voss** | Scholar | Sumpfkathedrale | +Lore Access | Recruited (Ch.1) |
| **Jorik Dammwächter** | Veteran | Laternenhof | +2 Armor | Recruited (Ch.1) |

### World Structure

**Regions (6+):**
1. **Graumarsch** (Gray Marshlands) — Chapter 1 hub, swamp hazards
2. **Sumpfkathedrale** (Swamp Cathedral) — Glass beast lair
3. **Laternenhof** (Lantern Court) — Safe haven, story progression hub
4. **Sonnenglasweite** (Sun-Glass Expanse) — Desert region
5. **Wurzelwald Nhal** (Root Forest) — Bio-region
6. **Eisenbrandküste** (Iron-Brand Coast) — Coastal industrial

### Story Mechanics

**Triggers (StoryManager):**
- `wave`: Tracks combat progress for quest advancement
- `npc_talk`: Triggers contextual dialogue
- `boss_kill`: Unlocks world flags & lore

**Quest Types:**
- **Main (MQ):** Chapter progression, story-gated
- **Companion (CQ):** NPC-specific arcs, optional but rewarding
- **Side (SQ):** World-building, lore deepening

---

## 4. Technical Architecture

### Tech Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Language** | TypeScript | Type-safe game logic & UI |
| **Framework** | Next.js 15 | Server + React for hub/menus |
| **3D Engine** | Three.js 0.183.2 | Real-time 3D vehicle/enemy rendering |
| **State Mgmt** | Zustand 5.0 | Lightweight game state & meta progression |
| **Multiplayer** | Socket.io 4.8.3 | WebSocket sync for 2v2 matches |
| **Build Tool** | Vite | Fast dev server, optimized production builds |
| **Testing** | Vitest 4.1.4 | Unit tests for game logic |
| **Styling** | Tailwind CSS 3.4.17 | Utility-first design system |
| **Database** | SQLite3 6.0.1 | Local save storage |
| **Auth** | Google OAuth 2.0 | Account management |
| **Email** | Nodemailer 8.0.5 | Account notifications |

### Project Structure

```
.
├── public/                           # Static assets
│   └── assets/                       # Game sprites, models, audio
├── src/
│   ├── app/                          # Next.js pages & layouts
│   │   ├── layout.tsx                # Root wrapper
│   │   ├── page.tsx                  # Home / Landing
│   │   ├── game/                     # Game client (React mount)
│   │   │   ├── page.tsx              # Game container
│   │   │   └── GameComponent.tsx     # Three.js game instance
│   │   └── garage/                   # Hub / Meta progression
│   │       ├── page.tsx              # Garage hub
│   │       └── components/           # Shop, Tech-Lab, Dashboard
│   ├── game/                         # Core game logic (engine-agnostic)
│   │   ├── Game.ts                   # Main orchestrator & loop
│   │   ├── Match.ts                  # Phase state machine
│   │   ├── Player.ts                 # Vehicle & player state
│   │   ├── Input.ts                  # Keyboard/gamepad input
│   │   ├── World.ts                  # Arena bounds & hazards
│   │   ├── HUD.ts                    # Score, timer, ability tracker
│   │   ├── Enemy.ts                  # Base enemy class
│   │   ├── Boss.ts                   # Boss entity
│   │   ├── Weapon.ts                 # Automated weapon system
│   │   ├── Combat.ts                 # Damage, effects, synergies
│   │   ├── HordeDirector.ts          # Wave spawning & difficulty
│   │   ├── WaveConfig.ts             # Wave data & progression
│   │   ├── AI.ts                     # Enemy/NPC AI decision-making
│   │   └── Match.test.ts             # Game logic tests
│   ├── content/                      # Game data (characters, skills, loot, etc.)
│   │   ├── schema.ts                 # TypeScript interfaces
│   │   ├── characters.ts             # 14 playable characters
│   │   ├── skills.ts                 # 28+ abilities
│   │   ├── vehicles.ts               # 12 vehicle definitions
│   │   ├── vehicleModules.ts         # 18 upgrade modules
│   │   ├── bosses.ts                 # 10 boss encounters
│   │   ├── loot.ts                   # 100+ loot items
│   │   ├── multiplayerCombos.ts      # 4+ duo synergies
│   │   └── index.ts                  # Export barrel
│   ├── config/                       # Gameplay tuning & constants
│   │   ├── tuning.ts                 # 95 gameplay constants (CFG)
│   │   ├── archetypes.ts             # Character stats, tricks, modifiers
│   │   └── assetPath.ts              # Asset path resolution
│   ├── auth/                         # Authentication
│   │   ├── AuthAPI.ts                # Google OAuth flow
│   │   ├── AuthStore.ts              # Auth state (Zustand)
│   │   └── GoogleAuthProvider.tsx    # React component
│   ├── audio/                        # Sound effects & music
│   │   └── SFX.ts                    # Audio manager
│   ├── build/                        # Build metadata
│   │   └── buildInfo.ts              # Version, commit hash
│   └── style.css                     # Global styles (Bebas Neue, Orbitron)
├── tests/                            # Integration & smoke tests
│   ├── viewport-smoke.mjs            # Responsive validation
│   └── fps-profile-real.mjs          # Performance profiling
├── index.html                        # Browser entry point
├── package.json                      # Dependencies & scripts
├── tsconfig.json                     # TypeScript config
├── vite.config.ts                    # Build config
└── next.config.mjs                   # Next.js config
```

### Core Game Modules

| Module | Responsibility |
|--------|-----------------|
| **Game.ts** | Main orchestrator. Owns loop (RAF), camera, scene, coordinates all systems. |
| **Match.ts** | Phase state machine (Drop → Wave1 → Wave2 → Boss → Extraction → End). Emits events. |
| **Player.ts** | Vehicle state: speed, health, position, abilities, status effects. |
| **Enemy.ts** | Base enemy: speed, HP, damage, scrap value, sprite grid, death handler. |
| **Boss.ts** | Multi-phase boss: hp, abilities, phase transitions, boss-specific mechanics. |
| **Weapon.ts** | Automated weapon system: range, damage, fire rate, muzzle flashes, targeting. |
| **Combat.ts** | Resolves tackles/collisions, applies damage, status effects, synergies. |
| **HUD.ts** | DOM-based score, timer, ability cooldowns, possession indicators, neon glow effects. |
| **Input.ts** | Maps keyboard (WASD, Space, Shift, Q) to player movement & actions. |
| **HordeDirector.ts** | Manages enemy wave spawning, difficulty scaling, boss burst triggers. |
| **WaveConfig.ts** | Data-driven wave definitions (count, interval, enemy mix, endless scaling). |
| **AI.ts** | Enemy behavior trees, boss attack patterns, pathfinding. |
| **RunController.ts** | Session management (start, save, end run). Syncs with persistent garage. |
| **StoryManager.ts** | Tracks story triggers, quest progress, NPC recruitment, region unlocks. |

### Development Setup

```bash
# Install dependencies
npm install

# Dev server (Vite + Next.js)
npm run dev

# Build for production
npm run build

# Start production server
npm start

# Run tests
npm test

# Run viewport smoke tests
npm run test:viewport

# Profile FPS
npm run test:fps

# Lint code
npm run lint
```

---

## 5. Development Roadmap

### Phase 1: Meta-Foundations & The Garage ✅ COMPLETE (2026-04-18)

| Feature | Status | Completion |
|---------|--------|------------|
| Save System | ✅ | Persistent localStorage (Zod schema) |
| Hub/Garage UI | ✅ | "Wasteland Dashboard" with immersive tabs |
| Shop System | ✅ | "Vending Machine" acquisition cards |
| Tech-Lab | ✅ | Branching skill tree with premium icons |
| Currency Integration | ✅ | Scrap/Tech banking & extraction loop |
| Visual Polish | ✅ | Nano Banan2 (4K assets, Bebas Neue + Orbitron typography) |

**Key Achievement:** Phase 1 **100% complete** with cohesive Wasteland aesthetic. Build fundamentals solid for Phase 2 multiplayer work.

### Phase 2: Character Depth & Skill Trees 🔄 IN PROGRESS

| Feature | Status | Details |
|---------|--------|---------|
| **Nitro Dash** | ✅ | Shift key, 2 charges, 8s cooldown, HUD pips |
| **Active Abilities** | ✅ | Rixa: Alchemical Trail (AoE). Marek: Drohnen-Wacht (turret) |
| **HeavyEnemy** | ✅ | 200 HP, slow, orange mesh, 30 scrap value |
| **Minefield** | ✅ | 6 mines per arena, pulsing warning, 25 damage |
| **ToxicZone** | ✅ | Rixa trail: green hazard, DPS over time |
| **Sentry Turret** | ✅ | Deployable 15s turret, auto-targets |
| **Synergy Bonuses** | ✅ | Tier-wide skill tree bonuses for maxed rows |
| **Vitest Suite** | ✅ | 17 unit tests (WaveConfig + CharacterData) |
| **Skill Tree UI** | 🔄 | Visual editor-style branching UI (in progress) |
| **Trait Implementation** | 🔄 | Complete Rixa/Marek passive systems |
| **Bounty System** | ⏳ | Pre-run contract selection |

**Goal:** Build deep meta-progression creating "Build Value." Each character unique playstyle.

### Phase 3: Production Polish & "Polygon Pro" 📋 PLANNED

**Goal:** Bring game to visually competitive standard.

- **Animation Pass:** AnimationMixer logic, FBX animations for vehicles/enemies
- **Cel-Shading Shaders:** Custom ShaderMaterial for outlines, flat-shaded colors
- **Juice & Particles:** GPU-efficient particle pools for explosions, trails, muzzle flashes
- **Sound Pass:** 3D audio normalization, positional sound, reactive audio cues

**Target:** 60 FPS on modern desktop + mobile browsers, high-contrast readable visuals.

### Phase 4: Social & Multiplayer 📋 PLANNED

**Goal:** Enable 2v2 competitive extraction vision.

- **WebSocket Sync:** Real-time state synchronization (positions, health, enemy spawns)
- **Matchmaking:** Simple lobby system for 2v2 or co-op play
- **Leaderboards:** Global ranking by "High Stakes Tech Extraction" (loot value)
- **Cross-Device:** Mobile touch-control optimization, responsive design

**Stretch Goal:** Guild system, seasonal battle pass, cross-realm raids.

---

## 6. Development Status & Known Issues

### Current Build Status (2026-04-24)

| Component | Status | Notes |
|-----------|--------|-------|
| **Game Loop** | ✅ Stable | Phase machine rock-solid, no crashes |
| **Save/Load** | ✅ Stable | Full game state persists correctly |
| **Hub/Garage** | ✅ Stable | All 4 tabs (Garage, Shop, Tech-Lab, Dashboard) functional |
| **Combat** | ✅ Stable | Damage, effects, synergies working |
| **Spawning** | ✅ Stable | Wave progression, endless scaling, boss bursts |
| **Audio** | ✅ Stable | SFX module ready for full integration |
| **Multiplayer** | 🔄 In Development | Socket.io framework established, lobby pending |

### Recent Completions (Phase 2)

- ✅ Nitro Dash (vehicle ability)
- ✅ Active Abilities (Rixa/Marek passive abilities)
- ✅ HeavyEnemy (200 HP slow tank)
- ✅ Minefield (arena hazard system)
- ✅ ToxicZone (status-effect hazards)
- ✅ Sentry Turret (deployable defense)
- ✅ Synergy Bonus System (tier-wide skill tree bonuses)
- ✅ Vitest Unit Test Suite (17 tests, 100% pass)

### Next Priorities

1. **Skill Tree UI Completion** — Visual editor for tech allocation
2. **Trait Implementation** — Full Rixa Chromrausch & Marek Schrottkern passive logic
3. **Bounty System** — Pre-run difficulty modifiers
4. **Story Integration** — Scherbenhimmel dialogue & quest triggers
5. **Cel-Shading Pass** — Visual polish (Phase 3)
6. **Multiplayer Lobby** — Socket.io matchmaking (Phase 4)

### Known Issues

- None critical (Phase 1 complete, Phase 2 on track)
- Future: Mobile touch input refinement, performance profiling on low-end devices

---

## 7. Coding Standards & Guidelines

### Architecture Principles

- **Dependency Flow:** Domain Logic → Application → Infrastructure → Presentation
- **One Responsibility:** Each module owns one concern (Game, Match, Player, etc.)
- **Testability:** Domain logic free of framework-specific code where practical
- **No Hot-Path Allocations:** Cache references in loops, avoid per-frame `new Object()`

### Naming Conventions

| Category | Convention | Example |
|----------|-----------|---------|
| **Types** | PascalCase | `CharacterDefinition`, `SkillEffect` |
| **Functions** | PascalCase | `ApplyDamage()`, `SpawnWave()` |
| **Variables** | camelCase | `playerHealth`, `enemySpeed` |
| **Constants** | UPPER_SNAKE_CASE | `MAX_WAVE_COUNT`, `BASE_DAMAGE` |
| **Private Fields** | `_camelCase` | `_activeEnemies`, `_gameState` |

### Testing Requirements

- **Unit Tests:** EditMode for deterministic rules (game logic, content)
- **Integration Tests:** PlayMode for scene flow, async behavior
- **Smoke Tests:** Viewport validation (responsive), FPS profiling
- **Coverage Goal:** 80%+ for critical paths (Match, Combat, HordeDirector)

### Definition of Done (Code)

- ✅ TypeScript compiles with zero errors
- ✅ Related tests pass locally (run `npm test`)
- ✅ Linting passes (`npm run lint`)
- ✅ Viewport tests pass on target devices (`npm run test:viewport`)
- ✅ Documentation updated if behavior changes
- ✅ Committed with clear message describing the what & why

---

## 8. Quick Reference & Links

### Core Documentation

- **[GDD.md](docs/GDD.md)** — Complete game design (vision, pillars, loop, characters)
- **[Technical_Architecture.md](docs/Technical_Architecture.md)** — Web stack, module structure, responsibilities
- **[IMPLEMENTATION_GUIDE.md](docs/IMPLEMENTATION_GUIDE.md)** — React/Zustand patterns, game loop details
- **[Coding_Conventions.md](docs/Coding_Conventions.md)** — Code standards, naming, testing

### Story & Content

- **[STORY_PROGRESSION.md](story/STORY_PROGRESSION.md)** — 7-chapter arc, NPCs, quest flow
- **[Scherbenhimmel_20h_Content_Bible.md](story/Scherbenhimmel_20h_Content_Bible.md)** — World-building, 42 characters, narrative design
- **[Mechanics_and_Database_Bible_v2.md](story/scherbenhimmel_20h_content_package_v2_mechanics_database/Mechanics_and_Database_Bible_v2.md)** — 156 abilities, status effects, vehicles, loot

### Roadmap & Status

- **[PHASE_1_STATUS.md](docs/PHASE_1_STATUS.md)** — Phase 1 completion report (2026-04-18)
- **[release-notes-2026-04-17.md](docs/release-notes-2026-04-17.md)** — Latest feature set & known issues

### Source Code Organization

**Game Logic:** `src/game/` — All engine-independent gameplay logic
**Game Content:** `src/content/` — Characters, skills, vehicles, loot, bosses (data-driven)
**Game Config:** `src/config/` — Tuning constants, archetypes, asset paths
**React Components:** `src/app/` — Hub, garage, game client, menus
**Authentication:** `src/auth/` — Google OAuth, session management
**Audio:** `src/audio/` — SFX playback & 3D sound

### Build & Deployment

- **Dev Server:** `npm run dev` (Vite, hot reload)
- **Production Build:** `npm run build` (optimized, minified)
- **Production Start:** `npm start` (Next.js server)
- **Deployment Target:** `/opt/htown-combat-web` (server path)

### Testing

- **Unit Tests:** `npm test` (Vitest, game logic)
- **Viewport Tests:** `npm run test:viewport` (responsive validation)
- **FPS Profile:** `npm run test:fps` (performance metrics)

---

## Summary

**H-Town Combat 67** is a **fully-scoped, Phase 1 complete** vehicle extraction roguelite with a **20-hour narrative campaign** (Scherbenhimmel), **14 playable characters**, **100+ loot items**, and a **4-phase development roadmap**. Built on a modern web stack (TypeScript + Next.js + Three.js), it trades editor complexity for rapid iteration and live deployment.

**Status:** Phase 1 ✅ (Meta-Foundations & Garage), Phase 2 🔄 (Character Depth), Phases 3-4 📋 (Polish & Multiplayer)

**Next Steps:** Complete skill tree UI, ship Phase 2, begin cel-shading work.

---

*Master Documentation Last Updated: 2026-04-24*
*For updates, check `/story/` and `/docs/` for detailed specs.*
