# Football Rules Used in the App

> **What this file is:** the football rules the app needs to record matches, calculate results and stats, and validate data. Each one is written as a short summary of the official law plus **what the app does with it**.
>
> **Source:** the IFAB *Laws of the Game* (the official rules of football, the 17 Laws). The laws are updated **every year, effective 1 July**. Before building, check every rule here against the latest edition at **theifab.com**.
>
> **Related files:** `rules.md` (app rules; its `LAW-*` and `COMP-*` sections point here) and `question.md`.
>
> **Labels used below**
> - 📏 = Official law (IFAB)
> - 📊 = Stats convention (not part of the laws; our own definition, following common practice)
> - ⚙️ = Setting the organizer can change per match or tournament
> - 🚫 = Not recorded in v1

---

## Part A — Match Formats

Most grassroots football is **not** 11-a-side. The app supports these formats as **presets**. Every value is ⚙️, so the organizer can change it.

| Format | Players per side (incl. GK) | Minimum to start | Default half length | Substitutions | Typical use |
|---|---|---|---|---|---|
| **5-a-side** | 5 | 3 ⚙️ | 2 × 20 min | Rolling, unlimited | Turf / cage football |
| **6-a-side** | 6 | 4 ⚙️ | 2 × 20 min | Rolling, unlimited | Turf |
| **7-a-side** | 7 | 5 ⚙️ | 2 × 25 min | Rolling, unlimited | Turf, youth |
| **9-a-side** | 9 | 6 ⚙️ | 2 × 30 min | Rolling ⚙️ | Youth |
| **11-a-side** | 11 | **7** 📏 | 2 × 45 min 📏 | Up to 5 📏 (rolling allowed at grassroots ⚙️) | Full football |
| **Futsal** | 5 | 3 | 2 × 20 min, stopped clock | Rolling, unlimited | 🚫 later. Futsal has **its own laws** (fouls are counted per team, stopped clock, kick-ins) |

**App rules**
- **F-1:** Every match stores its format and full settings (see Part D). The stats engine reads these settings and never assumes a 90-minute, 11-a-side match.
- **F-2:** Only the 11-a-side minimum (7) comes from the laws. Small-sided minimums are app defaults the organizer can change.
- **F-3:** Rankings and leaderboards are always **split by format** (see `rules.md` RANK-3).

---

## Part B — The 17 Laws and What the App Does With Them

### Law 1 — The Field of Play
📏 The field is a rectangle with touchlines and goal lines. For 11-a-side: length 90–120 m, width 45–90 m. The goal is **7.32 m wide × 2.44 m high**. The penalty area extends 16.5 m from the goal line, the goal area 5.5 m, the penalty mark is 11 m from the goal, and the centre circle has a radius of 9.15 m. Small-sided pitches are smaller.

**In the app:**
- Ground profiles store the surface (grass, artificial turf, indoor), size class (5s, 7s, 11s), lights (yes/no) and location.
- Field size is **not** checked when a match is recorded.
- Areas the app uses for events: **own half / opponent half / penalty area**. These are used for fouls and free kicks, and in future heat maps.

---

### Law 2 — The Ball
📏 Size 5 for adults (68–70 cm around, 410–450 g). Smaller balls are used in youth football.

**In the app:** 🚫 not recorded.

---

### Law 3 — The Players
📏
- **Up to 11 players** per team, one of them the goalkeeper.
- A match **can't start or continue if a team has fewer than 7** players.
- **Substitutes:** up to 5 in top-level competitions. In **youth, veterans, disability and grassroots football, "return substitutions" (rolling subs) can be allowed**, with the national FA's approval.
- **Extra concussion substitutes** may be allowed by competition rules.
- A substituted player can't return unless return substitutions are allowed.
- Any player can swap places with the goalkeeper if the referee is told and play has stopped.

**In the app:**
- **F-4:** The lineup has starters + substitutes. Exactly **one GK per team** must be on the pitch at all times; a GK swap is recorded as a `gk_change` event.
- **F-5:** If a team drops **below the minimum** (because of red cards or injuries), the app warns the scorer and offers **"Match abandoned"**.
- **F-6:** If rolling subs are **off**, a player who was substituted off can't be brought back on. If they're **on**, a player can come off and go back on any number of times.
- **F-7:** If there's a maximum number of subs (⚙️), the app blocks the next substitution once it's reached. Concussion subs, when enabled, don't count toward the limit.
- **F-8:** Substitutions are recorded as events with `player_off`, `player_on` and the minute. These events are how **minutes played** are calculated.

---

### Law 4 — The Players' Equipment
📏 Shirts, shorts, socks, shin guards and footwear. Goalkeepers wear colours that differ from both teams'.

**In the app:**
- Team profiles store **kit colours**, which are shown on match pages.
- **Shirt numbers** are stored on lineups. They're unique within a team for a match, and voice entry relies on them.
- 🚫 Equipment checks are not recorded.

---

### Law 5 — The Referee
📏 The referee has full authority. Decisions on facts related to play (such as whether a goal was scored) are **final**. The referee can stop, suspend or **abandon** a match.

**In the app:**
- A referee can be attached to a match (optional).
- **F-9:** If a registered referee confirms the result, the match moves to **verification Level 2** (`rules.md` VER-3).
- **F-10:** Match status values: `scheduled`, `live`, `half_time`, `full_time`, `abandoned`, `postponed`, `cancelled`. An abandoned match keeps its events, but by default its result doesn't count. The competition can decide otherwise (⚙️).

---

### Law 6 — The Other Match Officials
📏 Assistant referees, fourth official, VAR and others.

**In the app:** optional names for assistant referees. 🚫 VAR is not relevant at grassroots level.

---

### Law 7 — The Duration of the Match
📏
- **Two equal halves of 45 minutes.** They can be shorter if agreed before the match and allowed by competition rules (common in youth and grassroots football).
- **Half-time break:** at most 15 minutes.
- **Added time** (stoppage time) makes up for time lost to substitutions, injuries, time-wasting, celebrations and similar.
- **Drinks breaks / cooling breaks** may be allowed.
- An abandoned match is **replayed** unless the competition rules say otherwise.

**In the app:**
- **F-11:** The match clock runs from `period_start`. Times past the half length are shown as **stoppage time: 45+2'** (never "47'").
- **F-12:** Each period stores its scheduled length, its actual length and the added time (`stoppage_added` event).
- **F-13:** Minutes for an event in the 2nd half start counting from the end of the 1st half's length: an event 10 minutes into the 2nd half of a 2 × 25 match is **35'**.

---

### Law 8 — The Start and Restart of Play
📏 A **kick-off** starts each half and each period of extra time, and restarts play after every goal. The team that wins the coin toss chooses which goal to attack or to take the kick-off. A goal **can be scored directly from a kick-off** against the opponents. A **dropped ball** restarts play after the referee stops it for a reason not covered by another law.

**In the app:**
- `kick_off` / `period_start` events, plus **which team kicked off** (optional).
- 🚫 Dropped balls are not recorded.

---

### Law 9 — The Ball In and Out of Play
📏 The ball is out of play when it has **wholly** crossed the goal line or touchline, or when the referee stops play.

**In the app:** 🚫 not recorded (throw-ins, goal kicks and corners count as out-of-play restarts, see Laws 15–17).

---

### Law 10 — Determining the Outcome of a Match
📏
- **A goal is scored** when the **whole ball** passes over the goal line, between the posts and under the crossbar, and no offence was committed by the scoring team.
- The team that scores **more goals wins**. Equal goals (or none) = a **draw**.
- If the competition needs a winner, only these methods are allowed: **away goals rule, extra time, or kicks from the penalty mark** (penalty shootout).
- **Extra time:** two equal periods of **no more than 15 minutes** each.
- **Penalty shootout:**
  - It is **not part of the match**.
  - Each team takes **5 kicks**, alternating. If one team can no longer catch up, the shootout ends early.
  - If still level after 5 each → **sudden death**, one kick each until one team scores and the other misses.
  - Only players **on the field at the end of the match** (including extra time) can take kicks. Each player takes one kick before any player takes a second.
  - If one team has more players than the other, it must **reduce its number** so both teams have the same number of kickers.
  - **Goals scored in a shootout don't count as goals** in the match result.

**In the app:**
- **F-14:** The match result = goals in normal time + extra time. **Shootout kicks are stored separately** (`shootout_kick` events, period `PSO`).
- **F-15:** A match decided by a shootout shows as: **"2–2 (Team A won 4–3 on penalties)"**.
- **F-16:** For league points and stats, a match decided on penalties counts as a **draw**, unless the competition gives extra points for a shootout win (⚙️, for example 2 points for a shootout win and 1 for a shootout loss).
- **F-17:** Shootout kicks **never** count toward a player's goals, a team's goals for/against, a goalkeeper's clean sheet, or penalty stats. They're tracked as their own stats ("shootout kicks scored", "shootout saves").
- **F-18:** The app checks shootout rules: kickers come from the players on the field at the end, everyone kicks before anyone kicks twice, the shootout ends early once one team can't catch up, and sudden death applies after 5 kicks each.
- **F-19:** Away goals: 🚫 not supported in v1 (rarely used at grassroots level, and UEFA dropped it in 2021).

---

### Law 11 — Offside
📏 A player is in an offside position if, in the opponents' half, they are closer to the goal line than both the ball and the second-last opponent. That's an offence only if they become involved in active play. An offside offence is penalized with an indirect free kick. There's **no offside** from a goal kick, throw-in or corner kick.

**In the app:**
- 🚫 Offside is **not** recorded in v1. Most grassroots matches have no assistant referees, and it doesn't affect any stat in our list.
- Some small-sided formats play without offside at all. The format setting `offside: on/off` (⚙️) is shown on the match page for clarity.
- Later: an optional `offside` event for detailed stats.

---

### Law 12 — Fouls and Misconduct
This is the most important law for the event system.

**📏 A direct free kick** is awarded if a player commits any of these against an opponent **carelessly, recklessly or with excessive force:**
- charges, jumps at, kicks or attempts to kick, pushes, strikes or attempts to strike (including head-butts), tackles or challenges, trips or attempts to trip

**A direct free kick is also awarded for:**
- a **handball** offence
- **holding** an opponent
- **impeding** an opponent with contact
- **biting or spitting** at someone
- **throwing an object** at the ball, an opponent or a match official

**📏 An indirect free kick** is awarded for:
- playing in a **dangerous manner**
- **impeding** an opponent **without contact**
- **dissent**, offensive or abusive language or gestures
- preventing the goalkeeper from releasing the ball
- goalkeeper offences inside their own penalty area, such as handling the ball after a deliberate kick from a teammate or directly from a teammate's throw-in

**📏 Goalkeeper holding the ball too long (2025/26 change):** if the goalkeeper holds the ball for **more than 8 seconds**, the opponents are awarded a **corner kick**. Before this change, the punishment was an indirect free kick. ⚠️ Check this in the current edition.

**📏 Yellow card (caution)** offences:
- delaying the restart of play
- dissent by word or action
- entering, re-entering or deliberately leaving the field without the referee's permission
- failing to respect the required distance at a restart
- persistent offences
- unsporting behaviour (for example, a reckless foul, stopping a promising attack, simulation/diving)

**📏 Red card (sending-off)** offences:
- **denying an obvious goal-scoring opportunity** (DOGSO)
- **serious foul play**
- **violent conduct**
- **biting or spitting** at someone
- **offensive, insulting or abusive** language or gestures
- **a second caution** in the same match

A sent-off player **can't be replaced**. Their team plays with one fewer player.

**📏 Sin bins (temporary dismissal):** competitions in **youth, veterans, disability and grassroots football** may use temporary dismissals for some or all cautionable offences, instead of a yellow card.

**In the app:**
- **F-20:** `foul` event: the fouling player (required) and the fouled player (optional). There are optional `foul_type` values: `kick`, `trip`, `push`, `hold`, `tackle`, `handball`, `dangerous_play`, `impeding`, `other`.
- **F-21:** Card events use a `reason` code: `yellow` = `dissent`, `unsporting`, `persistent`, `delay`, `distance`, `entering_leaving`; `red` = `dogso`, `serious_foul_play`, `violent_conduct`, `spitting`, `offensive_language`, `second_yellow`.
- **F-22:** A **second yellow** for the same player in the same match automatically creates a linked `red_card` (reason `second_yellow`). The player is marked as off the pitch.
- **F-23:** After a **red card**, the player is removed from the pitch. The team **can't bring anyone on to replace them**. The app blocks such a substitution and checks the minimum number of players (F-5).
- **F-24:** Cards can be given to **substitutes and team officials** (coach) too. They count toward discipline stats but not toward on-pitch player counts.
- **F-25:** Sin bins: ⚙️ an optional `sin_bin` event with a duration (for example 10 minutes). The player is off the pitch until it ends, and the team plays short. 🚫 off by default in v1.
- **F-26:** Discipline stats: yellow cards, red cards, and fair-play points (⚙️, for example yellow = 1, red = 3), used for the fair-play table and tiebreakers.

---

### Law 13 — Free Kicks
📏
- A **direct** free kick can be scored directly into the opponents' goal.
- An **indirect** free kick only counts as a goal if the ball **touches another player** before it goes in. The referee raises an arm to signal it.
- If an indirect free kick goes directly into the **opponents' goal** → **goal kick**. Directly into **their own goal** → **corner kick** to the opponents.
- Opponents must stand at least **9.15 m** away until the ball is in play.
- A **direct free kick foul inside the offender's own penalty area** becomes a **penalty kick** instead.

**In the app:**
- **F-27:** `free_kick` event: `type` = `direct` / `indirect`, an optional `area`, and an optional `outcome` (goal, on target, off target, saved, blocked, cleared).
- **F-28:** A goal straight from a free kick is recorded as `goal` with `details.from = "direct_free_kick"`.
- **F-29:** The app warns if a goal is linked straight to an **indirect** free kick with no touch by another player. That goal isn't valid under Law 13, so the scorer confirms or fixes it.

---

### Law 14 — The Penalty Kick
📏
- Awarded when a **direct-free-kick offence** happens inside the offender's own **penalty area** while the ball is in play.
- Taken from the **penalty mark** (11 m from the goal). The goalkeeper stays on the goal line until the ball is kicked, with at least part of one foot touching, on, or in line with the line.
- The kicker must kick the ball **forward** and can't touch it again until another player has.
- A goal **can be scored directly**.
- Extra time is allowed at the end of each half for a penalty to be taken.

**In the app:**
- **F-30:** Linked events: `foul` (in the penalty area) → `penalty_awarded` (who won it, who conceded it) → `penalty_scored` or `penalty_missed` (`saved`, `off_target`, `hit_post`).
- **F-31:** A scored penalty also creates a `goal` with `details.penalty = true`, which counts toward the player's goals. It's tracked separately as "penalty goals".
- **F-32:** A penalty saved by a goalkeeper is counted in their stats (`penalty_saved`, see `rules.md` points table).
- **F-33:** The **winner of a penalty** (the fouled player) can optionally get a stat, but **not an assist** (see Part C).

---

### Law 15 — The Throw-in
📏 Given against the team that last touched the ball when it crossed the **touchline**. **A goal can't be scored directly from a throw-in.** There's no offside from a throw-in.

**In the app:**
- 🚫 Not recorded in v1.
- **F-34:** If a goal is linked directly to a throw-in, it can't count, so the app blocks it. A goal *after* a throw-in is fine if someone else touched the ball.
- Some 5-a-side formats use **kick-ins** instead (⚙️ `restart_type`).

---

### Law 16 — The Goal Kick
📏 Given when the ball crosses the **goal line** (outside the goal), last touched by an **attacking** player. A goal can be scored directly against the opponents, but **not into the kicker's own goal**. There's no offside from a goal kick.

**In the app:** 🚫 not recorded in v1.

---

### Law 17 — The Corner Kick
📏 Given when the ball crosses the **goal line** (outside the goal), last touched by a **defending** player. **A goal can be scored directly** against the opponents. Opponents must stand at least 9.15 m away. There's no offside from a corner kick.

**In the app:**
- **F-35:** The `corner` event is 🚫 in v1 and will come later (`rules.md` EVT-4).
- If a goal is scored straight from a corner, record it as `goal` with `details.from = "corner"`.

---

## Part C — Stats Conventions (not in the Laws)

The Laws decide **results**. They don't define **stats** like assists or clean sheets, so the app defines them. Each definition is 📊 and must be published on a help page (`rules.md` P-8).

| Stat | App definition |
|---|---|
| **Goal** | Credited to the player who last touched the ball, **unless it's an own goal**. Penalty goals count. Shootout kicks don't (F-17). |
| **Own goal** | A goal where a defending player put the ball into their own net. It counts for the **opposing team**, is credited to **nobody**, and is recorded as an `own_goal` against the player. If unsure, the scorer decides; for an attacker's shot that's deflected in, the attacker usually gets the goal. |
| **Assist** | The last pass, cross, header or touch from a **teammate** that leads **directly** to a goal. At most **one assist per goal**. **No assist** for: own goals, penalties, or goals where the scorer beat several opponents on their own after receiving the ball (scorer's judgment). Assists are optional, so a goal can have none. |
| **Appearance** | The player was on the pitch for at least **1 minute** of the match. A substitute who never came on doesn't get an appearance. |
| **Start** | The player was in the starting lineup at kick-off. |
| **Minutes played** | Minutes on the pitch, from the substitution and period events. Stoppage time is not counted. With rolling subs, add up each spell on the pitch. |
| **Clean sheet** | The team conceded **0 goals while the player was on the pitch**, and the player was on for **≥ 50% of the match minutes**. Goals conceded in a shootout don't count. Only counted for GK and DEF. |
| **Goals conceded** | Goals scored against the team **while this player was on the pitch**. This matters for goalkeepers. |
| **Penalty won** | The player who was fouled for a penalty. Optional. |
| **Penalty conceded** | The player who committed the foul. Optional. |
| **Player of the Match** | Not a law. Chosen as described in `rules.md` REC-1. |
| **Win / Draw / Loss (for a player)** | The match result for the player's team, counted only if the player made an appearance. |

---

## Part D — Competition Settings

These are **not** fixed by the Laws, so each **competition sets its own rules**. The app stores them per tournament and per match:

| Setting | Default | Options |
|---|---|---|
| `players_per_side` | from the format | 5 – 11 |
| `min_players` | 7 (11s), lower for small-sided | number |
| `half_length_min` | from the format | number |
| `half_time_break_min` | 10 | ≤ 15 📏 |
| `if_level` (knockout) | `extra_time_then_penalties` | `draw`, `penalties`, `extra_time_then_penalties` |
| `extra_time_half_min` | 15 (11s), 5 (small-sided) | ≤ 15 📏 |
| `points` | W 3 / D 1 / L 0 | any numbers, plus optional shootout win/loss points |
| `tiebreakers` | points → GD → GF → head-to-head → fair play | any order, plus `drawing_of_lots` as a last resort |
| `max_subs` | 5 (11s), unlimited (small-sided) | number / unlimited |
| `rolling_subs` | on for small-sided, off for 11s | on / off |
| `concussion_subs` | off | on / off |
| `offside` | on (11s), off (5s) | on / off |
| `sin_bin` | off | off / on with duration |
| `yellow_cards_for_suspension` | 3 (in one tournament) | number |
| `red_card_suspension_matches` | 1 | number |
| `restart_type` | throw-in | `throw_in`, `kick_in` |
| `walkover_score` | 3–0 | score (when a team doesn't show up) |

**App rules**
- **F-36:** League table order: points, then the tournament's tiebreakers in order. Head-to-head is calculated **only among the teams that are level**.
- **F-37:** **Walkover / forfeit:** if a team doesn't show, the result is recorded as a walkover using `walkover_score` (⚙️). **No player stats** are created from a walkover.
- **F-38:** **Suspensions:** the app counts yellow and red cards within a tournament. When a player reaches the limit, they're marked **suspended for their team's next N matches** and the scorer is **warned** if that player is added to a lineup.
- **F-39:** **Abandoned match:** the result is set by the competition. The options are replay, the result at the time of abandonment, or a decision by the organizer (⚙️). By default, events from an abandoned match are kept, but they **don't count** toward stats until the organizer decides.

---

## Part E — Validation Checklist

Run these checks while an event is entered (warnings are shown at once) and again at full time:

| # | Check | Severity |
|---|---|---|
| V-1 | Each team has **exactly one goalkeeper** on the pitch | Error |
| V-2 | Players on the pitch ≤ `players_per_side` | Error |
| V-3 | Players on the pitch ≥ `min_players`; if lower → offer "Abandon" | Warning |
| V-4 | A sent-off player isn't on the pitch and hasn't been replaced | Error |
| V-5 | A player with 2 yellows also has a red card | Auto-fix |
| V-6 | A substituted player doesn't come back on unless `rolling_subs` is on | Error |
| V-7 | Substitution count ≤ `max_subs` (concussion subs not counted) | Error |
| V-8 | Each goal's scorer is on the pitch at that minute | Error |
| V-9 | An assist provider is a **teammate** of the scorer and on the pitch | Error |
| V-10 | No goal directly from a throw-in or indirect free kick without a touch | Warning |
| V-11 | Shirt numbers are unique within a team for the match | Error |
| V-12 | Score = number of goal events (own goals counted for the other team) | Auto-calculated |
| V-13 | A shootout happens only when the score is level after normal/extra time and `if_level` allows it | Error |
| V-14 | Shootout kickers were on the field at the end of the match; everyone kicks before anyone kicks twice | Error |
| V-15 | Event minutes fit inside the period length + added time | Warning |
| V-16 | A suspended player in a lineup → warning | Warning |
| V-17 | **Suspicious result** (one player 10+ goals, an impossible score for the format) → send to review | Flag (`rules.md` VER-6) |

---

## Part F — Not in v1 (planned for later)

| Item | Why it's not in v1 |
|---|---|
| Offside events | No assistant referees at grassroots level; no stat needs it |
| Throw-ins, goal kicks, corners | Too many taps for the scorer; not needed for core stats |
| Shots, saves, possession | Needs a dedicated analyst or video |
| Futsal | Has its own laws (accumulated fouls, stopped clock, kick-ins) |
| Away goals rule | Rare at grassroots level |
| VAR | Not relevant |

---

## Part G — Keeping This File Up to Date

- **F-40:** Each match stores the **laws version** it was played under (for example `IFAB 2026/27`). Stats from older matches are **never changed** by a later law change.
- **Every July:** read the IFAB "Laws of the Game changes" summary, update this file, and add the new laws version to the app's settings.
- Before launch, ask a qualified referee or coach to **review this file**.
- Keep a change log here:

| Date | Change |
|---|---|
| 2026-12-14 | First version |
