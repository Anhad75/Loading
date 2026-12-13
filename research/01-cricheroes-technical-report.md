# CricHeroes (cricheroes.com): Technical Research Report

> **Scope:** a technical teardown of the CricHeroes website and platform: what it does, how it is built, how its systems fit together, and the engineering and product strategy behind it. Business and financial topics are deliberately left out.
>
> **Method:** passive, public-only observation in December 2026. That meant downloading public pages, robots.txt and sitemaps; reading HTTP response headers and DNS records; static analysis of the public JavaScript bundles; reading the legal pages (privacy policy, paid-service terms); and public app-store and SDK-tracker listings. No login, no private data and no load-testing.
>
> **Confidence labels used below:**
> - **[Observed]** seen directly in headers, DNS, HTML or JS.
> - **[Stated]** written by CricHeroes on their own site or legal pages.
> - **[Inferred]** a reasoned conclusion from observed evidence. Could be wrong.

---

## Table of contents

1. [What the platform is (product in one page)](#1-what-the-platform-is)
2. [Who uses it and why: user roles](#2-user-roles-and-why-they-come)
3. [Feature inventory, module by module](#3-feature-inventory)
4. [Website information architecture and URL design](#4-information-architecture-and-url-design)
5. [High-level system architecture](#5-high-level-system-architecture)
6. [Infrastructure, hosting and network edge](#6-infrastructure-hosting-and-network-edge)
7. [Frontend tech stack (website)](#7-frontend-tech-stack)
8. [Backend and API design](#8-backend-and-api-design)
9. [Data model (core entities)](#9-data-model)
10. [Cricket scoring engine: how it works](#10-cricket-scoring-engine)
11. [Live streaming, score ticker and Capture hardware](#11-live-streaming-ticker-and-capture)
12. [Analytics, insights, AI features](#12-analytics-insights-and-ai)
13. [Auth, identity and account model](#13-auth-identity-and-accounts)
14. [Payments and paid-feature plumbing](#14-payments-plumbing)
15. [Mobile apps (Android and iOS)](#15-mobile-apps)
16. [Third-party services and SDKs (full list)](#16-third-party-services)
17. [SEO and growth engineering strategy](#17-seo-and-growth-engineering)
18. [Security and privacy posture](#18-security-and-privacy)
19. [Performance techniques](#19-performance)
20. [Scale: public numbers](#20-scale)
21. [Technical strategy: the big picture](#21-technical-strategy)
22. [If you were to build something similar: learning notes](#22-learning-notes)
23. [Sources](#23-sources)

Appendices in this folder:
- [02-public-data-and-url-inventory.md](02-public-data-and-url-inventory.md): sitemap inventory, entity counts, robots.txt, ID ranges.
- [03-api-endpoint-map.md](03-api-endpoint-map.md): all 191 API endpoints found in the website bundles, grouped by module.

---

## 1. What the platform is

CricHeroes is a **grassroots (amateur and local) cricket platform**. It started on 17 Oct 2016 as a **ball-by-ball scoring app** for local matches. It has since grown into a full ecosystem: player profiles and stats, tournament and league management, live streaming, a services directory and analytics. **[Stated]**

Its core idea comes from their own About page: *"why should a cricket match still be scored on paper when everyone had a smartphone in their pocket?"* Every match scored on the app becomes structured data. That data then drives:

```
SCORE ──► PROFILE ──► ANALYSE ──► WATCH ──► RECOGNISE ──► ORGANISE
(record    (every       (stats,      (live      (awards,      (tournaments,
 the        player      insights)    stream,     leaderboards, associations,
 match)     gets an                  ticker)     badges)       community)
            identity)
```
*(These six pillars are the homepage's own framing.)*

**Platform split:**
| Surface | Role |
|---|---|
| **Mobile apps** (Android and iOS) | The main product. Scoring, streaming, PRO, community and everything else happen here. |
| **Website (cricheroes.com)** | A read/discovery layer: public scorecards, profiles, tournaments, directories and marketing pages, plus web checkout for some paid add-ons. It mainly drives SEO traffic and app installs. |
| **Satellite web apps** | Store, ticker admin, awards, iframe widgets, white-label websites, short-link service. |

---

## 2. User roles and why they come

The platform is built around **many stakeholder types**, not just players. That is the key product insight: *"cricket is bigger than the XI on the field."*

| Role | Why they use CricHeroes | Main features they touch |
|---|---|---|
| **Player** | A permanent career record, stats, recognition, sharing and improvement | Profile, stats, badges, leaderboards, awards, PRO insights, highlights |
| **Team captain/admin** | Manage squad, find opponents, track team stats | Team profile, members, "Looking for", team insights |
| **Scorer** | Score matches ball by ball, get listed and hired | Scoring engine, scorer directory listing with ratings |
| **Tournament organiser** | Run a tournament free: fixtures, points table, leaderboards | Tournament module, auto-schedule, NRR calculator, sponsors, white-label app or web |
| **Association (ICC/BCCI/district)** | League management, official records, player registration | League admin, player registration module, match-centre embed |
| **Live streamer** | Stream local matches with TV-style score overlays | Mobile live stream, OBS/vMix score ticker, Capture device |
| **Umpire / commentator** | Get listed and get hired | Directory listings with reviews |
| **Ground owner / academy / shop** | Get bookings and enquiries | Community directory (grounds, academies, shops, box cricket and nets) |
| **Fan / family** | Follow live scores and watch streams | Live matches, scorecards, commentary, streams |

---

## 3. Feature inventory

### 3.1 Scoring and match data
- Ball-by-ball live scoring (free), with resume, edit live or past scorecard, change player of the match. **[Stated, FAQ]**
- Live scorecard, commentary, mini-scorecard, summary. **[Observed, API]**
- Wagon wheel (shot direction), Manhattan (runs per over), worm (cumulative runs), run rate, partnerships, type-of-run and how-out charts. **[Observed: `/graph/get-match-over-summary`, `/graph/get-match-partnership-data-web`, `/graph/get-match-type-of-run-data`, `/graph/get-match-how-to-out-data`]**
- Modern rule support in the data model, for example **Impact Player** (`is_impact_player_in/out`, `is_impact_substitute`) and bonus runs. **[Observed in scorecard payload]**
- Per-ball video links: `wicket_videos`, `highlight_videos`, `ch_video_highlights` fields in scorecard data. **[Observed]**

### 3.2 Player identity and gamification
- Player profile: matches, stats (batting, bowling, fielding, captain), awards, badges, teams, photos, connections (followers and following). **[Observed: profile tabs and API]**
- Gamification: badges (3D badges in v26.12), "Heroes of the Match", "Fighter of the Match", monthly leaderboards and "of the month" awards. **[Observed: `/player/get-player-gamification`; App Store release notes]**
- City, state and national leaderboards; batting, bowling and fielding; filters by ball type (tennis or leather) and month. **[Observed: `/player/get-player-stat-ball-type-wise`, leaderboard endpoints]**
- MVP points system per match and tournament. **[Observed: `/mvp/*`]**
- Verified vs unverified players. A player is identified by mobile number and verified via OTP. Unverified players cannot claim records, be Hero of the Match, score or be team admin. **[Stated, FAQ]**

### 3.3 Tournaments and leagues
- Tournament page: matches (live, upcoming, past), leaderboard, points table, stats, heroes, sponsors, teams, gallery, about. **[Observed: page tabs]**
- Rounds and groups, standings, NRR, boundary tracker, auto schedule generator. **[Observed: API; App Store listing]**
- League management for associations: create league, association years, zones, player registration module. **[Observed: `/league/admin/*`, `/association/*`]**

### 3.4 Streaming and broadcast (section 11)
- Phone live streaming to YouTube or Facebook, OBS/vMix score ticker overlays (19 themes), Capture hardware, AI highlights.

### 3.5 Community and marketplace ("Network")
- Directories with ratings and reviews: Academies, Shops, Scorers, Commentators, Box cricket and nets, Grounds, Organisers, Umpires, Streamers. **[Observed: /community]**
- "Looking for": a feed of requests (need a player, team, ground, umpire or scorer). **[Observed: `/looking/*`]**
- Contact logs on listings, used for lead tracking. **[Observed: `/booking/services-contact-log-web`]**

### 3.6 Add-ons sold to organisers and associations
| Add-on | What it technically is |
|---|---|
| **Your App** | A white-label native app (Android and iOS) per tournament or association. It is the same codebase re-skinned (branding, scoring engine, leaderboards, push notifications, news, polls). |
| **Your Web** | A white-label website with an integrated match centre, news and sponsors. |
| **Super Sponsor** | Sponsor placements injected into tournament pages and scorecards, with click-through links. |
| **Score Ticker** | Browser-source overlay for OBS, vMix or Prism. |
| **Capture** | A plug-and-play streaming camera device. |
| **Player registration module** | A digital player-registration workflow for associations. |
| **WebInsights / CricInsights** | Analytics for selectors and coaches. |

### 3.7 Content
- Blog (blog.cricheroes.com) with categories: How-to, Success stories, Product, Tech, Cricketpedia (laws, batting, bowling...), monthly "Top scorers/umpires/streamers" lists.
- Cricket news (local, international, partnership), cricket tips, tournament organiser handbook, FAQs, cricket tools (calculators).

---

## 4. Information architecture and URL design

### 4.1 Main navigation (website)
```
Home
├── Live scores        /live-matches
├── Matches            (scorecards)
├── Tournaments        /tournaments  (/ongoing-, /upcoming-, /past-tournaments)
├── Associations       /associations, /icc-associations, /district-cricket-associations-bcci, /clubs, /other-associations
├── Network
│   ├── Community      /community → academies, shops, scorers, commentators, grounds, organisers, umpires, streamers
│   └── Looking        /looking-for
├── Add-ons
│   ├── CricHeroes PRO /cricheroes-pro
│   ├── Go Live        /crichereos-capture (with camera) · /live-stream-page (with phone) · /cricket-score-ticker-overlay
│   ├── Your app       /white-label-app
│   ├── Your web       /your-web
│   └── Super sponsor  /super-sponsor
└── More: Tournament guide, Cricket tips, News, FAQs, Blog, Organise tournament, Awards, Cricket tools, Store, Jobs, Contact
```

### 4.2 Entity URL patterns: SEO-first, ID + slug
Every public entity has a stable, readable URL that carries a **numeric ID** (the real key) and a **slug** (for SEO and humans). Sub-pages are separate URLs, so each tab is indexable.

| Entity | URL pattern | Indexed sub-pages |
|---|---|---|
| Match | `/scorecard/{matchId}/{tournament-slug or "individual"}/{teamA-vs-teamB}/{tab}` | `summary`, `scorecard` |
| Player | `/player-profile/{playerId}/{name-slug}/{tab}` | `stats`, `matches` (+ awards, badges, teams, photos, connections, profile) |
| Team | `/team-profile/{teamId}/{team-slug}/{tab}` | `profile`, `members`, `matches` (+ stats, leaderboard, photos) |
| Tournament | `/tournament/{tournamentId}/{slug}/{section}/{sub}` | `matches/live-matches`, `upcoming-matches`, `past-matches`, `teams`, `point-table` |
| Ground | `/cricket-ground-detail/{id}/{city}/{ground-slug}` | |
| Academy | `/cricket-academy/{id}/{city}/{slug}` | |
| Scorer / umpire lists | `/cricket-scorers/{cityId}/{city}`, `/cricket-umpires/{cityId}/{city}` | city landing pages |

**Why this design works [Inferred]:** the ID makes lookups O(1) and lets names change freely. The slug adds keywords. City-level list pages capture "near me" style local searches ("cricket umpires in Surat").

---

## 5. High-level system architecture

The diagram below is reconstructed from DNS, headers and JS. Treat it as **[Inferred]** where it goes beyond the observed hostnames.

```
                         ┌───────────────────────────────────────────────┐
  Users (browser) ──────►│ Cloudflare (DNS + proxy, WAF, bot mgmt __cf_bm)│
  Mobile apps ──────┐    └───────────────┬───────────────────────────────┘
                    │                    │
                    │        ┌───────────▼───────────┐
                    │        │ AWS CloudFront (CDN)  │
                    │        └───────────┬───────────┘
                    │                    │
                    │   ┌────────────────▼──────────────────────┐
                    │   │ AWS ELB "cricheroes-website" (Mumbai,  │
                    │   │ ap-south-1) → Next.js 16 SSR servers   │
                    │   │ host: next.cricheroes.com (assets too) │
                    │   └────────────────┬──────────────────────┘
                    │                    │ server-side fetch (SSR / RSC)
                    ▼                    ▼
           ┌─────────────────────────────────────────┐
           │  api.cricheroes.in  (Cloudflare-fronted) │  REST JSON, /api/v1/<module>/<action>
           │  Core backend: matches, players, teams,  │  shared by website + apps
           │  tournaments, scoring, payments, search… │
           └───────┬───────────────┬─────────────────┘
                   │               │
     ┌─────────────▼──┐   ┌────────▼──────────────┐    ┌──────────────────────────┐
     │ Databases /    │   │ AWS S3 (Mumbai bucket │    │ auth.cricheroes.in       │
     │ cache (Redis*) │   │ cricheroes-media-     │    │ central OAuth/SSO for    │
     │ (not visible)  │   │ mumbai) + CloudFront  │    │ admin tools (ticker etc.)│
     └────────────────┘   │ media.cricheroes.in   │    └──────────────────────────┘
                          └────────┬──────────────┘
                                   │ on-demand resize
                          ┌────────▼───────────────────────────┐
                          │ images.cricheroes.in → S3 redirect │
                          │ → API Gateway /prod/resize (Lambda)│
                          └────────────────────────────────────┘

 Satellite apps: store.cricheroes.com (Next.js) · iframe.cricheroes.com (Next.js embeds)
                 ticker-admin.cricheroes.com (behind SSO) · awards.cricheroes.com (Node/Express on EC2)
                 crhero.link (Next.js short-link/campaign service) · crichero.es (S3-hosted static Next export)
                 blog.cricheroes.com (Cloudflare→CloudFront; WordPress-style categories*)
 External:  YouTube Live API (streaming) · Razorpay · MoEngage · Firebase · GA4/GTM · Google Ad Manager · Twilio (SMS)
 (* = inferred: `/redis*` is disallowed in robots.txt, and the blog uses `?p=<id>` post URLs.)
```

**Key architectural traits:**
1. **One backend API, many clients.** The website, the Android and iOS apps, white-label apps and the iframe widgets all talk to `api.cricheroes.in`. **[Observed for the web; Inferred for the apps]**
2. **AWS-native, India region.** Compute, load balancer, S3 and API Gateway are all in `ap-south-1` (Mumbai), close to the majority of users. **[Observed]**
3. **Double edge:** Cloudflare in front of CloudFront in front of origin. **[Observed: both `cf-ray` and `x-amz-cf-id` on the same response]**
4. **Micro-frontends by subdomain.** Store, ticker admin, awards, iframe and short links are separate deployables. **[Observed]**

---

## 6. Infrastructure, hosting and network edge

| Hostname | What runs there | Evidence |
|---|---|---|
| `cricheroes.com` | Main site | DNS → Cloudflare IPs (104.18.x.x); `Server: cloudflare`; `via: CloudFront`; `vary: rsc, next-router-state-tree…` (Next.js App Router) |
| `next.cricheroes.com` | Next.js origin and static assets (`/_next/static/...`) | CNAME → `cricheroes-website-…ap-south-1.elb.amazonaws.com` |
| `api.cricheroes.in` | Backend REST API | Cloudflare-proxied; the root redirects (301) to cricheroes.com |
| `media.cricheroes.in` | Images, video thumbnails, site assets | CNAME → `d3g32sfpiejv5c.cloudfront.net`; `Server: AmazonS3` |
| `media-static.cricheroes.com` | Static assets (favicon etc.) | S3 + CloudFront, `x-amz-server-side-encryption: AES256` |
| `images.cricheroes.in` | On-the-fly image resizing | 307 → `…execute-api.ap-south-1.amazonaws.com/prod/resize?key=` (API Gateway + Lambda) |
| `store.cricheroes.com` | Apparel e-commerce store ("The Dressing Room" / 22 Yards brand) | `x-powered-by: Next.js`, CloudFront, Cloudflare; `cricheroes.com/store` → 308 here |
| `iframe.cricheroes.com` | Embeddable match-centre widgets for association websites | Next.js, CloudFront |
| `ticker-admin.cricheroes.com` | Score-ticker admin dashboard | 307 → `auth.cricheroes.in/oauth/<client-uuid>` |
| `auth.cricheroes.in` | Central auth / SSO | OAuth redirect target |
| `awards.cricheroes.com` | CricHeroes Awards microsite | `X-Powered-By: Express` (Node.js), direct EC2 IP (3.110.x.x, Mumbai) |
| `crhero.link` | Short links / campaign links | `X-Powered-By: Next.js` |
| `crichero.es` | Short domain / static site | S3 + CloudFront, Next.js static export (`__NEXT_DATA__`) |
| `blog.cricheroes.com` | Blog / content marketing | Cloudflare + CloudFront |
| `*.cricheroes.io` | Dev/staging environments (e.g. `dev-ticker-admin.cricheroes.io`) | URL referenced in the production JS bundle |

**DNS and email [Observed]:** nameservers `brianna/drake.ns.cloudflare.com`; MX `smtp.google.com` (Google Workspace); SPF `include:_spf.google.com ~all`.

**Domain strategy [Inferred]:** `.com` for public, SEO-facing surfaces; `.in` for API, media and auth (the legacy primary domain, since `cricheroes.in` now 301s to `.com`); `.io` for dev environments. The site has also moved from `www.cricheroes.com` to the apex `cricheroes.com`.

---

## 7. Frontend tech stack

| Layer | Technology | Evidence |
|---|---|---|
| Framework | **Next.js 16.2.4, App Router** (`appDir: true`) | `window.next={version:"16.2.4",appDir:!0}` in bundle |
| Bundler | **Turbopack** (Next's Rust bundler) | `turbopack-*.js` chunk |
| UI library | **React 19 (canary channel, 19.3.0-canary)**: what Next App Router ships with | version strings in bundle |
| Rendering | **Server-side rendering + React Server Components** (RSC flight data in `self.__next_f`) | `vary: rsc, next-router-state-tree, next-router-prefetch`; scorecard data embedded in the RSC payload |
| State management | **Redux** (`useSelector` / `useDispatch`; reducers like `countryReducer`, `ecosystemReducer`, `adConfigReducer`) | bundle |
| HTTP client | **Axios**, wrapped in a custom API client class (`Get/Post/Put`, `makeEndPoint` templating `{matchId}` etc.) | bundle |
| Forms/validation | **Yup** | bundle |
| Dates | **Moment.js** | bundle |
| Icons | **Font Awesome 6.7.2** (svg-core) | bundle |
| Carousels | **Slick** (react-slick) | CSS chunks |
| Layout CSS | Bootstrap-style grid classes (`.col-md-*`, `.container-fluid`) + custom CSS chunks | CSS |
| Polyfills | **core-js 3.38.1** | bundle |
| Device fingerprint | **FingerprintJS v3.3.3** (open-source), used to generate a device `udid` | bundle + `udid` request header |
| Fonts | Self-hosted WOFF2 preloaded via `Link` headers: Barlow, Ubuntu, Ubuntu Sans, Roboto Slab, Anton, Pacifico | response `link:` header |
| Images | `next/image`, WebP assets, `fetchpriority="high"` hero preload | headers/HTML |
| Ads | Google Publisher Tag (`googletag`, `securepubads.g.doubleclick.net`) + AdSense (`adsbygoogle`); slots configured from the backend (`/adconfig/get-website-ads`) | bundle |
| Tag management | **Google Tag Manager** (2 containers) + **GA4** | IDs in bundle |
| Payments (web) | **Razorpay Checkout** (`checkout.razorpay.com`; allowed in `Permissions-Policy: payment=(self https://checkout.razorpay.com)`) | header + bundle |
| Login widget | **OTPless** (passwordless / WhatsApp OTP style login) | endpoint `signin-with-cricheroes-otpless` |
| Engagement | **MoEngage** events relayed server-side (`/trackuser/send-moengage-event`) | bundle |
| Reverse geocoding | `geocode.maps.co/reverse` (detect the user's city) | bundle |

**Rendering pattern [Inferred from evidence]:**
- **Entity pages** (scorecards, profiles, tournaments) are server-rendered with a real `<title>`, meta description, canonical and JSON-LD. The scorecard's full ball data is embedded in the RSC payload, so crawlers get real content.
- **Listing pages** (/tournaments, /cricket-grounds) render a shell on the server and fetch the list client-side, based on the user's location.
- **`Cache-Control: private, no-store`** on HTML means pages are rendered fresh per request, which suits live scores. CloudFront mainly caches static assets.
- A **`/session-expired`** route handles 401s globally (the API client redirects there).

---

## 8. Backend and API design

### 8.1 What's visible
- **Base:** `https://api.cricheroes.in`
- **Style:** REST-ish, **RPC-flavoured verb paths**: `/api/v1/<module>/<verb-noun>`, e.g. `/api/v1/player/get-player-profile-web`, `/api/v1/tournament/set-tournament-as-interested`.
- **Versioning:** global `/v1/` plus **per-endpoint versions** where the contract changed: `/scorecard/v2/get-scorecard`, `/scorecard/v5/get-match-info`, `/search/v2/global-search-all`. They version individual endpoints rather than the whole API. **[Observed]**
- **Client-specific variants:** many endpoints have a `-web` suffix (`get-player-profile-web`, `user-signin-web`), meaning the backend shapes responses per client (Backend-for-Frontend style). **[Observed]**
- **191 distinct endpoints in 30 modules** were found in the website alone (the apps certainly use more). Full list: [03-api-endpoint-map.md](03-api-endpoint-map.md).

| Biggest modules | Count |
|---|---|
| association | 29 |
| booking (directory / marketplace) | 24 |
| tournament | 16 |
| player | 16 |
| league (admin) | 11 |
| user (auth) | 9 |
| search | 9 |
| leaderboard | 9 |
| scorecard | 8 |
| match | 8 |

### 8.2 Request contract [Observed]
Every call from the web client sends these headers:
| Header | Purpose |
|---|---|
| `api-key` | A **static client key hardcoded in the public JS bundle**. It identifies the client app; it is not a secret. (Value deliberately not reproduced here.) |
| `udid` | Device ID (FingerprintJS on the web; the device ID on mobile) |
| `device-type` | Client platform |
| `authorization` | User session token, read from a cookie; omitted when logged out |
| `User-Agent` | Set only on server-side calls (removed in the browser) |

On a 401 or session-expired status → redirect to `/session-expired`. Errors are normalised into `{status, data:null, message}`.

### 8.3 Backend stack: what we can and can't see
- The backend language and framework are **not directly visible** (Cloudflare masks server headers).
- **[Stated, privacy policy]:** **AWS EC2 & S3**, **Firebase**, **Google Maps Services**, **Twilio**, **Google Analytics**, **YouTube APIs**.
- **[Inferred]:** a **Redis** cache layer (robots.txt blocks `/redis*` paths); **Node.js** is used for at least some services (Express on awards, Next.js everywhere on the front); scoring and leaderboards are aggregated server-side and pre-computed (leaderboard export endpoints, monthly filters).
- Snake_case JSON fields (`player_id`, `economy_rate`, `how_to_out_short_name`) point to a relational-DB-backed API (SQL column naming). **[Inferred]**

---

## 9. Data model

Reconstructed from URL patterns, API names and scorecard JSON fields. **[Inferred]**

```
User/Player (player_id, name, mobile [unique identity], verified flag, batting_hand,
             bowling style, city, photo, PRO status, badges, followers)
   │ N:M
Team (team_id, name [unique like a handle], city, logo, captain, admins)
   │ N:M (team plays in many tournaments)
Tournament (tournament_id, name, city, dates, organiser, ball type, rounds → groups,
            sponsors, points table, heroes, gallery)
   │ 1:N
Match (match_id, tournament_id or "individual", teams, ground, date, overs, ball type,
       officials [umpires, scorer, commentator], status live/upcoming/past, MVPs, media)
   │ 1:N
Inning (inning no., batting team, total_run, total_wicket, overs, extras, trail_by)
   │ 1:N
Ball / Delivery (over, ball no., batsman, non-striker, bowler, run, extra_type_id
                 [wide/noball/bye/legbye], extra_run, bonus_run, wicket?, how_to_out,
                 dismiss_player_id, fielder, shot direction (wagon wheel), commentary,
                 is_scorer_note, video clip links)

Ecosystem/Service listing (type ∈ GROUND | ACADEMY | SHOP | SCORER | UMPIRE | COMMENTATOR |
                           STREAMER | ORGANISER | BOX_CRICKET, city, fees, photos, rating, reviews)
Association (ICC / BCCI state / district / club, zone, leagues, years, registration config)
LookingFor post (type, location, requirement)
Orders/Subscriptions (PRO plans, VAS purchases: streams, highlights, tickers, white-label)
```

**The ball (delivery) table is the heart of the system.** Every stat, leaderboard, insight, MVP, badge and highlight is **derived from the ball-by-ball event log**. That is classic **event-sourcing-style thinking**: store immutable events (balls), compute views (scorecards, stats, leaderboards). **[Inferred]**

Example scorecard fields observed: `inning, runs, balls, overs, maidens, wickets, economy_rate, how_to_out, how_to_out_short_name, dismiss_player_id/name, extra_type_run_wide, extra_type_run_noball, bonus_run, is_impact_player_in/out, is_impact_substitute, minutes, batting_hand, wicket_videos, highlight_videos, ch_video_highlights, trail_by, total_run, total_wicket`.

---

## 10. Cricket scoring engine

**How scoring works conceptually [Stated + Inferred]:**
1. **Match setup:** select teams (from the team DB), playing XI, toss, overs, ball type, officials, ground.
2. **Ball entry:** the scorer taps the outcome of each delivery (0–6, wide, no-ball, bye, leg-bye, wicket type, fielder, shot direction for the wagon wheel).
3. **Local state machine on device:** striker/non-striker rotation, over completion, bowler change rules, extras logic, innings end and target calculation, DLS/NRR helpers. The engine runs **on the phone** so scoring still works on weak rural networks. **[Inferred]**
4. **Sync to server:** each ball event is pushed to the API. The server updates the live scorecard, commentary and graphs.
5. **Fan-out:** web and app viewers see the live score. The ticker overlay and the live-stream overlay read the same feed, which is why the ticker only works for matches scored on CricHeroes ("The match must be scored on CricHeroes App for live streaming to work"). **[Stated]**
6. **Post-match:** stats recomputed → player profiles, leaderboards, MVP, Heroes of the Match, badges, insights, AI highlights (with video).
7. **Edits:** scorers can edit live and past scorecards; aggregates are recomputed. **[Stated, FAQ]**

**Design choices worth noting:**
- **Mobile number = global player identity.** Anyone can add a player by phone number; when that person installs the app later, they **claim** their pre-existing matches. This network-effect identity design is the main reason the player graph grew to tens of millions. **[Stated, FAQ]**
- **Unique team names** ("just like a Twitter handle") act as a namespace. **[Stated]**
- **Single source of truth:** the scored match feeds stats, streaming overlays, highlights and leaderboards, so **every feature increases the value of scoring a match on CricHeroes**.

---

## 11. Live streaming, ticker and Capture

### 11.1 Three tiers of streaming technology
| Tier | Setup | Tech |
|---|---|---|
| **Phone streaming** ("CricHeroes Live Stream") | Phone on a tripod → the app streams directly to **YouTube / Facebook** | Uses the **YouTube Live API via Google OAuth** (the user grants a YouTube scope; tokens stored server-side, per the privacy policy). The live score overlay is composited from the scoring feed. The stream stops automatically at the end of an innings or match, per the purchased plan. |
| **Pro streaming with Score Ticker** | Camera(s) → **OBS / vMix / Prism** on a laptop → YouTube | The ticker is a **web page used as a browser source** in OBS/vMix; it updates ball by ball with animations. 19 themes (some customisable), multi-language. Managed in `ticker-admin.cricheroes.com` (behind SSO). |
| **CricHeroes Capture** (own hardware) | One box: plug in, go live | 4 MP 30 fps camera, **25× optical zoom**, **GSM (cellular) + Wi-Fi**, **1080p** output, built-in score overlays, **remote start/stop**, power-bank powered (~6.5 h reported by a customer), AI highlights. **No laptop, HDMI or capture card needed.** |

**Advice from their own page:** ≤4 cameras → OBS (free); >4 cameras → vMix (paid).

### 11.2 Why it's built this way [Inferred]
- **Streaming to YouTube/Facebook instead of their own video CDN** keeps bandwidth costs off CricHeroes and uses free global delivery. CricHeroes owns the **overlay and data layer**, the part nobody else can copy.
- **The ticker as a web page** works with every broadcast tool without plugins.
- **Capture** vertically integrates the hardest part (wiring, crew) and **locks in** the data source, because the device needs a CricHeroes-scored match.

### 11.3 Highlights pipeline
- **AI Highlights** (launched 2025) auto-generate shareable clips after a match: per-ball `highlight_videos` / `wicket_videos` in the scorecard data, share as video or GIF (v26.9), plus "AI insights per shot and delivery" and AI commentary (v26.9). **[Observed + release notes]**
- **Likely mechanism [Inferred]:** the timestamps of the ball events from the scoring log are aligned with the stream recording, so 4s, 6s and wickets can be cut automatically without heavy computer vision. The data model already knows *when* each boundary or wicket happened.

---

## 12. Analytics, insights and AI

**CricInsights (PRO)** modules **[Stated, /cricheroes-pro]**: Batting insights, Bowling insights, Compare (you vs player), Face-off (you vs a specific bowler or batter), Live match insights, Past match insights, Upcoming match insights (scout the opponent), Team insights, Team compare, Tournament insights.

**Charts per match [Observed API]:** over summary (Manhattan/worm), partnerships, type of runs, modes of dismissal, wagon wheel.

**AI features (2025–26) [Stated, App Store notes / blog]:** AI highlights, AI-powered past-match insights, AI insights per shot and delivery, AI commentary, "CricBaba" (an assistant persona on the PRO page), Siri integration to follow matches.

**Technical pattern [Inferred]:** heavy aggregation queries (player vs bowler face-off, ball-type-wise splits) are likely **precomputed or cached**. The web exposes them as separate endpoints (`get-player-stat-ball-type-wise`, `get-player-statistic`), and leaderboards support CSV-style export.

---

## 13. Auth, identity and accounts

| Method | Evidence |
|---|---|
| **Mobile number + OTP** (primary) | `/user/verify-otp`, `/user/resend-otp`; Twilio named in the privacy policy (SMS) |
| **PIN login** (password alternative to OTP) | FAQ |
| **Email + OTP** | `/user/user-signin-email`, `/user/verify-email-otp` |
| **OTPless** (one-tap / WhatsApp-based passwordless) | `/user/signin-with-cricheroes-otpless` |
| **Sign in via app code** (log in on the web by approving from the app, like a QR/code device link) | `/user/sigin-in-via-app-code` |
| **Google Sign-In (OAuth)** | privacy policy section "Google user data & OAuth" |
| **Central SSO** for internal and partner tools | `auth.cricheroes.in/oauth/<client-id>` |

- The session token is stored in a cookie and sent as the `authorization` header.
- Account deletion happens in-app and removes stats, match history and subscriptions (irreversible). **[Stated]**

---

## 14. Payments plumbing

- **Web:** Razorpay Checkout. The flow is: create order (`/insights/get-razorpay-pro-order-id-web`, `/vas/get-vas-order-id`) → Razorpay popup → server verify (`/insights/update-razorpay-pro-transaction-web`, `/vas/update-vas-purchase-detail`). This is the standard **create-order → pay → server-side signature verify** pattern.
- **Apps:** Apple in-app purchase on iOS (PRO plans, live stream per match, match or player highlights); Google Play billing and Razorpay/Paytm on Android (Paytm is named in the paid-service terms). **[Observed: App Store IAP list]**
- **VAS (value-added services)** is a generic purchase module for per-match items (stream a match, ticker plan, highlight). Plans are fetched from the server (`/thirdparty/get-live-streaming-plans`, `/thirdparty/get-score-ticker-plans`), so pricing can change without an app release.

---

## 15. Mobile apps

| | Android | iOS |
|---|---|---|
| Package / ID | `com.cricheroes.cricheroes.alpha` | App Store id `1222844050` |
| First release | 2017-05-11 (per AppGoblin) | n/a |
| Language (dev) | **Kotlin** (Java legacy), **MVVM**, **Jetpack components**, **SQLite** local storage, REST/JSON, Material Design. Stated in their Android job post. | Swift (implied by iOS job keywords; not confirmed) |
| Platforms | Phones | iPhone, iPad, **Mac (M1+)**, **Apple Watch**, **Vision Pro** listed; requires iOS 17.4+ |
| Size | n/a | ~255.6 MB |
| Release cadence | weekly to bi-weekly | Versioning **YY.MM.patch** (e.g. `26.12.1`), roughly 2–4 releases a month |
| Rating (Dec 2026) | ~4.6–4.75 (≈ 390K ratings), ~29.6M installs (AppGoblin/Quash) | 4.7 (33K ratings, India store), #1 in Sports (India, free) |

**Recent app engineering (from release notes):** a new **design system + dark mode** (10-year release, Oct 2026), **Siri / App Intents** to follow matches, Action Button support, 3D badges, a stories feature, video/GIF highlight sharing, drill-down from a stat (e.g. "centuries") to the underlying matches.

**Offline-first [Inferred from the job post + use case]:** SQLite local storage plus an on-device scoring engine, so scoring continues without network and syncs later. That is essential for grounds with poor connectivity.

**Android SDKs detected (AppGoblin summary):** 15 development tools (incl. Google, Square, Airbnb Engineering libs; likely **OkHttp/Retrofit** (Square) and **Lottie** (Airbnb) [Inferred]), **10 ad networks** (Google AdMob, Facebook Audience Network, AppLovin, Unity Ads + mediation via **AdMob**), analytics (**Firebase**, **Google Analytics**, **MoEngage**), payments (**Razorpay**).

**Privacy labels (iOS):** data used for tracking: usage data. Linked to the user: name, phone, email, user ID, coarse location, product interaction, crash data. Third-party advertising: device ID, advertising data.

---

## 16. Third-party services

| Category | Service | Where seen |
|---|---|---|
| Cloud | **AWS**: EC2, ELB, S3, CloudFront, API Gateway (+ Lambda for image resizing) | DNS, headers, privacy policy |
| Edge / DNS / security | **Cloudflare** (DNS, proxy, bot management cookie `__cf_bm`) | headers, DNS |
| Email | **Google Workspace** | MX/SPF |
| Web framework | **Next.js 16 / React 19 / Turbopack** | bundle |
| Auth | Own OTP + **Twilio** SMS, **OTPless**, **Google OAuth** | API, privacy policy |
| Payments | **Razorpay**, **Paytm**, Apple IAP, Google Play Billing | headers, terms, App Store |
| Analytics | **GA4**, **Google Tag Manager**, **Firebase Analytics**, **MoEngage** (engagement, push, campaigns), Microsoft Clarity (string present; unconfirmed) | bundle, AppGoblin |
| Ads | **Google Ad Manager (GPT)**, **AdSense**, **AdMob** + Facebook, AppLovin, Unity (app) | bundle, AppGoblin |
| Maps / location | **Google Maps Services**, **geocode.maps.co** reverse geocoding | privacy policy, bundle |
| Video | **YouTube Live API**, Facebook Live; OBS / vMix / Prism compatibility | privacy policy, pages |
| Device ID | **FingerprintJS (OSS v3)** | bundle |
| Collaboration (internal) | **Slack** | careers page |
| Design | **Figma** | careers page |
| Messaging (support/sales) | WhatsApp click-to-chat links | bundle |

---

## 17. SEO and growth engineering

This is the most important strategy lesson in the website. **CricHeroes turns user-generated match data into millions of indexable pages: programmatic SEO at scale.**

### 17.1 How it's built
1. **Every match, player, team, tournament, ground, academy, scorer and umpire gets a public page** with a keyword-rich title ("*X vs Y - Tournament Scorecard | CricHeroes*", "*Name Cricket Profile - stats*").
2. **Sharded sitemaps:** a sitemap index with **28 child sitemaps**, each splitting into many gzip files of up to 50,000 URLs (e.g. **837 match sitemap files**, 339 player files, 133 team files, 109 tournament files). Regenerated daily (`lastmod` = current date). See the appendix for counts.
3. **Structured data (JSON-LD):** `Organization` on the home page, `ProfilePage` (with a `@graph`) on player pages, `SportsEvent` on tournament pages. This makes them eligible for rich results.
4. **Canonical URLs + `index, follow`** on all entity pages; tabs get distinct canonicals, so each tab ranks on its own.
5. **City landing pages** for local intent: `/cricket-scorers/{id}/{city}`, `/cricket-umpires/...`, academy and ground cities, live-match cities, tournament cities.
6. **Evergreen content hubs:** blog (61+ pages of posts), cricket tips, organiser handbook, FAQ, cricket tools (calculators). These capture informational searches.
7. **Server-side rendered content** (RSC payload includes the scorecard data), so Googlebot sees real data, not an empty JS shell.
8. **robots.txt** allows Googlebot and **Mediapartners-Google** (AdSense crawler), blocks admin, purchase, login and API-ish paths, and hides specific player profiles on request (privacy takedowns handled via robots `Disallow`).

### 17.2 The growth loop [Inferred]
```
Scorer scores a match ─► 22+ players get stats ─► each player shares the scorecard/profile link
        ▲                         │                    (WhatsApp/Instagram) ─► friends visit the web page
        │                         ▼                                    │
  more organisers  ◄─ tournament pages rank on Google ◄─ new page indexed │
  adopt CricHeroes                                                     ▼
        ▲                                         "Get the app" prompt on every web page
        └────────────── new users install the app ◄──────────────────────┘
```
- **Every match creates ~22 "invited" users** (added by mobile number), the viral coefficient of the identity design.
- The web shows **partial data and gates depth behind the app or PRO** ("You've enjoyed world-class stats—now unlock more with PRO", "Get the CricHeroes app" modal).
- **Deep links / short links** (`crhero.link`, `crichero.es`) take users from shares and campaigns straight into the app.
- **Monthly recognition content** ("Top scorers/umpires/streamers of the month") keeps the supply side (scorers, streamers) motivated and produces fresh content.

---

## 18. Security and privacy

### 18.1 HTTP security headers on cricheroes.com [Observed]
| Header | Value | Meaning |
|---|---|---|
| `Strict-Transport-Security` | `max-age=63072000; includeSubDomains; preload` | 2-year HSTS, preload-list eligible ✅ |
| `Content-Security-Policy` | `frame-ancestors 'none';` | Anti-clickjacking only; **no script-src policy** (scripts are not restricted) ⚠️ |
| `X-Content-Type-Options` | `nosniff` | ✅ |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | ✅ |
| `Permissions-Policy` | `camera=(), microphone=(), geolocation=(self), payment=(self https://checkout.razorpay.com)` | Least-privilege browser features ✅ |
| `Cache-Control` | `private, no-cache, no-store` on HTML | No shared caching of personalised pages ✅ |
| Cookie `__cf_bm` | `HttpOnly; Secure; SameSite=None; Partitioned` | Cloudflare bot management |

### 18.2 Observations (for learning, not exploitation)
- **A static client API key ships in the frontend bundle.** This is common, and acceptable only if the server treats it as an *app identifier*, not as authentication. Real protection must come from the user session token, rate limiting and bot management (Cloudflare). **Lesson:** never put real secrets in client bundles.
- **Dev hostnames are exposed in production JS** (`dev-ticker-admin.cricheroes.io`). Minor information disclosure; better removed at build time with environment variables.
- **Internal admin tools sit behind central OAuth SSO** (`auth.cricheroes.in`). ✅
- **Phone numbers are a privacy-sensitive identity key.** The FAQ promises they're not exposed without consent. Public directory listings, though, show names and sometimes phone numbers that users typed into their own display names.
- **Privacy policy** covers GDPR/EEA rights, Google API "Limited Use" compliance, a named DPO, account deletion and data-retention statements.

---

## 19. Performance

- **Font and hero preloading** via HTTP `Link` headers (fonts as WOFF2, hero image as WebP with `fetchpriority=high`): an early-hints style optimisation.
- **Code-splitting**: about 100 hashed chunks with long-cache static assets on `next.cricheroes.com/_next/static`.
- **Image pipeline:** an S3 origin plus a Lambda resizer on demand (`images.cricheroes.in/...` → `/prod/resize?key=`), so the client asks for the size it needs.
- **`requestIdleCallback`** (3.5 s timeout) defers non-critical scripts such as ads and analytics. **[Observed]**
- **IntersectionObserver** lazy-loading for below-the-fold content.
- **Edge:** Cloudflare (Anycast) + CloudFront PoPs in India (DEL, CCU, MAA observed).
- **Location-aware listing pages** fetch client-side, so the server-rendered HTML stays light.

---

## 20. Scale

| Metric | Value | Source / date |
|---|---|---|
| Cricketers (registered) | **5 Cr+ (50M+)** | homepage, Dec 2026 [Stated] |
| Matches scored | **2 Cr+ (20M+)** | homepage, Dec 2026 [Stated] |
| Countries | **150+** | homepage [Stated] |
| Associations | 52+ ICC, 23+ BCCI, 200+ district | /associations [Stated] |
| Scorers registered | 14K+ | /cricket-scorers [Stated] |
| Streamers registered | ~190 companies/individuals | /live-stream-cricket-matches [Stated] |
| Highest player ID seen | ~54,048,415 | sitemap [Observed] |
| Highest match ID seen | ~27,771,720 | sitemap [Observed] |
| Highest team ID seen | ~12,046,494 | sitemap [Observed] |
| Indexed match pages | ≈ 837 sitemap files × ~25K matches ≈ **~20M matches** (2 URLs each) | [Inferred estimate] |
| Android installs | ~29.6M | AppGoblin [Third-party] |

The ID sequences line up with the claimed totals, which suggests **auto-increment integer primary keys** in a relational DB. **[Inferred]**

---

## 21. Technical strategy

These are the patterns that explain *why* the platform is built the way it is.

1. **Data is the moat, scoring is the wedge.** A free scoring tool gives them the raw ball-by-ball data. Everything else (profiles, insights, highlights, streaming overlays, leaderboards, awards) is a *view* of that data. Competitors can copy features, but not 20M+ matches of history.
2. **Identity via phone number creates network effects.** Players are added by others before they ever install the app, so the graph grows through organisers and scorers, not marketing.
3. **App-first, web-for-discovery.** The website is an SEO and sharing surface that funnels people to the app. Heavy interactive work (scoring, streaming) stays in native apps, where offline storage, the camera and background upload work best.
4. **Programmatic SEO from user-generated content.** Millions of auto-generated, server-rendered, schema-marked pages, sharded sitemaps and city landing pages.
5. **Serve the whole ecosystem, not just players.** Scorers, umpires, streamers, grounds, academies, organisers and associations each get a role, a listing and tools. Each new role brings in more matches, which means more data.
6. **Reuse one engine everywhere.** The same scoring engine and API power the main apps, white-label apps (Your App), white-label sites (Your Web), iframe embeds for association websites and the ticker overlays. Build once, re-skin many times: a multi-tenant platform.
7. **Use other people's infrastructure for the expensive parts.** Video delivery via YouTube/Facebook; payments via Razorpay/App Store; SMS via Twilio; engagement via MoEngage; ads via Google.
8. **Vertical integration where friction is highest.** Capture hardware removes the laptop, OBS and crew problem in streaming. Owning the device also guarantees the match is scored on CricHeroes.
9. **Ship fast, small releases.** YY.MM.patch versioning, 2–4 app releases a month, per-endpoint API versioning (`v2`, `v5`) so new clients get new contracts without breaking old app versions still installed on millions of phones.
10. **AI on top of structured events.** Because every ball is time-stamped and labelled, AI highlights, insights and commentary need far less computer vision than raw-video approaches.

---

## 22. Learning notes

If you were designing a similar grassroots sports platform, these are the key building blocks, mapped to what CricHeroes does:

| Concern | CricHeroes choice | Typical alternatives |
|---|---|---|
| Event store for balls | Relational DB, ball table (inferred) | Postgres + append-only events table; Kafka for the live fan-out |
| Live score fan-out | Polling/refresh via API (no WebSocket seen on the web) | WebSockets / SSE, Firebase Realtime DB, Pusher/Ably |
| Offline scoring | On-device engine + SQLite | Room (Android), Core Data / SQLite (iOS), sync queue |
| Web | Next.js App Router, SSR + RSC | Remix, Nuxt, Astro (content pages) |
| SEO at scale | Sharded gz sitemaps, JSON-LD, canonical per tab | Same; plus IndexNow |
| Media | S3 + CloudFront + Lambda resizer | Cloudinary, imgix, Cloudflare Images |
| Streaming | YouTube Live API + browser-source overlay | RTMP ingest (e.g. AWS IVS, Mux) for own player |
| Auth | Phone OTP (Twilio), OTPless, Google OAuth, SSO for internal tools | Firebase Auth, Auth0, Supabase Auth |
| Payments (India) | Razorpay + IAP | Cashfree, PayU, Stripe (intl) |
| Engagement | MoEngage + Firebase | CleverTap, OneSignal, Braze |
| Edge | Cloudflare + CloudFront | Either one alone is usually enough |

**Suggested further study (hands-on):**
- Open a live match page in Chrome DevTools → Network tab, watch how often the scorecard endpoints refresh, and look at the JSON shapes.
- Read `robots.txt` and one gz sitemap to understand programmatic SEO.
- Paste a player or tournament URL into Google's Rich Results Test to see the JSON-LD.
- Compare the App Store release notes month by month to see their shipping cadence.

---

## 23. Sources

**Primary (observed directly):**
- https://cricheroes.com/ and its sub-pages: /aboutus, /founders-note, /cricheroes-pro, /paid-services, /live-stream-cricket-matches, /crichereos-capture, /cricket-score-ticker-overlay, /white-label-app, /your-web, /super-sponsor, /community, /associations, /cricket-scorers, /cricket-umpires, /cricket-academies, /faq, /careers, /privacypolicy, /terms-of-services
- https://cricheroes.com/robots.txt and https://cricheroes.com/sitemap.xml (+ child sitemaps)
- Public JS/CSS bundles on https://next.cricheroes.com/_next/static/
- HTTP headers and DNS for cricheroes.com, next.cricheroes.com, api.cricheroes.in, media.cricheroes.in, images.cricheroes.in, store/iframe/ticker-admin/awards.cricheroes.com, crhero.link, crichero.es

**Secondary:**
- Apple App Store listing: https://apps.apple.com/in/app/cricheroes-cricket-scoring-app/id1222844050
- AppGoblin (Android SDK summary, installs): https://appgoblin.info/apps/com.cricheroes.cricheroes.alpha
- Quash release-health tracker: https://quashbugs.com/release-health/cricheroes
- CricHeroes blog: https://blog.cricheroes.com/
- CricHeroes Medium (live streaming article): https://medium.com/cricheroes/want-a-tv-like-experience-for-your-local-cricket-tournaments-start-online-live-streaming-8871d9e23390
- YourStory Tech30 profile (2018): https://yourstory.com/2018/10/cricheroes-ahmedabad-based-app-aims-to-find-the-future-icons-of-indian-cricket

*Report compiled December 2026. Platform details change frequently. Re-verify versions and numbers before relying on them.*
