# A series of unfortunate features
* Timeline of errors and malpractice outlined below
* I used all inner joins in my final model which led to some cartesian joins and bad joins
* I used a field from pregame odds which obviously introduced some target leakage and led to an unbelievably good model
* My pregame odds join was too narrow on pregame odds id so I ended up with too few games
* I initially relied on the pitcher_stat table which was incomplete and left me with only 1800 games. 

# SQL design - pros and cons
* Pros
* * Adjustment of rolling period is easy
* * Performs decently quickly

* Cons
* * Large view is borderline unmanageable
* * Troubleshooting data issues difficult
* * Restrictive joins require extensive testing
* * Home and away teams require separate joins to intermediate tables
* * Starting pitcher requires separate join to intermediate table

# Features - “strategy”
* Arrogance - I started by trying to take a completely uneducated approach operating under the assumption that I might be able to come up with something unique
* Based on a tip from a knowledgeable party (dafrenchyman) I focused on starting pitcher and ignored the rest
* Based off of my memory of a scene in moneybag I grouped batters by team and included no individual level detail
* I initially included metrics for home and away teams individually
* Eventually I combined home and away metrics into difference metrics which you'll see in the final models with "diff" in the feature name

# Interesting yet bad features
* I tried using a simple game temperature feature but it was consistently low in feature importance
* I tried game temperature vs prior game temperature (home team - away team). My thought here was that a the team with the larger change in temperature might perform worse. It might be correlated with travel which I also felt would have a negative impact. Poor performance, however
* I tried calculating the game temperature difference from 72. I thought that maybe home teams might perform better in more extreme weather but I was mistaken
* I tried messing around with game temp difference from 72, making it boolean based on whether it was > 20 degrees - still terrible
* I tried a squared temp difference. The thought here was that I would exaggerate the larger values thus placing extra emphasis on the games in really poor weather. Still terrible. 
* Temperature metrics consistently appeared at the bottom of the brute force mean of response tables

# More bad features
* Home team's winning streak. I thought this would matter since I figured it was kind of the home team's game to lose since they win 55% of the time
* I created a metric comparing the home team streak vs the away team streak. Consistently low feature importance. 
* The only features that these streak-based features outperformed were the temperature-based features I outlined above.

# Even more bad features!
* Pitcher rest - I thought that rested pitchers would perform better. They probably do but I couldn't get a good metric to work
* Home pitcher's days since last pitch (capped at 3) - away pitcher's days since last pitch (capped at 3)

`       case when away.DaysSinceLastPitch > 2 then 3`
           `else away.DaysSinceLastPitch end as starting_pitcher_rest_dif_capped`
* unfortunately when looking at the distribution plot it became clear there was just too much concentration around 1 day of rest for it to really mean anything
* the bad features had very low correlation with any of the good features as shown in the correlation table

# More features - some a bit better
* I finally gave up on trying to make my own features and I began looking to the inter webs for help
* (Hits - field errors) / at bats (earned hits)
* * I tried this rolling for the last 200, 100, 25, 15, 10 days
* * I tried this for home and away separately. I then combined them by taking the difference
* Earned hits vs allowed hits
* * Similar to the above but I included hits allowed
* * I tried this rolling for the last 200, 100, 25, 15, 10 days
* * I tried this for home and away separately. I then combined them by taking the difference
* Doubles per plate appearance
* * I tried this rolling for the last 200, 100, 25, 15, 10 days
* * I tried this for home and away separately. I then combined them by taking the difference

# Despair and attempts at improvement
* I changed all my pitcher stats to divide by either outs or innings played to make direct comparisons more accurate
* I compared 10, 15, 25, 100 day rolling with 200 day rolling for all features
* I eventually settled on a 10 day rolling
* Due to my design the rolling period applies to all features
* It runs the quickest and is also the most accurate
* I removed squared metrics comparing the difference between home and away. This was removing the sign (positive or negative) of the number which indicated whether it skewed home or away and thus made it useless. I had tried squaring many metrics and removed all the squaring, even for the temperature metrics where it theoretically could have remained
* I paired down the features using the correlation, diff with mean of response, feature importance, etc.
* Unfortunately, my models still stink - it turns out this gambling thing is tough

# Better features!
* Swallowed my pride and turned to sabermetrics for advice
* kwERA
* * this was intended to be a good predictor of future ERA
* * 5.4 - (12*((strikeouts - walks allowed) / plate appearances
* FIP (altered slightly)
* * Also supposedly a good predictor of future performance according to some shady blog I found - why not try it out?
* * 13 * home runs + 3 * (walks allowed + hit by pitch) - 2 * strikeouts / outs played 
* * I substituted outs played for innings played
* I settled on a comparison between home and away for the starting pitcher but I also looked at home and away individually



