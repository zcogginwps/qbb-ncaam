# The flashing alerts

Settled 2026-10-30.

```
Close game  : within 5, under 3:00 left
Upset alert : favorite by more than 6 trailing, under 10:00 left
```

## Measure these in REAL time, not game time

This is the trap. Sampling every 15s of *game clock* says a close-game rule "fires on 21%
of games" - but that is a per-game lifetime rate, not what is on screen. The number that
decides whether a colour is wallpaper is **what share of the live board is lit at a given
instant**, which needs wall-clock stamps (ESPN puts one on every play).

A college game takes a median of **122 real minutes** for 40 minutes of play. The last
2:00 of game clock is **10.5%** of the broadcast, not the 5% a game-clock count implies.

Share of the live board flashing at any instant:

| rule | close alone | with upset alerts |
|---|---|---|
| within 3, under 2:00 (the original guess) | 2.5% | 4.8% |
| **within 5, under 3:00** | **4.5%** | **6.6%** |
| within 6, under 5:00 | 7.6% | 9.3% |

At within 3 / under 2:00 only **one** card flashed on a 20-game night, which is too thin
to be doing any work. The current rule puts ~2.6 cards on a 40-game board. Upset alert
sits at 2.75% on its own, so the two flashing tiers are balanced against each other.
A single flash lasts a median of ~4.7 real minutes.

## Shot clocks instead of minutes: tested, rejected

The idea: a minute late contains more basketball than a minute mid-game, because fouling
compresses possessions, so the reach curve should taper on possessions rather than on the
clock.

**The premise is true.** Scoring plays per game-minute, in close games:

| when | scoring plays / game-minute |
|---|---|
| first half | 8.0 |
| 10-5 left | 7.4 |
| 2:00-1:00 left | 9.6 |
| 1:00-0:30 left | 16.0 |
| last 0:30 | 57.0 |

**But the conclusion does not follow**, for two reasons.

1. Most of that inflation is **free throws** - every made foul shot is its own scoring
   event. The extra possessions are *purchased* by putting the leading team on the line.
2. The comeback odds, which already absorb all of that, collapse anyway. From 5 points
   down: **12.1%** with 3:00 left, **7.2%** at 2:00, **3.2%** at 1:00, **3.6%** at 0:30.
   Six shot clocks' worth of time is a real chance; two is not.

Also worth noting: shot clocks are just `seconds / 30`, a linear rescale of minutes. On its
own it changes nothing but constants. It would only differ by modelling the late
inflation - and the late inflation is exactly the part that does not help.

## The reach curve is already doing this correctly

Comeback odds along the Band 1 boundary (A between 0.9 and 1.1) are close to flat from the
midpoint of the game onward - 12.1% with 15-10 left, 11.6% with 10-5 left, 11.6% under
2:00. The first half sits higher (26.9%), which is deliberate: early games get the benefit
of the doubt.

For contrast, the same margin at different times is a completely different game:

| margin | 1st half | 10-5 left | under 2:00 |
|---|---|---|---|
| 3 | 38.4% | 32.9% | 15.6% |
| 5 | 33.5% | 19.8% | **5.6%** |
| 8 | 33.9% | 12.9% | 1.5% |
| 10 | 18.1% | 7.3% | 0.2% |

So "make 5 points always band 1" files a 5.6% game beside a 33.5% one. Zane went ahead
with it anyway, and on the numbers it is cheap: band 1 goes 62.9% -> 65.0% of the board
and its comeback rate 33.4% -> 32.5%. See `ordering.md` (`ALWAYS_REACH_MARGIN`).

Such a game also **flashes as a close game** independently, because the flash is about
what is worth watching right now and the band is about how reachable the game is. Two
different jobs, which is why they use different rules - and why a five-point game inside
3:00 would have been highlighted either way.

## ESPN's `situation` object: what is actually in it

Checked 2026-12-01 against 15 live D1 games. All 15 had a `situation`, so the comment that
used to sit above `trackRun` — that basketball gets no `situation` at all — was simply wrong.

What it contains is narrow: **`lastPlay` only.** No possession arrow, no shot clock, no team
fouls, no bonus. And `lastPlay` is a *scoring* play only about one time in five:

| last play seen | games |
|---|---|
| PersonalFoul | 3 |
| Steal | 2 |
| LayUpShot *(2 pts)* | 2 |
| Substitution | 2 |
| MadeFreeThrow *(1 pt)* | 1 |
| End Period, ShortTimeOut, OfficialTVTimeOut, Dead Ball Rebound, Defensive Rebound | 1 each |

So it cannot replace the run line. The football app's "say what just scored" fallback does
not port either: there, the line normally holds down-and-distance and went *blank* when ESPN
fell quiet, so naming the score was an improvement over nothing. Here the run line is absent
by default and only appears when something notable is happening — filling it with "Foul on
Cameron Holmes" would turn a signal into wallpaper.

`lastPlay.team.id` always matches one of the two competitor ids (13 of 15; the other two were
an End Period and a TV timeout, which carry no team). `scoreValue` is reliably the points of
the play: 2 for a layup, 1 for a free throw, 0 for everything non-scoring.

### The one thing worth taking: win probability

`lastPlay.probability` carries `homeWinPercentage`, `awayWinPercentage` and `tiePercentage`,
live, in the scoreboard feed itself — no extra request. It is absent at halftime and on plays
with no team, so anything using it must tolerate gaps. The full play-by-play curve is also
available at

```
https://sports.core.api.espn.com/v2/sports/basketball/leagues/{slug}/events/{id}/competitions/{id}/probabilities
```

(451 entries for one NBA game).

This matters most for the **other basketball leagues**, where there is often no betting line
to key an upset off: NCAA women's games are priced only 13% of the time and G League games 0%,
which kills all six spread-gated tints. Win probability is the natural line-free substitute —
"the team the model had at 80% is losing" instead of "the favourite laying more than 6 is
losing". Not needed here, where 99.7% of conference games are priced.

## How often both teams score inside one poll

Zero times in 255 poll intervals across 15 live games, sampled every 15s on 2026-12-01.

| interval | share |
|---|---|
| no score | 85% |
| exactly one team scored | 15% |
| **both teams scored** | **0%** |

This is the blind spot `trackRun` deliberately accepts, and the measurement says it costs
nothing. The run tracker needs no change on this account.

The tracker was also checked end to end the same night, against real scoring rather than demo
data: it tracked 14 of 15 live games, and run lines rendered correctly on the cards — "7-0 run
SYR" (Syracuse at Oklahoma, 9:19 of the 2nd) and "7-0 run HOF" (Hofstra at Saint Mary's). An
independent replica of the function run against the live feed confirmed an 8-0 Colorado State
run at 3:27 of the 2nd. Note that most runs happen in games the default chips filter out, so
reproducing this needs the All chip on.
