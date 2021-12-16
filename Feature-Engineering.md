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





