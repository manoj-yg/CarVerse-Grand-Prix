# CarVerse Grand Prix
### A Modular, Step-by-Step Gemini Build Guide (for VS Code + Gemini)

Built against: `Dealership_Gaming_Hackathon_Brief.pdf` + real event log
(`z_event_log_may_june_2026.csv` — 170,162 events, 3,347 unique action codes,
3,800 bookings, 9 departments, 1,578 delivered / 472 cancelled).

---

## PART 1 — THE CONCEPT

**Theme:** Every booking is a race car. Every department is a pit crew station.
The dealership is a Grand Prix circuit. Delivery is the finish line.

**Why judges will remember it:** it satisfies "Design a game people will
actually want to play while doing their job" (Key Message) *and* every
Judging Criteria bucket at once:

| Criteria | Weight | How CarVerse Grand Prix hits it |
|---|---|---|
| Game Design Quality | 30% | Race-track metaphor, RPG progression, seasons, boss battles — a real game loop, not a point table |
| Real-world relevance | 25% | Built directly on the real action-code distribution & funnel from the dataset |
| Anti-gaming robustness | 20% | Milestone-only scoring, velocity caps, rework penalties, audit replay — detailed below |
| Team collaboration | 15% | Cross-department "relay bonus," Guild (branch) wars, pit-crew roles |
| Creativity | 10% | Boss battles, AI race commentator, live animated race track |

---

## PART 2 — FULL FEATURE SET

### A. Core Loop — The Race Track
- Each active booking renders as a **car icon** moving along an SVG track with
  checkpoints: `Enquiry → Booking → Discount → Finance → Documents → Invoice →
  Registration → PDI → Insurance → Dispatch → Delivered`.
- Car speed/glow = how cleanly it's moving (no escalations, no rework, no
  cancellation risk flags).
- A **"Ghost Car"** shows the dealership's best-ever time for that booking type,
  so DSEs are racing history, not just each other.

### B. RPG Progression Layer
- Every employee has a **Driver Card**: avatar, role class (Driver / Engineer /
  Mechanic / Strategist / Steward / Support), Level, XP bar, title
  (Rookie → Pro → Ace → Legend → Grand Champion).
- **Skill trees per role** — e.g., a DSE can specialize toward "Closer"
  (bonus XP on `BOOKING_CREATED → FINANCE_APPROVED` speed) or "Concierge"
  (bonus XP on zero-escalation deliveries).
- Cosmetic unlocks only (car paint jobs, track themes, badges) — **never**
  unlocks that affect actual dealership permissions or customer data.

### C. Team & Branch Layer — Guild Wars
- Each dealership location = a **Guild** with its own garage/livery.
- **Branch vs Branch League** (reuses Scenario 2): weekly/monthly standings,
  promotion/relegation tiers (Bronze → Silver → Gold → Platinum Circuit).
- **Pit Crew Combos**: when two departments hand off a booking quickly
  (e.g., Finance approves → EDP creates invoice within a same-day window),
  both get a **Relay Bonus** — this is what makes it a *team* game, not 9
  separate leaderboards.

### D. Boss Battles (reuses Scenario 4)
- Weekly dealership-wide challenge, e.g. "Defeat the **Delay Demon**: clear
  25 bookings past Invoice Approval with zero escalations."
- Boss has a visible HP bar drained by team milestone actions, and heals
  slightly on cancellations/escalations — creating real urgency without
  needing gimmicks.
- Fits Constraint: still scored from the same ≤20 action whitelist.

### E. Seasons
- Monthly "Season" (e.g., "Monsoon Cup," "Diwali Derby") with its own
  leaderboard reset, a season MVP, and a permanent Hall-of-Fame archive —
  gives the game long-term legs (Participant Guide Step 7: "sustainable for
  months").

### F. Anti-Gaming System (this is your 20%-weight section — make it visible in the UI, not just backend logic)
1. **Milestone-only scoring** — only state-changing, one-time actions score
   (`FINANCE_APPROVED`, not `FINANCE_INFO_UPDATED`).
2. **Diminishing returns curve** on any action that *can* repeat — points
   decay geometrically after the 1st occurrence per booking per day.
3. **Velocity cap** — a hard ceiling on points per user per hour; beyond it,
   a **"Fair Play Meter"** visibly throttles further scoring instead of
   silently failing (transparency = trust = better demo).
4. **Negative events reverse points** — `BOOKING_CANCELLATION_REQUEST_APPROVED`,
   escalations, and invoice cancellations claw back a fraction of the points
   already earned on that booking.
5. **Document-set completion, not document pieces** — 6+ granular
   `DOCUMENTS_*` uploads collapse into one derived milestone
   `DOCUMENT_SET_COMPLETED` (exactly the brief's Example 3).
6. **Audit replay view** — judges can click any score and see the literal
   event chain that produced it. This single feature answers "how do we
   know this can't be gamed?" better than any slide.

### G. Presentation Layer ("very high quality game" requirement)
- Dark neon "race control room" UI: glassmorphism panels, animated track,
  particle effects on milestone completion, confetti + engine-rev sound on
  `DELIVERED`.
- Live **AI Race Commentator** (optional Gemini API call from the app itself —
  see Phase 6) generating short dynamic commentary lines from the day's top
  events ("KIRAN just crossed the finish line in Whitefield — clean run, zero
  rework, personal best!").
- A **"Live Grid"** landing view: real-time-feeling ticker of the last N
  meaningful events across all branches (simulated by replaying the CSV on a
  clock), so a judge watching the demo sees the game "alive."

---

## PART 3 — SUGGESTED SCORING ACTION WHITELIST (≤20, per Constraint)

Derived from actual frequency/meaning analysis of the real log — treat as a
strong starting point for Gemini to encode, not gospel; a few of these are
best represented as *derived* milestones (aggregating several raw codes).

| # | Action (raw or derived) | Type | Why it counts |
|---|---|---|---|
| 1 | `BOOKING_CREATED` | One-time | Race starts |
| 2 | `DISCOUNT_APPROVED` | One-time | Pricing locked |
| 3 | `FINANCE_APPROVED` | One-time | Loan cleared |
| 4 | `CREDIT_APPROVED` | One-time | Payment verified |
| 5 | `DOCUMENT_SET_COMPLETED` (derived from all `DOCUMENTS_*`) | Derived milestone | Full pit stop, not each part |
| 6 | `INVOICE_APPROVED_EDP` / `INVOICE_APPROVED_SALES` | One-time | Billing cleared |
| 7 | `REGISTRATION_APPROVED_SALES` / `RTO_REQUEST` completion | One-time | Legal clearance |
| 8 | `PDI_COMPLETED` (derived from PDI add→complete) | One-time | Vehicle race-ready |
| 9 | `INSURANCE_APPROVED_BY_CCM` | One-time | Safety net secured |
| 10 | `GATEPASS_ISSUED_BY_ACCOUNTS` | One-time | Car leaves the pit |
| 11 | `DISPATCH_BY_CCM` / `DISPATCH_BY_PDI` | One-time | Final dispatch check |
| 12 | `DELIVERED` (derived: stage flips to DELIVERED) | **Highest value** | Finish line |
| 13 | Relay Bonus (derived, cross-department handoff speed) | Team bonus | Collaboration reward |
| 14 | `BOOKING_CANCELLATION_REQUEST_APPROVED` | **Penalty** | Reverses points |
| 15 | `DISCOUNT_ESCALATED` | **Penalty (small)** | Friction signal |
| 16 | `INVOICE_ESCALATED` | **Penalty (small)** | Rework signal |
| 17 | `REGISTARTION_ESCALATED` | **Penalty (small)** | Rework signal |
| 18 | `INVOICE_CANCEL_APPROVED` | **Penalty** | Reversed billing |
| 19 | `DSE_COMMITMENTS_UPDATED` (rate-capped, low weight) | Low-weight effort | Effort ≠ outcome |
| 20 | `BOOKING_NOTE_ADDED` (rate-capped, near-zero weight) | Noise guard | Kept only to prove you deliberately down-weighted it |

Explicitly **excluded from scoring** (call this out in your deck — judges
will check): `USER_LOGGED_IN` (27,764 events — pure noise), individual
`DOCUMENTS_*` uploads, `*_INFO_UPDATED` variants, `PAYMENTS_UPDATED`.

---

## PART 4 — TECH STACK RECOMMENDATION

- **Frontend:** React + TypeScript + Vite + Tailwind CSS + Framer Motion
  (animation) + Recharts or D3 (leaderboards/charts) + Zustand (state)
- **Backend:** Lightweight Node/Express (or just a typed in-memory service —
  a hackathon doesn't need a real DB). Use SQLite only if you want
  persistence between demo runs.
- **Data:** Load the 3 CSVs at startup, replay them on a virtual clock to
  simulate "live" events for the demo.
- **Optional AI layer:** Gemini API call for the race commentator text
  generation (nice-to-have, not core — build it last, and have a static
  fallback in case of no internet during judging).

### Suggested repo structure
```
carverse-grand-prix/
├── packages/
│   ├── scoring-engine/        # pure TS, framework-agnostic, unit tested
│   │   ├── src/
│   │   │   ├── actionMap.ts        # the ≤20 action whitelist + weights
│   │   │   ├── antiGaming.ts       # velocity caps, decay, penalties
│   │   │   ├── milestones.ts       # derived milestone logic (doc set, PDI, delivered)
│   │   │   └── scoreBooking.ts     # main scoring function
│   │   └── tests/
│   ├── data-ingest/            # CSV loaders + event replay clock
│   │   └── src/
│   ├── server/                 # API: /events, /leaderboard, /bookings/:id/replay
│   │   └── src/
│   └── web/                    # React app
│       └── src/
│           ├── components/
│           │   ├── RaceTrack/
│           │   ├── DriverCard/
│           │   ├── Leaderboard/
│           │   ├── BossBattle/
│           │   ├── GuildWar/
│           │   └── LiveGrid/
│           └── pages/
├── data/                        # the 3 CSVs
└── README.md
```

---

## PART 5 — THE PHASE-BY-PHASE GEMINI PROMPTS

Paste these **one phase at a time** into Gemini in VS Code. Wait for each
phase to fully build/run before moving to the next — this keeps Gemini's
context tight and lets you actually test as you go instead of debugging a
giant one-shot generation.

Give Gemini this **anchor block once at the start of the session**, then
follow with Phase 0:

```
CONTEXT ANCHOR (paste once, keep pinned):
I'm building "CarVerse Grand Prix," a gamification layer for a real car
dealership, for a hackathon. Theme: every booking is a race car, every
department is a pit crew, delivery = finish line. Stack: React + TypeScript
+ Vite + Tailwind + Framer Motion + Zustand + Node/Express, monorepo with
packages: scoring-engine, data-ingest, server, web. I will build this in
phases. Always ask before adding new dependencies. Always write TypeScript
with strict types. Keep the scoring-engine package framework-agnostic and
unit-testable — no UI imports there. I'll paste each phase prompt in order;
treat each as a continuation of the same project, not a new one.
```

### Phase 0 — Project Scaffold
```
Scaffold the monorepo described in the anchor. Set up:
- pnpm workspaces (or npm workspaces) with packages/scoring-engine,
  packages/data-ingest, packages/server, packages/web
- TypeScript configured across all packages with a shared tsconfig.base.json
- Vite + React + Tailwind in packages/web, with dark neon "race control room"
  theme tokens in tailwind.config (deep navy/black background, neon
  cyan/magenta accents, glassmorphism card class)
- Vitest set up in scoring-engine for unit tests
- A basic Express server in packages/server with a health-check route
Give me the exact commands to run and the file tree at the end.
```

### Phase 1 — Scoring Engine (pure logic, no UI)
```
In packages/scoring-engine, implement the scoring system for these action
definitions: [PASTE THE PART 3 TABLE HERE]. Requirements:
1. actionMap.ts: typed map of action code -> { points, type: 'milestone' |
   'penalty' | 'lowWeight', oneTimePerBooking: boolean }
2. milestones.ts: derived milestone logic — e.g. DOCUMENT_SET_COMPLETED only
   fires once all required document types exist for a booking; PDI_COMPLETED
   and DELIVERED are derived from state transitions, not raw single events.
3. antiGaming.ts:
   - velocity cap: max points per user per rolling hour, configurable
   - diminishing returns: repeatable actions decay by a configurable factor
     after the 1st occurrence per booking per day
   - penalty reversal: cancellations/escalations subtract a % of points
     already earned on that booking
4. scoreBooking.ts: given an ordered list of raw events for one booking,
   return { totalPoints, milestonesHit, penaltiesApplied, auditTrail } where
   auditTrail is a human-readable line-by-line explanation of every point
   awarded or removed — this powers the "Audit Replay" UI feature later.
5. Write unit tests covering: normal happy path to delivery, a booking that
   gets cancelled after finance approval, a booking with repeated
   BOOKING_NOTE_ADDED spam, a booking with 3 escalations.
Do not touch the web or server packages yet.
```

### Phase 2 — Data Ingestion & Live Replay Clock
```
In packages/data-ingest, build a loader for the 3 CSVs (event log,
employees, locations — I'll place them in /data). Requirements:
1. Parse the event log CSV into a typed Event[] (id, department, username,
   userId, enquiryNo, locationCode, actionCode, createdDate, etc.)
2. Group events by (enquiryNo, locationCode) into Booking objects, since
   that combination is unique per the dataset notes.
3. Build a "replay clock": given the full historical event stream, emit
   events in order on a virtual timeline compressed to real seconds (e.g.
   1 simulated hour = 2 real seconds, configurable), so the app can feel
   "live" during a demo without needing real dealership integration.
4. Expose a simple EventEmitter/observable interface the server can
   subscribe to.
Write a small script to sanity-print: total events, total bookings, and
delivered vs cancelled counts, and confirm it roughly matches: ~170k events,
~3800 bookings, ~1578 delivered, ~472 cancelled.
```

### Phase 3 — Server API
```
In packages/server, wire data-ingest and scoring-engine together. Build:
- GET /api/bookings/:enquiryNo/:locationCode -> current state + score +
  audit trail (using scoreBooking from Phase 1)
- GET /api/leaderboard?scope=individual|department|branch&period=day|week|
  season -> ranked list with points, movement (up/down arrows vs last period)
- GET /api/live-feed -> the last N replayed events, formatted as friendly
  commentary strings (e.g. "RAVI approved finance for booking #4021 at
  Whitefield")
- WebSocket (or SSE) endpoint that pushes new replayed events as they occur
  on the virtual clock, for the Live Grid feature
- GET /api/boss-battle -> current weekly boss HP and contributing events
Show me how to test each route with curl before moving on.
```

### Phase 4 — Race Track & Driver Card UI
```
In packages/web, build:
1. <RaceTrack /> — an SVG/CSS animated track with checkpoints matching the
   lifecycle stages. Active bookings render as glowing car icons that move
   smoothly between checkpoints as new events arrive via the websocket from
   Phase 3. Cars with recent penalties flicker/dim briefly.
2. <DriverCard /> — avatar, name, department, Level, XP bar, title (Rookie/
   Pro/Ace/Legend/Grand Champion computed from lifetime points), and 2-3
   equipped cosmetic badges.
3. Use Framer Motion for all car movement and milestone pop animations
   (confetti + sound trigger placeholder on DELIVERED).
Wire these to the live server endpoints from Phase 3 — no mock data once
this phase is done.
```

### Phase 5 — Leaderboards, Guild Wars & Seasons
```
Build:
1. <Leaderboard /> supporting individual / department / branch(guild) /
   season scopes, with promotion/relegation tier badges (Bronze/Silver/
   Gold/Platinum) for the branch view.
2. <GuildWar /> — head-to-head comparison view between two branches showing
   points, deliveries, and a "clean run %" stat (deliveries with zero
   penalties / total deliveries).
3. Season switcher (e.g. "Monsoon Cup") with an archived Hall of Fame view
   for past seasons.
Pull all data from the leaderboard API; add period filters (day/week/season)
using the query params already built in Phase 3.
```

### Phase 6 — Boss Battle & Live Grid (the "wow" features)
```
Build:
1. <BossBattle /> — a full-width panel with a boss name/art placeholder, an
   animated HP bar that drains as the team hits the weekly milestone target
   (e.g. 25 invoice approvals), and a small feed of "hits" (which team
   member/department contributed which milestone).
2. <LiveGrid /> — landing-page ticker of the live-feed commentary strings
   from Phase 3, auto-scrolling, newest on top, with department-colored tags.
3. Optional: add a getCommentary(events) function that calls the Gemini API
   with a short prompt turning the day's top 3-5 milestone events into punchy
   race-commentator lines, with a static fallback array if the API call
   fails or there's no key configured — never let a missing API key break
   the demo.
```

### Phase 7 — Audit Replay, Fair Play Meter & Polish
```
Build:
1. <AuditReplay /> — click any score anywhere in the UI to open a modal
   showing the literal ordered event list and per-event point/penalty math
   for that booking, using the auditTrail from the scoring engine.
2. <FairPlayMeter /> — a small persistent UI element per user showing how
   close they are to the velocity cap, so throttling is visible, not silent.
3. Final polish pass: loading states, empty states, responsive layout for a
   projector/demo laptop, consistent dark neon theme, and a one-click
   "Demo Mode" toggle that speeds up the replay clock for a 3-minute judge
   walkthrough.
```

---

## PART 6 — DEMO SCRIPT CHEAT SHEET (for judging day)

1. Open on the **Live Grid** — let it visibly tick for 5 seconds, showing
   it's "alive."
2. Cut to the **Race Track** — point at one booking crossing from Finance
   to Documents in real time.
3. Open **Audit Replay** on a delivered booking — this is your
   anti-gaming proof point, spend real time here.
4. Show the **Fair Play Meter** throttling a spammy user — say out loud:
   "if you repeat an action 50 times, you don't get 50x points" (directly
   quoting the brief's own test question back at the judges).
5. Show **Boss Battle** HP draining as a team clears the backlog.
6. Close on a **Guild War** branch comparison and the Season Hall of Fame —
   this is your "sustainable for months" answer to Participant Guide Step 7.

Total: under 3 minutes, hits all 5 judging criteria in order of their weight.
