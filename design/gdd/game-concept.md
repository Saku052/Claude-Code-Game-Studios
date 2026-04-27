# Game Concept: Slime Surge

*Created: 2026-04-27*
*Status: Draft*

---

## Elevator Pitch

> It's a 2D omnidirectional arena shooter where you play as a tiny slime that
> grows bigger and more powerful with every enemy you kill — surviving wave
> after wave until you become an unstoppable blob of destruction.

---

## Core Identity

| Aspect | Detail |
| ---- | ---- |
| **Genre** | 2D Arena Shooter / Survivor-like |
| **Platform** | Web / Browser (Unity WebGL) |
| **Target Audience** | Casual-to-mid-core players; fans of Vampire Survivors, bullet chaos games |
| **Player Count** | Single-player |
| **Session Length** | 5–10 minutes per run |
| **Monetization** | None (1-day jam prototype) |
| **Estimated Scope** | Small (1 day solo) |
| **Comparable Titles** | Vampire Survivors, Geometry Wars, Nikke |

---

## Core Fantasy

You start as a helpless, tiny slime barely surviving the first wave. By the
end you are a massive, bullet-spraying blob filling half the screen, killing
everything on contact. The fantasy is pure power escalation: the satisfaction
of starting weak and becoming overwhelmingly, visibly, undeniably powerful
through aggression. Every kill is not just progress — it is *transformation*.

---

## Unique Hook

Like *Vampire Survivors*, AND ALSO your slime physically grows on screen with
every kill — bigger body, wider bullet spread, higher fire rate — so your
power is always visible, not hidden behind numbers.

---

## Visual Identity Anchor

**Direction: Pop Anime Slime**

*Visual rule: Everything is saturated, bouncy, and alive — the slime wobbles, bullets sparkle, and every hit explodes with color.*

Supporting visual principles:
- **Saturation first** — colors are vivid, never muddy. Design test: if it looks desaturated on a phone screen, brighten it.
- **Slime expressiveness** — the slime reacts to everything: squishes when hit, stretches when moving fast, pulses when growing. Design test: if the slime feels like a circle, add more squash/stretch.
- **Anime pop VFX** — kills produce bright starburst hits, growth triggers a flash + scale-up pop. Design test: if removing a VFX makes nothing feel different, it wasn't working.

Color philosophy: Primary palette of vivid green (slime), hot pink and cyan (bullets), deep purple (arena floor). Enemy palette uses warm reds and oranges to contrast the cool player colors.

---

## Player Experience Analysis (MDA Framework)

### Target Aesthetics (What the player FEELS)

| Aesthetic | Priority | How We Deliver It |
| ---- | ---- | ---- |
| **Sensation** (sensory pleasure) | 2 | Bullet spray VFX, slime wobble, pop anime particle hits |
| **Fantasy** (make-believe, role-playing) | 1 | Slime identity, physical growth fantasy, power escalation |
| **Narrative** (drama, story arc) | N/A | No narrative in v1 |
| **Challenge** (obstacle course, mastery) | 3 | Enemy wave escalation, survival pressure |
| **Fellowship** (social connection) | N/A | Single-player |
| **Discovery** (exploration, secrets) | N/A | Single arena |
| **Expression** (self-expression, creativity) | N/A | No build choices in v1 |
| **Submission** (relaxation, comfort zone) | N/A | Intentionally high-tension |

### Key Dynamics (Emergent player behaviors)
- Players will prioritize aggressive play (killing more = growing faster) over cautious survival
- Players will try to reach the next visual growth stage on each run
- Players will share screen captures of their max-size slime

### Core Mechanics (Systems we build)
1. **Omnidirectional shooting** — player fires continuously in the aimed direction; fire rate and spread scale with growth stage
2. **Growth system** — each kill adds to a growth meter; at thresholds the slime visually scales up and gains a bullet upgrade
3. **Wave spawner** — enemies spawn from screen edges in escalating waves; 2 types: rusher (melee) and ranged

---

## Player Motivation Profile

### Primary Psychological Needs Served

| Need | How This Game Satisfies It | Strength |
| ---- | ---- | ---- |
| **Autonomy** | Omnidirectional aiming — full spatial control at all times | Core |
| **Competence** | Visual growth = visible proof of performance; survival time as skill signal | Core |
| **Relatedness** | Connection to the slime itself — watching it transform is a relationship | Supporting |

### Player Type Appeal (Bartle Taxonomy)

- [x] **Achievers** — Growth stages and survival time as clear goals to beat
- [ ] **Explorers** — No exploration in v1
- [ ] **Socializers** — No social features in v1
- [x] **Competitors** — Survival time score invites comparison and self-competition

### Flow State Design

- **Onboarding curve**: No tutorial — first wave is slow and sparse. The game teaches by doing in 30 seconds.
- **Difficulty scaling**: Wave density and enemy speed increase linearly; enemy HP scales with player growth stage to keep pressure constant.
- **Feedback clarity**: Visual size change is the primary skill indicator — players instantly see how well they're doing.
- **Recovery from failure**: Instant restart. No menus, no loading. Death → "Play Again" → back in 2 seconds.

---

## Core Loop

### Moment-to-Moment (30 seconds)
Move the slime → aim in any direction → hold fire, spraying bullets rapidly → enemies rush in from edges → bullets hit enemies → enemies die → slime grows slightly. Chaos escalates as the player grows and more bullets fill the screen.

### Short-Term (5-15 minutes)
Survive waves of escalating enemies. Each kill pushes the growth meter. Around the 2–3 minute mark the slime reaches Stage 2 and visually pops into a larger form with wider spread. "One more wave" kicks in — players push toward the next growth stage.

### Session-Level (5–10 minutes)
A full run lasts until death. Goal: survive as long as possible and hit maximum growth (Stage 3). Natural stopping point is death. Hook back: "I hit Stage 2 last time — I want to reach Stage 3."

### Long-Term Progression
No meta-progression in v1. The run IS the progression. Growth from Stage 1 → Stage 3 within a single session is the full arc.

### Retention Hooks
- **Mastery**: Survival time as a self-competition metric — players naturally try to beat their last run.
- **Curiosity**: "What does Stage 3 look like?" drives first few sessions.
- **Investment**: Watching the slime grow creates emotional attachment to that specific run.

---

## Game Pillars

### Pillar 1: Visible Power
*Everything that makes you stronger must be immediately visible on screen.*

*Design test*: If a player can't see the upgrade reflected in the slime's appearance or bullet behavior within 0.5 seconds, the upgrade doesn't ship.

### Pillar 2: Chaotic Satisfaction
*The screen should feel overwhelmingly alive at peak power — thrilling, not cluttered.*

*Design test*: At Stage 3 (max size), bullets should fill the screen in a way that feels exhilarating. If it reads as visual noise, reduce enemy count before reducing bullets.

### Pillar 3: Zero Friction
*No menus, no loadouts, no choices between runs. Pick up and play in under 5 seconds.*

*Design test*: If a feature requires reading or explanation before use, it does not belong in v1.

### Anti-Pillars (What This Game Is NOT)

- **NOT meta-progression** (XP, unlocks, currencies): Compromises Zero Friction and is out of 1-day scope.
- **NOT multiple slime types or character selection**: Compromises Visible Power focus and Zero Friction.
- **NOT story or dialogue**: Compromises the 1-day timeline and Zero Friction.
- **NOT multiple arenas or levels**: Single arena only — scope control.

---

## Inspiration and References

| Reference | What We Take From It | What We Do Differently | Why It Matters |
| ---- | ---- | ---- | ---- |
| Vampire Survivors | Auto-attack power escalation loop; "grow overwhelmingly powerful" feel | Omnidirectional manual aiming; slime physically grows on screen | Validates the power-fantasy loop has broad appeal |
| Nikke | Pop/anime aesthetic; stylish 2D shooter feel; satisfying bullet feedback | No characters or story; pure mechanical loop | Validates the visual direction for a browser audience |
| Geometry Wars | Screen-filling bullet chaos; neon visual language; single arena | No twin-stick shooter precision required; growth mechanic; anime not neon | Validates the arena + chaos format |

**Non-game inspirations**: Slime characters from anime (Re:Zero, Dragon Quest slimes) — friendly, expressive, underestimated. The visual language of J-pop idol aesthetics — saturated, sparkly, energetic.

---

## Target Player Profile

| Attribute | Detail |
| ---- | ---- |
| **Age range** | 16–30 |
| **Gaming experience** | Casual to mid-core |
| **Time availability** | 5–15 minute sessions; low commitment |
| **Platform preference** | Browser / mobile web |
| **Current games they play** | Vampire Survivors, Genshin Impact, casual mobile games |
| **What they're looking for** | Quick, satisfying power fantasy with cute/anime visual appeal |
| **What would turn them away** | Complex menus, slow early game, unclear feedback, low visual flair |

---

## Technical Considerations

| Consideration | Assessment |
| ---- | ---- |
| **Recommended Engine** | Unity (WebGL export — developer's existing engine) |
| **Key Technical Challenges** | Bullet count performance in WebGL; smooth slime scale animation |
| **Art Style** | 2D pop anime — vibrant colors, wobbly sprite, sparkle VFX |
| **Art Pipeline Complexity** | Low — 1 slime sprite sheet (3 scale stages), 2 enemy sprites, simple arena |
| **Audio Needs** | Minimal — 1 BGM loop, 3 SFX (shoot, hit, grow) |
| **Networking** | None |
| **Content Volume** | 1 arena, 2 enemy types, 3 growth stages, ~10 min gameplay |
| **Procedural Systems** | Wave spawner with escalating density — no full procedural generation |

---

## Risks and Open Questions

### Design Risks
- Growth may feel cosmetic if bullet-count change isn't dramatic enough between stages — needs playtesting in first build
- Single arena may feel too repetitive past 5 minutes for experienced players

### Technical Risks
- WebGL bullet count performance — if >200 bullets on screen causes frame drops, cap or pool aggressively
- Slime scale animation jank — smooth scale-up needs proper Unity animation or tween

### Market Risks
- Browser audience expects instant-load and mobile-friendly touch controls — verify WebGL load time is < 5 seconds

### Scope Risks
- WebGL build and test cycle eats into dev time — build to browser on hour 1, not hour 8
- VFX polish can expand infinitely — timebox particle work to 1 hour max

### Open Questions
- Does the growth feel rewarding enough at Stage 2 and Stage 3? (Answer via first playtest)
- What is the right bullet cap before WebGL performance degrades? (Answer via technical spike, hour 1)

---

## MVP Definition

**Core hypothesis**: Players find it satisfying to grow from a tiny slime to a massive bullet-spraying blob in a single 5–10 minute session.

**Required for MVP**:
1. Slime moves in 8 directions and shoots continuously in aimed direction
2. Growth system: 3 stages triggered by kill count thresholds — visual scale + bullet spread increase
3. 2 enemy types spawning from edges in escalating waves
4. Death state + instant restart
5. Pop/anime color palette and basic VFX (hit flash, growth pop)

**Explicitly NOT in MVP**:
- Score display or leaderboard
- BGM (SFX only acceptable)
- Tutorial or UI overlays
- More than 1 arena

### Scope Tiers

| Tier | Content | Features | Timeline |
| ---- | ---- | ---- | ---- |
| **MVP** | 1 arena, 2 enemy types, 3 growth stages | Shoot, grow, die, restart | 1 day |
| **Vertical Slice** | + score display, BGM, basic SFX polish | + survival timer, high score | +1 day |
| **Alpha** | + 1 more enemy type, difficulty ramp tuning | + simple main menu | +2 days |
| **Full Vision** | + 5 enemy types, boss wave, unlockable slime skins | + meta-progression, leaderboard | +2 weeks |

---

## Next Steps

- [ ] Run `/setup-engine` to configure Unity and populate version-aware reference docs
- [ ] Run `/art-bible` to formalize the Visual Identity Anchor into a full art spec
- [ ] Run `/design-review design/gdd/game-concept.md` to validate concept completeness
- [ ] Run `/map-systems` to decompose concept into individual systems with dependencies
- [ ] Run `/design-system` to author per-system GDDs for: Shooting, Growth, Wave Spawner
- [ ] Run `/create-architecture` to produce the master architecture blueprint
- [ ] Run `/gate-check` to validate readiness before committing to production
- [ ] Run `/prototype slime-surge-core` to build the MVP and validate the core loop
