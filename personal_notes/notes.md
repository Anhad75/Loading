# Personal Notes

## Current Scope

- Focus on football first. Do not expand to other sports until the football product is established.
- Record football match data and publish updates to the match stream whenever someone updates the score or other match details.
- For now, live streaming means live match-data updates only, not live video.
- Record the score and relevant match events for every participant.
- Automatically calculate useful football match, team, and player statistics from recorded events; identify which metrics matter and ensure calculations fit the match format and football rules.
- Create a way to verify that a match is genuine and that its recorded score and events are trustworthy; identify who is responsible for verification.
- Identify each player by their match role, such as striker, midfielder, defender, or goalkeeper, and indicate separately if they are the captain.
- Record the match location and timing.
- Explore microphone-based match entry: listen to a spoken update, interpret it, and use it to update the match data.
- Create a fair player scoring and ranking system that makes it easy to compare players within the same game format and across the platform, including individual rankings.
- Create a rough product map showing how the app's areas and user journeys fit together.
- Review the full football rulebook and use it to guide match recording and future features.

## Player Profiles

- Make profile registration simple; compare Google/Gmail sign-in with phone-number OTP sign-in.
- Assign every player account a unique, permanent backend ID when the account is created. Keep it unchanged across sign-ins and name changes, and use it to link the player's profile, statistics, and match records.
- Treat a player's display name as editable profile information, not as their identity key; changing the name must not detach them from previous matches.
- If a player already has a profile, attach that profile to the match.
- If a player does not have a profile:
  1. Enter the player's name manually in the match list.
  2. When the player creates or receives a profile later, link the earlier match entry to the player's permanent ID.
- Show each player's position/role in the match lineup to make players easier to identify.
- Build a lifetime player record, including stats, badges, leaderboard positions, awards, professional (PRO) insights, and highlights.
- Add milestone-based player rewards: for example, award a badge or achievement when a player reaches a set number of goals or matches played.
- Give players a profile page where they can manage their information and choose what is visible to others and what remains private.
- Let players indicate that they are looking for a team or are open to joining one.

## Football Match Events

- Record fouls and free kicks as clear match events, including the player involved, event time, and outcome where available.
- Make events easy for the match recorder to enter and easy for viewers to understand in the live match-data stream.

## Coach and Team Experience

- Provide a dedicated team area where coaches can manage their team.
- Let coaches send notifications to team members.
- Allow teams to be public or private. Support joining public teams, requesting access to private teams, and discovering nearby teams.
- Let players contact a team to ask to join, subject to privacy and messaging controls.
- Let a match organizer either select existing teams or create a new match and enter player names manually.

## Match Viewer Experience

- Provide a separate match-viewing area for people following a match.
- Include a cheering/support feature for viewers.

## Match Statistics Automation

- Calculate match and player statistics from recorded score and match events rather than requiring users to calculate them manually.
- Explore team metrics such as wins, draws, losses, goals for/against, goal difference, and competition points, plus player metrics such as appearances, goals, assists, and cards where data is recorded.
- Keep calculations accurate to the football format and only derive metrics supported by entered or verified data.

## First Football App: Launch Feature Model

Use the following ten cricket-app launch ideas as product inspiration, translating each into a football feature for the first football version:

1. **Match event-by-event scoring:** Record goals and other agreed football events as they happen, replacing paper scorekeeping with a clear digital match record.
2. **Add your team:** Create a team, manage its players, and keep match history and individual records connected to player profiles.
3. **Live scores:** Show live match scores and event updates inside this app's website and mobile app, and help users discover nearby matches. No YouTube or other external live-streaming platforms in the current scope.
4. **Analyse:** Show useful team and player statistics derived from recorded match events, including local comparisons where data and privacy settings allow.
5. **Arrange a match:** Find nearby teams and invite or challenge them, or start a match by selecting existing teams.
6. **Player recognition:** Recognize football performances through transparent player-of-the-match selections and milestone badges or achievements.
7. **Follow teams and players:** Let users follow teams and players to see their public profiles and match updates, subject to privacy controls.
8. **Leaderboards:** Provide football-relevant rankings, such as top scorers and role-aware player rankings, using clear rules and trustworthy match data.
9. **Share match information:** Make match pages and scorecards easy to share within the app ecosystem; decide separately whether shareable links outside the app are in scope. Live video sharing is not part of this version.
10. **Football profile:** Give every player a profile with identity-linked match history, position, stats, achievements, and controls for what is public or private.

## Future Ideas

- Explore AI-generated match insights, such as selecting the player of the match and explaining the reasons using recorded match data.
- Use the fair player scoring system to support player rankings and comparisons.
- Keep detailed analysis and other advanced insights for a later version.

## Platform Responsibilities

- **Website:** Build a complete football platform, not just an informational landing page. Use the supplied cricket-site structure as inspiration, study what each section is for, explain it clearly, and adapt suitable sections to football rather than copying cricket-specific pages or products.
- **Website architecture to explore:**
  - **Home:** Overview, discovery, and entry points for players and general visitors.
  - **Live matches:** Live score and match-data streams.
  - **Matches:** Match listings, scorecards, results, and match details.
  - **Tournaments:** Ongoing, upcoming, and past competitions, with tournament details and standings.
  - **Organizations:** Football associations, clubs, academies, and other relevant organizations.
  - **Network:** Community directory and a "looking for" area for players seeking teams and teams seeking players; consider coaches, referees, scorers, grounds, and organizers.
  - **Player and team areas:** Profiles, stats, teams, coach tools, rankings, rewards, and privacy controls.
  - **Tools and services:** Explain relevant products or add-ons as they are defined; keep live video out of current scope.
  - **Guides and support:** Football guides, rules, FAQs, news or articles, tournament organization, contact, and help.
- Prepare a clear project handoff for implementation: product scope and priorities, sitemap and user flows, screen requirements, wireframes/design guidance, data model and API contracts, roles and permissions, frontend/backend responsibilities, and acceptance criteria.
- Consider a blog for guides and updates, with readable, stable URL slugs for individual articles.
- **Website and mobile app:** Work together as connected surfaces over shared, permission-aware football data: the website supports discovery and viewing, while the mobile app is the main tool for recording and managing matches.
- **Mobile app:** Serve as the main tool for recording and managing football match data.
