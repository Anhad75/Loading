# Appendix: CricHeroes Web API endpoint map

> Source: endpoint constants found in the public JavaScript bundles served by `next.cricheroes.com` (Next.js website), collected Dec 2026.
> Base URL: `https://api.cricheroes.in` (behind Cloudflare). All paths follow the pattern `/api/v1/<module>/<action>`; a few have a version segment (`/v2/`, `/v5/`).
> Path parameters appear in the code as `{matchId}`, `{playerId}`, `{teamId}`, `{tournamentId}`, `{associationId}` placeholders filled at runtime.
> This is a **map of what the website calls**, for studying the API design. It is not documentation, and the endpoints are private: do not call them in bulk or outside normal browser use.

**Total distinct endpoint paths found: 191 across 30 modules.**

| Module | # endpoints | What it covers |
|---|---|---|
| `association` | 29 | Cricket association (ICC/BCCI/district) pages, zones, player-registration config, association admin |
| `booking` | 24 | Community/marketplace directory: grounds, academies (coaching centres), shops, streamers, scorers, umpires, commentators, cities, contact logs |
| `player` | 16 | Player profile, stats (overall, ball-type-wise), matches, teams, awards, gamification/badges, follow/unfollow, connections |
| `tournament` | 16 | Tournament listing, detail, rounds/groups, standings/points table, teams, heroes, media, sponsors, search, "interested" |
| `league` | 11 | League admin (association side): create league, list leagues, association years |
| `leaderboard` | 9 | Batting/bowling/fielding leaderboards (player and team level), leaderboard export |
| `search` | 9 | Global search, ecosystem search by type (ACADEMY/GROUND/SHOP), near-by-me matches & tournaments, country search |
| `user` | 9 | Authentication: web sign-in, email sign-in, OTP verify/resend, OTPless sign-in, sign-in via app code, profile update |
| `match` | 8 | Match listing and filters, match heroes, officials, media, match types, tournament matches |
| `scorecard` | 8 | Match info (v5), full scorecard (v2), ball-by-ball commentary (v2), mini/summary/upcoming scorecards |
| `other` | 6 | Misc: countries, cities, statistics counters, local news |
| `team` | 5 | Team profile, members, matches, photos, statistics |
| `graph` | 4 | Match analytics charts: over summary (Manhattan/worm), partnerships, type-of-run, how-out |
| `insights` | 4 | CricHeroes PRO plans, PRO page data, Razorpay order creation and transaction update |
| `organizer` | 4 | Tournament organiser directory and city filters |
| `cms` | 3 | CMS content: FAQ, cricket tips, contact-us submissions |
| `filters` | 3 | Generic filter metadata |
| `looking` | 3 | "Looking for" feed (players/teams/grounds/umpires wanted), type list, filters |
| `marketplace` | 3 | Marketplace filters/listings |
| `mvp` | 2 | MVP points: match & tournament player MVP |
| `special` | 2 | Boundary tracker (tournament / team) |
| `support` | 2 | TV dashboard counters |
| `thirdparty` | 2 | Plans for live streaming and score ticker |
| `vas` | 2 | Value-added-service purchases: order id, purchase update |
| `youtube` | 2 | Live-streaming and OBS ticker landing-page data |
| `adconfig` | 1 | Website ad slot configuration |
| `capture` | 1 | CricHeroes Capture (hardware) demo request |
| `media` | 1 | Media upload |
| `promotion` | 1 | Promotions |
| `trackuser` | 1 | Server-side relay of MoEngage events |

## `association` (29)

Cricket association (ICC/BCCI/district) pages, zones, player-registration config, association admin

```
/api/v1/association/check-association-tournament-and-match-active
/api/v1/association/enable-player-registration
/api/v1/association/get-association-album-detail
/api/v1/association/get-association-albums-listing
/api/v1/association/get-association-details-web
/api/v1/association/get-association-documents-by-role
/api/v1/association/get-association-gallery
/api/v1/association/get-association-grounds
/api/v1/association/get-association-list-by-zone
/api/v1/association/get-association-news
/api/v1/association/get-association-players
/api/v1/association/get-association-representative
/api/v1/association/get-association-sponsors
/api/v1/association/get-association-stats
/api/v1/association/get-association-streams
/api/v1/association/get-association-tournament-web
/api/v1/association/get-association-tours
/api/v1/association/get-associations
/api/v1/association/get-child-association-by-id
/api/v1/association/get-news-detail
/api/v1/association/get-registration-config-master
/api/v1/association/get-teams-by-association
/api/v1/association/get-tournament-player-matches-count
/api/v1/association/get-your-app-become-pro-link-config
/api/v1/association/get-your-app-become-pro-order-id
/api/v1/association/get-zone-wise-association-list
/api/v1/association/save-registration-config
/api/v1/association/search-tournaments
/api/v1/association/update-your-app-become-pro-transaction
```

## `booking` (24)

Community/marketplace directory: grounds, academies (coaching centres), shops, streamers, scorers, umpires, commentators, cities, contact logs

```
/api/v1/booking/get-coaching-center-cities
/api/v1/booking/get-coaching-center-data
/api/v1/booking/get-coaching-center-detail
/api/v1/booking/get-cricket-Shops-data
/api/v1/booking/get-cricket-Shops-detail
/api/v1/booking/get-ground-Matches
/api/v1/booking/get-ground-cities
/api/v1/booking/get-ground-detail
/api/v1/booking/get-ground-detail-by-city
/api/v1/booking/get-ground-tournaments
/api/v1/booking/get-live-stream-provider-by-id
/api/v1/booking/get-live-stream-provider-cities
/api/v1/booking/get-live-stream-provider-data
/api/v1/booking/get-other-service-provider-cities
/api/v1/booking/get-other-service-provider-data
/api/v1/booking/get-other-service-provider-detail-by-id
/api/v1/booking/get-services-Matches
/api/v1/booking/get-services-cities
/api/v1/booking/get-services-data
/api/v1/booking/get-services-detail
/api/v1/booking/get-shop-cities
/api/v1/booking/rating/rating-information-by-type
/api/v1/booking/rating/rating-information-detail-by-type
/api/v1/booking/services-contact-log-web
```

## `player` (16)

Player profile, stats (overall, ball-type-wise), matches, teams, awards, gamification/badges, follow/unfollow, connections

```
/api/v1/player/follow-player
/api/v1/player/get-player-award-new
/api/v1/player/get-player-connections/followers
/api/v1/player/get-player-connections/followings
/api/v1/player/get-player-filter-new
/api/v1/player/get-player-gamification
/api/v1/player/get-player-match
/api/v1/player/get-player-match-media
/api/v1/player/get-player-profile-info-web
/api/v1/player/get-player-profile-stats-web
/api/v1/player/get-player-profile-web
/api/v1/player/get-player-stat-ball-type-wise
/api/v1/player/get-player-statistic
/api/v1/player/get-player-team
/api/v1/player/get-player-team-ids
/api/v1/player/unfollow-player
```

## `tournament` (16)

Tournament listing, detail, rounds/groups, standings/points table, teams, heroes, media, sponsors, search, "interested"

```
/api/v1/tournament/get-my-web-tournaments
/api/v1/tournament/get-tournament-detail
/api/v1/tournament/get-tournament-heroes-new
/api/v1/tournament/get-tournament-matches-media
/api/v1/tournament/get-tournament-points-table-matches
/api/v1/tournament/get-tournament-standing
/api/v1/tournament/get-tournament-statistic
/api/v1/tournament/get-tournament-teams-and-players
/api/v1/tournament/get-tournaments
/api/v1/tournament/get-tournaments-filter
/api/v1/tournament/search-tournament
/api/v1/tournament/search-tournament-web
/api/v1/tournament/set-tournament-as-interested
/api/v1/tournament/sponsor/get-tournament-sponsor-data-by-tournament-id
/api/v1/tournament/tournament-groups-by-round-id
/api/v1/tournament/tournament-rounds
```

## `league` (11)

League admin (association side): create league, list leagues, association years

```
/api/v1/league/admin/create-league
/api/v1/league/admin/edit-league
/api/v1/league/admin/get-association-years
/api/v1/league/admin/get-cities-by-country-id
/api/v1/league/admin/get-league-details-by-association-id
/api/v1/league/admin/get-league-details-by-short-url
/api/v1/league/admin/get-my-leagues
/api/v1/league/get-league-club-detail
/api/v1/league/get-league-club-list
/api/v1/league/get-league-club-member-list
/api/v1/league/get-league-club-team-list
```

## `leaderboard` (9)

Batting/bowling/fielding leaderboards (player and team level), leaderboard export

```
/api/v1/leaderboard/export-match-leaderboard
/api/v1/leaderboard/export-tournament-leaderboard
/api/v1/leaderboard/get-batting-leaderboard
/api/v1/leaderboard/get-bowling-leaderboard
/api/v1/leaderboard/get-fielding-leaderboard
/api/v1/leaderboard/get-player-leaderboard-matches
/api/v1/leaderboard/get-team-batting-leaderboard
/api/v1/leaderboard/get-team-bowling-leaderboard
/api/v1/leaderboard/get-team-fielding-leaderboard
```

## `search` (9)

Global search, ecosystem search by type (ACADEMY/GROUND/SHOP), near-by-me matches & tournaments, country search

```
/api/v1/search/global-search-all/10
/api/v1/search/search-Ecosystem-by-type
/api/v1/search/search-Ecosystem-by-type/ACADEMY
/api/v1/search/search-Ecosystem-by-type/GROUND
/api/v1/search/search-Ecosystem-by-type/SHOP
/api/v1/search/search-country
/api/v1/search/v2/global-search-all
/api/v1/search/v2/near-by-me-matches
/api/v1/search/v2/near-by-me-tournaments
```

## `user` (9)

Authentication: web sign-in, email sign-in, OTP verify/resend, OTPless sign-in, sign-in via app code, profile update

```
/api/v1/user/resend-email-otp
/api/v1/user/resend-otp
/api/v1/user/sigin-in-via-app-code
/api/v1/user/signin-with-cricheroes-otpless
/api/v1/user/update-profile
/api/v1/user/user-signin-email
/api/v1/user/user-signin-web
/api/v1/user/verify-email-otp
/api/v1/user/verify-otp
```

## `match` (8)

Match listing and filters, match heroes, officials, media, match types, tournament matches

```
/api/v1/match/get-Matches-filter
/api/v1/match/get-match-heroes
/api/v1/match/get-match-media
/api/v1/match/get-match-official
/api/v1/match/get-match-type-web
/api/v1/match/get-matches
/api/v1/match/get-my-web-Matches
/api/v1/match/get-tournament-matches
```

## `scorecard` (8)

Match info (v5), full scorecard (v2), ball-by-ball commentary (v2), mini/summary/upcoming scorecards

```
/api/v1/scorecard/get-match-detailed-info
/api/v1/scorecard/get-mini-scorecard
/api/v1/scorecard/get-summary-scorecard
/api/v1/scorecard/get-upcoming-scorecard
/api/v1/scorecard/get-upcoming-scorecard-info
/api/v1/scorecard/v2/get-commentary
/api/v1/scorecard/v2/get-scorecard
/api/v1/scorecard/v5/get-match-info
```

## `other` (6)

Misc: countries, cities, statistics counters, local news

```
/api/v1/other/get-all-countries
/api/v1/other/get-all-local-news
/api/v1/other/get-city
/api/v1/other/get-local-news-details
/api/v1/other/get-statistics-data
/api/v1/other/search-cities
```

## `team` (5)

Team profile, members, matches, photos, statistics

```
/api/v1/team/get-team-match
/api/v1/team/get-team-match-photo
/api/v1/team/get-team-member
/api/v1/team/get-team-profile-info
/api/v1/team/get-team-statistic
```

## `graph` (4)

Match analytics charts: over summary (Manhattan/worm), partnerships, type-of-run, how-out

```
/api/v1/graph/get-match-how-to-out-data
/api/v1/graph/get-match-over-summary
/api/v1/graph/get-match-partnership-data-web
/api/v1/graph/get-match-type-of-run-data
```

## `insights` (4)

CricHeroes PRO plans, PRO page data, Razorpay order creation and transaction update

```
/api/v1/insights/get-cricheroes-pro-page-data-web
/api/v1/insights/get-cricheroes-pro-plans
/api/v1/insights/get-razorpay-pro-order-id-web
/api/v1/insights/update-razorpay-pro-transaction-web
```

## `organizer` (4)

Tournament organiser directory and city filters

```
/api/v1/organizer/get-tournament-organizer-city-filter
/api/v1/organizer/get-tournament-organizer-detail
/api/v1/organizer/get-tournament-organizer-list
/api/v1/organizer/get-tournament-organizer-tournaments
```

## `cms` (3)

CMS content: FAQ, cricket tips, contact-us submissions

```
/api/v1/cms/get-batting-tips
/api/v1/cms/get-faq
/api/v1/cms/save-contact-us-detail
```

## `filters` (3)

Generic filter metadata

```
/api/v1/filters/get-association-filters-web
/api/v1/filters/get-association-tournament-filters-web
/api/v1/filters/get-team-profile-filters
```

## `looking` (3)

"Looking for" feed (players/teams/grounds/umpires wanted), type list, filters

```
/api/v1/looking/get-looking-for-feed
/api/v1/looking/get-looking-for-filter-data
/api/v1/looking/get-looking-for-type-list
```

## `marketplace` (3)

Marketplace filters/listings

```
/api/v1/marketplace/get-market-data-web
/api/v1/marketplace/get-market-place-filter
/api/v1/marketplace/get-marketplace-detail-data
```

## `mvp` (2)

MVP points: match & tournament player MVP

```
/api/v1/mvp/get-match-player-mvp
/api/v1/mvp/get-tournament-player-mvp
```

## `special` (2)

Boundary tracker (tournament / team)

```
/api/v1/special/get-tournament-boundary-tracker-detail
/api/v1/special/get-tournament-team-boundary-tracker
```

## `support` (2)

TV dashboard counters

```
/api/v1/support/get-tv-dashboard-total-count
/api/v1/support/get-tv-monthly-ad-weekly-count
```

## `thirdparty` (2)

Plans for live streaming and score ticker

```
/api/v1/thirdparty/get-live-streaming-plans
/api/v1/thirdparty/get-score-ticker-plans
```

## `vas` (2)

Value-added-service purchases: order id, purchase update

```
/api/v1/vas/get-vas-order-id
/api/v1/vas/update-vas-purchase-detail
```

## `youtube` (2)

Live-streaming and OBS ticker landing-page data

```
/api/v1/youtube/landingscreen/get-live-streaming-landing-data
/api/v1/youtube/obsticker/landingscreen/get-ticker-streaming-landing-data
```

## `adconfig` (1)

Website ad slot configuration

```
/api/v1/adconfig/get-website-ads
```

## `capture` (1)

CricHeroes Capture (hardware) demo request

```
/api/v1/capture/save-capture-demo-request
```

## `media` (1)

Media upload

```
/api/v1/media/upload
```

## `promotion` (1)

Promotions

```
/api/v1/promotion/get-brand-promotion-coupon-code
```

## `trackuser` (1)

Server-side relay of MoEngage events

```
/api/v1/trackuser/send-moengage-event
```
