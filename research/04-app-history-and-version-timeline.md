# CricHeroes: App history and version-by-version timeline (2016 → 2026)

> **What this is:** how the CricHeroes app and website looked and worked at launch, and how features were added version by version over 10 years.
>
> **How it was built (Dec 2026):**
> - **iOS release notes**: 222 versions recovered from the App Store version history (15 archived copies of the App Store page on the Wayback Machine, 2019–2026, plus the live page). Full raw log: [05-ios-release-notes-full-log.md](05-ios-release-notes-full-log.md).
> - **Android**: 12 archived copies of the Google Play page (2019–2026), giving version, size, installs, rating and "What's new".
> - **Website**: 14 archived copies of the homepage (cricheroes.in 2016–2024, cricheroes.com 2024–2026), giving the feature lists, navigation and front-end tech.
> - **Screenshots**: official App Store screenshots from each era, saved in [assets/app-screenshots/](assets/app-screenshots/).
>
> **Known gaps:** no release notes exist before Nov 2017 (Android 1.x) or for Dec 2021 → Jun 2022 (v8.0–8.2) and Jan → May 2024 (v10.0–10.2). Some Medium and YourStory articles on early history could not be accessed.

---

## Table of contents
1. [The 10-year timeline at a glance](#1-the-10-year-timeline-at-a-glance)
2. [Before launch: the 2016 pre-launch site](#2-before-launch-2016)
3. [Version 1: what the app could do at launch (Oct 2016)](#3-version-1-at-launch)
4. [Platform rollout: Android first, iOS later](#4-platform-rollout)
5. [Era by era: version-by-version changes](#5-era-by-era)
6. [How it looked: visual evolution of the app](#6-how-the-app-looked)
7. [How the website evolved (design, navigation, tech)](#7-website-evolution)
8. [Version numbering and release cadence](#8-versioning-and-release-cadence)
9. [Growth signals over time (installs, ratings, users)](#9-growth-signals-over-time)
10. [Feature "first seen" index (A–Z)](#10-feature-first-seen-index)
11. [What the history teaches (patterns)](#11-what-the-history-teaches)
12. [Sources](#12-sources)

---

## 1. The 10-year timeline at a glance

| Year | Big theme | Headline launches (first seen) |
|---|---|---|
| **2016** | **Birth: scoring app** | Pre-launch site (Sep). First match scored **17 Oct 2016**. Android **private beta** (Dec). Ball-by-ball scoring, teams, live scores, profiles, leaderboards. |
| **2017** | Tournaments and associations | Tournament pages (schedule, points table with NRR, leaderboard, sponsors, gallery). First cricket association. iOS app released (viewing only). Website adds academies, grounds, scorers, umpires, commentators. Premium add-ons: Power Promote, Super Sponsor, White-Label App. |
| **2018** | Content + **PRO (first paid product)** | **v2.0** Cricket Feed (videos, tips, news, quiz, poll). **v3.0 CricHeroes PRO + CricInsights**. Compare, Tournament Insights, **Wagon Wheel**, **MVP**, **Badges**, Truecaller sign-up. |
| **2019** | iOS catches up + **marketplace** | **v4.0: scoring arrives on iPhone** (Feb). Monthly PRO, NRR calculator, iPad, **QR codes**, new player profile, **CricHeroes Market** (v5.0), dropped-catch recording, CricBaba videos. Score ticker and streaming era begins. |
| **2020** | **Social + live streaming** | Innings of 2019 recap, virtual toss, fielding stats, **Live Streaming for all** (v6.1), CricInsights 2.0, **Stories**, **Chat**, **DLS method**, nearby matches map, reactions and comments, PRO Infinity, **Live Stream 2.0** (video per ball). Looking For. |
| **2021** | Formats + recognition | Certified umpire badges, Explore tab, Super Over, auto ball-by-ball video, **The Hundred** format, **CH Leaderboard** (city/state/country), **Pair cricket**, verified teams, CricHeroes Awards. |
| **2022** | **Video era (Shots, highlights)** | CricPay (team expenses), batter tags, **DMs**, Facebook live, **Shots** (short videos), **Watch** tab, shot type in scoring, **Score Ticker in-app**, scorecard + stream merged, **auto match highlights**, ICC new playing conditions, **Box cricket** mode. Account deletion. |
| **2023** | Ecosystem + Apple features | Awards show, **WhatsApp login (OTPless)**, self-serve Super Sponsor, **Book A Ground**, stream themes, bowler tags, **badge leaderboard**, **Live Activity / Dynamic Island**, **Impact Player**, Looking For v2.0, **CricHeroes Store**. |
| **2024** | **AI highlights** + Pro community | Challenges, **Pro Club**, CRED-coins PRO offer, new search, iOS 18 widgets, **Apple Watch** live activity, **AI-generated match and player highlights** (v10.7), official leaderboards for scorers/umpires/commentators. Website rebuilt on **Next.js** at cricheroes.com. |
| **2025** | Live experience + on-device AI | **Dugout** (live match room), team attendance, Apple Intelligence profile pics and logos, matches-of-interest feed, tournament heroes auto-published, **AI news articles and AI live commentary** (iOS 26), stream replay, personalised insights, Stories v2. |
| **2026** | **10-year redesign** | Women's leaderboard, **liquid-glass UI**, Highlights Pass, **English willow bats**, Fighter of the Match, **Siri** integration, **AI insights per shot**, **dark mode + "Pavilion" design system** (v26.10), 3D badges. **Capture** streaming device on the website (exact launch date unknown). Website moved to Next.js 16 App Router. |

---

## 2. Before launch (2016)

**Archived page: cricheroes.in, 26 Sep 2016** (pre-launch). [View it on the Wayback Machine](https://web.archive.org/web/20160926094240/http://cricheroes.in/)

- Title: **"CricHeroes | Your Cricket Network"**; tagline **"Your social cricket network"**.
- Hero: *"Launching Soon… An app for the passionate cricketer in you. Add a Team, Arrange a Match, Score a Match, Share Moments, Be a CricHero, Relive the Match - Forever!"*
- **Growth hack:** *"Get a FREE t-shirt & a VIP access to the app! Register and get a unique promo code"*: a waitlist with a referral incentive.
- Navigation was just **Features · About · Contact**.

**Archived page: 3 Dec 2016:** *"Launched in private beta…"* with a **"Download Android App"** button and a new **Live Scores** link. **[Observed]**

---

## 3. Version 1 at launch

The first match was scored on **17 October 2016** (Android, private beta). The 2016 website listed exactly **10 launch features**:

| # | Launch feature | What it meant (2016 wording) |
|---|---|---|
| 01 | **Ball to Ball Scoring** | "Stop using painful paper scorecards and score your matches … just like an international match." |
| 02 | **Add Your Team** | Create your team, keep individual records forever. "No more fights about the top performers, data speaks for itself!" |
| 03 | **Live Scores** | Share live scores with the world; explore live local matches around you. |
| 04 | **Analyse** | Stats and records of your team members and nearby teams. |
| 05 | **Arrange A Match** | Find and challenge local teams. |
| 06 | **Be a CricHero** | Recognition for performances. |
| 07 | **Follow Teams and Players** | Follow local teams and players. |
| 08 | **Leaderboard** | Top batsman, bowler and fielder. |
| 09 | **Share** | Share live scores, photos, videos. |
| 10 | **Your Cricket Profile** | "Flaunt it like an international cricketer on social media." |

**How the first scoring worked [Stated in press]:** it was designed to work "almost like a calculator". The scorer just taps the runs, and they are automatically credited to the striker. The founder spent about **four months building the first scoring model**. Players were identified by **mobile number**, so anyone added to a team could later claim their stats (a core design that survives to today).

**What v1 did NOT have** (added later, see section 5): tournaments, PRO/insights, wagon wheel, badges, MVP, iOS scoring, live video streaming, market/ecosystem, DMs, AI.

---

## 4. Platform rollout

| Platform | When | Notes |
|---|---|---|
| **Android** | Oct–Dec 2016 (private beta) → public 2017 | The original platform. Play Store "first released" date per AppGoblin: **2017-05-11** (public listing). Package `com.cricheroes.cricheroes.alpha`: the "alpha" from the beta days never changed. |
| **Website** | 2016 (cricheroes.in) | Marketing site + live scores; later public scorecards, profiles and admin panels. |
| **iOS (iPhone)** | 2017 (app id 1222844050) | **Viewing only for 2 years**: follow scores, profiles, feed. Tournaments could be registered from v3.3 (Sep 2018). **Scoring arrived only in v4.0 (13 Feb 2019).** |
| **iPad** | v4.1 (Mar 2019) | "Made the app iPad compatible for the lovers of big screen." |
| **Apple Live Activities / Dynamic Island** | v9.6 (Sep 2023) | Live scores on the lock screen. |
| **Apple Watch** | v10.6 (Sep 2024) | Live Activity on the watch ("Sir, score kya hua hai?"). |
| **Control Centre widgets, custom icons** | v10.6 (Sep 2024) | iOS 18 features. |
| **Apple Intelligence** | v11.1.4 (Apr 2025), v11.5 (Sep 2025) | Image Playground logos; on-device AI news articles and commentary. |
| **Siri** | v26.7.2 (Jul 2026), v26.9 (Sep 2026) | "Follow match", insights, messaging via Siri. |
| **White-label apps** | from 2017 | Published under the same developer account, e.g. **Atlanta Cricket League Scoring**, **BCB Match Centre** (Bangladesh Cricket Board), **Utah Cricket Association** (2023). |
| **Side products (2020–2023)** | | **The Academy App** (academy management), **Booking Manager App** (ground bookings), **CricHeroes11** (fantasy cricket). Listed on the website in 2020–2023; removed from navigation by 2024. |

---

## 5. Era by era

The notes below come from official release notes, condensed. Versions are iOS unless marked **(Android)**. For every word of every release, see [05-ios-release-notes-full-log.md](05-ios-release-notes-full-log.md).

### 5.1 · 2017: tournaments, associations, premium add-ons
*(No archived release notes before v1.6.1; the website shows what was added.)*
- **Tournament pages** (by Dec 2017): branding (banner/logo), schedule, **leaderboard**, **points table using the BCCI NRR formula**, sponsors, teams, gallery, rules, "CricHeroes" (heroes of past matches). *"Score local cricket tournaments just like the IPL!"*
- **Associations**: state and district association sections. The first association joined in 2017.
- **Directory (ecosystem) beginnings:** Academies, Grounds, Scorers, Umpires, Commentators, News, Cricket Tips, FAQs.
- **Premium add-ons:** **Power Promote** (promote a tournament), **Super Sponsor**, **White Label App**.
- Available in **24 countries** (Dec 2017 site list: India, Canada, Kenya, UK, USA, UAE, Pakistan…).
- v1.6.1 (Nov 2017), v1.6.2 (Dec 2017): bug fixes.

### 5.2 · 2018: content feed and the first paid product (PRO)
| Version | Date | What was added |
|---|---|---|
| **2.0** | 5 Jan 2018 | *"Biggest update since the beginning"*: **Cricket Feed**, cricket videos, tips, news, **quiz**, **poll**. |
| 2.1–2.1.2 | Jan 2018 | iOS 11 support, **player mini-profile**. |
| 2.1.3 | 6 Feb 2018 | **Profile completeness indicator**, district vs state associations split, news UI. |
| **2.2** | 28 Mar 2018 | **Add a tournament** from the app, improved scorecard, **team leaderboard**, **fielding leaderboard**. |
| **3.0** | 3 Jun 2018 | 🔑 **CricHeroes PRO membership + CricInsights** (first monetisation for players). |
| 3.0.1 | 12 Jun 2018 | **Compare** yourself with any player (PRO); tournament winner/runner-up auto-posted to feed. |
| 3.0.2 | 21 Jun 2018 | **15-day free PRO trial**, better navigation. |
| **3.1** | 26 Jul 2018 | **Tournament Insights**, **Wagon Wheel**, **MVP (Most Valuable Player)** for match and tournament. |
| 3.2 | 23 Aug 2018 | Redesigned player, team and tournament profiles; global search; **notification preferences**. |
| 3.3 | 26 Sep 2018 | **Upcoming and live match insights** (PRO); register a tournament on iOS ("next step… scoring module, fingers crossed!"). |
| 3.3.2 | 1 Nov 2018 | **Redesigned scorecard**, faster sharing, **quick sign-up with Truecaller**. |

Website (Aug 2018) also shows: **Badges** ("unlock a virtual badge for every cricketing achievement"), **ICC / Club / Other associations**, **Cricket Shops**, **CricInsights** page, **CH T-shirts** (first merchandise).

### 5.3 · 2019: scoring on iPhone and the marketplace
| Version | Date | What was added |
|---|---|---|
| 3.3.4 | 17 Jan 2019 | **Team compare** insights, iOS 12. |
| **4.0** | 13 Feb 2019 | 🔑 **Scoring is available on iPhones**: individual and tournament matches. |
| **4.1** | 20 Mar 2019 | **PRO monthly plan**, **quick insights** (pre-match tips), scoring completed, **upcoming tournaments near you**, **overs view in commentary**, **iPad support**. |
| 4.1.1 | 30 Mar 2019 | **Smart NRR calculator** ("No need to contact CricHeroes to find out how many runs you need"). |
| (Android) 4.3 | Mar 2019 | **IPL team stickers/hashtags** on profile photo; promote **videos** of tournaments, not just banners. |
| **4.2** | 3 May 2019 | **QR code for every player and team**, **new player profile**, **find friends** (contacts), **invite teams with PIN**, **ratings and reviews** for grounds, shops and academies (ecosystem redesign). |
| 4.3 | 26 Jun 2019 | **Captaincy records**, **dropped-catch recording**, innings/spell insights from the scorecard, **self-registration** for academy/ground/shop and umpire/scorer/commentator, year-wise stats filter, walkover/abandon, logout from all devices. |
| **5.0** | 30 Jul 2019 | 🔑 **CricHeroes Market**: buy/sell products, services and skills ("where cricket meets business"). |
| 5.1 | 15 Aug 2019 | Redesigned **global search**, quick search, **viewers' insights** (next batter/bowler during live matches), all-matches view. |

Website 2019: **"CricBaba"** comedy video series promoting data-driven captaincy; "World's Number 1 Cricket Scoring App" title. The company timeline marks 2019 as **CricHeroes Stream + Ticker** (score overlay for streamers).

### 5.4 · 2020: social features and live streaming for everyone
| Version | Date | What was added |
|---|---|---|
| **5.5** | 4 Jan 2020 | **"Innings of 2019"** (first yearly recap), live quick insights, **fielding events** (runs saved, missed, brilliant/dropped catch), **virtual toss**. |
| 5.5.2 | 30 Jan 2020 | **Ball-by-ball view of an innings**, **transfer scoring** to another scorer, bowling side, **Emerging Cricket** news integration. |
| 5.5.4 | 21 Feb 2020 | **PRO T-shirt** with yearly PRO, **gift a PRO membership**, **Market stories**, tournament **bonus points**. |
| **6.0** | 14 Apr 2020 | **Edit completed scorecards**, **fielding insights**, **rate officials**, **daily top performers** leaderboard. |
| **6.1** | 19 May 2020 | **Ground insights**, scoring quick options, start match with **OTP** (no admin needed), bowling quota, add player via link, 🔑 **Live Streaming for all from iPhone**. |
| 6.2 | 8 Jun 2020 | 🔑 **CricInsights 2.0** (best bowlers against a batter, captaincy analysis), tournament awards, redesigned share cards. |
| **6.3** | 11 Jul 2020 | 🔑 **Stories**, **in-app Chat** (Market and Looking), new **OUT screen**, new nav bar and top bar. |
| **6.4** | 12 Aug 2020 | **DLS method**, **tournament QR code**, **nearby matches on a map**, chat location sharing. |
| 6.5 | 10 Sep 2020 | **Reactions and comments** on feed ("Well played", "Respect"), **PRO landing page** (partner benefits). |
| (Android) 6.9 | Nov 2020 | Live-streamed matches in the feed, tournament-wise stat compare, **excellent catch and saved runs counted in MVP**. |
| **6.6** | 9 Dec 2020 | **PRO Infinity** plan, 🔑 **Live Stream 2.0**: **video of every ball attached to the commentary**, almost real time. |

Website 2020: login with **My Matches / My Tournaments / Organiser Admin**; new nav sections **ECOSYSTEM, MARKET, LOOKING, Premium (PRO, Tournament Plus, Live Stream, Your App…)**; "More than **5 million** cricketers trust CricHeroes".

### 5.5 · 2021: new formats, recognition and leaderboards
| Version | Date | What was added |
|---|---|---|
| 6.7 | 27 Jan 2021 | Live streams on the feed, easier add-players, comment-reply notifications, **CricInsights education videos**. |
| 6.8 | 26 Feb 2021 | **Certified umpire badges** (CricHeroes umpiring course), **public stats filter** (PRO), square/circle profile pics, daily top performer card. |
| 6.9 | 24 Mar 2021 | **Featured tournaments**, **multiple powerplays**, share video of every ball, team stat filters. |
| **7.0** | 22 Apr 2021 | Match insights revamp, 🔑 **Explore** tab, **extended commentary**, **partnership analysis**. |
| 7.1 | 4 May 2021 | New start-match flow, **custom wide/no-ball rules**. |
| 7.3 | 4 Jun 2021 | **Live-match edit**, match status (drinks, strategic timeout), **vaccination stickers** (COVID era). |
| 7.4 | 27 Jun 2021 | **Auto ball-by-ball video** in live stream, **buy live stream in advance**. |
| 7.5 | 26 Jul 2021 | **Super Over scoring**, innings insights (PRO), daily centurions/fifers stories, **minutes on pitch**. |
| 7.6 | 27 Aug 2021 | **The Hundred** format, **challenge nearby teams**, **brand stores** in Market. |
| **7.7** | 21 Sep 2021 | 🔑 **CH Leaderboard**: city, state and country ranks; daily, weekly and monthly top performers. |
| 7.8 | 21 Oct 2021 | **Pair cricket** scoring (box cricket), **verified teams** (11+ verified players), feed **shortcuts**, redesigned notifications. |
| (Android) 8.0.4 | Jan 2022 | **"Innings of 2021"** recap. |

The company timeline marks 2021 as the first **CricHeroes Awards**. Website (Jul 2021): "**8 million** cricketers"; nav adds **NETWORK**, **Fantasy Admin**; products menu lists **The Academy App, Booking Manager, CricHeroes11 (fantasy)**.

### 5.6 · 2022: the video era (Shots, highlights, ticker)
*(v8.0–8.2, Dec 2021 → May 2022, are missing from the archive.)*
| Version | Date | What was added |
|---|---|---|
| **8.3** | 8 Jun 2022 | **CricPay** (team expense manager), **batter tags** (Steady, Classicist, Accumulator, Hard Hitter, Destroyer), **Direct Messages**. |
| 8.4 | 28 Jun 2022 | Faster add-teams, upgraded leaderboard and points table. |
| 8.4.2 | 19 Jul 2022 | **Delete account from the app** (store-policy compliance). |
| 8.4.4 | 3 Aug 2022 | **Live stream to Facebook** profiles and pages. |
| **8.5** (Android 9.0) | 11 Aug 2022 | 🔑 **CricHeroes Shots** (short videos from streamed matches), **restructured bottom navigation** with a new **Watch** section. |
| 8.6 | 17 Sep 2022 | Start-a-match **approval in app**, **shot type + wagon wheel** in scoring, **bulk add players**, 🔑 **buy Score Ticker in app**, iOS 16 / iPhone 14 Pro. |
| 8.7 | 7 Oct 2022 | **Scorecard + live stream merged** into one screen, tag friends in comments. |
| **8.7.2** | 20 Oct 2022 | 🔑 **Automatic match highlights** for streamed matches; **ICC new playing conditions** (new batter on strike after a catch; Mankad = run out). |
| 8.7.3 | 15 Nov 2022 | Team profile awards and leaderboard. |
| 8.8 | 10 Dec 2022 | **Box cricket mode** (no wagon wheel), **CricPay with UPI**, custom-ball formats (50/60/70-ball). |

Company timeline: **1 crore (10M) users** reached in 2022.

### 5.7 · 2023: ecosystem features and Apple features
| Version | Date | What was added |
|---|---|---|
| 8.9 | 6 Jan 2023 | **Negative runs** in box cricket, curated highlights, **shots analysis**. |
| **9.0** | 13 Feb 2023 | **CricHeroes Awards 2022** show, schedule as image, **head-to-head** stats, 🔑 **WhatsApp login (OTPless)**. |
| 9.1 | 18 Mar 2023 | **Self-serve Super Sponsor**, new filter design across the app. |
| 9.1.3 | 23 Apr 2023 | Highlight notifications, better **auto-schedule**. |
| **9.2** | 1 Jun 2023 | 🔑 **Book A Ground** (select cities), PRO batting/bowling insights upgrade, **team QR code**, leaderboard stories, ground profiles. |
| 9.3 | 27 Jun 2023 | **Live stream ticker themes**, DM in ecosystem, ground-owner booking management. |
| 9.4 | 20 Jul 2023 | **Bowler tags** (Underdog, Wildcard, Economist, Spearhead), post-match insights, resume streaming. |
| 9.5 | 3 Aug 2023 | **Badge leaderboard**, badge stories, "My Cricket" discover. |
| **9.6** | 14 Sep 2023 | **New onboarding**, 🔑 **Live Activity + Dynamic Island**, 50% off first stream, ground slots as stories. |
| 9.7 | 5 Oct 2023 | **Badges revamp**. |
| 9.8 | 31 Oct 2023 | **Pre-match insights**, **Looking For v2.0**, 🔑 **Impact Player** rule. |
| 9.8.2–9.8.4 | Nov 2023 | **Sponsors shown during live stream**, ground profiles, safer DMs, **DM the captain**. |
| 9.9 | 2 Jan 2024 | **Innings of 2023**, **Awards 2023**, **BookMyGround stories**; (Android 10.7) **Home/Away** tournament labels. |

Company timeline: **CricHeroes Store** (2023), later branded **"The Dressing Room"** and the **22 Yards** apparel line.

### 5.8 · 2024: AI highlights and the Pro community
*(v10.0–10.2, Jan → May 2024, are missing from the archive.)*
| Version | Date | What was added |
|---|---|---|
| 10.2.1 | 14 May 2024 | **Add teams via link**, bulk player add. |
| 10.2.3 | 4 Jun 2024 | 🔑 **Challenges** (monthly), faster scoring. |
| **10.3** | 19 Jun 2024 | 🔑 **Pro Club** (a community space for PRO members), streaming reliability. |
| 10.3.2 / 10.3.3 | Jul 2024 | **World Cup themes**, faster wagon wheel, captain-shares-link onboarding. |
| 10.4 | 7 Aug 2024 | Updated PRO privileges, **new past-match scorecard design**. |
| 10.4.3 | 23 Aug 2024 | **PRO with CRED coins** (partner offer). |
| 10.5 | 3 Sep 2024 | 🔑 **Rebuilt search** ("Our search feature wasn't great"), **free promotion of new tournaments to past participants**, innings insights redesign. |
| **10.6** | 17 Sep 2024 | **iOS 18 custom icons**, **Control Centre widgets**, **Apple Watch Live Activity**, StandBy mode. |
| **10.7** | 1 Oct 2024 | 🔑 **AI-powered highlights**: *"For the first time in cricket history"*, auto match highlights + **player highlights**, more widgets. |
| 10.7.1 | 19 Oct 2024 | Instagram-style sharing, upgraded DMs. |
| 10.7.2 | 26 Oct 2024 | **One-day streaming plan**, Diwali store sale. |
| 10.7.4 (Android 11.8) | Nov 2024 | **Flip mini-profile** for instant insights, swipe between players. |
| 10.7.5 | 21 Nov 2024 | **Official leaderboards for scorers, umpires, commentators**; Looking upgrade. |
| 10.7.6 | 10 Dec 2024 | Super Sponsor with logo links to WhatsApp/website. |
| 10.7.7 / 10.7.8 | Dec 2024 / Jan 2025 | **Innings of 2024** recap (rankings, favourite ground, distance run between wickets). |

Website: **cricheroes.in → cricheroes.com**, rebuilt on **Next.js** (Feb 2024). New tagline **"Your Cricket Matters"**. Company timeline: **1 crore matches** reached in 2024.

### 5.9 · 2025: the live experience and on-device AI
| Version | Date | What was added |
|---|---|---|
| (Android) 11.9.6 | Feb 2025 | **Squad banners** and **match / face-off banners** for social sharing. |
| **11.0** | 6 Mar 2025 | 🔑 **Dugout**: live match room with updates, CricInsights, **live chat** and reactions. |
| 11.1.1 | 12 Mar 2025 | **Team attendance** (players mark availability). |
| 11.1.2 | 19 Mar 2025 | Ball-by-ball updates in Dugout. |
| 11.1.4 | 1 Apr 2025 | **AI-generated profile pics and logos** (Apple Intelligence Image Playground), sponsor visibility. |
| 11.1.8 | 29 Apr 2025 | Smarter search, **private team attendance**, redesigned DMs. |
| 11.3 | 6 Jun 2025 | 🔑 **Matches of Your Interest** home feed, Find Friends. |
| 11.3.3 | 12 Jun 2025 | **New animated live-stream tickers**. |
| 11.3.5 | 2 Jul 2025 | **Match official badges**, **auto-published tournament heroes**, faster team insights. |
| 11.3.6 | 10 Jul 2025 | **Request AI highlights**. |
| 11.4 | 9 Aug 2025 | **Real-time player recognition** for milestones. |
| **11.5** | 14 Sep 2025 | 🔑 **Apple Intelligence (iOS 26), on device**: **AI news articles** from performances, **AI live commentary**. |
| 11.5.2 | 18 Sep 2025 | **Replay** of the last ball during mobile streaming. |
| 11.6 | 17 Oct 2025 | "A fresh look in progress" (start of the redesign). |
| 11.6.3 | 21 Nov 2025 | Matches of interest widened (contacts, nearby, popular, city). |
| 11.6.6 | 20 Dec 2025 | **Personalised post-match insights**. |
| 11.6.7 | 28 Dec 2025 | **Stories** for scores/badges/ranks, **gear recommendations after every match** (store), redesigned **CricHeroes Stream**. |

### 5.10 · 2026: the 10-year redesign
| Version | Date | What was added |
|---|---|---|
| 11.7 | 7 Jan 2026 | **Cricket Year Recap 2025**. |
| 11.7.6 | 2 Mar 2026 | 🔑 **Women's leaderboard** (batting, bowling, fielding). |
| **26.03.1** | 11 Mar 2026 | **New version scheme (YY.MM)**. **Liquid-glass theme**, smoother home, **Highlights Pass** (10 matches). |
| 26.3.4 | 26 Mar 2026 | **All live-streaming matches in one place**. |
| 26.4.1 | 13 Apr 2026 | **Network Stories** ("+ Story"). |
| 26.5.1 | 6 May 2026 | **Live-match insights**; past-match insights inside the scorecard. |
| 26.5.4 | 20 May 2026 | 🔑 **English willow bat series** (4 bats): physical products. |
| 26.5.5 / 26.6.x | May–Jun 2026 | **Fighter of the Match** (best player on the losing side), structured support. |
| 26.7.1 | 2 Jul 2026 | **Congratulate match heroes**, real-time innings insights. |
| 26.7.2 | 16 Jul 2026 | **Follow matches with Siri**. |
| 26.8.2 | 28 Aug 2026 | Own photos on trophy cards, stories from contacts, smart "Current Form" filters. |
| **26.9.1** | 14 Sep 2026 | 🔑 **AI insights for every highlight** (score per shot and delivery), loop/slow-mo/GIF highlights, smarter Siri, richer AI commentary. |
| **26.10.1** | 15 Oct 2026 | 🔑 **"10 years of CricHeroes"**: **dark mode**, **Action Button** (start match, tournament, go live), powerful filters, **"Pavilion" design system**. |
| 26.11.1 | 6 Nov 2026 | Tap a stat (30s, 50s, 100s, 3- and 5-wicket hauls) to see the matches behind it. |
| 26.12.1 | 3 Dec 2026 | **3D badges**, monthly filter on all leaderboards, "other ball" team leaderboard. |

Also on the website by 2026: the **CricHeroes Capture** plug-and-play streaming camera (no release note names its launch date), the founder's 10-year note ("The Status Machine of Grassroots Cricket"), and the homepage rebuilt as a 10-year story.

---

## 6. How the app looked

Official App Store screenshots from each era, saved locally:

### 2019: dark scoring screen, red header (logo "Your ~~social~~ cricket network")
| | | |
|---|---|---|
| ![2019 scoring](assets/app-screenshots/2019-1.jpg) | ![2019](assets/app-screenshots/2019-2.jpg) | ![2019 live scores](assets/app-screenshots/2019-3.jpg) |

- **Scoring screen:** a dark theme with a translucent stadium photo, a big score ("8/0 (0.5/16)"), striker and non-striker, and the last balls as round chips.
- **Live score screen:** a **red app bar**, tabs **INFO · SUMMARY · SCORECARD · COMMENTARY · ANALYSIS**, a green "INSIGHTS" button (PRO upsell), view counts ("1730 Total Views, 250 Live Viewers"), and a "WATCH LIVE" banner.
- Branding: the red ball logo; *"social"* is struck through in the tagline, a playful hint that the app had moved from a social network to a cricket network.

### 2021–2025: iPad layout and the scoring keypad
| | |
|---|---|
| ![2021 iPad scoring](assets/app-screenshots/2021-1.jpg) | ![2023 marketing](assets/app-screenshots/2023-5.jpg) |

- The iPad scoring keypad, unchanged for years: 0–6 run buttons, **WD / NB / BYE / LB**, **UNDO**, **OUT**, and a "5,7" button for rare runs.
- 2023 store art: *"Trusted by **20+ Million** Cricketers"*.

### 2025: the stream inside the scorecard
![2025 scorecard with stream](assets/app-screenshots/2025-5.jpg)

- **Live video sits on top of the scorecard**, with the **score ticker overlaid on the video**, then tabs **INFO · SUMMARY · SCORECARD · COMMS · SQUADS**. A "VDO" toggle switches video on and off. The red header is still the brand colour. *"Join 40M+ cricketers."*

### 2026: liquid glass, rounded cards, AI tabs
| | |
|---|---|
| ![2026 home](assets/app-screenshots/2026-1.jpg) | ![2026 match](assets/app-screenshots/2026-3.jpg) |

- **Home** is now a social feed: **stories row** at the top, **"Matches of your interest"** cards, chat and notification icons, a **"+" Action Button** in teal.
- **Match screen:** glass-style floating header buttons, video with ticker, tabs **Info · Summary · Scorecard · Highlights · AI Comms**, and **"Performance Insights"** cards with AI text ("Your contribution was 12% of your team's total effort…").
- **Lock-screen Live Activity** with a team logo, batters, target and required run rate.
- *"Join 5.1 Cr+ cricketers."*

**Design-language summary:**
| Period | Look |
|---|---|
| 2016–2018 | Material-style Android UI, red brand, dark scoring screen |
| 2018–2020 | Red app bar, tabbed match screens, PRO "Insights" upsell buttons, redesigned scorecard (v3.3.2), new nav/top bar (v6.3) |
| 2022 | Bottom navigation restructured with a **Watch** tab (v8.5) |
| 2023 | New onboarding (v9.6), new filter design (v9.1), revamped badges (v9.7) |
| 2024–2025 | Instagram-like sharing, flip mini-profiles, Dugout live room, animated tickers |
| 2026 | **Liquid glass** (v26.03), **dark mode + Pavilion design system** (v26.10), 3D badges |

---

## 7. Website evolution

You can open each version in your browser via the Wayback Machine.

| Snapshot | Title / tagline | Navigation | Front-end tech (observed) |
|---|---|---|---|
| [Sep 2016](https://web.archive.org/web/20160926094240/http://cricheroes.in/) | "CricHeroes \| Your Cricket Network", "Launching Soon…" | Features · About · Contact | Static HTML, **Bootstrap**, **jQuery**, "dmaterial" (Material Design for Bootstrap), Owl Carousel, jQuery Typeahead, Google Analytics |
| [Dec 2016](https://web.archive.org/web/20161203221632/http://cricheroes.in/) | "Launched in private beta…" | + Live Scores, Download Android App | same |
| [May 2017](https://web.archive.org/web/20170516184731/http://cricheroes.in/) | Emotional poem hero ("From you, rose a Dhoni…") | Live Scores | Bootstrap 3.3.6 |
| [Dec 2017](https://web.archive.org/web/20171206051733/http://cricheroes.in/) | "The Ultimate Cricket Scoring App" | Associations · Tournaments · Power Promote · Super Sponsor · White Label App · Matches · More (News, Academies, Grounds, Scorers, Umpires, Commentators, Tips, FAQs) | same |
| [Aug 2018](https://web.archive.org/web/20180827003548/http://cricheroes.in/) | + "Introducing… the most advanced Cricket Insights" | + ICC/Club/Other associations, Cricket Shops, **CricInsights**, **CH T-Shirts** | + **video.js** (video player) |
| [Jul 2019](https://web.archive.org/web/20190722201435/http://cricheroes.in/) | "World's Number 1 Cricket Scoring App" | + **CricHeroes PRO** | same |
| [Aug 2020](https://web.archive.org/web/20200806071056/http://cricheroes.in/) | "5 million cricketers" | **Sign In** + My Matches / My Tournaments / **Organiser Admin**; LIVE SCORES · ASSOCIATIONS · TOURNAMENTS · MATCHES · **ECOSYSTEM** · **MARKET** · **LOOKING** · **Premium** · More (**The Academy App**, **Booking Manager App**, Tournament Guide, Blogs) | + **gtag (GA4)**, jQuery Cookie |
| [Jul 2021](https://web.archive.org/web/20210702121049/http://cricheroes.in/) | "8 million cricketers"; "CricHeroes is better on the app → SWITCH TO APP" | + NETWORK, **Fantasy Admin**, Products (**CricHeroes11**) | same |
| [Jun 2023](https://web.archive.org/web/20230602182240/http://cricheroes.in/) | "Making grassroots cricket better; one match at a time"; 10m+ Android / 1m+ iOS downloads | + **Association Admin**, **Ticker Admin**, **SCORE TICKER**, **YOUR WEB**, JOBS, Organize Tournament | + **AdSense** |
| [Feb 2024](https://web.archive.org/web/20240217072032/https://cricheroes.com/) | **Moved to cricheroes.com**; "Your Cricket Matters"; 14m+ / 2m+ downloads | HOME · … · **COMMUNITY** · **ADD ONS** | 🔄 **Rebuilt on Next.js (Pages Router, `__NEXT_DATA__`)**, Slick carousel |
| [Jul 2025](https://web.archive.org/web/20250714202534/https://cricheroes.com/) | "We make grassroots cricketers heroes"; 2.7Cr+ / 40L+ downloads | + **GO LIVE (with camera / with phone)**, **AWARDS**, **STORE** | Next.js, Google Ad Manager (GPT), extra ad scripts |
| Dec 2026 (live) | "Making grassroots cricket world-class": the 10-year story homepage | as in the main report | 🔄 **Next.js 16 App Router + React 19 + Turbopack** (see [main report §7](01-cricheroes-technical-report.md#7-frontend-tech-stack)) |

**Tech migration story [Observed]:**
```
2016–2023  cricheroes.in   → server-rendered pages + jQuery + Bootstrap 3 + Owl Carousel (classic multi-page site)
Feb 2024   cricheroes.com  → Next.js (Pages Router, __NEXT_DATA__), React; old .in domain 301-redirects to .com
2026       cricheroes.com  → Next.js 16 App Router (React Server Components), Turbopack, assets on next.cricheroes.com
```

---

## 8. Versioning and release cadence

**iOS version numbers over time:**
```
1.6.x (late 2017) → 2.0 (Jan 2018) → 3.0 PRO (Jun 2018) → 4.0 iPhone scoring (Feb 2019) → 5.0 Market (Jul 2019)
→ 6.0 (Apr 2020) → 7.0 (Apr 2021) → 8.x (2022) → 9.0 (Feb 2023) → 10.x (2024) → 11.0 Dugout (Mar 2025)
→ 11.7.6 (Mar 2026) → switch to calendar versioning: 26.03.1 (11 Mar 2026) → 26.12.1 (Dec 2026)
```
- A **major version roughly every year** until 2025. In March 2026 they switched to **CalVer (YY.MM.patch)**, which matches a monthly release train.
- **Android numbers ran ahead of iOS** (e.g. Android 9.0 = iOS 8.5 in Aug 2022; Android 10.7 = iOS 9.9 in Jan 2024; Android 12.5 = iOS 11.3.8 in Aug 2025). Both moved to **26.x** in 2026, so the platforms are now aligned.

**iOS releases recovered per year** (lower bounds, because of the archive gaps):

| 2017* | 2018 | 2019 | 2020 | 2021 | 2022* | 2023 | 2024* | 2025 | 2026 |
|---|---|---|---|---|---|---|---|---|---|
| 2 | 18 | 12 | 16 | 22 | 18 | 28 | 29 | 40 | 37 |

\* partial year in the archive. Cadence has roughly **tripled** since 2019: now about **3–4 releases a month**.

**Release-note style:** short, feature-led notes in 2018–2023; witty cricket puns for bug-fix releases from 2025 ("Bugs were trying to steal a single. We ran them out."; "We fixed the wides and no-balls").

---

## 9. Growth signals over time

**Android (from archived Google Play pages):**
| Date | Version | APK size | Min Android | Installs | Rating |
|---|---|---|---|---|---|
| Mar 2019 | 4.3.1 | 12 MB | 4.4+ | 1,000,000+ | n/a |
| Aug 2019 | 5.3.2 | 14 MB | 5.0+ | 1,000,000+ | n/a |
| Nov 2020 | 6.9 | 16 MB | 5.0+ | 1,000,000+ | n/a |
| May 2021 | 7.6.1 | 19 MB | 5.0+ | 1,000,000+ | n/a |
| Jan 2022 | 8.0.4 | 19 MB | 5.0+ | **5,000,000+** | n/a |
| Aug 2022 | 9.0 | n/a | n/a | 5M+ | 4.5 (110K reviews) |
| Jan 2024 | 10.7 | n/a | n/a | **10M+** | 4.5 (183K) |
| Nov 2024 | 11.8 | n/a | n/a | 10M+ | 4.6 (248K) |
| Feb 2025 | 11.9.6 | n/a | n/a | 10M+ | 4.7 (273K) |
| Aug 2025 | 12.5 | n/a | n/a | 10M+ | 4.7 (294K) |
| Jul 2026 | 26.7.1 | n/a | n/a | 10M+ | 4.5 (351K) |

**Registered-cricketer claims on CricHeroes' own pages and store art:**
| Year | Claim |
|---|---|
| Aug 2020 | 5 million cricketers |
| Jul 2021 | 8 million |
| 2022 | 1 crore (10M) users (company timeline) |
| 2023 | "20+ Million" (App Store art) |
| 2025 | "40M+" (App Store art) |
| Dec 2026 | "5.1 Cr+" / 5 Cr+ cricketers, 2 Cr+ matches, 150+ countries |

**Developer address history (Play listing):** "Digicorp House, Ambawadi, Ahmedabad" (2019–2022), then "Zion Z1, Bodakdev, Ahmedabad" (2024+). The early office sat inside Digicorp (a software services company), which is typical of a startup incubated by a services firm. **[Observed; interpretation Inferred]**

---

## 10. Feature "first seen" index

"First seen" is the earliest date this research found evidence for. Some features may have shipped earlier on Android.

| Feature | First seen | Where |
|---|---|---|
| Ball-by-ball scoring, teams, live scores, profiles, leaderboard, follow | Oct 2016 | v1 (Android) |
| Tournament pages, points table (NRR), sponsors | 2017 | website Dec 2017 |
| Power Promote, Super Sponsor, White-label app | 2017 | website Dec 2017 |
| Cricket Feed (videos, quiz, polls, news, tips) | Jan 2018 | iOS 2.0 |
| Team and fielding leaderboards | Mar 2018 | iOS 2.2 |
| **CricHeroes PRO / CricInsights** | Jun 2018 | iOS 3.0 |
| Wagon Wheel, MVP, Tournament Insights | Jul 2018 | iOS 3.1 |
| Badges | 2018 | website Aug 2018 |
| Truecaller sign-up | Nov 2018 | iOS 3.3.2 |
| **iPhone scoring** | Feb 2019 | iOS 4.0 |
| NRR calculator, iPad | Mar 2019 | iOS 4.1–4.1.1 |
| QR codes, find friends, ecosystem ratings | May 2019 | iOS 4.2 |
| **CricHeroes Market** | Jul 2019 | iOS 5.0 |
| Score ticker / streaming (company timeline) | 2019 | homepage timeline |
| Yearly recap ("Innings of …") | Jan 2020 | iOS 5.5 |
| Virtual toss, fielding events | Jan 2020 | iOS 5.5 |
| **Live streaming from phone (all users)** | May 2020 | iOS 6.1 |
| Stories, in-app chat | Jul 2020 | iOS 6.3 |
| DLS method, nearby matches map | Aug 2020 | iOS 6.4 |
| Reactions and comments | Sep 2020 | iOS 6.5 |
| PRO Infinity, video per ball (Live Stream 2.0) | Dec 2020 | iOS 6.6 |
| Super Over | Jul 2021 | iOS 7.5 |
| The Hundred format | Aug 2021 | iOS 7.6 |
| CH Leaderboard (city/state/country) | Sep 2021 | iOS 7.7 |
| Pair cricket, verified teams | Oct 2021 | iOS 7.8 |
| CricHeroes Awards | 2021 | homepage timeline |
| CricPay, batter tags, DMs | Jun 2022 | iOS 8.3 |
| Account deletion in-app | Jul 2022 | iOS 8.4.2 |
| Facebook live | Aug 2022 | iOS 8.4.4 |
| **Shots** (short videos), Watch tab | Aug 2022 | iOS 8.5 |
| Score Ticker purchase in app, shot type | Sep 2022 | iOS 8.6 |
| Automatic match highlights | Oct 2022 | iOS 8.7.2 |
| Box cricket mode, UPI | Dec 2022 | iOS 8.8 |
| WhatsApp (OTPless) login | Feb 2023 | iOS 9.0 |
| Book A Ground | Jun 2023 | iOS 9.2 |
| Bowler tags | Jul 2023 | iOS 9.4 |
| Badge leaderboard | Aug 2023 | iOS 9.5 |
| Live Activity / Dynamic Island | Sep 2023 | iOS 9.6 |
| Impact Player, Looking For v2 | Oct 2023 | iOS 9.8 |
| CricHeroes Store | 2023 | homepage timeline |
| Challenges, Pro Club | Jun 2024 | iOS 10.2.3 / 10.3 |
| Apple Watch, widgets | Sep 2024 | iOS 10.6 |
| **AI highlights (match + player)** | Oct 2024 | iOS 10.7 |
| Officials' leaderboards | Nov 2024 | iOS 10.7.5 |
| Dugout live room | Mar 2025 | iOS 11.0 |
| Team attendance | Mar 2025 | iOS 11.1.1 |
| AI profile pics/logos (Image Playground) | Apr 2025 | iOS 11.1.4 |
| AI news articles, AI commentary | Sep 2025 | iOS 11.5 |
| Stream replay | Sep 2025 | iOS 11.5.2 |
| Women's leaderboard | Mar 2026 | iOS 11.7.6 |
| Liquid-glass UI, Highlights Pass | Mar 2026 | iOS 26.03.1 |
| English willow bats | May 2026 | iOS 26.5.4 |
| Fighter of the Match | May 2026 | iOS 26.5.5 |
| Siri follow-match | Jul 2026 | iOS 26.7.2 |
| AI insights per shot | Sep 2026 | iOS 26.9 |
| Dark mode, Pavilion design system, Action Button | Oct 2026 | iOS 26.10 |
| 3D badges | Dec 2026 | iOS 26.12.1 |

---

## 11. What the history teaches

1. **Start with one painful job, done 10× better.** For two years v1 was *only* scoring plus profiles. Everything later stands on that data.
2. **Platform sequencing followed the users.** Android first (India's grassroots players are mostly on Android). The iPhone got **viewing first and scoring two years later** (v4.0, 2019), so engineering went where the users were.
3. **Monetise after the habit forms.** PRO arrived **20 months after launch** (Jun 2018), and only once there was enough personal data for insights to be valuable.
4. **Layering order:** scoring → social (feed, follow) → insights (PRO) → marketplace/ecosystem → streaming → video/shorts → AI. Each layer reuses the ball-by-ball data from the layer below.
5. **Streaming evolved in steps:** score ticker for pro streamers (2019) → phone streaming for all (2020) → video per ball (Dec 2020) → auto ball clips (2021) → Shots and auto highlights (2022) → **AI highlights** (2024) → AI insights per shot (2026) → own hardware (Capture, on sale by 2026).
6. **Keep up with real cricket rules.** DLS (2020), Super Over and The Hundred (2021), ICC 2022 playing conditions, Impact Player (2023), custom wide/no-ball rules. Grassroots players want to play "like the pros".
7. **Adopt new platform features quickly.** Live Activities (2023), Apple Watch and widgets (2024), Apple Intelligence (2025), Siri and liquid glass (2026). Being early on new Apple features helps them get featured on the App Store.
8. **Rituals drive retention.** The yearly "Innings of <year>" recap every January since 2020, the annual CricHeroes Awards, and monthly top-performer lists.
9. **Prune experiments.** Fantasy cricket (CricHeroes11), The Academy App, Booking Manager and CricPay appeared and then disappeared from the main navigation. Not every bet survives.
10. **The tech stack changed when the product's needs changed.** A jQuery site was enough for marketing (2016–2023). Once SEO across millions of pages mattered, they rebuilt on Next.js (2024) and later moved to the App Router and Server Components (2026).

---

## 12. Sources

**Archived pages (Internet Archive / Wayback Machine):**
- App Store listing id1222844050: 15 snapshots, Apr 2019 → Jul 2026 (e.g. https://web.archive.org/web/20190415015628/https://itunes.apple.com/us/app/cricheroes/id1222844050?mt=8)
- Google Play listing `com.cricheroes.cricheroes.alpha`: 12 snapshots, Apr 2019 → Jul 2026 (e.g. https://web.archive.org/web/20190405122350/https://play.google.com/store/apps/details?id=com.cricheroes.cricheroes.alpha)
- Homepage: cricheroes.in 2016–2024 and cricheroes.com 2024–2026 (links in section 7)

**Live pages (Dec 2026):**
- https://apps.apple.com/in/app/cricheroes-cricket-scoring-app/id1222844050 (current version history)
- https://cricheroes.com/ (10-year timeline), https://cricheroes.com/aboutus, https://cricheroes.com/founders-note
- https://appgoblin.info/apps/com.cricheroes.cricheroes.alpha (Android first-release date)

**Press (via search results):**
- YourStory Tech30 (Oct 2018): https://yourstory.com/2018/10/cricheroes-ahmedabad-based-app-aims-to-find-the-future-icons-of-indian-cricket ("works almost like a calculator", about 4 months to build the first scoring model, PRO ₹499/yr)
- CricHeroes blog: https://blog.cricheroes.com/?p=37 (17 Oct 2016 first match)
- Indiantelevision, on the Shots launch: https://indiantelevision.com/news-headline/cricheroes-surpasses-15-million-users-launches-shots-for-cricketers/

*Screenshots in `assets/app-screenshots/` are CricHeroes' official App Store promotional images, saved for study. They belong to CricHeroes.*
