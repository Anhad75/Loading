# Appendix: Public data and URL inventory (cricheroes.com)

> Collected December 2026 from public `robots.txt`, sitemaps and pages. Counts are what the files contained on the collection day.

## 1. robots.txt (summary)

```
User-agent: *  /  Googlebot  /  Mediapartners-Google   → Allow: /
Sitemaps: /sitemap/sitemap.xml, /sitemap/matches.xml, /sitemap/tournaments.xml, /sitemap/players.xml
Disallow (technical paths):
  /redis*            → hints at a Redis layer exposed under that path prefix at some point
  /*/login           /purchase*         /admin/*          /association-admin/*
  /umpires-association/*                /social-integration/*                /static-content/*
  /faq-mobile        /faq-tournament-mobile   (in-app WebView versions of FAQ)
  /the-academy-app/  /booking-manager/        (separate web apps / products)
Disallow (privacy): 5 individual /player-profile/... URLs (takedown requests handled via robots)
```

**Takeaways:** they let Google and the AdSense crawler index everything public. Admin, purchase and WebView-only pages are hidden. Individual profile removals are handled by adding robots rules.

## 2. Sitemap index: 28 child sitemaps

Each child sitemap is either a list of URLs or an index of `.xml.gz` shards (max 50,000 URLs per shard). Every sitemap's `lastmod` was the current date, so they are **regenerated daily**.

| Child sitemap | Shards / URLs (Dec 2026) | Sub-pages per entity | Rough entity estimate* |
|---|---|---|---|
| matches.xml + matches-2.xml | **499 + 338 = 837 shards** (last shard ≈ 3,018 URLs; first = 50,000) | 2 (`summary`, `scorecard`) | ~20 million matches |
| players.xml | **339 shards** (last ≈ 15,210 URLs) | 2 (`stats`, `matches`) | ~8 million indexed players |
| teams.xml | **133 shards** (last ≈ 34,545 URLs) | 3 (`profile`, `members`, `matches`) | ~2 million teams |
| tournaments.xml | **109 shards** (last ≈ 39,870 URLs) | 5 (live, upcoming, past matches, teams, point-table) | ~1 million tournaments |
| organizer-details.xml | 9 shards | 1 | ~0.4 million organiser pages |
| ground-detail.xml | 11 shards | 1 | ~0.5 million grounds |
| grounds.xml | 1 shard, 11,529 URLs | city pages | |
| shops.xml | 1 shard, 32,396 URLs | city pages | |
| associations.xml | 1 shard, 26,752 URLs | | |
| academies.xml | 1 shard, 2,399 URLs | | |
| scorers.xml | 1 shard, 2,945 URLs (city pages) | | |
| umpires.xml | 1 shard, 1,776 URLs (city pages) | | |
| commentators.xml | 1 shard, 759 URLs | | |
| livestreamer.xml | 1 shard, 5,359 URLs | | |
| page-sitemap.xml | 31 static pages | | |
| Others | academies-cities, commentators-details, scorers-details, umpires-details, livestreamer-matches, live-match-cities, tournament-cities, organizers, shop-details, localnews, internationalnews, partnershipnews | | |

\* *Estimate = (shards − 1) × (50,000 ÷ sub-pages per entity) + last shard. Only publicly indexed entities are counted, so these are lower bounds and approximations.*

## 3. URL patterns with real examples

```
/scorecard/27771720/cdpl-16/johnnie-walker-vs-dhurandhars/summary
/scorecard/374348/individual/kalol-strikers-spl3-vs-bank-of-baroda-gandhinagar-region/scorecard
/player-profile/54048415/arjun-vr/stats
/team-profile/12046494/jeet-warrior/members
/tournament/42651/dev-cricket-club-2-2019/matches/upcoming-matches
/cricket-ground-detail/222829/thiruvananthapuram/ace-press-ground
/cricket-academy/1709/coimbatore/sam-sports-academy
/cricket-scorers/1/ahmedabad          /cricket-umpires/2/surat
```
- `individual` = a match not part of any tournament.
- Low IDs (e.g. match 374348, tournament 42651) are from 2017–2019; the newest IDs are in the tens of millions. That fits sequential auto-increment keys.

## 4. Highest IDs observed (scale signal)

| Entity | Highest ID seen in sitemap |
|---|---|
| Player | ~54,048,415 |
| Match | ~27,771,720 |
| Team | ~12,046,494 |

## 5. Public SEO metadata per page type

| Page type | `<title>` template | JSON-LD type |
|---|---|---|
| Home | "Free Cricket Scoring App with League Management & Live Scores" | `Organization` (+ sameAs social links) |
| Player | "{name} Cricket Profile - {tab} \| CricHeroes" | `ProfilePage` in `@graph` |
| Match | "{teamA} vs {teamB} - {tournament} Scorecard \| CricHeroes" | (none seen) |
| Team | "{team} Team Players - CricHeroes" | (none seen) |
| Tournament | "{tournament} - matches - {tab} \| CricHeroes" | `SportsEvent` |

All entity pages: `<meta name="robots" content="index, follow">` + a self-referencing `<link rel="canonical">` per tab.

## 6. Public platform statistics (self-reported, Dec 2026)

| Stat | Value | Page |
|---|---|---|
| Cricketers | 5 Cr+ (50M+) | Home |
| Matches | 2 Cr+ (20M+) | Home |
| Countries | 150+ | Home |
| ICC / BCCI / District associations | 52+ / 23+ / 200+ | /associations |
| Registered scorers | 14K+ | /cricket-scorers |
| Registered streamers | ~190 | /live-stream-cricket-matches |
| Score-ticker themes | 19 | /cricket-score-ticker-overlay |
| App ratings | iOS 4.7 (33K, India); Android ≈4.6–4.75 (≈390K) | App stores / trackers |
| Android installs | ≈29.6M | AppGoblin |

## 7. Product timeline (from the homepage "10 years" section)

| Year | Milestone |
|---|---|
| 2016 | First match scored (17 Oct 2016) |
| 2017 | First association onboarded |
| 2018 | CricHeroes PRO (insights) |
| 2019 | CricHeroes Stream + Score Ticker |
| 2020 | "Looking for" marketplace |
| 2021 | CricHeroes Awards |
| 2022 | 1 crore (10M) users |
| 2023 | CricHeroes Store |
| 2024 | 1 crore (10M) matches |
| 2025 | AI Highlights |
| 2026 | English willow bats (physical products), Capture device, 10-year redesign + dark mode |
