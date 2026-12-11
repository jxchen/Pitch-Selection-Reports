What's included:
1) 2 Page Summary on creating the 4-State Simple Mixed Strategy Model tailored to each Pitcher's pitch cloud vs specific batter tendencies
2) Top 30 Worst Pitch Mixers in MLB and AAA, potential acquisition targets...this also has data on most exploitable hitters
3) Rays-specific pitch mix scouting reports
4) Post-Game Analysis for 2 Griffin Jax games
5) New Pitch Addition Ideas for MLB and AAA pitchers


Research Notes for those interested in more detail:

To simplify the mixed strategy into something that could actually be implemented on the field, I compressed the 12-state pitch count model into only 4 states:

Early (0-0, 1-0, 0-1, 1-1, 2-1)
2 Strike (0-2, 1-2, 2,2)
Behind (2-0, 3-0, 3-1)
Full (3-2)

In each state given a specific batter the algorithm determines which pitches are worth throwing and gives them equal weighting (way easier than 38% CU, 41% FC, 5% FF, etc).

For states when only 1 pitch is a standout, such as FF on 3-0, I added a 20% surprise factor to avoid exploitability.

This pitch model captures about 80% of the Runs/100 PA of the unrealistic "optimal" model.

I found little additional benefit in considering pitch sequencing or tunneling so I threw those parts out too. I think the simplicity and unpredictability gained from basic mixed strategy compensates for whatever benefit you get from sequencing. Pitch tunneling seems more of a player development problem.
