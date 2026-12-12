# Hoops Rotation — App Guide

## What This Is

A basketball rotation planner. For each player you enter a share of the game
(percent), the positions they can play (1–5), and whether they start and/or
close. The app plans who plays each shift and at which position. Requires
sign-in; the roster and saved games are per user.

## Files

```
__init__.py                            — Blueprint: route /hoops-rotation
templates/hoops_rotation/index.html    — the page: roster UI, plan view, swaps, Firestore
static/rotation_engine.js              — the planning algorithm (no DOM; Node can require it)
static/hoops_rotation.css              — this app's styles, incl. print styles
```

## The Game Clock
Settings: periods (4 → "Q", 2 → "H", else "P"), minutes per period, and a sub
grid of 1:00 or 0:30. The game is a grid of **ticks** of that length and the
planner picks a lineup per tick, i.e. it chooses the sub times. Labels use the
counting-down game clock ("Q2 5:00"). Sub times are targets; the coach subs at
the next dead ball.

## Rules
Hard (never broken by the planner):
- Every tick has exactly one player at each position 1–5, only at a position
  that player has selected (a player can have any number of positions)
- Tick 0 is exactly the 5 starters; the last `closeMinutes` are exactly the 5 closers
- Only players marked Here are used

Settings, enforced as penalties that tighten during the search, so they hold
whenever they can (tests: always met so far):
- **Max in per sub** (default 2): players coming in at one stoppage. Any
  number may change at a period break
- **Min stint** (default 3:00): once in, a player stays at least this long
- **Max stint** (default one period, and it follows the period length until
  set to something else): the longest a player stays on without a rest.
  Period breaks don't count as rest. Players nobody else can replace at a
  position are exempt. Must be ≥ min stint and ≥ the closing stretch. If the
  players can't meet it, the engine plans with the lowest max stint it can
  (see Engine) and the page says so above the plan
- **Low-minute players hit their number** (fixed, not a setting): anyone whose
  target is below the team average gets at least their target, rounded up to
  the sub grid (9:14 → 10:00); high-minute players absorb the difference.
  Players at 0% are exempt (`lowMinuteFloors`)
- **No long sits** (fixed, not a setting): nobody sits half the game or more
  in a row, and with 3+ periods nobody misses more than one whole period.
  Players at 0% are exempt

## What a percent means
A player's % is the share of the **game clock** they should be on the floor
(75% of 32:00 ≈ 24:00). The floor holds 5 × game length player-minutes, so the
team should total 500%. Otherwise everyone below 100% is scaled by one common
factor to fill the floor minutes (`RotationEngine.scaleShares`). The roster shows
"≈ m:ss" per player after scaling and a summary line: "Asking for 140:48 of
160:00 floor minutes … scaled up 25%" (`scalingInfo` in the page).

## Engine (`RotationEngine.plan({ players, ticks, tickMinutes, periodTicks, maxSubs, minStint, maxStint, closeTicks, seed })`)
1. **Targets**: percents scaled by one common factor so the total is 500%,
   capped at 100% each (water-filling).
2. **Search** (`search`): simulated annealing over per-tick bitmasks, from
   "starters until the closing stretch". The first `minStint` ticks are fixed
   as the starters (the min-stint rule forces it; left to the search, a
   low-minute starter got stuck being pulled a minute in). A move swaps player y in for x over
   a stretch where x is on and y is off (all of it, or part sharing one end);
   moves that leave a tick unable to cover 1–5 are skipped. 3 restarts, best kept;
   up to 8 more while the best still breaks a rule.
   **Max stint too strict**: if the best plan at the asked max stint breaks
   more rules than a plan with no limit, the engine looks for the lowest max
   stint that does no worse (quick runs stepping up 1, 1, 2, 4… ticks, then
   halving), plans at it, and returns it as `maxStintUsed` (0 = no limit).
   That takes 2–4 s instead of ~0.4 s. "Lowest" means the lowest the search
   found, not a proof: on tests it was consistent run to run.
   Cost (`WEIGHTS`, hand-tuned on two sample rosters of 10 and 13 players):
   squared minutes off target + `spread` (running total vs even pace) +
   `bench` (squared length of each sit) + `event` per stoppage + `gap` when
   two stoppages (or a period start and a stoppage) are closer than min stint.
3. **Positions**: ticks collapse into segments; DP over segments minimising
   position changes, then sweeps that also count changes across a bench stint.

`RotationEngine.check(players, rules, segments)` lists rule breaks (too many
in, short or long stint, wrong starters/closers, ineligible position, and the
sitting and minutes rules). The page runs
it after every hand edit and shows the results in red.

Tradeoffs worth knowing: more weight on `event`/`gap` = fewer stoppages but
longer sits and looser minutes; `bench` does the reverse. The family prefers
more subs over long sits, so `bench` is high (4) and `event` low (1): on the
sample rosters that's ~11–14 stoppages per 32-min game, worst sit 10–11 min.
Raising `bench` past 4 barely shortens sits but bunches subs together. Low-minute players
can't appear in every quarter when min stint × quarters exceeds their minutes.

## Data Model
- Roster on screen: `users/{uid}/hoopsRotation/roster` =
  `{ name, players: [{ id, name, pct, positions, starter, closer, present }], settings }`,
  autosaved (debounced) on every edit ("Autosaved"), so a reload brings it back
- Saved rosters (named, like Cook Timer's saved dishes): `users/{uid}/hoopsRosters/{id}` =
  `{ name, players, settings, updatedAt }`, synced live via `onSnapshot()`.
  **Save roster** saves the roster on screen under the Roster name (same name,
  any case → confirm, then overwrite). **Load** replaces the players and game
  settings on screen (confirm if any player is named). **Delete** asks first
- Saved games: `users/{uid}/hoopsGames/{gameId}` =
  `{ label, date, settings, players (snapshot), segments: [{ start, end, slots: [5 ids] }], targets, warnings, seed }`.
  start/end are ticks of `settings.grid` minutes; targets are in ticks.
  `settings.maxStint` is the value the plan actually used (raised if needed);
  games saved before max stint existed have none and aren't checked for it
  Segments are objects because Firestore can't store nested arrays

## Page
- Lineups table: one row per lineup with its start time and length, preceded by
  an In/Out line. Tap a name to put in an eligible bench player or swap
  positions (changes only that segment; equal neighbours merge). A green left
  edge marks a player just subbed in
- Minutes by player: a timeline bar per player (blocks labelled with position,
  period lines), Plan and Target as m:ss and percent. Amber = 2:00+ off target
- "Reset positions & %" clears every player's positions and sets everyone to an
  equal split (500% ÷ players Here, max 100%); names, Start/Close, Here/Out stay
- A plan made from the roster is flagged stale when the roster/settings change
- Planning runs after a 30 ms repaint so the button can show "Planning…"
  (about 0.2–0.5 s)
- Print hides the setup and controls and prints both tables on landscape
  Letter at 16px. On paper, In/Out move from their own line into two columns
  on the lineup's row (`.print-col`, hidden on screen; `.changes-row` hidden
  in print). Page 1 is the lineups only (start times, no lineup lengths), so it
  can be shown to the players without revealing minutes: up to ~21 lineups print at 16px, longer plans
  shrink to fit (`--rows` set by `renderLineups`, used in the print CSS).
  Page 2 starts with a forced break: the notes/rule breaks (a print-only copy,
  `#plan-warnings-print`) and Minutes by player
