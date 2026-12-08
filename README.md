# Premier League 2020/21: Who Scored, Who Created and Who Was Unlucky?

Player analysis of the 2020/21 Premier League season using 522 players with their goals, assists, expected goals and cards. It looks at who scored and created the most, who scored more or fewer goals than their chances deserved, which players and positions collect the most cards, and which teams scored more or less than expected.

## Executive Summary

- **Harry Kane (23 goals) and Mohamed Salah (22) led the scoring,** and both were close to what their chances were worth (22.2 and 20.3 xG). **Kane also led the assists (14)**, but from only 7.6 expected assists, so teammates finished his chances well.
- **Some players scored far more than their chances:** Son Heung-Min (+5.7 non-penalty goals above xG), Gareth Bale (+5.2) and Ilkay Gündogan (+4.0). **Others far fewer:** Timo Werner (-7.4), Jamie Vardy (-6.1) and Neal Maupay (-5.7).
- **Be careful with those gaps.** Across the 61 players with enough chances, the typical gap is 2.7 goals and 46% are more than 2 goals away from their xG. Over one season this is often luck.
- **The league scored less than its chances:** 972 goals from 1,044 xG (93%).
- **Midfielders are carded the most** (0.18 yellow cards per 90 minutes), then defenders (0.14), forwards (0.07) and goalkeepers (0.04), among players with one listed position and at least 900 minutes. Defenders got 19 of the 31 red cards in this group.
- **Teams score what they create** (team goals correlate 0.91 with team xG). Manchester City scored the most (77 goals). Tottenham (+8.2 goals above xG), Manchester United (+6.0) and Leicester (+4.9) beat their chances, while Brighton (-15.3), Sheffield United (-15.1) and Chelsea (-13.3) fell far short.

## Terms

- **xG (expected goals):** the chance that each shot becomes a goal, added up. A player with 10 xG took chances that should give about 10 goals.
- **xA (expected assists):** the same idea for passes: the xG of the shots a player's passes created.
- **npg / npxG:** non-penalty goals and non-penalty xG. Penalties are left out because they are easy goals taken by a few players.
- **Key pass:** a pass that leads straight to a shot.
- **Per 90:** a number divided by minutes played and multiplied by 90, so players with different playing time can be compared.

## Questions

| Question | Short answer |
|---|---|
| Who scored and created the most? | Kane (23 goals, 14 assists), Salah (22 goals), Fernandes (18 goals, 12 assists, most key passes with 95) |
| Who scored more or fewer goals than their chances? | Above: Son, Bale, Gündogan. Below: Werner, Vardy, Maupay. Mostly small gaps that can be luck |
| Which positions get the most cards? | Midfielders, then defenders (players with one listed position). Defenders get the most red cards |
| Which teams beat or missed their chances? | Above: Tottenham, Manchester United, Leicester. Below: Brighton, Sheffield United, Chelsea |

## Dataset

- **File:** `data/epl_player_stats_2020_21.csv`, one row per player, 522 players and 18 columns: player, team, games, minutes, position, goals, non-penalty goals, assists, shots, key passes, xG, npxG, xA, xGChain, xGBuildup, yellow and red cards. The column names match Understat's player tables.
- **Source:** a Kaggle dataset of 2020/21 Premier League player statistics. The original page could not be found again, so there is no link and no license information here.
- **Season:** 2020/21 (Kane 23 goals, Salah 22, Fernandes 18).
- **Players who changed clubs:** 8 players played for two clubs and have both clubs in one field. They scored 18 goals (1.9%), so they are in the player analysis and left out of the team analysis.
- **Positions:** the position text lists every position a player played, in alphabetical order, and "S" means a substitute appearance. The first letter is not the main position (for example Jordan Henderson and Fabinho are listed as "D M S"). 323 players have one listed position, 149 have two or three, and 50 only came on as substitutes. Position comparisons only use players with exactly one listed position.

## Tools

Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook

## Key Insights

### Top scorers and creators

![Top scorers](images/top_scorers.png)

| Player | Team | Goals | xG | Non-penalty goals |
|---|---|---|---|---|
| Harry Kane | Tottenham | 23 | 22.2 | 19 |
| Mohamed Salah | Liverpool | 22 | 20.3 | 16 |
| Bruno Fernandes | Manchester United | 18 | 16.0 | 9 |
| Son Heung-Min | Tottenham | 17 | 11.0 | 16 |
| Patrick Bamford | Leeds | 17 | 18.4 | 15 |

Bruno Fernandes took 9 of his 18 goals from the penalty spot.

![Top creators](images/top_creators.png)

Bruno Fernandes (12 assists from 11.5 xA) and Kevin De Bruyne (11 from 10.0) created chances that matched their results. Marcus Rashford (9 assists from 4.2 xA) and Jamie Vardy (9 from 5.1) had more assists than the chances they created. Per 90 minutes, Gareth Bale was the most productive (1.29 goals and assists, but in only 909 minutes), followed by Harry Kane (1.08).

### Finishing

![Finishing](images/finishing.png)

| Most goals above their chances | Non-penalty goals vs npxG | Most goals below their chances | Non-penalty goals vs npxG |
|---|---|---|---|
| Son Heung-Min | +5.7 | Timo Werner | -7.4 |
| Gareth Bale | +5.2 | Jamie Vardy | -6.1 |
| Ilkay Gündogan | +4.0 | Neal Maupay | -5.7 |
| Kelechi Iheanacho | +3.7 | Kevin De Bruyne | -4.6 |
| Danny Ings | +3.4 | Michail Antonio | -4.1 |

Only players with at least 5 npxG are compared (61 players). The typical gap is 2.7 goals and 46% of these players are more than 2 goals from their xG, so this is a list of names to watch, not proof of who finishes better.

### Discipline

![Yellow cards by position](images/yellow_cards_by_position.png)

Among the 199 regular players (at least 900 minutes) with one listed position, midfielders collect the most yellow cards per 90 minutes (0.18), then defenders (0.14), forwards (0.07) and goalkeepers (0.04). Defenders got 19 of the 31 red cards in this group (0.11 per 1,000 minutes, against 0.06 for midfielders). Only 22 forwards are in the group, so their rate is less certain. The 128 regular players with several positions are not in the comparison. John McGinn had the most yellow cards of all players (12), followed by Harry Maguire and Conor Gallagher (11 each).

### Teams

![Team goals and xG](images/teams_goals_xg.png)

Manchester City scored the most (77 goals, 2.0 a game), then Manchester United (68), Tottenham (66), Leicester and Liverpool (64 each). Sheffield United scored the least (18). Brighton had 482 shots, about the same as Aston Villa (483), but scored 39 goals against 49. Sheffield United were also the most carded team (70 yellow cards).

Team goals follow team chances closely (correlation 0.91 with xG and 0.79 with shots). Team totals add up the players' goals, so they miss own goals and the 8 players who moved clubs. Each team plays 38 games, so goals per game is goals divided by 38.

## Data Check

| Check | Result |
|---|---|
| Missing values | 0 |
| Duplicate players | 0 |
| Players with more games than 38 or more minutes than 3,420 | 0 |
| Non-penalty goals above total goals | 0 |
| Players without a goal | 48.9% |

## Limitations

- One season only, so most player differences cannot be separated from luck.
- xG and xA come from a model supplied with the data. A different model would give different numbers.
- Team totals miss own goals and 8 players who changed clubs (18 goals, 1.9%), and goals per game assumes 38 games for every team.
- The position field lists every position a player played, so the main position is not known. The card comparison by position only covers players with one listed position (199 of the 327 players with at least 900 minutes).
- The data has no information on opponents, match situation or the position played in each game, so a player's numbers say nothing about the quality of the teammates around him.

## Repository Structure

```
├── data/
│   └── epl_player_stats_2020_21.csv
├── notebooks/
│   └── epl_player_analysis.ipynb
├── images/
├── requirements.txt
└── README.md
```

## How to Run

1. Install the packages: `pip install -r requirements.txt`
2. Open the notebook: `jupyter notebook notebooks/epl_player_analysis.ipynb`
3. Click Kernel, then Restart & Run All. The notebook reads `../data/epl_player_stats_2020_21.csv` and saves the charts to `../images/`.

The outputs are already saved in the notebook, so it can be read on GitHub without running it.
