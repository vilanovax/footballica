# Footballica — Game Modes & Workflows (living doc)

- **Status:** Current as of 2026-11-26
- **Authority:** Product surface in `/play` + Prisma enums; design rules in [ADR 001](./adr/001-game-mode-vs-format-and-daily-mystery.md) and [ADR 002](./adr/002-campaign-and-grid-pillars.md)
- **Related:** [economy.md](./economy.md), `lib/game/liveModes.ts`, `lib/game/economy.ts`, `PRD.md`

This document catalogs **core match modes**, **Live-Ops engines**, **question formats**, and **end-to-end workflows**. It is the product map for Play IA — not a substitute for ADR decision history.

---

## 1. Architecture layers

Footballica separates **session rules** from **how a prompt looks**:

| Layer | What it defines | Examples |
|-------|-----------------|----------|
| **Game Mode** | Win condition, session shape, ledger | Penalty, Survival, Duel |
| **Question Format** | Prompt / answer UI inside a quiz draw | TEXT, CAREER_PATH, HIGHER_LOWER |
| **Live Mode (engine)** | Visual puzzle with its own domain tables | Mystery, Grid, Memory, Star Path, Tiki-Taka |
| **Metagame** | Club progression outside a single match | Hub, Campaign missions, RecordChallenge |

**Rules (from ADR 001 / 002):**

1. New variety that is still “answer N items under mode rules” → extend `QuestionType` (format).
2. New variety that is a different session / daily puzzle → Live Mode domain, **not** a new permanent Play card by default.
3. Live modes are **engines**. Surfaces are gated by `GameConfig.liveModes` (`duel` / `gotd` toggles in Admin `/admin/modes`).

```text
Club Hub (metagame)
    ↓ stamina / coins / fans
Play — permanent cards
    ├── Penalty
    ├── Survival  (+ RecordChallenge events)
    └── Duel      (+ one-shot Live Mode specials)

Game of the Day slot (rotating, not a permanent card)
    └── Live Modes with liveModes[*].gotd === true

Inside classic quiz draws:
    TEXT · IMAGE · CAREER_PATH · HIGHER_LOWER · REVEAL_IMAGE
```

---

## 2. Core Game Modes

Permanent Play cards today (`components/play/PlayModes.tsx`): **Penalty · Survival · Duel**.

| Mode | FA label (product) | Ledger | Prisma | Route |
|------|--------------------|--------|--------|-------|
| **Penalty** | پنالتی | `Match` | `MatchMode.PENALTY` | `/play/penalty` |
| **Quick Match** | مسابقه سریع | `Match` | `MatchMode.QUICK_MATCH` | `/play/quick` (twin of Penalty; not a main Play card) |
| **Survival** | بقا | `Match` | `MatchMode.SURVIVAL` | `/play/survival` |
| **Duel** | دوئل | `DuelMatch` / `DuelRound` | own domain (not `Match`) | `/play/duel` |

### 2.1 Penalty

**Simple pitch:** Short high-stakes shootout. Correct = Goal, wrong = Keeper save. Fuse / whistle timer — not a boring exam clock.

| Knob | Source |
|------|--------|
| Question count | `GameConfig.match.questionCount` |
| Tutorial length | `GameConfig.match.tutorialQuestionCount` |
| Stamina | Match entry cost (economy settle) |
| Rewards | Coins / XP / Fans via match settle (`lib/game/economy.ts`) |

**Workflow:**

```text
Hub or Play → stamina gate → /play/penalty
  → draw questions (formats may mix via Live-Ops bias)
  → per kick: answer under fuse → Goal / Miss + haptics/FX
  → resolveMatch (server verifies answerLog)
  → post-match summary → Hub
```

### 2.2 Quick Match

**Simple pitch:** Rapid-fire twin of Penalty (PRD §4C: 5–10 questions). Same `Match` ledger family; different pacing / count (`GameConfig.match.quickQuestionCount`).

Kept in schema and `/play/quick` for FTUE / economy parity. **Do not** treat it as a fourth permanent Play card unless product revises Play IA.

**Workflow:** Same settle path as Penalty with `MatchMode.QUICK_MATCH`.

### 2.3 Survival

**Simple pitch:** Endless category run with limited lives. Chase personal / category records; soft economy per correct + clear bonuses.

| Knob | Source (defaults in `lib/game/survival.ts` / `GameConfig.survival`) |
|------|---------------------------------------------------------------------|
| Lives | `survival.lives` |
| Stamina cost | `survival.staminaCost` |
| Coins / XP / Fans per correct | `survival.coinsPerCorrect` etc. |
| Fuse | `SURVIVAL_DURATION_MS` |
| Difficulty ramp | Easy (0–5) → Medium (6–15) → Hard (16+) by questions seen |

**Workflow:**

```text
Play → Survival lobby → pick category
  → spend stamina → batch-draw questions
  → answer loop (prefetch next batch when queue low)
  → wrong answer consumes a life
  → end: eliminated | cleared bank
  → settleSurvival → CategoryRecord / weekly XP
  → optional RecordChallenge overlay when a live event exists
```

**Related event surface:** `RecordChallenge` — time-boxed premium Survival chapters (تاج / Road to …), not a separate `MatchMode`.

### 2.4 Duel (async Draft)

**Simple pitch:** Turn-based 1v1. Each full match has a fixed number of rounds (v1: 2). Attacker drafts a category (or locks a Live special); defender answers the same payload.

| Knob | Source (`GameConfig.duel`) |
|------|----------------------------|
| Questions per quiz attack | `questionsPerAttack` |
| Rounds | `rounds` (locked 2 for v1) |
| Draft choices | `draftChoices` |
| Turn timeout | `turnHours` + `timeoutAction` (`AUTO_FORFEIT` \| `SHADOW_BOT`) |
| Matchmaking wait | `matchmakingMs` then bot pool |
| Stamina / weekly XP | `staminaCost`, `winWeeklyXp` |
| Memory / Tiki timers | `memoryTurnMs`, `tikiTakaTurnMs`, … |

**Round types** (`DuelRoundType`):

| Type | Role |
|------|------|
| `QUIZ` | Default: draft category + MCQ attack/defend |
| `MEMORY` | Shared memory board halves |
| `MYSTERY` | Mystery-player special |
| `GRID` | Grid special |
| `STAR_PATH` | Star Path special |
| `TIKI_TAKA` | Tiki-Taka mini-turn special |

Specials are offered only when `GameConfig.liveModes[id].duel === true` (`duelEnabledModes`).

**Workflow:**

```text
Play → /play/duel → matchmaking or inbox (your turn)
  → Round N attacker: draft QUIZ category OR lock special
  → attacker half → status advances → defender notified
  → defender half → round scored
  → after all rounds → resolve winner → weekly XP / history
  → AFK path: AUTO_FORFEIT or SHADOW_BOT (cron + shadowBot)
```

Key modules: `lib/duel/fsm.ts`, `lib/duel/scoring.ts`, `actions/duel/*`.

---

## 3. Live Modes (engines)

Stable ids: `lib/game/liveModes.ts` → `LIVE_MODE_IDS`.

| Id | EN | FA | GotD route (typical) | Duel special |
|----|----|----|----------------------|--------------|
| `mystery` | Mystery Player | بازیکن مرموز | `/play/mystery` | `MYSTERY` |
| `grid` | Football Grid | جدول فوتبال | `/play/grid` | `GRID` |
| `starPath` | Star Path | مسیر ستاره | `/play/star-path` | `STAR_PATH` |
| `memory` | Memory Pairs | حافظه جفت‌ها | `/play/memory` | `MEMORY` |
| `tikiTaka` | Tiki-Taka | تیکی‌تاکا | (placement-dependent) | `TIKI_TAKA` |

**Placement matrix** (`GameConfig.liveModes`):

```ts
{ duel: boolean; gotd: boolean }
```

- Admin content: `/admin/mystery`, `/admin/grid`, `/admin/star-path`, `/admin/memory`, …
- Admin surface toggles: `/admin/modes`
- Rotator: `lib/grid/gotd.ts` (`gameOfTheDayRotation` among `gotdEnabledModes`)

### 3.1 Mystery Player

Daily (Tehran `dateKey`) guess loop with attribute feedback. **Not** written to `Match`. Tables: `DailyMysteryPuzzle` / `DailyMysteryAttempt`. Club fields for mystery streak habit.

**GotD workflow:**

```text
GotD card → /play/mystery
  → load today’s puzzle (cron pre-seed + ensureToday fallback)
  → sequential guesses + feedback
  → SOLVED / FAILED → coins/xp (+ streak / perfect bonus from GameConfig.gotd)
  → share card
```

### 3.2 Football Grid

Immortal-style 3×3: fill cells that satisfy row × column constraints. Dedicated daily domain (ADR 002) — not `MatchMode`.

**GotD workflow:** pick entities → validate cells → clear / fail → rewards + share.

### 3.3 Star Path

Clue ladder toward a target; earlier correct guess pays more (`gotd.starPathWinCoinsMax` … `Min`).

**GotD workflow:** reveal clues → guess → score band → rewards.

### 3.4 Memory Pairs

Timed pair matching. GotD uses daily puzzle domain; Duel uses shared `boardJson` with attack/defend halves (`memoryPairs`, `memoryTurnMs`).

### 3.5 Tiki-Taka

Duel-oriented mini-turn engine (`tikiTakaTurnMs`). Can also appear in GotD placement when enabled.

### 3.6 Game of the Day workflow (shared)

```text
Play / Hub → GotD slot
  → rotator picks among liveModes[*].gotd for Tehran day
  → player completes that engine’s daily attempt
  → direct Club.coins + User.xp (no Match ledger)
  → streak / perfect bonuses per GameConfig.gotd
```

UI: `components/play/PlayGotdSection.tsx`, `GameOfTheDayCard.tsx`.

---

## 4. Question Formats

Presentation types inside classic quiz draws. Prisma `QuestionType` / `QuizQuestionType` in `lib/quiz/types.ts`.

| Type | Simple description |
|------|--------------------|
| `TEXT` | Standard 4-option MCQ |
| `IMAGE` | Image prompt + options |
| `CAREER_PATH` | Ordered club stops → identify the player |
| `HIGHER_LOWER` | Compare two entities on a metric |
| `REVEAL_IMAGE` | Progressive / reveal image prompt |

Content contracts: `lib/quiz/formats.ts`. Live-Ops may bias draws (`lib/quiz/formatBias.ts`, `GameConfig.liveOps`).

**Formats are not modes.** A Career Path item can appear in Penalty, Survival, or Duel `QUIZ` without a Play card.

---

## 5. Metagame (not MatchModes)

| Surface | Role |
|---------|------|
| **Club Hub** | Stadium visuals, stamina, upgrades, economy chips |
| **Campaign / Missions** | Seasonal ladder via `MissionBatchKind.CAMPAIGN` — progress by playing existing modes |
| **RecordChallenge** | Premium Survival event chapters |
| **Theme week** | Global Live-Ops theme for classic draws (`GameConfig.liveOps`) |
| **Weekly leaderboard** | Weekly XP ranking |

Campaign must **not** add `MatchMode.CAMPAIGN` unless a future ADR revises Play IA (ADR 002).

---

## 6. Core loop (product)

From `PRD.md`, still the spine for solo matches:

```text
Hub → Stamina gate → Match (Penalty / …) → Resolve answers
  → Rewards (coins, XP, fans) → Spend on upgrades → Better hub / stamina
```

Duel and GotD attach to the same economy principles (server-authoritative settle; see [economy.md](./economy.md)) but use their own ledgers where noted above.

---

## 7. Code & admin map

| Concern | Location |
|---------|----------|
| Mode placement helpers | `lib/game/liveModes.ts` |
| Economy + liveModes defaults | `lib/game/economy.ts` |
| GotD rotator | `lib/grid/gotd.ts` |
| Survival math | `lib/game/survival.ts` |
| Duel FSM / scoring | `lib/duel/*` |
| Play cards UI | `components/play/PlayModes.tsx` |
| Format bias | `lib/quiz/formatBias.ts` |
| Admin mode toggles | `/admin/modes` |
| Prisma enums | `MatchMode`, `QuestionType`, `DuelRoundType` |

---

## 8. Play screen rule (summary)

```text
Permanent Play cards: Penalty | Survival | Duel
+ Game of the Day slot (rotating Live Modes)
+ Live-Ops banners (RecordChallenge / Campaign season)
+ Quick Match available as twin route / schema, not a fourth card
```

When adding content:

- Same session shape → prefer **format** or **GotD rotation**.
- New permanent Play card → requires product + ADR evidence (retention / support cost).
