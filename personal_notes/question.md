# Open Questions

## Player Identity

- Should registration support Google/Gmail sign-in, phone-number OTP, or both? Compare ease of use, reliability, account recovery, and access for players without a Google account or phone.
- What should be entered in the match list when a player does not have a profile?
- How should an unnamed player be uniquely identified later if they are not yet registered?
- Should the manually entered name be editable after the player's profile is created?
- If a player changes their display name, should old match pages show the current name or the name recorded at the time of the match?
- How should duplicate accounts be identified and safely merged without losing match history?
- Can a player have more than one position, and who assigns or confirms a player's position and captain status for each match?
- Which profile details should be public, visible only to a team, or private to the player?

## Football Match Events

- Which foul and free-kick details should be recorded (for example, fouling player, fouled player, event time, direct/indirect free kick, and outcome)?
- Who should enter or confirm these events during a match?
- Should related events such as yellow/red cards and penalties be recorded in the same event system?

## Organization

- How should organization profiles or accounts be verified?
- What organization details and documents are required for verification?

## Website Architecture

- Which website sections should be public, and which should require sign-in or connect to a player's/team's account?
- Which community categories and tools from the supplied cricket-site example are useful for a football-first platform?
- What should each page let players, coaches, teams, and general visitors understand or do?
- Which website features should be available on the mobile app too, and which should be website-only?

## Match Verification

- Who should be allowed to verify a match and confirm its score and events?
- What evidence should be accepted to confirm a match is genuine, and how should disputed or suspected fake matches be handled?
- Should unverified match data count toward player rankings, lifetime stats, or milestone rewards?

## Player Scoring and Rankings

- Which football actions and statistics should affect a player's score, and how much should each contribute?
- Should rankings be separated by player role, match format, age group, or competition level?
- How should players be compared across matches with different lengths, teams, or levels of competition?
- Which milestones should earn a reward (for example, goals scored or matches played), what should the thresholds be, and which badge or achievement should each milestone unlock?

## Live Streaming

- Who is allowed to update the score and match details, and should updates be reviewed before appearing in the match stream?
- What match timing should be recorded (for example, scheduled start, actual start, and match duration)?
- Should the microphone feature apply a recognized update immediately, or ask the user to confirm it first?
- Should spoken audio be processed on the device, or sent to a service for recognition?
