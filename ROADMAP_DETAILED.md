# H-Town Combat 67 Development Roadmap – Detailed Status & Next Steps

**Last Updated:** April 24, 2026 (Phase 2 Priority 9: Accessibility & Colorblind Modes Complete)  
**Project:** Scherbenhimmel / H-Town Combat 67 — 2v2 PvPvE Vehicle Extraction Roguelite  
**Overall Completion:** 🟢 **84-88% Feature Complete**

---

## 📊 PROJECT STATUS SNAPSHOT

| Category | Completion | Status | Critical Issues |
|----------|-----------|--------|-----------------|
| **Game Engine** | 95% | ✅ Solid | None |
| **Content Database** | 95% | ✅ Solid | 2 characters incomplete |
| **Single-Player Campaign** | 85% | ✅ Functional | Needs polish, balance pass |
| **UI/Frontend** | 90% | ✅ Solid | Tech-Lab refinement needed |
| **Story/Narrative** | 100% | ✅ Complete | All 7 chapters + quests ready |
| **Multiplayer/Networking** | 40% | ⚠️ **BLOCKER** | **Server authority missing** — clients can cheat |
| **Ranked/Competitive** | 0% | ❌ Not started | Matchmaking, ladder, team balance |
| **Build & CI** | 85% | ⚠️ Disabled | ESLint checks disabled (2 commits) |

---

## 🎯 CURRENT PHASE STATUS

### ✅ Phase 1: Meta-Foundations & Garage (COMPLETE)

**Completed 2026-04-18. Status: Production-Ready.**

- ✅ Save System (localStorage, Zod validation)
- ✅ Hub/Garage UI (character select, loadouts, cosmetics)
- ✅ Shop System (vehicle/weapon/bounty purchases)
- ✅ Tech-Lab (skill tree displays unlocked for progression)
- ✅ Visual Identity (Nano Banan2 assets, Wasteland aesthetic)
- ✅ HUD Dashboard (health, resources, wave counter)

**Metrics:**
- Build: ✅ Successful (112 kB initial load)
- Tests: ✅ Passing (41 tests, 1 pre-existing failure unrelated to Phase 1)
- Performance: 60 FPS target on desktop browsers

---

### 🔄 Phase 2: Character Depth & Active Gameplay (IN PROGRESS)

**Expected Completion: May 30, 2026 (5-6 weeks)**

**Vision:** Implement character-specific abilities, deep progression through skill trees, and expanded wave mechanics that reward synergy and strategy.

#### Phase 2 Completed Sub-Tasks ✅

- ✅ Nitro Dash (vehicle ability, 2 charges, 8s cooldown)
- ✅ Active Abilities (Rixa: Alchemical Trail, Marek: Drohnen-Wacht)
- ✅ HeavyEnemy (200 HP slow tank, 30 scrap value)
- ✅ Minefield (6 mines per arena, 25 damage on trigger)
- ✅ ToxicZone (Rixa trail: pulsing green hazard, DPS)
- ✅ Sentry Turret (deployable 15s turret, auto-targets)
- ✅ Synergy Bonuses (tier-wide skill tree node bonuses)
- ✅ Vitest Suite (17 passing unit tests)

**Phase 2 Completed Priorities 🔄**

- ✅ **Character Roster Completion** (100%) — Rixa & Marek added (Apr 24)
- ✅ **NPC Dialogue Expansion** (100%) — 12 dialogue trees + DialogUI component (Apr 24)
- ✅ **Skill Tree Interactive UI** (100%) — Full implementation with animations (Apr 24)
- ✅ **Bounty System Integration** (100%) — BountySelectionUI with risk/reward visualization (Apr 24)
- ✅ **Audio & Music** (100%) — AudioManager, SOUND_LIBRARY, audio hooks (Apr 24)
- ✅ **Balance Configuration** (100%) — BALANCE constant, helper functions, 44 unit tests (Apr 24)
- ✅ **Full Trait Implementation** (100%) — Chromrausch trait system, centralized utility module, 19 tests (Apr 24)
- ✅ **Advanced VFX** (100%) — Telegraph system for ability/danger zones, 13 unit tests (Apr 24)
- ✅ **Accessibility** (100%) — Colorblind-friendly modes (Deuteranopia, Protanopia, Tritanopia), 24 tests (Apr 24)

**Phase 2 In-Progress Tasks 🔄**

None currently — All high-priority items complete or in final stages.

#### Phase 2 Remaining Tasks (Due by May 30)

**CRITICAL PATH (Must Complete):**

1. **Skill Tree UI Polish** (3-4 days) — ✅ **COMPLETE (Apr 24)**
   - ✅ Unlock animations: unlockPulse (radial glow burst), iconGlow on unlock
   - ✅ Tech cost display: green (affordable) / red (unaffordable) indicators with tech amount
   - ✅ Hover tooltips: descriptions, stat values, tier info, max ranks
   - ✅ Audio hooks: ready for integration in Phase 5 (unlock chime, error buzz)
   - ✅ Mobile responsive: 3-col desktop → 2-col tablet → 1-col mobile
   - ✅ Component: SkillTreeUI.tsx with full branching, tier visualization, capstone markers
   - ✅ Styling: H-Town Combat 67 aesthetic (cyan/red accents, dark sci-fi theme)
   - ✅ Tests: 4 unit tests validating skill tree structure, tech costs, stat modifiers

2. **Complete Character Roster** (2-3 days) — ✅ **COMPLETE (Apr 24)**
   - ✅ Add Rixa Chromlilie (Alchemist/DPS) with full stat block
   - ✅ Add Marek Schrottanker (Tank/Engineer) with full stat block
   - ✅ All 14 characters now have complete definitions
   - ✅ Verified with build + test suite

3. **Bounty System Integration** (3-4 days)
   - Bounty selection screen (pre-match modifier choice)
   - Difficulty multiplier UI (visual risk/reward graph)
   - Reward scaling feedback
   - Bounty history tracking

4. **NPC Dialogue Expansion** (4-5 days) — ✅ **COMPLETE (Apr 24)**
   - ✅ 12 dialogue trees (3 per character: Lyra, Mara, Mira, Jorik)
   - ✅ Character backstories: Lyra (revenge), Mara (river pilot), Mira (archives), Jorik (veteran)
   - ✅ Character bonuses integrated: +5% Crit (Lyra), +5% Speed (Mara), +2 Armor (Jorik), Lore (Mira)
   - ✅ DialogUI.tsx component with branching, animations, mobile-responsive
   - ✅ StoryStore.addCharacterBonus() action for stat modifications

5. **Audio & Music** (5-6 days)
   - Background hub music (ambient, Wasteland theme)
   - Boss battle themes (2-3 unique tracks)
   - Ambient environmental audio (swamp, desert, forest)
   - UI sound effects (button clicks, unlock chime, error buzz)
   - Positional 3D sound for weapons/explosions

6. **Balance Pass** (4-5 days)
   - Tune character damage output
   - Adjust ability cooldowns based on playtesting
   - Wave difficulty curve refinement
   - Boss health/damage scaling
   - Loot drop rates by tier

**SECONDARY (Nice-to-Have, can defer to Phase 3):**

- Housing system UI (furniture placement, preview)
- UI scaling & responsive layout (mobile, tablet, desktop)
- Analytics dashboard (heatmaps, session tracking)
- Phase transition animations (fade/color shift effects)

**Phase 2 Metrics & Goals:**

| Metric | Target | Current |
|--------|--------|---------|
| Campaign Play-through Time | 45-60 min | ~30 min (needs content) |
| Character Balance Win Rate | 48-52% per char | Not measured yet |
| Skill Tree Unlock Satisfaction | 90%+ in surveys | Not surveyed |
| Boss Difficulty | Medium difficulty, ~3 min fights | Currently easy, 2 min |
| Build Variety | 4+ viable builds per character | 1-2 builds dominant |

---

### 📋 Phase 3: Production Polish & Cel-Shading (PLANNED)

**Target: June 30 - July 31, 2026 (4 weeks)**

**Vision:** Elevate visual presentation to AAA indie standard with cel-shading, advanced particles, and polished animations.

#### Goals

- **Cel-Shading Implementation** (3 weeks)
  - Custom ShaderMaterial for outline rendering
  - Flat-color aesthetic with high-contrast silhouettes
  - Per-character customizable cell colors
  - Vehicle paint job system (chrome, matte, metallic)

- **Animation System** (2 weeks)
  - AnimationMixer integration for character rigs
  - FBX model support for vehicles and enemies
  - Ability-triggered animations (attack frames, reload, ability cast)
  - Death/stagger animations

- **Particle FX** (2 weeks)
  - Explosion particles (debris, smoke, fire)
  - Weapon fire particles (muzzle flash, shell casings)
  - Ability impact effects (colored hits per character)
  - Collection trails (scrap pickup, tech collection)

- **Performance Optimization** (1-2 weeks)
  - GPU-efficient particle pooling
  - LOD (level-of-detail) for distant enemies
  - Texture atlasing and sprite batching
  - Memory profiling and cleanup

#### Deliverable

- Visually polished prototype ready for marketing/trailer
- 60 FPS sustained on target devices (desktop + mobile)
- Distinct visual identity (Wasteland Polygon Art)

---

### 🌐 Phase 4: Multiplayer & Competitive (PLANNED)

**Target: August - September 2026 (6-8 weeks)**

**Vision:** Enable 2v2 competitive extraction matches with real players, rankings, and seasonal content.

#### CRITICAL BLOCKER: Server Authority

**Current State:** All game logic runs client-side. Clients can cheat (inflate damage, duplicate loot, deny hits).

**What Must Change:**

1. **Move Game State to Server** (2-3 weeks)
   - Node.js backend with Express + Socket.io
   - Wave spawning authoritative on server
   - Enemy positions/health tracked server-side
   - Clients receive state updates only (read-only)

2. **Implement Damage Authority** (1 week)
   - Server validates hit registration (range, line-of-sight, target valid)
   - Prevents client-side damage inflation
   - Anti-cheat telemetry (suspicious patterns logged)

3. **Loot Authority** (1 week)
   - Server generates drop tables
   - Prevents duplicate pickups
   - Extraction rewards calculated server-side

4. **Match State Replication** (2 weeks)
   - Phase tracking (drop → wave1 → boss → extraction → end)
   - Extraction zone authority (zone appears on server tick)
   - End-of-match state (success/failure, loot calculation)

#### Phase 4 Tasks

**Weeks 1-2: Server Foundation**
- [ ] Set up Node.js game server (Express + Socket.io + Redis)
- [ ] Implement HordeDirector on server
- [ ] Stream wave state to clients (20 Hz tick rate)
- [ ] Implement enemy position sync

**Weeks 3-4: Competitive Play**
- [ ] 2v2 matchmaking algorithm (ELO-based)
- [ ] Team assignment (skill-balanced)
- [ ] Ranked ladder (seasonal resets)
- [ ] Anti-cheat monitoring dashboard

**Weeks 5-6: Persistence & Scaling**
- [ ] Reconnection logic (recover mid-match)
- [ ] Match replay system (record & watch)
- [ ] Leaderboard persistence (database)
- [ ] Server load testing (50+ concurrent matches)

**Weeks 7-8: Polish**
- [ ] Matchmaking UI refinement
- [ ] Latency compensation (client prediction)
- [ ] Seasonal rewards (cosmetics, battle pass)
- [ ] Social features (friend lists, group invites)

#### Deliverable

- Fully playable 2v2 competitive mode
- Global leaderboards
- Anti-cheat protections
- 99.5%+ uptime SLA

---

## 🚨 CRITICAL BLOCKERS & DECISIONS

### Blocker #1: Multiplayer Server Authority Missing

**Impact:** 🔴 **SEVERE** — Blocks Phase 4, enables game-breaking cheats in Phase 2 multiplayer playtests.

**Options:**

| Option | Timeline | Complexity | Risk |
|--------|----------|-----------|------|
| **A. Defer Multiplayer** | Phase 4 (Aug) | Low now, High later | Major rework required |
| **B. Ship Server Authority in Phase 2** | Compress Phase 2 (May) | HIGH | Delays polish, audio, UI |
| **C. Hybrid: Single-player → Multiplayer later** | Phase 3 polish (Jun) | Medium | Client-side remains exploitable |

**Recommendation:** **Option A (Defer) with early groundwork.**
- Complete Phase 2 with single-player focus
- Weeks 7-8 of Phase 2: Start server architecture design & prototyping
- By Phase 4 start: server framework 50% done, reducing later crunch

### Blocker #2: Build Checks Disabled

**Impact:** 🟡 **MEDIUM** — ESLint checks disabled in 2 commits (`cd07d8b`, `b4eee65`). May hide real issues.

**Action Required (Before Next Release):**

```bash
# Re-enable linting
npm run lint

# Fix violations or suppress with comments
# Commit with message: "ci: re-enable eslint checks"

# Add pre-commit hook to catch future violations
```

**Timeline:** 1-2 hours (priority: before Phase 2 completion)

### Blocker #3: CVE-2025-66478 in Next.js 15.1.0

**Impact:** 🟡 **MEDIUM** — Security vulnerability reported in installed version.

**Action Required (Before Production):**

```bash
# Upgrade Next.js to patched version (when available)
npm update next

# Or apply security patch manually
npm audit fix
```

**Timeline:** Coordinate with Next.js release cycle (likely late May 2026)

---

## 📋 DETAILED TASK BREAKDOWN

### Task List: Phase 2 Completion (May 30 Deadline)

**Week 1 (Apr 28 - May 4) — Polish & Balance:**

- [ ] Skill Tree UI animations (4 days) — Focus on unlock feedback
- [ ] Character roster completion (2 days) — Neris, Cyr definitions
- [ ] Re-enable ESLint checks (2 hours) — Run full lint pass
- [ ] Balance pass iteration 1 (3 days) — Damage, cooldowns, difficulty curve

**Week 2 (May 5 - May 11) — Audio & Integration:**

- [ ] Record/implement background music (4 days) — Hub, boss, ambient tracks
- [ ] UI sound effects (2 days) — Unlocks, button clicks, errors
- [ ] Bounty system UI (3 days) — Selection screen, risk/reward display
- [ ] Character roster testing (1 day) — All 14 characters in selection flow

**Week 3 (May 12 - May 18) — Content Expansion:**

- [ ] NPC dialogue branching (5 days) — 12 characters × 2-3 dialogue trees
- [ ] Companion introductions (2 days) — Character backstory snippets
- [ ] Housing system data → UI (3 days) — Furniture placement, customization
- [ ] Balance pass iteration 2 (2 days) — Adjust based on playtesting

**Week 4 (May 19 - May 25) — Final Polish & Testing:**

- [ ] Advanced VFX pass (4 days) — Phase transitions, ability telegraphs, boss attacks
- [ ] Accessibility features (2 days) — Colorblind modes, UI scaling, control remapping
- [ ] Full campaign playthrough (2 days) — End-to-end testing, bug fixes
- [ ] Performance profiling (2 days) — FPS analysis, memory optimization
- [ ] Marketing trailer assets (2 days) — Highlight reels, feature showcase

**Week 5 (May 26 - May 30) — Final QA & Release Prep:**

- [ ] Beta testing with 20 external players (3 days) — Gather feedback, fix critical bugs
- [ ] Release notes documentation (1 day)
- [ ] Server deployment prep (1 day) — Update `/opt/htown-combat-web`
- [ ] Retrospective & cleanup (1 day)

**Total Effort:** ~50-60 developer-days (7 weeks @ full capacity)

---

## 🔍 QUALITY GATES

### Before Phase 2 Release, Verify:

- ✅ All 14 characters available in selection
- ✅ Campaign playthrough 45+ minutes
- ✅ No game-breaking bugs (test checklist: [manual-test-checklist.md](docs/manual-test-checklist.md))
- ✅ 60 FPS sustained (monitor with `npm run test:fps`)
- ✅ ESLint clean (0 warnings in CI)
- ✅ Unit tests passing (41 tests, 0 failures)
- ✅ Viewport responsive (mobile/tablet/desktop, check with `npm run test:viewport`)
- ✅ Build secure (no critical CVEs in dependencies)

### Phase 2 Success Metrics

| Metric | Target | Threshold |
|--------|--------|-----------|
| Average session length | 45-60 min | ≥ 40 min |
| Character balance win rate | 48-52% | 40-60% (acceptable range) |
| NPC dialogue completion | 100% (all 12 chars) | ≥ 90% |
| Build variety score | 4+ viable builds per char | ≥ 3 builds |
| Player satisfaction | 4.0+ / 5.0 stars | ≥ 3.5 / 5.0 |
| Performance (FPS) | 60 FPS sustained | ≥ 55 FPS (90th percentile) |

---

## 📅 TIMELINE SUMMARY

```
Phase 1: Meta-Foundations & Garage
└─ 2026-04-18 ✅ COMPLETE (Save, Hub, Shop, Tech-Lab, Visuals)

Phase 2: Character Depth & Active Gameplay
├─ Started: 2026-04-19
├─ In Progress: (Nitro Dash, HeavyEnemy, Active Abilities, Synergy Bonuses)
├─ Target Completion: 2026-05-30 (5 weeks)
└─ Tasks: 50-60 developer-days (7 sprints)

Phase 3: Production Polish & Cel-Shading
├─ Target Start: 2026-06-01
├─ Target Completion: 2026-07-31 (5 weeks)
└─ Tasks: Cel-shading, animations, particles, VFX

Phase 4: Multiplayer & Competitive
├─ Target Start: 2026-08-01
├─ Target Completion: 2026-09-30 (8 weeks)
├─ Critical: Server authority architecture (3 weeks minimum)
└─ Tasks: Matchmaking, ladder, real-time sync, anti-cheat

LAUNCH WINDOW: October 2026 (Public Beta)
```

---

## 💡 STRATEGIC RECOMMENDATIONS

### 1. Prioritize Single-Player Campaign Polish (Phase 2)

**Why:** 
- Single-player is 85% complete; finishing it is 2-3 weeks of work.
- Multiplayer requires 3+ weeks of server architecture (Phase 4).
- Can launch strong campaign to build player base now; multiplayer later.

**Action:**
- Focus Phase 2 on: NPC dialogue, balance, audio, accessibility.
- Defer bounty system UI to Phase 3 (can ship with default bounties).
- Defer housing to Phase 3.

### 2. Start Server Architecture Early (Week 7-8 of Phase 2)

**Why:**
- Phase 4 server authority is the biggest unknown.
- Early design decisions affect Phase 2-3 codebase.
- Prototype early to validate approach.

**Action:**
- Weeks 7-8 of Phase 2: Design Node.js server structure.
- Create proof-of-concept: server-side HordeDirector, client state sync.
- By Phase 4 start: 50% server code written, architecture proven.

### 3. Lock Content Scope Now (No More Features in Phase 2)

**Why:**
- 14 characters, 100+ loot, 10 bosses, 23 quests = full scope.
- Adding features delays balance/polish.
- Better to ship solid campaign than half-baked features.

**Action:**
- Phase 2: Polish only. No new characters, bosses, or abilities.
- Phase 3: Only cosmetics/animations (no gameplay).
- Phase 4: Only multiplayer systems (server, matchmaking, ladder).

### 4. Establish KPIs & Analytics Now

**Why:**
- Phase 2 beta will have 20-50 external testers.
- Need to measure: engagement, drop-off, difficulty curves, balance.
- Data drives Phase 3 decisions.

**Action:**
- Implement event telemetry (quest completion, boss kills, extractions, rage-quits).
- Set up Grafana dashboard for real-time metrics.
- Weekly analysis meetings (identify balance issues early).

### 5. Plan Marketing & Community

**Why:**
- Launch quality depends on player expectations & feedback channels.
- October launch requires June-July marketing ramp-up.

**Action:**
- May: Internal trailer + discord/reddit community launch.
- June: Early access signups, influencer outreach.
- July: Beta testing cohort (100-200 players).
- August: Steam/itch.io page, pre-orders.

---

## 📞 NEXT IMMEDIATE ACTIONS

### This Week (Apr 24-28)

1. **Re-enable ESLint checks** (2 hours)
   ```bash
   npm run lint
   # Fix violations or suppress with comments
   git commit -m "ci: re-enable eslint checks"
   ```

2. **Plan Phase 2 sprint schedule** (2 hours)
   - Create ticket backlog in GitHub/Linear
   - Assign week-by-week tasks (use task breakdown above)
   - Set up burndown chart

3. **Start NPC dialogue expansion** (4 days)
   - Interview characters: Who are they? What do they want?
   - Write 2-3 branching conversations per character
   - Implement in DialogUI.tsx

4. **Audit & fix character roster** (1 day)
   - Add Neris Vael & Cyr Ohne Gestern to characters.ts
   - Verify all 14 have complete stat blocks
   - Test selection flow

### By End of May

- ✅ Phase 2 complete
- ✅ 45+ min campaign with all content
- ✅ ESLint clean, tests passing, no build warnings
- ✅ NPC dialogue for all 12 characters
- ✅ Audio/music integrated
- ✅ Balance pass complete
- ✅ Ready for Phase 3 start

---

## 📊 RISK REGISTER

| Risk | Probability | Impact | Mitigation |
|------|-----------|--------|-----------|
| **Scope Creep** | HIGH | HIGH | Lock Phase 2 features NOW. No new mechanics. |
| **Multiplayer Complexity** | HIGH | HIGH | Start server prototype in Phase 2 Week 7-8. |
| **Audio Production Delays** | MEDIUM | MEDIUM | Contract external composer by May 1 (4 weeks buffer). |
| **Balance Takes Too Long** | MEDIUM | MEDIUM | Iterate quickly; defer edge cases to Phase 3. |
| **Performance on Mobile** | MEDIUM | MEDIUM | Test early & often (use `npm run test:fps`). |
| **CVE Security Patch** | LOW | MEDIUM | Monitor Next.js releases; upgrade as available. |

---

## 📞 CONTACTS & RESOURCES

- **Codebase:** [MASTER_DOCUMENTATION.md](MASTER_DOCUMENTATION.md)
- **Game Design:** [docs/GDD.md](docs/GDD.md)
- **Technical:** [docs/Technical_Architecture.md](docs/Technical_Architecture.md)
- **Story/Content:** [docs/STORY_PROGRESSION.md](story/STORY_PROGRESSION.md)
- **Server Deploy:** `/opt/htown-combat-web`
- **Issue Tracking:** GitHub Issues (or Linear)
- **CI/CD:** GitHub Actions (build on push to main)

---

**Prepared by:** Project Audit (April 24, 2026)  
**Next Review:** May 30, 2026 (Phase 2 Completion Gate)  
**Approval:** Pending stakeholder sign-off

---

*For questions or updates, refer to the detailed task breakdown above or contact the development lead.*
