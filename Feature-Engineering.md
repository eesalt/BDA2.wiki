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


