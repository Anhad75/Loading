# Open Questions — with Answers

> **Vision:** a football platform that does for grassroots football what CricHeroes does for grassroots cricket. Every local match gets recorded, every player gets a lifetime profile, and stats, rankings and recognition are generated automatically.
>
> **How to read this file**
> - Each question is followed by a **recommended answer** for the first version (v1). Answers are decisions you can change later. They are not final rules.
> - **CricHeroes reference** points to what the cricket app does, taken from the `research/` folder.
> - Questions marked **(reworded)** were made clearer. Questions marked **(new)** were missing and are important.
> - Football rules come from the IFAB *Laws of the Game*. Check the latest edition before building, because the laws change every year.

---

## 0. Core Principles (new)

These principles answer half of the questions below, so they come first:

1. **Everything is an event.** A match is a list of events: kick-off, goal, card, substitution, foul, half-time and so on. Scores, stats, rankings and badges are all *calculated* from events. Nobody types in a total by hand.
2. **One login = one account = one permanent ID.** One phone number (e.g. 1234567890) **or** one email (e.g. name@example.com) can create exactly **one** account, which gets a permanent player ID.
   - **The player can change:** name, photo, bio, city/location, positions, preferred foot, shirt number.
   - **The player can't change:** the login phone/email, the player ID, or other identity fields (date of birth, once set).
   - Players added to a match before they sign up also get a permanent ID right away (see 1.2).
3. **The football record must be trusted by coaches.** Every match has a verification level, and on top of that each player gets a **public rating and scouting profile, like LeetCode or Codeforces** (see 9.5). A coach who has never met the player should be able to open the profile and decide, "this player really knows football, let's bring them to trials."
4. **Private by default for sensitive data, public by default for football data.** Goals and appearances are public. Phone number, exact location and date of birth are private.
5. **Offline-first progressive web app (PWA).** Grounds often have bad network coverage. The scorer must be able to record a full match with no internet and sync afterwards (see 10.5).
6. **Data is never deleted or changed silently.** Nothing disappears or changes unless a person with permission does it on purpose. Every edit or delete is saved as a new record (who, when, why), and the old version stays in the history (see 10.5).

---

## 1. Player Identity

### 1.1 Should registration support Google sign-in, phone-number OTP, or both?

**Answer: offer both at sign-up, but each account is tied to only ONE login identifier, which can never be changed.** The player picks **phone OTP** (recommended) **or Google sign-in** at sign-up. Whatever they pick becomes that account's permanent identity.

| | Phone OTP | Google sign-in |
|---|---|---|
| Ease | Very easy: almost every player has a phone | One tap, but only if a Google account is already on the device |
| Reach (India, grassroots) | Highest: works for players who have no email | Lower: many players don't use Gmail actively |
| Cost | Every SMS costs money (about ₹0.15–0.25 each) | Free |
| Reliability | SMS can be delayed. WhatsApp OTP is a good backup | Very reliable |
| Recovery | Lost or changed number = a problem | Lost Google account = a problem |
| Links to teammates | **Yes**: teammates already know your phone number, so the scorer can add you by phone and you claim the profile later | No |

**Why phone comes first:** a phone number is how a captain adds a player to a match before that player has signed up (see 1.2). That makes the phone number the bridge from placeholder player to real account.

**Rules:**
- **One identifier → one account.** A phone number or email can belong to only **one** account, enforced by a unique constraint in the database. Signing in again with the same number always opens the same account and the same ID.
- **The login identifier is locked.** Players can't change their phone or email from the app. This stops account takeovers and "profile selling", and it keeps the record trustworthy for coaches (see 9.5).
- **What the player can edit:** name, photo, bio, city/location, positions, preferred foot, shirt number, "looking for a team" status, and privacy settings.
- **What the player can't edit:** login phone/email, player ID, and date of birth once it's set. Changing date of birth needs support review, because age groups decide which rankings a player can enter.
- Never use phone or email as the database key. Use the player ID. The identifier is a locked attribute linked to the ID.

**Two real-world problems this creates, and how to handle them:**

| Problem | Solution |
|---|---|
| **The player loses or changes their phone number** | The only way to change the identifier is a **support-reviewed recovery**: photo ID + confirmation from a team admin or verified coach who knows the player + OTP on the new number. The old number is then permanently retired for that account. This is rare, manual, and logged. |
| **Phone numbers get recycled** (in India, an inactive number can be given to a new person) | If an account hasn't been used for **6+ months** and someone logs in from a **new device**, OTP alone isn't enough. Ask one extra check (e.g. "Which team did you last play for?" or date of birth), otherwise send the request to support. |

> **CricHeroes reference:** uses phone OTP as the main login (OTPless + Twilio), with Google OAuth as an extra option. Players are added to matches by phone number.

---

### 1.2 What should be entered in the match lineup when a player does not have a profile? (reworded)

**Answer: enter a name (required) plus a phone number (strongly encouraged). The system creates a placeholder player with a permanent ID immediately.**

Minimum fields:
- **Name**: required
- **Phone number**: optional but strongly encouraged. It's the cleanest way to link the record to the real person later.
- **Shirt number**: optional, but helpful in the lineup and for voice entry ("goal number 9")
- **Position** for this match: optional

The match never stores "just a name". It always stores a **player ID**, even for a placeholder.

```
players
  id            = P-1048213   (permanent, created now)
  display_name  = "Rahul K"
  status        = UNCLAIMED
  phone_hash    = (if a phone number was given)
  created_by    = captain's user ID
```

#### If the player already has an account: they must confirm they played

When the scorer adds a player who **already has an account** (found by phone number, or picked from search), the match **doesn't go onto their profile straight away**. First the player confirms it:

1. The scorer adds the player to the lineup → the lineup entry is marked **`PENDING_CONFIRMATION`**.
2. The player gets a **notification on their phone**:
   > *"FC Kothrud added you to the match vs Baner United, Sun 14 Dec, 7:00 PM at Kothrud Turf. Did you play in this match?"*
   > **[Yes, I played]**  **[No, this wasn't me]**
3. **Yes** → the entry becomes `CONFIRMED`. When the match is verified, the player's goals, assists, cards and minutes are added to their profile, rating and badges.
4. **No** → the entry becomes `REJECTED`. The player's stats from this match stay on the **match page** under a placeholder ("Unknown #9"), but **never** reach that account. The scorer is told so they can fix the lineup. If one scorer gets many rejections, they're flagged for review (anti-fake).
5. **No reply** → the request stays pending. Remind the player after 24 hours and again after 3 days. After **14 days**, the entry stays **unconfirmed**: it's visible on the match page but doesn't count toward the player's rating or badges. The player can still confirm later from their "Pending matches" list.

**Why this matters:**
- Nobody can add fake goals to someone else's profile, or add someone to a match they didn't play.
- It's the **first layer of trust** for the coach-facing rating (9.5): every match on a profile was confirmed by the player **and** verified at the match level.
- The player can also **dispute a specific event** ("I didn't get a red card") from the same screen. That opens a dispute on the match (see 8.2).

| Lineup entry status | Shown on match page | Counts on the player's profile/rating |
|---|---|---|
| `PENDING_CONFIRMATION` | ✅ (with a "pending" tag) | ❌ |
| `CONFIRMED` | ✅ | ✅ (if the match is Level 1+) |
| `REJECTED` | ✅ as "Unknown #9" | ❌ never |
| `UNCLAIMED` (placeholder, no account) | ✅ | Added when the profile is claimed (1.3) |

---

### 1.3 How should an unregistered player be uniquely identified later?

**Answer: the placeholder already has a permanent ID (see 1.2). "Identifying later" really means claiming that placeholder.** There are three ways to claim one:

1. **Phone match (automatic):** the player signs up with the same phone number → the app shows "You have 4 matches waiting. Is this you?" → they confirm **each match** (the same Yes/No as 1.2) → the confirmed matches move to their account.
2. **Invite link:** the captain or scorer shares a claim link (on WhatsApp, for example) → the player opens it and signs in → the placeholder is linked to their account.
3. **Claim request:** the player finds the match, taps "This was me" → the team admin or match scorer approves.

**Safety rules:**
- Placeholders created without a phone number can only be claimed through methods 2 or 3, which need approval.
- One person can't claim two different players in the **same match**.
- Every claim is written to an audit log, so it can be undone.

---

### 1.4 Which profile details can be edited, and by whom? (reworded)

**Answer: the player owns their profile details. Identity details are locked (see 1.1).**

| Field | Before claim (placeholder) | After claim (real account) |
|---|---|---|
| Name | Creator or team admin can fix spelling | Player, at most **once every 30 days** (stops impersonation) |
| Photo, bio | — | Player, any time |
| City / location (city level) | — | Player, any time |
| Positions, preferred foot, shirt number | Team admin | Player, any time |
| Login phone / email | — | 🔒 **Locked.** Support-reviewed recovery only (1.1) |
| Date of birth | — | 🔒 Set once; changing it needs support review |
| Player ID | 🔒 Never | 🔒 Never |

- Every change is saved in the **profile history** (old value, new value, when). Nothing is overwritten silently (principle 6).

---

### 1.5 If a player changes their name, should old match pages show the new name or the old one?

**Answer: show the current name everywhere, because the link is by ID.** Store the name as written at match time in a snapshot field so the official match record still shows "listed as" if anyone needs it.

- Scorecards and lineups show the **current name** and link to the profile. That's what users expect and how CricHeroes behaves.
- For tournaments that need official records, offer "Show names as recorded" as an option.

---

### 1.6 How should duplicate accounts be found and safely merged without losing match history?

**Answer: use the same 5-step approach large platforms use: Prevent → Detect → Decide → Merge → Undo.** In data engineering this is called **entity resolution** or **record linkage**. CRMs like Salesforce, Master Data Management (MDM) systems, LinkedIn, Wikidata and sports registration platforms like PlayHQ all do it.

#### How duplicates appear in our app

| Case | Example | How common |
|---|---|---|
| **A. Placeholder + placeholder** | Two teams both typed "Rahul K" without a phone number | **Most common** |
| **B. Placeholder + real account** | A team typed "Rahul" with an old phone number, and Rahul has an account with a new number | Common |
| **C. Account + account** | One person signed up with a phone number and also with Google | Rare, because of the one-login rule (1.1) |

---

#### Step 1 — PREVENT (the cheapest fix; this is where big platforms put the most effort)

- **Unique login identifier** (1.1): the same phone or email can never create a second account. This alone removes most of case C.
- **Search before creating.** When a scorer types a name into a lineup, show **existing players first**, ranked by phone match, then same teams, then same city:
  > *"Rahul Kumar · FWD · Pune · plays for FC Kothrud. Is this the same person?"*
- **Ask for a phone number** when adding a placeholder (1.2). Phone is the strongest matching key.
- **"Find my profiles" at sign-up.** Right after sign-up, show "We found 3 player records that might be you" and let the player claim them. This is the pattern PlayHQ calls **"Find My Profiles / Claiming Profiles"** (see sources).

#### Step 2 — DETECT (a nightly background job)

This follows the standard method used in CRMs and MDM tools such as Salesforce: **exact matching on strong keys + fuzzy matching on weak keys**, which together produce a **match score**.

| Signal | Type | Score |
|---|---|---|
| Same phone number (hashed) | Exact, strong | +60 |
| Same email | Exact, strong | +60 |
| Very similar names ("Rahul Kumar" vs "Rahul K", Jaro-Winkler ≥ 0.9) | Fuzzy | +15 |
| Played for the **same team** | Context | +15 |
| Shares **3+ teammates** | Context | +10 |
| Same city | Context | +5 |
| Same shirt number on the same team | Context | +5 |
| **Appeared in the same match** | **Blocker** | **Impossible: can never be merged** |
| Different date of birth (both set) | Blocker | Impossible |

#### Step 3 — DECIDE (by confidence threshold, with a human always in the loop)

| Score | Action |
|---|---|
| **≥ 80** (high) | **Suggest to the player** in the app: "Is this also you?" |
| **40–79** (medium) | Put it in the **review queue** for the team admin or our support team |
| **< 40** (low) | Ignore |

**Rule: never merge automatically.** Even big platforms ask someone to confirm, because a wrong merge mixes two people's careers. LinkedIn, for example, only merges when the person can show they **have access to both accounts**.

**Who must approve each case:**

| Case | Who confirms |
|---|---|
| A. Placeholder + placeholder | The admins of the teams that created them (or our support team) |
| B. Placeholder + account | The account owner, and they also confirm each match (like 1.2) |
| C. Account + account | The person must pass an **OTP on both identifiers** (proving they own both) |

#### Step 4 — MERGE (with survivorship rules + redirect)

- **Survivor:** the **older claimed account** survives. Its ID and login identifier stay.
- **Survivorship rules:** decide which value wins for each field.

| Field | Rule |
|---|---|
| Player ID, login identifier | Taken from the surviving account |
| Match history, events, badges | **Combined** (all matches move over) |
| Name, photo, bio | Surviving account's values |
| Positions | Combined |
| Teams | Combined |

- **Redirect, don't delete.** The merged record becomes `merged_into = <survivor ID>`, **like Wikidata redirects**, so old links like `/player/<old-id>` still work and open the survivor.
  - **We deliberately don't copy LinkedIn here:** LinkedIn **purges** the duplicate's data after a merge. We keep everything (principle 6).
- The merged account's login identifier is **retired**. It's linked to the survivor and can't be used to create a new account.
- Stats, ratings (9.5) and badges are **recalculated** for the survivor.

#### Step 5 — UNDO + AUDIT

- Every merge is written to the audit log (who requested it, who approved it, the match score, and the time).
- A merge **can be undone for 30 days** by reverting the redirect. After that, only support can undo it.
- If any merge is undone, both records' stats are recalculated.

> **CricHeroes reference:** I couldn't find a public help article explaining how CricHeroes merges duplicate profiles. Their blog only mentions combining duplicate players during a bulk data migration, done by their team. The method above is taken from LinkedIn, Salesforce, Wikidata and PlayHQ instead.

**Sources:** [PlayHQ: Find My Profiles / Claiming Profiles](https://support.playhq.com/hc/en-us/articles/23951602908828-Find-My-Profiles-Claiming-Profiles) · [LinkedIn Help: merging duplicate accounts](https://www.linkedin.com/help/learning/answer/1275) · [Salesforce Trailhead: Duplicate Management](https://trailhead.salesforce.com/content/learn/modules/sales_admin_duplicate_management/sales_admin_duplicate_management_unit_2) · [CricHeroes blog: data migration](https://blog.cricheroes.com/?p=4752)

---

### 1.7 Can a player have more than one position, and who sets position and captain for each match?

**Answer:**
- **Profile:** a player picks one **primary position** and any number of **secondary positions**. These are preferences shown on the profile.
- **Match:** each lineup entry has **one starting position** for that match. Positions can change during a match, so record changes as events if needed.
- **Captain** is a separate yes/no flag on the lineup entry, with exactly **one** captain per team per match. The captaincy can be handed to another player during the match as a `captain_change` event.
- **Who sets them:** the team admin or captain, or the match scorer if no team admin is present. Players can't change their own match position after kick-off.

Positions in v1: **GK, DEF, MID, FWD**. Detailed positions such as CB, LB, CDM and ST can come later as an optional sub-role.

> Store the position **per match** in `match_lineup`, not only on the profile. The role-aware ranking system in section 9 depends on it.

---

### 1.8 Which profile details should be public, visible only to the team, or private?

| Field | Default | Can the player change it? |
|---|---|---|
| Name, photo | Public | Yes |
| Positions, preferred foot, shirt number | Public | Yes |
| Match history, stats, badges, rankings | Public | No. Football record stays public (that's the product) |
| City/area | Public (city level only) | Can hide |
| Teams they belong to | Public | Yes for private teams |
| "Looking for a team" | Public when switched on | Yes |
| Age / date of birth | **Private**. Show only the age group (U14, U17, Open) | Can share the age group |
| Phone number | **Private**. Never shown | Team admins see a masked number (98XXXXXX12) |
| Email | **Private** | — |
| Exact location | **Never stored** for players | — |

**Players under 18: visible so they can grow, with their location always protected.**

Young players need to be **found** by coaches, academies and new teams, so hiding them would stop their growth. Under-18 players therefore get the **same public football profile as everyone else**:

| | Under-18 player |
|---|---|
| Public profile, stats, rating, badges (9.5) | ✅ Public, same as adults |
| Appears in public search and leaderboards | ✅ Yes |
| Coaches can find and scout them | ✅ Yes |
| Age group shown (U13, U15, U17) | ✅ Yes (date of birth stays private, like for adults) |
| **Location** | ❌ **Never shown. Not even the city.** Coaches can still see the area from the teams and tournaments the player plays in. |
| Exact location / home address | ❌ Never collected (same as adults) |

**One legal requirement we can't remove:** India's **DPDP Act 2023** (and the DPDP Rules) says that for anyone under 18, the app must get **verifiable consent from a parent once, at sign-up**. Keep it as light as possible:
- At sign-up, the player enters a parent's phone number → the parent gets an OTP/link → taps **"I agree"** → done.
- After that, **the player runs their own account**. The parent doesn't manage the profile and doesn't approve each match.
- The same law also says **no targeted ads and no behavioural tracking** for under-18 users, so turn those off for them.
- ⚠️ Have a lawyer check this before launch. It's a legal duty, not a product choice.

---

## 2. Teams and Match Setup

### 2.1 What information is needed to find nearby teams, and should location be approximate?

**Answer: yes, always approximate.**

- A team stores a **home area** (city, locality) and the **home ground** (a public place such as a turf or park, which can be exact).
- A player's own location is **never stored**. For "near me", the app uses the phone's GPS **only for that one search** and doesn't save it.
- Search by distance: "within 5 / 10 / 25 km". Show the distance rounded ("about 4 km"), not the exact distance.
- Filters: format (5-a-side, 7-a-side, 11-a-side), age group, level, public/private, "looking for players".

Technical note: use **geohash** or PostGIS for radius searches.

---

### 2.2 How should joining a public team differ from requesting to join a private team?

| | Public team | Private team |
|---|---|---|
| Visible in search | Yes | Name and area only (or hidden entirely, if the team chooses) |
| Roster and stats visible | Yes | Members only |
| How to join | Tap **Join** → becomes a member immediately (the admin can remove them) | Tap **Request to join** → the admin approves or rejects |
| Invite link | Yes | Yes. An invite link skips the request step |

Tip: offer a third setting, **"Public, approval required"**. Many teams want to be found but still want to choose who joins.

---

### 2.3 Should players contact teams through in-app messaging, a join request, or both?

**Answer for v1: a join request with a short message. No open chat.**

- The request carries a 200-character note ("Left back, free weekends, 5 years of experience").
- The admin can **Accept**, **Decline** or **Reply once**.
- Full in-app chat comes later. Chat brings moderation, spam, abuse reports and child-safety work that v1 should avoid.
- Never show the team's phone number publicly. Contact starts in the app.

---

### 2.4 When starting a match with existing teams, who selects the teams and confirms lineups?

**Answer:**
- The **match creator** (organizer or scorer) picks both teams.
- If the creator is an admin of only **one** team, the **other team's admin gets a notification** and can confirm their own lineup. If they don't respond before kick-off, the creator can enter the opponent's lineup, but the match starts at a lower verification level (see section 8).
- Each team's admin/captain confirms **their own** lineup: the starting XI, substitutes, captain and goalkeeper.

---

### 2.5 What are the minimum details needed to create a match with manually entered players?

**Required:**
- Two team names (an existing team, or a temporary team with a typed name)
- **Format**: players per side, half length, whether to use extra time/penalties if level
- **Date and start time** (default: now)
- **Location**: a ground from the list, or a typed name
- At least the **minimum player count per side**. That's 7 for 11-a-side under Law 3; for small-sided games, let the organizer decide.

**Optional:** shirt numbers, positions, captain, referee name, tournament link.

Aim to go from opening the app to kick-off in **under 60 seconds**. CricHeroes's quick match-creation flow is a big reason it spread.

---

## 3. Football Match Events

### 3.1 Which foul and free-kick details should be recorded?

**Answer: use one event structure for every event type. Each type has its own required and optional fields.**

Common fields for every event:
```
event_id, match_id, sequence_no, type, team_id,
period (1H / 2H / ET1 / ET2 / PSO),
match_minute (e.g. 45+2), wall_clock_time,
player_id, secondary_player_id, details{}, entered_by, created_at
```

**Fouls and free kicks:**

| Field | Required in v1? | Notes |
|---|---|---|
| Fouling player | Yes, if known | `player_id` |
| Fouled player | Optional | `secondary_player_id` |
| Minute | Yes | Filled in automatically from the match clock |
| Free-kick type | Optional | **Direct** / **Indirect** (Law 13) |
| Area | Optional | Own half / opponent's half / inside the box (inside the box → becomes a penalty event) |
| Outcome | Optional | Goal / shot on target / saved / cleared / no outcome |
| Card shown | Optional | Creates a linked card event |

**Keep v1 quick:** the scorer taps **Foul** → picks a player → done. Everything else is optional. If entering an event takes too long, scorers won't record it.

---

### 3.2 Who should enter or confirm these events during a match?

**Answer:**
- **One main scorer per match.** One person has write access at a time to avoid conflicting edits. This can be handed over ("Transfer scoring to…").
- **Optional second scorer** from the other team, who can **confirm or dispute** events but not create them. This doubles as verification (section 8).
- If a **referee** is registered, they can confirm the final result. Their confirmation counts for the most.
- After full time, both team admins get a **24-hour window** to dispute events. After that, the record is locked.

> **CricHeroes reference:** one scorer per match, with "transfer scoring" to another device.

---

### 3.3 Should cards and penalties be recorded in the same event system?

**Answer: yes. Everything goes in one event table.** v1 event types:

| Group | Event types |
|---|---|
| Match flow | `kick_off`, `half_time`, `full_time`, `period_start`, `period_end`, `stoppage_added` |
| Scoring | `goal` (details: assist_player, body_part, `own_goal`, `penalty`), `shot` (later) |
| Discipline | `foul`, `yellow_card`, `second_yellow`, `red_card` (with reason) |
| Set pieces | `free_kick`, `penalty_awarded`, `penalty_scored`, `penalty_missed`, `corner` (later) |
| Players | `substitution` (off, on), `injury`, `captain_change` |
| Shootout | `shootout_kick` (scored/missed, order). **Kept separate** because shootout goals don't count as goals in stats |

Linked events: one action can create several events. For example, a foul in the box → `foul` + `penalty_awarded` + `yellow_card` + `penalty_scored` (+ `goal`). They're tied together with a `parent_event_id`.

---

## 4. Organizations

### 4.1 How should organization profiles be verified?

**Answer: use levels, like a blue tick.**

| Level | Meaning | How it's earned |
|---|---|---|
| Unverified | Anyone can create one | Sign up |
| **Basic verified** | A real, active organization | Official email domain or official social account, plus a phone call or video check |
| **Officially verified** | A registered club, academy or association | Registration documents reviewed by your team |
| **Partner** | Your platform's official partner (e.g. a district FA) | A signed agreement |

Verified organizations can verify their **own tournaments' matches** automatically. That's the main reason to verify them.

### 4.2 Which documents are needed?

- **Club/academy:** registration certificate (society, trust or company), a contact person's ID, address, logo, and the official email or social account.
- **Association:** affiliation proof, such as a letter from the state FA or AIFF.
- **Turf/ground owner (later):** proof of business, such as GST or a trade licence.

Store documents **privately** in an encrypted bucket that only reviewers can access. Delete them after review, or keep them for a fixed period stated in your privacy policy.

---

## 5. Website Architecture

### 5.1 Which website sections are public, and which need sign-in?

| Section | Public (no login) | Login needed |
|---|---|---|
| Home, live matches, match pages, scorecards | ✅ | — |
| Public player, team and tournament pages, leaderboards | ✅ | — |
| Organizations, guides, blog, rules, FAQ | ✅ | — |
| Follow, cheer, join a team, request to join | — | ✅ |
| My profile, privacy settings, my teams | — | ✅ |
| Team management, coach tools, notifications | — | ✅ + team admin role |
| Organization dashboard, tournament admin | — | ✅ + org role |

**Why so much is public:** public match and player pages are how people find the site through Google search. CricHeroes has 50M+ player pages and 27M+ match pages in its sitemaps (see `research/02`).

---

### 5.2 Which sections of the cricket site are useful for football?

| CricHeroes section | Football version | Priority |
|---|---|---|
| Live matches | Live matches | v1 |
| Match centre (summary, scorecard, commentary) | Match centre (timeline, lineups, stats) | v1 |
| Player profile | Player profile | v1 |
| Team profile | Team profile | v1 |
| Tournaments + points table | Tournaments + league table + knockout bracket | v1.5 |
| Leaderboards | Leaderboards (top scorers, assists, clean sheets) | v1.5 |
| Community: grounds, umpires, scorers, coaches, academies, shops | Turfs/grounds, **referees**, scorers, coaches, academies | v2 |
| Looking for (player/team/opponent) | Same: "Player needed", "Team needed", "Opponent needed" | v2 |
| Store, ticker, streaming, Capture | Skip (out of scope) | — |
| Blog | Guides + rules explained | v1.5 |

---

### 5.3 What should each page let each user type understand or do?

| Page | Visitor | Player | Coach/Team admin |
|---|---|---|---|
| Home | See live and recent local matches, understand the product | Shortcut to their matches and teams | Shortcut to team tasks |
| Match page | Follow the score and timeline | Cheer, see their own stats | Confirm or dispute events |
| Player profile | See the career record | Edit their profile and privacy | — |
| Team page | See results, squad and stats | Join or request to join | Manage roster, notify players |
| Tournament page | Table, fixtures, top scorers | Follow | Organizer: create fixtures |
| Leaderboards | See the best local players | Check their own rank | Scout players |

---

### 5.4 Which features belong on the mobile app vs the website?

Because we're building an **offline-first PWA** (see 10.5), the "app" and the "website" are the **same code**. The difference is how they're used: the PWA is **installed on the phone** (works offline and is used for scoring), while the **website on a laptop** is better for big-screen admin work. Some features are still limited to one of the two:

| Feature | Installed PWA (phone) | Website (desktop browser) |
|---|---|---|
| **Live scoring/recording a match** | ✅ (main tool, works offline) | ❌ in v1 (needs to be installed for reliable offline use) |
| Viewing matches, profiles, tables | ✅ | ✅ |
| Profile editing, privacy | ✅ | ✅ |
| Team management, notifications | ✅ | ✅ |
| Tournament admin (fixtures, bulk setup) | Basic | ✅ (big screens suit admin work) |
| Organization verification upload | — | ✅ |
| Voice entry | ✅ only | — |

> **CricHeroes reference:** for years the website was view-only and all scoring happened in the app. That's a good model for v1.

---

### 5.5 Should the blog be in the beta? What URL slug rules should it follow?

**Answer: not in the beta. Add it in v1.5.** A few static guide pages (rules, how to score) are enough at the start.

Slug rules:
- Format: `/blog/<slug>`, lowercase, hyphens only, ASCII, at most about 60 characters, with no dates or stop words.
- Example: "How to Organize a 7-a-side Tournament" → `/blog/organize-7-a-side-tournament`
- Store `article_id` as the real key. Keep a `slug_history` table.
- **If the title changes, the slug can change too, but every old slug must 301-redirect** to the new one. Never break an old link.
- Set the canonical URL (`<link rel="canonical">`) to the current slug.

Use the same rules for players, teams and matches: `/player/<id>/<name-slug>`, as CricHeroes does. The **ID** is what the server looks up, so a name change only changes the slug part and old links still work.

---

## 6. Automated Football Statistics

### 6.1 Which stats should be calculated automatically, and which events are needed?

| Stat | Needs these events | v1? |
|---|---|---|
| Result (W/D/L), goals for/against, goal difference | `goal` (+ `own_goal`) | ✅ |
| Points, league table | Result + competition rules | ✅ |
| Appearances, starts, sub appearances | Lineup + `substitution` | ✅ |
| **Minutes played** | Lineup + `substitution` + `kick_off` / `period_end` times | ✅ (needed for fair rankings) |
| Goals, assists | `goal` with `assist_player` | ✅ |
| Yellow/red cards, suspensions | Card events | ✅ |
| Clean sheets (GK/DEF) | Goals conceded while the player was on the pitch | ✅ |
| Goals per 90 minutes | Goals + minutes | ✅ |
| Penalties scored/missed | Penalty events | ✅ |
| Shots, shots on target, saves | `shot` events | ⏳ v2 (scorers rarely record these) |
| Possession, passes, tackles | Need video/AI or a dedicated analyst | ❌ later |

**Rule:** only show a stat if the events behind it were actually recorded. If shots weren't tracked, show "—", **never 0**.

---

### 6.2 Which rules decide points, standings, extra time and penalties for different formats?

Store the rules as a **competition config** attached to each match or tournament:

```json
{
  "players_per_side": 7,
  "half_length_min": 25,
  "points": { "win": 3, "draw": 1, "loss": 0 },
  "if_draw": "draw | extra_time_then_penalties | penalties",
  "extra_time": { "halves": 2, "length_min": 15 },
  "tiebreakers": ["points", "goal_difference", "goals_for", "head_to_head", "fair_play"],
  "rolling_subs": true,
  "max_subs": null,
  "yellow_cards_for_suspension": 3
}
```

Key rules:
- **League:** 3 points for a win, 1 for a draw, 0 for a loss (the global standard). Tiebreaker order is set per tournament.
- **Knockout:** if level after normal time → extra time (2 × 15 min in 11-a-side; shorter for small-sided) → penalty shootout (Law 10).
- **Penalty shootout goals are not goals.** They don't count toward the player's goals or the team's goals for/against. The match is recorded as a draw with "won on penalties".
- **Extra-time goals do count** toward stats.
- **Own goals** count for the opposing team. They aren't credited to any player as a goal.
- Small-sided formats (5- and 7-a-side) often use rolling substitutions, so minutes played must be tracked through substitution events.

Save each formula with a version number (`stats_v1`, `stats_v2`) so every stat can be recalculated when rules change.

---

### 6.3 Should stats from unverified matches be labeled or excluded?

**Answer: count them in the player's personal stats, but label them. Exclude them from rankings and rewards.** See the table in 7.3.

---

### 6.4 Which stats and leaderboards are needed for the first release?

**v1:** match results, league table, and per-player appearances, goals, assists, cards, clean sheets and minutes.
**v1 leaderboards:** top scorers, top assists, most clean sheets (GK). Each can be filtered by **city + format + season**.
**Later:** a player rating score (section 10), shots and saves, a team strength rating, and AI insights.

---

## 7. First-Version Feature Scope

### 7.1 Which of the ten launch features are essential for v1?

| # | Feature | v1 (MVP) | v1.5 | v2 |
|---|---|---|---|---|
| 1 | Event-by-event scoring | ✅ **core** | | |
| 2 | Add your team | ✅ **core** | | |
| 3 | Live scores (in the app and website) | ✅ **core** | | |
| 10 | Football profile | ✅ **core** | | |
| 4 | Analyse (basic stats) | ✅ basic | Full | |
| 6 | Player recognition | ✅ Player of the Match | Badges | AI POTM |
| 9 | Share match info | ✅ share link | Shareable image cards | |
| 7 | Follow teams/players | | ✅ | |
| 8 | Leaderboards | | ✅ | |
| 5 | Arrange a match / find opponents | | | ✅ (needs safety work) |

**The core loop to get right first:** create a match → record events → viewers watch live → the match ends → profiles and stats update automatically → people share it. Everything else is built on top of this loop.

---

### 7.2 Should match links be shareable outside the app? (reworded)

**Answer: yes. Public match links that open in any browser are the most important growth channel.**

- Sharing a match on WhatsApp brings new users: a viewer opens the link, sees their friend's name, and installs the app.
- The link opens the **website match page** (works without installing anything), with a "Get the app" button.
- Privacy holds because the page only shows **public fields** (see 1.8). Matches involving private youth teams can be set to **unlisted**, so only people with the link can see them.

> **CricHeroes reference:** public share links, Google-indexed match pages and share-image cards are central to how CricHeroes grew (see `research/01`, the SEO section).

---

### 7.3 How should Player of the Match be decided?

**Answer: a combination, in this order:**
1. **The system suggests** the top 3 players based on match stats (goals, assists, clean sheet, a winning goal).
2. **The organizer or scorer chooses** one of the three, or anyone else.
3. **Later (v2):** players and viewers vote, weighted. Players can't vote for themselves or their own team.

Always show **why** ("2 goals, 1 assist"). Recognition only feels fair when the reason is visible.

---

### 7.4 Which discovery and challenge actions are safe to allow?

**Safe in v1:** search for teams by area, view public team pages, send a join request with a note, follow.
**v2, with safeguards:** "Challenge this team".
- Only **team admins aged 18+** can send or accept challenges.
- Challenges only go to **public teams** that have switched on "open to challenges".
- No exact location or contact details are shared until both sides accept.
- Block and report buttons are available everywhere.
- Rate limits stop spam (for example, at most 5 challenges a day).
- Youth teams are excluded from open challenges.

---

## 8. Match Verification

### 8.1 Who can verify a match?

Use **verification levels**. A match moves up as it gets more confirmation:

| Level | Name | How it's reached |
|---|---|---|
| 0 | Unverified | Recorded by one person |
| 1 | **Both teams confirmed** | The other team's admin confirms the final score (or doesn't dispute it within 24h after being notified) |
| 2 | **Officiated** | A registered referee confirmed it |
| 3 | **Official** | Part of a tournament run by a verified organization |

---

### 8.2 What evidence counts, and how are disputes and fake matches handled?

**Automatic signals that a match is real:**
- The scorer's device was at the ground (a GPS check at kick-off, stored only as yes/no, not the coordinates)
- Events were entered **live** over time (a real match produces events spread across ~60–90 minutes; a fake one is typed in within 2 minutes)
- The two teams are different, with mostly different players
- Optional: a team photo or short video at full time

**Red flags (send the match for review automatically):**
- One player scoring 10+ goals
- The same people creating many matches between their own teams
- A match finished faster than its format allows
- Scores that look impossible for the format

**Disputes:** either team admin taps **Dispute** → explains which events are wrong → the scorer can edit → if it's still disputed, the match is **frozen at Level 0** (it doesn't count toward rankings). In v1, your team reviews these manually.

---

### 8.3 Should unverified data count toward rankings, lifetime stats or rewards?

| Use | Level 0 (unverified) | Level 1+ |
|---|---|---|
| Match page, live view | ✅ | ✅ |
| Player's personal career stats | ✅ with a label: "includes unverified matches" | ✅ |
| Leaderboards / rankings | ❌ | ✅ |
| Milestone badges / rewards | ❌ | ✅ |
| Official tournament records | ❌ | Level 3 only |

---

## 9. Player Scoring and Rankings

### 9.1 Which actions should affect a player's score, and by how much?

**Answer: a simple, open points system for v1, with different values by role.** Here's a starting version to test and tune:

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

**Why defenders get more for a goal:** it's rarer for them, and the table rewards different kinds of contribution, not only scoring. That's what the notes asked for.

**Rating (what's shown):** points **per 90 minutes**, averaged over the player's last N verified matches. Publish the full formula on a help page.

---

### 9.2 Should rankings be separated by role, format, age group or level?

**Answer: yes. The ranking key is:**
```
role × format × age group × area × season
e.g. "Goalkeepers · 7-a-side · Open · Pune · 2027"
```
- **Role:** always split. Goalkeepers and forwards can't be compared.
- **Format:** always split. A 5-a-side goal is not worth the same as an 11-a-side goal.
- **Age group:** split (U13, U15, U17, Open, Veterans).
- **Area:** city by default, with state and national views on top.
- **Level:** add later, once tournaments have levels.

---

### 9.3 How should players be compared across matches of different lengths, teams or levels?

1. **Length → normalize per 90 minutes.** This is why minutes played must be tracked. Require a minimum (e.g. 270 verified minutes) before a player shows up in rankings.
2. **Strength of opponents → v2.** Give each team an **Elo-style rating** that rises or falls after each result. Points earned against stronger teams are multiplied by up to about 1.3×, and points against much weaker teams count less. This also cuts down on farming points by beating weak teams.
3. **Small samples → shrinkage.** A player with 2 matches shouldn't top the table above a player with 40. Blend their rating with the average until they've played enough (a "Bayesian average").
4. **Recency:** weight recent matches more (for example, a 12-month rolling window).

---

### 9.4 Which milestones earn rewards, and at what thresholds?

Only **verified (Level 1+)** matches count:

| Badge family | Thresholds |
|---|---|
| Appearances | 1 (Debut), 10, 25, 50, 100, 250 |
| Goals | 1 (First Goal), 10, 25, 50, 100 |
| Assists | 10, 25, 50 |
| Clean sheets (GK/DEF) | 5, 15, 30 |
| Single-match feats | Hat-trick, Brace + Assist, Clean sheet + Goal (DEF) |
| Recognition | First Player of the Match, 5× / 10× POTM |
| Fair play | 25 matches without a card |
| Team | First win, unbeaten in 5, tournament winner |

Anti-abuse: single-match feats (such as a hat-trick) need **Level 1 or higher** and aren't awarded if the match has been flagged.

---

### 9.5 How do we build a rating a coach can trust, like LeetCode or Codeforces? (new)

**Goal:** a coach who has never met a player opens their profile and, within 30 seconds, can decide: *"This player really knows football. Let's invite them to trials."* That only works if the number **can't be faked** and is **easy to read**.

#### What LeetCode and Codeforces do, and how we copy it

| Codeforces / LeetCode | Why it works | Our football version |
|---|---|---|
| **Rating that goes up or down after every contest** (Elo-style) | One number that shows current skill | **Player Rating** that changes after every **verified** match |
| **Beating strong people gives more points** | Can't climb by beating beginners | Good performance against **higher-rated teams** gives more points |
| **Colour tiers / titles** (Newbie → Pupil → Expert → Master → Grandmaster) | Understood at a glance | **Football tiers** (table below) |
| **Rating graph over time** | Shows progress and consistency | **Rating history graph** on the profile |
| **Provisional rating** for new accounts (first few contests) | One lucky contest doesn't make someone a "Master" | **Provisional** for the first **5 verified matches** (shown with a "?" mark) |
| **Top % / percentile** (LeetCode: "Top 5%") | Easy to compare | "**Top 8% of 7-a-side midfielders in Pune**" |
| **Contests are run by the platform**, so results are trusted | No fake results | Only **verified + player-confirmed** matches count (1.2, section 8) |
| **Plagiarism checks / cheaters' results are cancelled** | Protects trust | **Fake-match detection**; ratings from fake matches are cancelled (8.2) |
| **Public profile with full history** | Anyone can check the record | Every rated match is **linked and openable** from the profile |

#### Football tiers (first draft; tune later)

| Tier | Rating | Colour |
|---|---|---|
| **Rookie** | below 1200 | Grey |
| **Amateur** | 1200–1399 | Green |
| **Club** | 1400–1599 | Cyan |
| **Semi-Pro** | 1600–1799 | Blue |
| **Elite** | 1800–1999 | Purple |
| **Star** | 2000–2199 | Orange |
| **Legend** | 2200+ | Red |

New players start at **1400** (provisional). Like Codeforces, the rating is split by **format** and **position** (9.2). A player has a separate rating for "7-a-side MID" and "11-a-side DEF". Their **main rating** is the one with the most verified matches.

#### How the rating changes after a match (simple Elo-style formula)

```
1. Performance score   = points from the role table (9.1), per 90 minutes
2. Expected score      = what a player of this rating would usually score
                         against an opponent of that strength
3. Rating change       = K × (Performance − Expected), capped at ±50 per match
   K = 40 for provisional players (first 5 matches), then 20
```
- Playing **well against a strong team** → big gain. Playing **badly against a weak team** → loss.
- The **team result** is part of the performance score (+2 win, +1 draw), so team players who don't score are still rewarded.
- **Later (v2):** switch to **Glicko-2**, which also stores a **confidence value** for each rating. That makes "provisional" a proper calculation.

#### What the coach sees: the Scouting Card

```
┌──────────────────────────────────────────────────────────┐
│  Rahul Kumar  ·  MID (also FWD)  ·  U19  ·  Right foot   │
│  ● ELITE  1874  (7-a-side MID)  · Top 6% in Pune         │
│  📈 Rating graph — last 12 months                          │
│                                                          │
│  Verified matches: 48  (92% of all matches verified)     │
│  Referee-officiated: 11  ·  Tournament matches: 19       │
│  Distinct opponents: 31   ← played many different teams  │
│                                                          │
│  Per 90: 0.6 goals · 0.5 assists · Player of Match: 7×   │
│  Discipline: 3 yellow, 0 red  ·  Fair-play: ✅            │
│  Recent form (last 5): ▲ W W D W L                       │
│  Badges: 50 Apps · 25 Goals · Hat-trick                  │
│                                                          │
│  [See all 48 matches]   [Invite to trial]                │
└──────────────────────────────────────────────────────────┘
```

**Trust indicators are as important as the rating.** A coach should look at:
- **% verified**: how much of the record is verified (section 8).
- **Referee-officiated / tournament matches**: the highest-trust matches (Level 2–3).
- **Distinct opponents**: 30 different teams is much more convincing than 30 matches against the same friends.
- **Every match is clickable**, so the coach can check any result.

#### Anti-cheating (the rating is only valuable if it can't be gamed)

| Trick | How we stop it |
|---|---|
| Fake matches between friends | Only Level 1+ verified **and** player-confirmed matches count (1.2, 8) |
| Playing the same weak team again and again | **Diminishing returns:** after 3 matches against the same team in 90 days, those matches give **half** the rating change, then zero |
| A small group always playing each other ("rating farm") | A **network check** flags groups that only play among themselves, and their ratings are frozen for review |
| Adding a top scorer to a match they didn't play | The player must confirm, and the other team can dispute (1.2, 8) |
| Rating hidden by not playing | The rating stays, but a **"last active"** date is shown so coaches know how recent it is |
| One huge match | Rating change capped at **±50 per match** |

#### Later (v2+): coach endorsements
Verified coaches (organization Level 2+, see section 4) can write a short **endorsement** ("Excellent work rate, strong left foot"). Shown separately from the rating. **Only coaches who actually coached or played against the player** can endorse them, which is checked from match records.

---

## 10. Live Match Updates (formerly "Live Streaming")

> Reworded: "streaming" usually means video. These questions are about **live match data**.

### 10.1 Who can update the score, and should updates be reviewed before they appear?

**Answer: only the current scorer can update it, and updates appear immediately with no review.** People expect live scores to be instant.
- Mistakes are fixed with **Undo** or **Edit**, and the correction is broadcast to viewers.
- Every edit is saved in the **audit log** (who, what, when, old value and new value).
- Review happens **after** the match through the dispute window (section 8), not before each update.

**Technical:**
- The phone sends each event with an `event_id` (a UUID made on the phone) and a `sequence_no`.
- The server ignores duplicates (same `event_id`) and puts events in `sequence_no` order. That handles bad networks and retries.
- Offline: events are saved in a queue on the phone and sent when the network returns.
- Viewers receive updates through **WebSockets or Server-Sent Events**. Fall back to polling every 10 seconds if those fail.

> **CricHeroes reference:** CricHeroes's "Match ticker" and live scores also work this way: the scorer's app sends ball-by-ball events and viewers see them almost instantly.

---

### 10.2 What match timing should be recorded?

| Field | Why |
|---|---|
| `scheduled_start` | Fixtures, reminders |
| `actual_kickoff` | Starting point for the match clock |
| Every `period_start` / `period_end` (1H, 2H, ET1, ET2) | Accurate minute stamps, half-time breaks |
| `stoppage_added` per period | Shows "45+2'" correctly |
| `full_time` | Total duration, the match is finished |
| Each event's `match_minute` **and** `wall_clock_time` | The minute is for display. The wall-clock time is for auditing and spotting fake matches |
| Timezone | Store everything in UTC and show it in the viewer's local time |

---

### 10.3 Should voice entry apply an update immediately or ask first?

**Answer: always ask first in v1.** A wrong goal broadcast to everyone is worse than one extra tap.

Flow:
1. The scorer holds the mic button and says: *"Goal, number nine, assist number seven."*
2. The app shows a card: **⚽ GOAL, #9 Rahul K, assist #7 Aman S, 34'** with **Confirm** and **Edit** buttons.
3. One tap confirms it.
4. Later, after accuracy is proven: an optional "auto-confirm when confidence is above 95%" mode, with a 5-second undo.

Recognizing **shirt numbers** is much more reliable than recognizing names, which is another reason to record shirt numbers in lineups (see 1.2).

---

### 10.4 Should audio be processed on the device or sent to a server?

**Answer: on the device first.**

| | On the device | Cloud |
|---|---|---|
| Works offline (at the ground) | ✅ | ❌ |
| Privacy (no audio leaves the phone) | ✅ | ❌ needs consent |
| Cost | Free | Paid per minute |
| Accuracy for names/accents | Lower | Higher |

**v1 approach (for a PWA):**
- ⚠️ **A PWA runs in the browser, so it can't use the phone's native speech APIs.** The browser's own **Web Speech API** usually sends the audio to Google's servers in Chrome and has limited support in Safari, so it **isn't offline and isn't private**.
- So run a **small speech model inside the browser itself** (WebAssembly), which works offline:
  - **Vosk (browser version):** small (~40 MB), works offline, and can be **limited to our football vocabulary** (a fixed grammar), which makes it very accurate for commands like "goal number nine".
  - Or a tiny **Whisper** model (via whisper.cpp or Transformers.js): more flexible, but larger and slower on cheap phones.
- Download the model **once**, cache it, and only if the scorer turns on voice entry.
- Turn the text into an event with **simple rules + a small football vocabulary** ("goal", "yellow", "foul", "sub", numbers) and **fuzzy matching against the match's lineup**. You don't need a large AI model for this.
- If in-browser speech is too slow on low-end phones, a **native wrapper** (see 10.5) can use the phone's native on-device speech recognition later (Android `SpeechRecognizer`, iOS `SFSpeechRecognizer`).
- **Never store audio.** Only the confirmed event is saved.
- Later: an optional cloud model for better accuracy with names and accents, but only after the user opts in.

> **CricHeroes reference:** in 2025 CricHeroes added on-device AI commentary (see `research/04`). That shows on-device AI is now a realistic choice for a sports app.

---

### 10.5 How do we build an offline-first PWA where data is never lost or silently deleted? (new)

**Answer: an installable Progressive Web App that saves everything on the phone first, plus an append-only data model where nothing is ever overwritten or removed.**

#### Part 1 — Offline-first PWA

A **PWA** is a website that can be **installed on the home screen** and works like an app, **including offline**. One codebase serves the phone app and the website.

| Piece | What it does |
|---|---|
| **Web App Manifest** | Makes the site installable (icon, name, full-screen) |
| **Service Worker** | Caches the app shell (HTML, JS, CSS, icons), so the app **opens with no internet** |
| **IndexedDB** (in the browser) | Local database on the phone. **Every event is saved here first**, before any network request |
| **Outbox queue** | List of events not sent yet. Sent automatically when the network returns |
| **Background Sync API** | Sends the outbox even if the app is closed (**Chrome/Android only**) |
| **Sync on open** | On iPhone (Safari has no Background Sync), sync runs whenever the app is opened or comes back online |
| `navigator.storage.persist()` | Asks the browser **not to clear** our local data when storage is low |

**How scoring works offline:**
```
Scorer taps "Goal #9"
   → saved in IndexedDB immediately (never lost, even if the battery dies)
   → shown on the scorer's screen immediately
   → added to the outbox
   → [network returns] → sent to the server (with event_id + sequence_no)
   → server confirms → marked "synced ✓"
```
- The scorer always sees a sync status: **"✓ All synced"** / **"⏳ 12 events waiting, offline"**.
- Duplicates are safe: the server ignores an `event_id` it already has (10.1).
- **One scorer at a time** (8.2 / `rules.md` SCORE-1), so two offline phones can't create conflicting versions of the same match.

**PWA limitations to know about (and the plan):**

| Limitation | Plan |
|---|---|
| **iPhone (Safari)** may clear a website's stored data if it isn't used for a while | Ask scorers to **install** the PWA to the home screen (installed web apps are treated better), and **sync as soon as the network is back**. The phone is a temporary store; the server is the permanent one |
| No Background Sync on iPhone | Sync on open + a reminder: "Open the app once you have network" |
| Push notifications on iPhone only work for **installed** PWAs (iOS 16.4+) | Ask users to install it; needed for the "Did you play this match?" confirmation (1.2) |
| Native speech recognition isn't available (10.4) | Use an in-browser model |
| App Store / Play Store presence | Later, publish the same PWA as a store app (**Trusted Web Activity** on Android, **Capacitor** wrapper on iOS) without rewriting it |

#### Part 2 — Data is never deleted or changed silently

**Rule: we never UPDATE or DELETE a row. We only ADD new rows.** This is called an **append-only, event-sourced** design. Banks use it for transactions, and git uses it for code history.

| User action | What actually happens in the database |
|---|---|
| Add a goal | **New** `goal` event |
| **Edit** the goal (wrong scorer) | **New** `correction` event: "event E-123 replaced by E-456: scorer #9 → #7", with **who, when and why**. E-123 stays in the history |
| **Delete** the goal (it was a mistake) | **New** `void` event: "event E-123 cancelled by X at 19:42, reason: 'wrong team'". E-123 stays in the history, marked as cancelled |
| Edit a profile field | **New** row in the profile history (old value → new value) |
| Merge players | **Redirect** record, never a deletion (1.6) |

**Who can edit or delete what:**
- **During the match:** only the current scorer.
- **During the 24-hour dispute window:** the scorer, after a dispute is raised by a team admin.
- **After the match is locked:** only support, with a written reason.
- **Nothing happens automatically.** No background job or cleanup script ever removes match data.

**What users see:**
- The match page shows the **current state** (after corrections).
- A **"History"** button shows every change: *"34' Goal by #9 → changed to #7 by Coach Arjun, 19:42, reason: wrong player."* This also builds trust for coaches (9.5).

**Backups:** daily database backups stored in a different region, plus point-in-time recovery. Even a server failure doesn't lose data.

**The one legal exception: account deletion.** The DPDP Act gives users the right to delete their personal data. When a player deletes their account:
- Their **personal data** (name, photo, phone, bio) is erased or anonymized → shown as **"Deleted player"**.
- Their **football events stay**, so other people's match results, scores and stats don't break.
- This is done **only when the player asks**, and it's logged.

---

## 11. New Questions You Should Also Answer Later (new)

- **Scorer handover offline:** if the scorer's phone dies mid-match, how does a second phone take over without network? (Suggestion: a "handover QR code" that the new phone scans from the old one, or wait for network to transfer scoring.)
- **Rating launch:** how many verified matches should exist in a city before the rating and tiers (9.5) are switched on there, so early tiers aren't meaningless?
- **Referees:** should referees have their own profiles and a record of matches they officiated? This also helps verification.
- **Suspensions:** should the app track automatic suspensions (for example, 3 yellows = miss the next match) in tournaments?
- **Data export:** can players download their data, and can they delete their account? (The DPDP Act gives people this right.) If someone deletes their account, what happens to their goals in other people's matches? (Suggestion: anonymize the player as "Deleted player", but keep the events so match results stay correct.)
- **Moderation:** who handles reports of abusive names, photos or fake profiles?
- **Monetization (later):** what would a "PRO" plan offer? CricHeroes's first paid product came 20 months after launch, so this can wait.
- **Tech stack:** which PWA framework (e.g. Next.js or SvelteKit with a service worker), local database library (e.g. Dexie for IndexedDB), backend, real-time layer and database? This belongs in `tech.md` and the handoff document.
