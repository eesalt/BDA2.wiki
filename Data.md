Dataset: MLB baseball data from 2007-2012 recording games and metrics associated with those games like batting, pitching, odds, game times, temperatures, teams, records, etc. 

Response variable: HOME_TEAM_WINS
This is built off boxscore table’s winner_home_or_away field with case statement

`CASE WHEN b.winner_home_or_away = "H" then 1 else 0 END as HOME_TEAM_WINS`

Tables used for this project:
* Game
* Pitcher_counts,
* Boxscore
* Team_streak
* Team_game_prior_next
* pregame_odds
