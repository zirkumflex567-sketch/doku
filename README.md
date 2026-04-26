# H-Town Combat 67 – Complete Project Documentation

**H-Town Combat 67** is a **high-speed, 2v2 PvPvE Vehicle Extraction Roguelite** combining chaotic power-scaling mechanics with extraction shooter risk/reward. It features a **20-hour single-player campaign** (Scherbenhimmel) and competitive multiplayer progression.

**Campaign Structure:** Scherbenhimmel is **not a large seamless open world**. It uses a **Hub → Quest → Area Instance → Extraction → Hub** structure. Areas are quest-gated first; after their area questline is resolved, they unlock as repeatable Free Run / farming / bounty / boss-hunt zones.

**Localization Rule:** Player-facing text is preproduced in **German and English**. Code/data/agent implementation instructions are documented in **English**.

**Agent Skill:** The repo includes `.chatgpt/skills/htown-combat-dev/`, a reusable project guardrail skill for agents working on H-Town Combat 67 / Scherbenhimmel. Use it before implementing or reviewing docs, quests, areas, extraction, rewards, localization, systems, QA, or coding tasks.

**Tech Stack:** Next.js 15 + React 19 + TypeScript 6 + Three.js + Zustand + Socket.io + Vitest/Playwright, with SQLite/Redis-capable persistence/server tooling.

**Status:** Phase 1 ✅ (Complete 2026-04-18) | Phase 2 🔄 (Character rollout still open) | Phase 3 🔄 (Tech foundations implemented) | Phase 4 📋 (Planned)

---

## 🚀 Quick Start

```bash
npm install
npm run dev
```

Open http://localhost:3000 in your browser. Start a run, extract loot, upgrade your garage.

---

## 📖 Complete Documentation

### **[→ 20H_DOCUMENTATION_INDEX.md](docs/preproduction/20H_DOCUMENTATION_INDEX.md)** ← **AGENT START HERE**

Master navigation and traceability guide. Explains source-of-truth order, which document owns which detail, feature-to-doc mapping, content ID matrix, link completeness expectations, and what counts as missing information.

### **[→ Technical_Architecture.md](docs/Technical_Architecture.md)** ← **CURRENT STACK / SENIOR DEV ARCHITECTURE**

Current Next.js/React/TypeScript/Three/Zustand/Socket.io architecture, runtime layer rules, state machines, validation gates, testing strategy, and senior-dev pitfalls to avoid.

### **[→ 20H_CONTENT_DATABASE_SCHEMA_AND_SEEDS.md](docs/preproduction/20H_CONTENT_DATABASE_SCHEMA_AND_SEEDS.md)** ← **CONTENT DB BLUEPRINT**

Implementable schemas and seed examples for areas, area instances, quests, objectives, choices, rewards, characters, statuses, bounties, items, codex, shop entries, Tech-Lab nodes, localization tables, and validation.

### **[→ 20H_IMPLEMENTATION_EXAMPLES_AND_ANTI_PATTERNS.md](docs/preproduction/20H_IMPLEMENTATION_EXAMPLES_AND_ANTI_PATTERNS.md)** ← **IMPLEMENTATION EXAMPLES**

Concrete TypeScript-style examples for quest flow, extraction reward resolution, localization, area state, save writes, Zustand boundaries, Three.js boundaries, content validation, PR templates, and senior-dev anti-patterns.

### **[→ 20H_AGENT_IMPLEMENTATION_PLAYBOOK.md](docs/preproduction/20H_AGENT_IMPLEMENTATION_PLAYBOOK.md)** ← **AGENT WORK RULES**

Defines how coding/design/QA/content agents must work from the docs: no hardcoded player-facing text, use stable localization keys, follow Hub → Deploy → Area Instance → Extraction → Hub, validate rewards and persistence, and update docs before coding missing behavior.

### **[→ htown-combat-dev Skill](.chatgpt/skills/htown-combat-dev/SKILL.md)** ← **REUSABLE PROJECT GUARDRAIL**

Reusable ChatGPT skill bundle committed into the repo. It encodes the project-specific source-of-truth order, area model, localization rules, stop conditions, reward/extraction defaults, and review checklists so future agents consistently follow the documentation contracts.

### **[→ COMPLETE_GAME_FUNCTION_SPEC.md](docs/COMPLETE_GAME_FUNCTION_SPEC.md)** ← **IMPLEMENTATION CONTRACT**

Exact player-facing behavior for boot, Garage, Deploy, menus, run states, combat, loot, extraction, defeat, run summary, Shop, Tech-Lab, Quest Log, story triggers, modes, settings, persistence rules, and debug flows. Use this before coding or QA-checking any feature.

### **[→ 20H_AREA_PROGRESSION_MODEL.md](docs/preproduction/20H_AREA_PROGRESSION_MODEL.md)** ← **CAMPAIGN STRUCTURE RULE**

Authoritative rule that the 20-hour campaign is hub-driven and area-instanced, not a seamless open world. The player accepts/chooses quests in the Hub, launches an area instance through Deploy, resolves extraction, returns to the Hub, and only farms an area after its area questline has unlocked Free Run.

---

## 📚 Detailed Specifications

For deep dives into specific areas:

| Topic | Document |
|-------|----------|
| **Agent Start / Traceability** | [20H_DOCUMENTATION_INDEX.md](docs/preproduction/20H_DOCUMENTATION_INDEX.md) — Source-of-truth order, feature matrix, ID matrix, missing-info rules |
| **Current Technical Architecture** | [Technical_Architecture.md](docs/Technical_Architecture.md) — Current stack, runtime layers, state machines, validation, tests, pitfalls |
| **Content DB Schema & Seeds** | [20H_CONTENT_DATABASE_SCHEMA_AND_SEEDS.md](docs/preproduction/20H_CONTENT_DATABASE_SCHEMA_AND_SEEDS.md) — Schemas and seed examples for all authored game content |
| **Implementation Examples & Anti-Patterns** | [20H_IMPLEMENTATION_EXAMPLES_AND_ANTI_PATTERNS.md](docs/preproduction/20H_IMPLEMENTATION_EXAMPLES_AND_ANTI_PATTERNS.md) — TypeScript examples, senior-dev mistakes to avoid, PR template |
| **Reusable Agent Skill** | [htown-combat-dev Skill](.chatgpt/skills/htown-combat-dev/SKILL.md) — Project guardrails for agents, docs, localization, extraction, QA, and implementation reviews |
| **Agent Implementation Rules** | [20H_AGENT_IMPLEMENTATION_PLAYBOOK.md](docs/preproduction/20H_AGENT_IMPLEMENTATION_PLAYBOOK.md) — English agent instructions, data requirements, validation, QA, stop conditions |
| **Systems & Data Contracts** | [20H_SYSTEMS_AND_DATA_CONTRACTS.md](docs/preproduction/20H_SYSTEMS_AND_DATA_CONTRACTS.md) — Save, area/quest/run state, inventory, economy, shop, Tech-Lab, codex, settings, validation |
| **Campaign Structure** | [20H_AREA_PROGRESSION_MODEL.md](docs/preproduction/20H_AREA_PROGRESSION_MODEL.md) — Hub → Quest → Area Instance → Extraction → Hub; Free Run after area questline clear |
| **Complete Game Functions** | [COMPLETE_GAME_FUNCTION_SPEC.md](docs/COMPLETE_GAME_FUNCTION_SPEC.md) — Exact player flows, menus, extraction, rewards, modes, persistence, debug |
| **20h Quest Bible** | [20H_QUEST_BIBLE.md](docs/preproduction/20H_QUEST_BIBLE.md) — Main quests, side quests, companion quests, objectives, rewards, flags, QA |
| **20h Region Pages** | [20H_REGION_PAGES.md](docs/preproduction/20H_REGION_PAGES.md) — Quest-gated areas, hazards, loot bias, extraction modifiers, world-state |
| **20h Character Pages** | [20H_CHARACTER_PAGES.md](docs/preproduction/20H_CHARACTER_PAGES.md) — Playable roster, kits, arcs, unlocks, companion hooks |
| **20h Bounty Catalog** | [20H_BOUNTY_CATALOG.md](docs/preproduction/20H_BOUNTY_CATALOG.md) — Optional contracts, objectives, modifiers, rewards, failure rules |
| **20h Status Effects** | [20H_STATUS_EFFECT_CATALOG.md](docs/preproduction/20H_STATUS_EFFECT_CATALOG.md) — Combat, quest, extraction, and hazard statuses |
| **20h Multiplayer Wireframes** | [20H_MULTIPLAYER_WIREFRAMES.md](docs/preproduction/20H_MULTIPLAYER_WIREFRAMES.md) — Co-op/2v2 contracts around same extraction model |
| **Localization DE/EN** | [20H_LOCALIZATION_DE_EN.md](docs/preproduction/20H_LOCALIZATION_DE_EN.md) — UI, Hub, Deploy, quests, regions, characters, bounties, status, dialogue, debug strings |
| **Systems Localization DE/EN** | [20H_LOCALIZATION_SYSTEMS_DE_EN.md](docs/preproduction/20H_LOCALIZATION_SYSTEMS_DE_EN.md) — Save, inventory, economy, shop, Tech-Lab, roster, codex, settings, accessibility strings |
| **Lore/Codex DE/EN** | [20H_LORE_CODEX_DE_EN.md](docs/preproduction/20H_LORE_CODEX_DE_EN.md) — World, region, faction, character, boss, item, hub lore text |
| **Area Model Audit** | [20H_AREA_MODEL_DOCUMENT_AUDIT.md](docs/preproduction/20H_AREA_MODEL_DOCUMENT_AUDIT.md) — Audit overriding any open-world interpretation |
| **Game Design** | [GDD.md](docs/GDD.md) — Core vision, loop, currencies, skill trees |
| **Implementation Guide** | [IMPLEMENTATION_GUIDE.md](docs/IMPLEMENTATION_GUIDE.md) — React/Zustand patterns, game loop |
| **Code Standards** | [Coding_Conventions.md](docs/Coding_Conventions.md) — Naming, testing, architecture rules |
| **Story & Lore Legacy** | [story/STORY_PROGRESSION.md](story/STORY_PROGRESSION.md) — Legacy story summary; use only if compatible with preproduction contracts |
| **Complete Mechanics Legacy** | [Mechanics_and_Database_Bible_v2.md](story/scherbenhimmel_20h_content_package_v2_mechanics_database/Mechanics_and_Database_Bible_v2.md) — Legacy mechanics/content bible; preproduction docs override conflicts |
| **Phase 1 Status** | [PHASE_1_STATUS.md](docs/PHASE_1_STATUS.md) — Phase 1 completion (2026-04-18), Phase 2 progress |

---

## 🎮 Project Structure

Recommended implementation structure is defined in [Technical_Architecture.md](docs/Technical_Architecture.md). Existing code may differ while the project is being migrated; new work should follow the documented architecture unless a PR explicitly updates the docs.

---

## 🛠️ Development

### Build & Run

```bash
npm run dev        # Start Next.js dev server
npm run build      # Production build
npm start          # Run multiplayer server + production Next server
npm test           # Run unit tests (Vitest)
npm run lint       # ESLint check
```

### Testing

```bash
npm test                # Unit tests (game logic, content)
npm run test:viewport   # Responsive validation
npm run test:fps        # Performance profiling
```

---

## 🌍 Deployment

**Production Deployment Path:**
```bash
/opt/htown-combat-web
```

**Update Flow:**
```bash
cd /opt/htown-combat-web
git pull --ff-only origin main
npm ci
npm run build
```

---

## 📊 Development Status

| Phase | Status | Features |
|-------|--------|----------|
| **Phase 1** | ✅ Complete | Save System, Hub/Garage, Shop, Tech-Lab, Visual Polish (Nano Banan2) |
| **Phase 2** | 🔄 In Progress | Nitro Dash, Active Abilities, HeavyEnemy, Minefield, Synergy Bonuses, Bounty UI, Dialog UI, Balance config |
| **Phase 3** | 🔄 In Progress | Cel-Shading material/config, outline renderer, animation manager, particle system, tests in place |
| **Phase 4** | 📋 Planned | WebSocket Multiplayer, Matchmaking, Leaderboards, Mobile Optimization |

### ✅/⬜ README Checklist (verified 2026-04-25)

- [x] Complete game-function contract added
  - `docs/COMPLETE_GAME_FUNCTION_SPEC.md` defines exact player flows for Deploy, extraction, defeat, run summary, Garage systems, quests, modes, persistence, and debug
- [x] Hub-driven area progression model added
  - `docs/preproduction/20H_AREA_PROGRESSION_MODEL.md` makes clear the 20h campaign is not a seamless open world; areas unlock through quests and become Free Run zones after their area questline clears
- [x] Current technical architecture refreshed
  - `docs/Technical_Architecture.md` now reflects Next.js 15, React 19, TypeScript 6, Three.js, Zustand, Socket.io, validation, testing, and senior-dev pitfalls
- [x] Content database schemas and seeds added
  - `docs/preproduction/20H_CONTENT_DATABASE_SCHEMA_AND_SEEDS.md` defines implementable entries for areas, quests, objectives, rewards, characters, statuses, bounties, items, codex, shop, Tech-Lab, localization, validation
- [x] Implementation examples and anti-patterns added
  - `docs/preproduction/20H_IMPLEMENTATION_EXAMPLES_AND_ANTI_PATTERNS.md` gives concrete examples for quest flow, reward resolution, localization, area state, save writes, Zustand/Three boundaries, validation, PR checklist
- [x] Agent implementation playbook added
  - `docs/preproduction/20H_AGENT_IMPLEMENTATION_PLAYBOOK.md` defines English agent instructions, data requirements, QA rules, and stop conditions
- [x] Reusable project agent skill added
  - `.chatgpt/skills/htown-combat-dev/` packages the project guardrails as a reusable skill folder
- [x] System/data contracts added
  - `docs/preproduction/20H_SYSTEMS_AND_DATA_CONTRACTS.md` defines save, area, quest, run, inventory, economy, shop, Tech-Lab, codex, settings, validation contracts
- [x] German/English localization packs added
  - `docs/preproduction/20H_LOCALIZATION_DE_EN.md`, `docs/preproduction/20H_LOCALIZATION_SYSTEMS_DE_EN.md`, and `docs/preproduction/20H_LORE_CODEX_DE_EN.md`
- [x] Phase 3 rendering foundations exist and tests pass (cel shading, outline, animation manager, particles)
- [x] Core Phase 2 systems from latest merge are present (bounty/dialog/audio/balance/traits scaffolding)
- [x] Phase 2 character gameplay parity for full 14-character roster is wired
  - `src/data/CharacterData.ts` now includes: `rixa`, `marek`, `lyra`, `mira`, `tarek`, `siofra`, `brannok`, `edda`, `kael`, `oren`, `yara`, `neris`, `velka`, `cyr`
  - `src/game/CharacterTraits.ts` now includes trait multipliers for the same 14-character roster
- [x] Story-based character unlock integration is in place
  - Source of truth: `story/scherbenhimmel_20h_content_package_v2_mechanics_database/Mechanics_and_Database_Bible_v2.md` unlock column
  - Chapter companions unlock via story rewards (`Mira/Tarek/Siofra/Brannok/Edda/Kael`)
  - Post-20h roster (`Oren/Yara/Neris/Velka/Cyr`) unlocks when campaign finale quest `MQ-22` is completed
  - Validation: `CharacterData.test.ts` + `CharacterTraits.test.ts` passing
- [x] Phase 2 closure pass done for this iteration
  - Focused tests green (CharacterData, CharacterTraits, performance stress)
  - Production build green (`npm run build`)
- [x] Phase 3 integration baseline verified
  - Runtime import gap fixed by adding `src/rendering/performance/PerformanceMonitor.ts`
  - Rendering/perf-related suites passing (cel/outline/animation/particles/perf stress)

---

## 🎯 Next Steps

1. [x] **Document complete game-function contract** — exact menus, extraction, rewards, quests, modes, persistence, and debug flows
2. [x] **Document hub-driven area model** — Hub → Quest → Area Instance → Extraction → Hub; Free Run after area questline completion
3. [x] **Refresh technical architecture** — current stack, runtime layers, validation, tests, pitfalls
4. [x] **Document content database schemas and seed entries** — areas, quests, rewards, characters, statuses, bounties, items, codex, shop, Tech-Lab
5. [x] **Document implementation examples and anti-patterns** — concrete code patterns and common senior-dev failure modes
6. [x] **Document agent workflow** — English instructions for implementation agents, validation, QA, and stop conditions
7. [x] **Commit reusable project skill** — `.chatgpt/skills/htown-combat-dev/` for future project-aware agent work
8. [x] **Document system/data contracts** — save, run, quest, area, inventory, economy, shop, Tech-Lab, codex, settings, accessibility
9. [x] **Document German/English localization** — UI, systems, quest, lore, codex, dialogue, errors, debug
10. [ ] **Implement the 20h content pack** — using the documentation contracts above
11. [ ] **Ship Multiplayer** — 2v2 extraction matches with real players after single-player foundations are stable

---

## 📞 Key Contacts & Resources

- **Repository:** `main`
- **Server:** `/opt/htown-combat-web`
- **Documentation:** Start with [20H_DOCUMENTATION_INDEX.md](docs/preproduction/20H_DOCUMENTATION_INDEX.md), then [Technical_Architecture.md](docs/Technical_Architecture.md), [20H_AGENT_IMPLEMENTATION_PLAYBOOK.md](docs/preproduction/20H_AGENT_IMPLEMENTATION_PLAYBOOK.md), and the [htown-combat-dev Skill](.chatgpt/skills/htown-combat-dev/SKILL.md)
- **Issues & Tracking:** GitHub issues + Linear (TBD)

---

*Last Updated: 2026-04-25 | For implementation, start with [20H_DOCUMENTATION_INDEX.md](docs/preproduction/20H_DOCUMENTATION_INDEX.md)*
