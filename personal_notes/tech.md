# Technical Considerations

## Data Management

- Plan how match, player, team, statistics, badges, awards, and highlight data will be stored and managed.
- Keep recorded match data consistent so it can support player profiles, team tools, viewer features, and future insights.
- Assign each player account an immutable, unique backend ID at account creation. Use this ID—not a display name, email address, or phone number—as the stable reference connecting the player to match participation and historical statistics.
- Allow display names and contact details to change without changing the player ID or breaking historical links. Keep account identity data separate from public profile fields.
- Link manually entered, unclaimed match participants to the correct player ID when their identity is confirmed; handle duplicate-account merges with an auditable process that preserves match history.
- Represent match events such as fouls, free kicks, cards, and penalties with a consistent event structure, including event type, match time, involved players, and outcome when applicable.
- Store a player's match-specific position (striker, midfielder, defender, or goalkeeper) separately from captain status, so roles can change between matches.
- Store match location and timing alongside the match record.
- Design score and match-detail updates so they appear in the match stream in near real time and remain consistent with the recorded match data.

## Match Verification

- Track match verification status and retain an audit history of score and event changes, including who made them and when.
- Define a process for reviewing match details, recording supporting evidence, and handling disputes or reports of fake matches.
- Apply verification status consistently when calculating player statistics, rankings, and milestone rewards.

## Player Scoring and Rankings

- Define a transparent scoring model using relevant football performance data, with rules that can be explained to players.
- Account for player roles and match/game formats so the score is fair rather than rewarding only one type of contribution.
- Decide how to normalize scores for comparisons across matches and formats, and how individual and platform-wide rankings are calculated.
- Keep the underlying match statistics available so rankings can be reviewed and recalculated if the scoring model changes.
- Define milestone-based reward criteria using reliable match or season data (for example, reaching a set number of goals or matches played). Make thresholds clear and resistant to score manipulation.

## Live Streaming

- Current scope is live match-data updates, not live video. When a score or match detail is changed, publish the update to the match stream and viewer experience.
- Choose a real-time data delivery approach based on latency, audience scale, network reliability, operating cost, and privacy.
- Handle dropped connections and duplicate or out-of-order updates so the displayed match state stays correct.

## Microphone-Based Match Entry

- Explore speech recognition that converts spoken score or match-event updates into structured match data.
- Handle football-specific names and terms, and allow the user to review or correct uncertain recognition before it is saved.
- Consider audio privacy and avoid retaining recordings unless they are needed and the user has agreed.

## Privacy

- Design a privacy system that protects private information and prevents it from being exposed in public match, profile, or viewer experiences.
- Define who can access or share each type of data, especially for players, coaches, teams, and viewers.
- Provide profile visibility controls so players can manage which profile fields are public, team-visible, or private.
- Ensure private data is not used in public-facing statistics or AI insights without appropriate permission.

## Registration and Account Access

- Compare Google sign-in and phone-number OTP for ease of registration, account recovery, reliability, user access, and privacy.
- Keep account access secure and provide a recovery path if a user loses access to their Google account or phone number.

## Website and Mobile App Architecture

- Design the website and mobile app as connected clients of shared football services and data, with clear access permissions for public visitors, players, coaches, teams, and organizations.
- Keep match records and player/team profiles consistent across both surfaces; publish only fields allowed by profile and match privacy settings.
- Define which capabilities are public and read-only (such as match pages and scorecards) and which require authentication or a role (such as recording match events or managing a team).
- Plan website navigation and page responsibilities around the product areas in the notes, keeping routes understandable and avoiding duplicate or conflicting sources of data.