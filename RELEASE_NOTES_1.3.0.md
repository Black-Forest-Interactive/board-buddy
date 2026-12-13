# Board Buddy 1.3.0

## New
- **Extra battle points when starting a battle:** The start dialog now has a field for attacker and defender each, so cards that aren't modelled in the game yet can be accounted for. The points are added to the battle hand, and at least one card always stays in hand.
- **Spectator view for more than two players:** Players who aren't fighting stay in the lobby. There they see an "A vs B" card marked "Spectating" and can follow the battle, but can't trigger anything. The fighters' reserves stay hidden from them.

## Fixed
- **Chaos with three or more players:** Uninvolved players used to be pulled into every battle automatically and saw the attacker's data as their own.
- **Battle overwrite:** If a battle is already running, a second one can no longer be started and overwrite it.
- **City defender bonus:** The defender of a city now gets the intended 3 extra cards. Previously the bonus never applied, because the attacker calculation ran for both sides.
- **Stale display:** The battle and lobby views no longer overwrite newer data with an older response that arrives late.
- **Wrong opponent in the lobby:** The lobby now shows the actual opponent in the battle, not simply the first other participant.
- **Back to the lobby:** When no battle is active any more, the battle view returns to the lobby automatically.

## Security
- Only the attacker, the defender or the host can start a battle. Only the participants or the host can cancel or finish it.

## Technical
- Angular 22.2, Nx 23.2, vitest 5, `@ngxpert/hot-toast` 7.
- Micronaut 5.2, Gradle 9.8, Logback 1.6.5, Caffeine 3.3, Simple Java Mail 9.3.5.
- New tests for the battle hand calculation.

## Note on existing games
The city bonus changes how strong city defenders are compared with earlier versions. This affects battles started from this version on.
