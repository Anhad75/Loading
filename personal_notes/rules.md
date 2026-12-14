# App Rules: Football Platform

> This file lists, in one place, every rule decided for the app so far.
> Sources: `notes.md`, `tech.md`, `question.md` (the answers), and lessons from the CricHeroes research in `research/`.
> Each rule has an ID (for example **ID-3**) so the design, code and tests can refer to it.
> **Status:** draft v1. Any rule can change, but when one does, update this file first.

---

## 0. Core Principles

| ID | Rule |
|---|---|
| **P-1** | **Football first.** Don't add other sports until the football product is established. |
| **P-2** | **Everything is an event.** A match is a list of events. Scores, stats, rankings and badges are always *calculated* from events, never typed in by hand. |
| **P-3** | **One login = one account = one permanent ID.** One phone number or one email creates exactly one account. Players can edit their name, photo, bio, location, positions and similar fields, but **never** their login phone/email or ID. Players, teams, matches and organizations all get permanent IDs. |
| **P-4** | **A record coaches can trust.** Every match has a verification level (0–3), and every player has a LeetCode/Codeforces-style **rating and scouting card** built only from trusted matches (section 14A). |
| **P-5** | **Football data is public, personal data is private.** Goals and appearances are public. Phone, exact location, date of birth and email are private. |
| **P-6** | **Offline-first PWA.** The app is an installable Progressive Web App. A scorer must be able to record a full match with no internet and sync afterwards (section 16A). |
| **P-9** | **Data is never deleted or changed silently.** Every edit or delete is a new record (who, when, why), and the old version stays in the history. Only a person with permission can do it, on purpose (section 16A). |
| **P-7** | **No live video in the current scope.** "Live" means live match-data updates only, shown inside our own app and website. No YouTube or other external streaming. |
| **P-8** | **Explain every number.** Any stat, rating, award or ranking shown to users must have a reason or formula they can read. |

---

## 1. Accounts and Login

| ID | Rule |
|---|---|
| **AUTH-1** | At sign-up the player picks **phone OTP (recommended)** or **Google sign-in**. That one identifier becomes the account's permanent login. |
| **AUTH-2** | **One identifier → one account.** A phone number or email can belong to only one account (unique in the database). |
| **AUTH-3** | **The login identifier is locked.** It can't be changed in the app. Editable fields: name, photo, bio, city/location, positions, preferred foot, shirt number, privacy settings. Locked fields: login phone/email, player ID, date of birth (once set; changes need support review). |
| **AUTH-4** | Never use phone or email as a database key. Use the player ID only. |
| **AUTH-5** | **Lost or changed number:** the only way to change the identifier is a support-reviewed recovery (photo ID + a team admin or verified coach vouching + OTP on the new number). The old identifier is retired for that account. |
| **AUTH-8** | **Recycled numbers:** if an account was inactive for 6+ months and someone logs in from a new device, OTP alone isn't enough. Ask one extra check or send it to support. |
| **AUTH-6** | Keep login identity data (phone, email, auth tokens) **separate** from public profile fields. |
| **AUTH-7** | Never put secrets (API keys, tokens) in the app or website code, and never commit them to git. |

---

## 2. Player Identity

| ID | Rule |
|---|---|
| **ID-1** | A match lineup always stores a **player ID**, never just a name. |
| **ID-2** | When a player without a profile is added, create an **unclaimed placeholder player** with a permanent ID immediately. |
| **ID-3** | Adding a placeholder requires a **name**. Phone number, shirt number and position are optional, but a phone number is strongly encouraged. |
| **ID-4** | Placeholders are claimed in one of three ways: (a) automatic phone match at sign-up, with the user confirming; (b) an invite link; (c) a "This was me" request that a team admin or scorer approves. |
| **ID-5** | A placeholder **without a phone number** can only be claimed through an invite link or an approved request. |
| **ID-6** | One person can't claim two players in the **same match**. |
| **ID-7** | Every claim, merge and name change is written to an **audit log** and can be undone. |
| **ID-8** | **Name edits:** before a profile is claimed, the creator and team admins can edit the name. After it's claimed, only the player can, at most **once every 30 days**. Every profile change is kept in the profile history. |
| **ID-13** | **Players with an account must confirm they played.** When added to a lineup, the entry is `PENDING_CONFIRMATION` and the player gets "Did you play in this match?" **[Yes] / [No]**. |
| **ID-14** | **Yes** → `CONFIRMED`: the stats go to the profile once the match is Level 1+. **No** → `REJECTED`: the stats stay on the match page as "Unknown #N" and never reach that account; the scorer is told, and repeated rejections flag the scorer. |
| **ID-15** | **No reply:** remind after 24 hours and 3 days. After 14 days the entry stays unconfirmed (it's visible on the match page but doesn't count toward rating or badges). The player can still confirm later. |
| **ID-9** | Match pages show the player's **current name**, linked by ID. The name at match time is stored as a snapshot ("listed as"). |
| **ID-10** | **Duplicates are handled in 5 steps: Prevent → Detect → Decide → Merge → Undo.** Prevent: unique login, search before creating a player, "Find my profiles" at sign-up. Detect: a nightly match score (exact phone/email + fuzzy name + shared teams/teammates/city). Decide: ≥ 80 → suggest to the player, 40–79 → review queue, < 40 → ignore. |
| **ID-11** | **Never merge automatically.** Placeholder + placeholder → team admins approve. Placeholder + account → the account owner approves and confirms each match. Account + account → OTP on **both** identifiers. |
| **ID-16** | **Merge = redirect, never delete.** The older claimed account survives (its ID and login stay). Match history, badges, positions and teams are combined. The merged record becomes `merged_into`, and old links redirect. The merged identifier is retired. Stats and ratings are recalculated. It can be undone for 30 days, after that only by support. |
| **ID-12** | **Two players who appear in the same match can never be merged.** |

---

## 3. Positions and Captain

| ID | Rule |
|---|---|
| **POS-1** | Positions in v1 are **GK, DEF, MID and FWD**. Detailed positions (CB, ST and so on) come later as an optional sub-role. |
| **POS-2** | A profile has one **primary** position and any number of **secondary** positions. These are preferences only. |
| **POS-3** | The **match position** is stored per match in the lineup, separately from the profile. |
| **POS-4** | **Captain** is a separate yes/no flag on the lineup, with exactly **one** captain per team per match. A change during the match is a `captain_change` event. |
| **POS-5** | The team admin or captain sets positions and the captain. If there's no admin, the scorer sets them. Players can't change their own match position after kick-off. |

---

## 4. Privacy

| ID | Rule |
|---|---|
| **PRIV-1** | Default visibility: **name, photo, positions, preferred foot, shirt number, match history, stats, badges and rankings are public.** |
| **PRIV-2** | City or locality is public at **city level only**, and the player can hide it. |
| **PRIV-3** | Date of birth is **private**. Only the age group (U13, U15, U17, Open, Veterans) can be shown. |
| **PRIV-4** | Phone and email are **never shown publicly**. Team admins see a masked phone number (98XXXXXX12). |
| **PRIV-5** | A player's **exact location is never stored.** "Near me" search uses GPS for that one search only and doesn't save it. |
| **PRIV-6** | Distances are shown rounded ("about 4 km"). |
| **PRIV-7** | **Players under 18 are public and searchable**, like everyone else (profile, stats, rating, badges, leaderboards, coach scouting), so they can grow. The **only difference: their location is never shown, not even the city.** |
| **PRIV-12** | **Under-18 legal minimum (DPDP Act 2023):** one-time verifiable parental consent at sign-up (the parent gets an OTP and taps "I agree"). The player then runs their own account. No targeted ads or behavioural tracking for under-18 users. ⚠️ Have a lawyer check this before launch. |
| **PRIV-8** | Private data is never used in public stats or AI insights without permission. |
| **PRIV-9** | Matches involving private or youth teams can be **unlisted**, so only people with the link can see them. |
| **PRIV-10** | Users can **export** their data and **delete** their account. A deleted player becomes "Deleted player", but their match events stay so results remain correct. This is the only case where personal data is erased, and only when the player asks. |
| **PRIV-11** | **Audio is never stored.** Only the confirmed event is saved. |

---

## 5. Teams

| ID | Rule |
|---|---|
| **TEAM-1** | A team is **public**, **public with approval** or **private**. |
| **TEAM-2** | **Public team:** the roster and stats are visible, and tapping Join makes someone a member immediately. The admin can remove members. |
| **TEAM-3** | **Private team:** search shows only its name and area (or nothing). The roster is visible to members only. Joining takes a request that the admin approves. |
| **TEAM-4** | An **invite link** skips the request step for any team type. |
| **TEAM-5** | A team stores a **home area** (city or locality) and a **home ground** (a public place, which can be an exact location). |
| **TEAM-6** | v1 contact is a **join request with a message of up to 200 characters**. The admin can Accept, Decline or Reply once. No open chat in v1. |
| **TEAM-7** | A team's phone number is never shown publicly. |
| **TEAM-8** | Coaches and team admins can send notifications to team members. |
| **TEAM-9** | Both **permanent teams** and **temporary match teams** (players entered by hand) are supported. A temporary team can be turned into a permanent team later. |

---

## 6. Match Setup

| ID | Rule |
|---|---|
| **MATCH-1** | Required to create a match: **two teams, the format, date and time (default: now), the location, and the minimum number of players per side.** |
| **MATCH-2** | For 11-a-side, the minimum is **7 players per side** (Law 3). For small-sided formats, the organizer sets it. |
| **MATCH-3** | The format includes: players per side, half length, and what happens if it's a draw (draw / extra time then penalties / straight to penalties). |
| **MATCH-4** | The match creator picks both teams. If the creator is not an admin of the opposing team, that team's admin is notified so they can confirm their lineup. |
| **MATCH-5** | Each team admin or captain confirms their **own** lineup: starters, substitutes, captain and goalkeeper. |
| **MATCH-6** | If the opponent doesn't confirm before kick-off, the creator can enter the opponent's lineup, but the match starts at **verification Level 0**. |
| **MATCH-7** | Target: going from opening the app to kick-off takes **under 60 seconds**. |
| **MATCH-8** | Every match stores its **location and timing** (see LIVE-6). |

---

## 7. Match Events

| ID | Rule |
|---|---|
| **EVT-1** | Every event uses **one shared structure**: `event_id, match_id, sequence_no, type, team_id, period, match_minute, wall_clock_time, player_id, secondary_player_id, details{}, parent_event_id, entered_by, created_at`. |
| **EVT-2** | `period` is one of **1H, 2H, ET1, ET2 or PSO** (penalty shootout). |
| **EVT-3** | v1 event types:<br>• **Match flow:** kick_off, half_time, full_time, period_start, period_end, stoppage_added<br>• **Scoring:** goal (with assist, own goal and penalty details)<br>• **Discipline:** foul, yellow_card, second_yellow, red_card<br>• **Set pieces:** free_kick, penalty_awarded, penalty_scored, penalty_missed<br>• **Players:** substitution, injury, captain_change<br>• **Shootout:** shootout_kick |
| **EVT-4** | Later event types: shot, shot_on_target, save, corner. |
| **EVT-5** | **Foul:** the fouling player and the minute are required. The fouled player, free-kick type (direct/indirect, Law 13), area, outcome and card are optional. |
| **EVT-6** | One action can create several **linked events**, tied together with `parent_event_id` (for example, foul → penalty_awarded → yellow_card → penalty_scored → goal). |
| **EVT-7** | Entering an event takes **at most 2 taps** for the required fields. Everything else is optional. |
| **EVT-8** | `match_minute` is filled in automatically from the match clock. Stoppage time is shown as **45+2'**. |

---

## 8. Scoring Permissions

| ID | Rule |
|---|---|
| **SCORE-1** | **One active scorer per match.** Only the scorer can create events. |
| **SCORE-2** | Scoring can be **transferred** to another person or device. |
| **SCORE-3** | An optional **second scorer** from the other team can confirm or dispute events, but not create them. |
| **SCORE-4** | A registered **referee** can confirm the final result. |
| **SCORE-5** | After full time, both team admins have a **24-hour dispute window**. After that, the match is **locked**. |

---

## 9. Football Law Rules (for stats and results)

> Source: the IFAB *Laws of the Game*. Check the current edition every year.
> **The full list of football rules is in [`football-rules.md`](football-rules.md).** That file covers all 17 laws, match formats, stat definitions, competition settings and validation checks. This section is a short summary.

| ID | Rule |
|---|---|
| **LAW-1** | **Points:** win = 3, draw = 1, loss = 0 (default, can be changed per competition). |
| **LAW-2** | **Extra time:** 2 × 15 minutes in 11-a-side. It's shorter in small-sided formats, as configured. |
| **LAW-3** | **Penalty shootout goals are not goals.** They don't count toward player goals or team goals for/against. The match is recorded as a **draw, won on penalties**. |
| **LAW-4** | **Extra-time goals do count** toward all stats. |
| **LAW-5** | **An own goal** counts for the opposing team and isn't credited to any player as a goal. |
| **LAW-6** | **A second yellow** card means a red card and a sending-off. |
| **LAW-7** | Free kicks are **direct** or **indirect** (Law 13). A direct-free-kick foul inside the box means a **penalty** (Law 14). |
| **LAW-8** | Small-sided formats can allow **rolling substitutions**, so minutes played are tracked through substitution events. |

---

## 10. Competition Rules

| ID | Rule |
|---|---|
| **COMP-1** | Every match or tournament has a **competition config**: players per side, half length, points, what happens on a draw, extra time, tiebreakers, rolling subs, max subs, and yellow cards for a suspension. |
| **COMP-2** | The default league **tiebreaker order** is points → goal difference → goals for → head-to-head → fair play. Each tournament can change it. |
| **COMP-3** | Knockout: if level → extra time (if enabled) → penalty shootout. |
| **COMP-4** | Suspensions (for example, 3 yellows = miss the next match) are set per tournament. |

---

## 11. Statistics

| ID | Rule |
|---|---|
| **STAT-1** | Stats are **always calculated from events**, never entered by hand. |
| **STAT-2** | v1 team stats: W/D/L, goals for/against, goal difference, points and the league table. |
| **STAT-3** | v1 player stats: appearances, starts, sub appearances, **minutes played**, goals, assists, yellow/red cards, clean sheets, goals per 90 minutes, and penalties scored/missed. |
| **STAT-4** | **Clean sheet:** the team conceded no goals while the player was on the pitch, and they played at least 50% of the match minutes (GK/DEF). |
| **STAT-5** | **Only show a stat if the events behind it were recorded.** If they weren't, show "—", never 0. |
| **STAT-6** | Stat formulas are **versioned** (`stats_v1`, `stats_v2`). When rules change, everything can be recalculated. |
| **STAT-7** | Keep the raw match events forever, so rankings can be reviewed and recalculated. |

---

## 12. Match Verification

| ID | Rule |
|---|---|
| **VER-1** | **Level 0, Unverified:** recorded by one person. |
| **VER-2** | **Level 1, Both teams confirmed:** the other team's admin confirms the score, or doesn't dispute it within 24 hours of being notified. |
| **VER-3** | **Level 2, Officiated:** a registered referee confirmed it. |
| **VER-4** | **Level 3, Official:** a tournament run by a verified organization. |
| **VER-5** | **Automatic trust signals:** the scorer was at the ground at kick-off (stored only as yes/no), events were spread over real match time, the teams are different, and an optional full-time photo. |
| **VER-6** | **Red flags send the match to review automatically:** one player scoring 10+ goals, the same people creating many matches between their own teams, a match that ended faster than its format allows, or a score that's impossible for the format. |
| **VER-7** | A **disputed** match stays at Level 0 until it's resolved. Your team reviews disputes manually in v1. |
| **VER-8** | **Where unverified data counts:**<br>• Match page: Level 0 and above<br>• Personal career stats: Level 0 and above, labeled "includes unverified matches"<br>• Leaderboards and rankings: **Level 1 and above**<br>• Badges and rewards: **Level 1 and above**<br>• Official tournament records: **Level 3 only** |
| **VER-9** | Every score and event change is kept in an **audit history**: who, what, when, old value and new value. |

---

## 13. Organizations

| ID | Rule |
|---|---|
| **ORG-1** | Organization levels: **Unverified → Basic verified → Officially verified → Partner**. |
| **ORG-2** | **Basic verified:** an official email domain or social account, plus a phone or video check. |
| **ORG-3** | **Officially verified:** registration documents reviewed (registration certificate, a contact person's ID, address, and affiliation proof for associations). |
| **ORG-4** | Verification documents are stored **encrypted and private**, are visible to reviewers only, and are deleted after a fixed period. |
| **ORG-5** | Tournaments run by verified organizations make their matches **Level 3** automatically. |

---

## 14. Player Rating and Rankings

| ID | Rule |
|---|---|
| **RANK-1** | Ratings use a **transparent points table that differs by position** (see below). The formula is published on a help page. |
| **RANK-2** | The rating shown is **points per 90 minutes**, averaged over recent verified matches. |
| **RANK-3** | A ranking is split by **position × format × age group × area × season**. Competition level is added later. |
| **RANK-4** | To appear in rankings, a player needs at least **270 verified minutes** (default). |
| **RANK-5** | With few matches, a player's rating is blended toward the average (a **Bayesian average**) until they've played enough. |
| **RANK-6** | Recent matches count more (a **12-month rolling window**). |
| **RANK-7** | v2: an **Elo-style team rating** adjusts for opponent strength (a multiplier of about 0.8–1.3×). |
| **RANK-8** | Only **Level 1+** matches with a **player-confirmed** lineup entry count toward rankings. |

**Starting points table (to be tuned):**

| Action | GK | DEF | MID | FWD |
|---|---|---|---|---|
| Appearance (≥ 50% of match minutes) | +2 | +2 | +2 | +2 |
| Goal | +10 | +8 | +6 | +5 |
| Assist | +4 | +4 | +4 | +3 |
| Clean sheet (≥ 50% of minutes) | +6 | +5 | +1 | 0 |
| Every 2 goals conceded | −1 | −1 | 0 | 0 |
| Penalty saved | +6 | — | — | — |
| Penalty missed | −3 | −3 | −3 | −3 |
| Win / draw | +2 / +1 | +2 / +1 | +2 / +1 | +2 / +1 |
| Player of the Match | +3 | +3 | +3 | +3 |
| Yellow / red card | −1 / −4 | −1 / −4 | −1 / −4 | −1 / −4 |
| Own goal | −3 | −3 | −3 | −3 |

---

## 14A. Coach-Trust Rating and Scouting Card (LeetCode / Codeforces style)

| ID | Rule |
|---|---|
| **TRUST-1** | Every player has an Elo-style **Player Rating** for each format × position. It changes after every **verified, player-confirmed** match. |
| **TRUST-2** | Starting rating: **1400, provisional** (shown with "?") for the first **5 verified matches**. |
| **TRUST-3** | Rating change = K × (performance − expected), where K = 40 while provisional and 20 after that, **capped at ±50 per match**. Performance comes from the role points table (section 14), per 90 minutes, and includes the team result. Doing well against stronger opponents gives more points. v2: Glicko-2. |
| **TRUST-4** | Tiers: **Rookie** < 1200 · **Amateur** 1200–1399 · **Club** 1400–1599 · **Semi-Pro** 1600–1799 · **Elite** 1800–1999 · **Star** 2000–2199 · **Legend** 2200+. Each tier has its own colour. |
| **TRUST-5** | The profile shows a **rating history graph** and a **percentile** ("Top 6% of 7-a-side MIDs in Pune"). |
| **TRUST-6** | **Scouting card** for coaches: tier and rating, graph, verified match count and % verified, referee-officiated and tournament matches, distinct opponents, per-90 stats, discipline, recent form, badges. Every match on it can be opened. |
| **TRUST-7** | **Anti-gaming:** after 3 matches against the same team within 90 days, those matches give half the rating change, then zero. "Rating farms" (closed groups that only play each other) are frozen for review. Ratings from fake matches are cancelled. A "last active" date is always shown. |
| **TRUST-8** | v2: endorsements from verified coaches, only from coaches who actually coached or played against the player. Shown separately from the rating. |

---

## 15. Recognition and Badges

| ID | Rule |
|---|---|
| **REC-1** | **Player of the Match:** the system suggests the top 3 players from match stats → the organizer or scorer picks one. Voting can come in v2. Players can't vote for themselves or their own team. |
| **REC-2** | The reason for every Player of the Match award is shown ("2 goals, 1 assist"). |
| **REC-3** | Badges are earned only from **Level 1+** matches. Flagged matches don't award badges. |
| **REC-4** | Badge thresholds:<br>• **Appearances:** 1, 10, 25, 50, 100, 250<br>• **Goals:** 1, 10, 25, 50, 100<br>• **Assists:** 10, 25, 50<br>• **Clean sheets:** 5, 15, 30<br>• **Single match:** hat-trick, brace + assist, clean sheet + goal (DEF)<br>• **Player of the Match:** first, 5 and 10 awards<br>• **Fair play:** 25 matches without a card<br>• **Team:** first win, unbeaten in 5, tournament winner |

---

## 16. Live Match Updates

| ID | Rule |
|---|---|
| **LIVE-1** | Only the active scorer can update the match. Updates appear **immediately**, with no review before they go live. |
| **LIVE-2** | Mistakes are fixed with **Undo or Edit**, and the correction is broadcast to viewers. Every change is in the audit log. |
| **LIVE-3** | Each event has an `event_id` (a UUID made on the phone) and a `sequence_no`. The server **ignores duplicates** and **puts events in sequence order**. |
| **LIVE-4** | Offline events are saved in IndexedDB first, queued in an outbox, and sent when the network returns (see section 16A). |
| **LIVE-5** | Viewers get updates through **WebSockets or Server-Sent Events**, falling back to **polling every 10 seconds**. |
| **LIVE-6** | Stored timing: `scheduled_start`, `actual_kickoff`, every `period_start` and `period_end`, `stoppage_added`, `full_time`, and each event's `match_minute` **and** `wall_clock_time`. |
| **LIVE-7** | All times are stored in **UTC** and shown in the viewer's local time. |
| **LIVE-8** | Viewers have a separate match-viewing area with a **cheer/support** feature. |

---

## 16A. Offline-First PWA and Data Permanence

| ID | Rule |
|---|---|
| **PWA-1** | The app is an **installable PWA**: a Web App Manifest + a Service Worker that caches the app shell, so it opens with no internet. |
| **PWA-2** | Every event is **saved to IndexedDB before any network request**, then put in an **outbox** and synced when the network returns. |
| **PWA-3** | Sync uses the Background Sync API where it's supported (Chrome/Android), and **sync on open / back online** everywhere else (iPhone). |
| **PWA-4** | Call `navigator.storage.persist()`, and ask scorers to **install** the PWA, so the browser doesn't clear local data. |
| **PWA-5** | Always show the sync status: "✓ All synced" / "⏳ N events waiting". |
| **PWA-6** | Later: publish the same PWA to the stores (Trusted Web Activity on Android, Capacitor on iOS) without rewriting it. |
| **DATA-1** | **Append-only:** match events and profile history are never updated or deleted in the database. Only new rows are added. |
| **DATA-2** | **Edit = a new `correction` event** and **delete = a new `void` event**, each recording who, when and why. The original stays in the history, marked as replaced or cancelled. |
| **DATA-3** | Only people with permission can edit or delete: the scorer during the match, the scorer after a dispute within the 24-hour window, and support (with a reason) after the match is locked. **No automatic job ever removes match data.** |
| **DATA-4** | Every match has a public **History** view showing every change. |
| **DATA-5** | Daily backups stored in another region + point-in-time recovery. |
| **DATA-6** | The only exception is **account deletion on the player's own request** (DPDP Act): personal data is erased, the player is shown as "Deleted player", and their football events stay. |

---

## 17. Voice Entry

| ID | Rule |
|---|---|
| **VOICE-1** | A spoken update **always asks for confirmation** in v1 (a card with Confirm and Edit). |
| **VOICE-2** | Later: an optional auto-confirm when confidence is ≥ 95%, with a **5-second undo**. |
| **VOICE-3** | Speech recognition runs **on the device, inside the browser**: a small WebAssembly model (Vosk with a football grammar, or tiny Whisper), downloaded once and cached. Don't use the browser's Web Speech API, because it usually sends audio to a server and doesn't work offline. A native wrapper can use native speech recognition later. |
| **VOICE-4** | Text is turned into an event with **rules + a football vocabulary + fuzzy matching against the lineup**. Shirt numbers are preferred over names. |
| **VOICE-5** | **Audio is never stored.** A cloud speech model can only be used after the user opts in. |

---

## 18. Discovery, Sharing and Safety

| ID | Rule |
|---|---|
| **DISC-1** | Team search filters: distance (5, 10 or 25 km), format, age group, level, public/private, and "looking for players". |
| **DISC-2** | Players can mark themselves as **"Looking for a team"**. |
| **SHARE-1** | Match links are **public web links** that open without the app and show a "Get the app" button. |
| **SHARE-2** | Shared pages show **public fields only**. Unlisted matches are visible only to people with the link. |
| **SAFE-1** | **Challenges (v2):** only team admins **aged 18+** can send or accept them, only to public teams that are "open to challenges", with at most **5 a day**, and without sharing contact details until both sides accept. |
| **SAFE-2** | **Block** and **Report** buttons are available on profiles, teams, matches and requests. |
| **SAFE-3** | No open chat in v1. |

---

## 19. Website and App

| ID | Rule |
|---|---|
| **WEB-1** | The website and app are **connected views of the same shared data and APIs**. There's no separate copy of the data. |
| **WEB-2** | **Public (no login):** home, live matches, match pages, scorecards, player, team and tournament pages, leaderboards, organizations, guides, blog, rules and FAQ. |
| **WEB-3** | **Login required:** follow, cheer, join or request to join, my profile, privacy settings and my teams. |
| **WEB-4** | **Role required:** team management and notifications (team admin), and the organization dashboard and tournament admin (organization role). |
| **WEB-5** | **The app and website are one PWA codebase.** The **installed PWA on the phone** is the main tool for recording matches. There's no scoring in a desktop browser in v1, and voice entry is in the installed PWA only. |
| **WEB-6** | The website is the better place for **tournament admin and organization verification uploads**. |
| **WEB-7** | Scorecards and match pages look and behave the same on the website and the app. |
| **WEB-8** | Website sections: Home, Live, Matches, Tournaments, Organizations, Network (v2), Player and team areas, Tools, Guides and support. |

---

## 20. URLs and SEO

| ID | Rule |
|---|---|
| **URL-1** | Entity URLs use the format **`/player/<id>/<name-slug>`**, `/team/<id>/<slug>`, `/match/<id>/<slug>` and `/tournament/<id>/<slug>`. The server looks up the **ID**, so the slug can change safely. |
| **URL-2** | Blog URLs are **`/blog/<slug>`**: lowercase, hyphens, ASCII, at most about 60 characters, with no dates or stop words. |
| **URL-3** | Articles are keyed by `article_id`, and every old slug is kept in `slug_history`. |
| **URL-4** | **Every changed slug is 301-redirected to the new one. Old links never break.** |
| **URL-5** | Every page sets a `<link rel="canonical">` pointing to its current URL. |
| **URL-6** | Public pages go into sitemaps so Google can find them. |
| **URL-7** | The blog isn't in the beta. It arrives in v1.5, with a few static guide pages at launch. |

---

## 21. Release Scope

| ID | Rule |
|---|---|
| **SCOPE-1** | **The v1 core loop:** create a match → record events → viewers watch live → full time → profiles and stats update automatically → share. |
| **SCOPE-2** | **v1:** event-by-event scoring, teams, live scores, football profiles, basic stats, Player of the Match, and share links. |
| **SCOPE-3** | **v1.5:** follow teams and players, leaderboards, badges, full stats, tournaments with tables and brackets, share-image cards, and the blog. |
| **SCOPE-4** | **v2:** arranging matches and challenges, the Network directory (referees, coaches, turfs), chat, shot and save stats, the Elo team rating, and voting. |
| **SCOPE-5** | **Later:** AI insights (such as an AI Player of the Match with explanations), advanced analysis, a PRO plan, and other sports. |
| **SCOPE-6** | **Out of scope for now:** live video, YouTube or external streaming, and a store. |

---

## 22. Engineering and Handoff

| ID | Rule |
|---|---|
| **ENG-1** | Before building starts, deliver a handoff pack: goals and non-goals, MVP scope, user roles, user journeys, sitemap, screen specs, wireframes, data model, API contracts, permission rules, the real-time update flow, privacy requirements, and acceptance criteria. |
| **ENG-2** | Every screen designs its **loading, empty and error states** and meets basic accessibility. |
| **ENG-3** | Secrets live in environment configuration, never in git. |
| **ENG-4** | Each feature has a test strategy. Stats and ranking formulas need **unit tests with real match examples**. |
| **ENG-5** | Deliver in small steps: build the core loop first, then add features on top of it. |
