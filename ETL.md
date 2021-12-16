# Tools used:

Extract and transformation is done in SQL, specifically MariaDB (because it's open-source and free)

The data was loaded into python using SQLAlchemy


# Tranformation Details:

## Pitching stats
* Rolling games table with self join on game
* * Pulls game_id, prior_game_id for all games in last x days
* Pitcher_counts_rolling table
* * Self join with pitcher_counts
* * Sums metrics from pitcher counts by game_id and pitcher
* * Built on rolling games table

## Batting stats
* Batter_counts_consolidated table
* * Summed selected metrics grouped by game and team (more on this later)
* Batter_counts_rolling table
* * Sums metrics grouped by game and team again
* * Also built on rolling games table

## Metrics are joined together using one giant, hideous view
* Speed is a problem
* Indexes added for optimization on all intermediate tables on game_id field (and sometimes team_id as well)
* One hideous view built on top of them
* Script runs in a few minutes (~10ish)
* Doesn’t include load to python time (view vs table)



