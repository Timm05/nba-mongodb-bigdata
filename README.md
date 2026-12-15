# nba-mongodb-bigdata
Final Project for Big Data Tools and Techniques

This project ingests around 20 seasons of NBA box-score data from 2003 to 2022 into MongoDB, cleans it and turns it into insights using the Medallion Architecture. Then the results are visualized in Tableau

## Dataset
[NBA games data](https://www.kaggle.com/datasets/nathanlauga/nba-games) by Nathan Lauga (Kaggle)
In the dataset it contains 5 csv files which are 'game_details.csv' which is the main one 'ranking.csv', 'games.csv', 'players.csv', and 'teams.csv'.
`game_details.csv` has 668,628 rows with 29 columns.

## Architecture
Bronze - raw data loaded as is into MongoDB
Silver - cleaned, typed, and de-duplicated
Gold - aggregation-pipeline results 
Take those results and put it in Tableau to make visualization.

## Data Cleaning (Silver)
Issues Found - Players who did not play (empty stats)
'MIN' stored as text for example: `34:21` and `24`,
Negative minutes
Duplicate player-game rows
Duplicate games
Games with no score
Bench players have an empty `START_POSITION`

Result: `silver_game_details.csv` has 558,658 rows with 30 columns. Which is around 100,000 less than the original raw data.

## Gold questions (MongoDB aggregation pipelines)
| Collection | Question | Pipeline stages used |
|---|---|---|
| `gold_three_point_trend` | How has 3-point shooting changed? | `$match`, two-level `$group`, `$project`, `$out` |
| `gold_home_advantage` | Is home-court advantage real? | `$group`, `$avg` |
| `gold_top_scorers` | Best career scorers since 2003 | `$group`, `$match`, `$sort`, `$limit` |
| `gold_player_efficiency` | Best all-around player (NBA Efficiency rating) | `$group` sums, arithmetic in `$project` (`$add`, `$subtract`, `$divide`) |

## Key findings
1. 3-point attempts more than doubled (14.9 → 35.2 per team game) while 3P% stayed at about 35–37%.
2. Home teams won about 60% of games in the 2000s, but only about 54–55% in the COVID seasons (2019-20, 2020-21).
3. Best all-around players by NBA Efficiency (PTS + REB + AST + STL + BLK − misses − turnovers, per game): Joel Embiid 29.5, LeBron James 29.0, Nikola Jokic 28.7.
4. Top scorers since 2003 (points per game): Kevin Durant 27.3, LeBron James 27.1, Kobe Bryant 27.0.

## nba_project.ipynb
This is the notebook that contains all of the code for the analysis and the use of the medallion architecture.

## Tools that were used in this Final
MongoDB, Python, Pandas, Pymongo, Tableau, and JuypterLab
