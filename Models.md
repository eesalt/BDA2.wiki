# Models I tried:
* Random Forest
* Adaboost
* Logistic Regression
* Decision Tree
* In a moment of desperation I even tried a linear regression model with predictably bad results


# Performance measurement
* I measured performance by generating confusion matrixes for the models

# Initial results:
* Prior to pairing down most of the features
* First random forest model was really bad. Accuracy is 49.2%. 1014 predicted home wins, 576 predicted away wins. 
* Better off doing the opposite of the model's recommendations
* First logistic regression, decision tree, and Adaboost models were very poor

# Random forest performance improvements:
* I tried using the predict_proba method for probability calibration since it's predicting too many wins but I wasn't able to improve the accuracy with this method. 
* I reduced the model from the full list down to: 
  * diff_adj_FIP
  * diff_kwERA
  * bat_strikeout_diff
  * bat_double_diff
  * rolling_hits_diff
  * diff_outs_played
  * hits_earned_vs_allowed_rolling_diff
  * home_line
  * start_pitch_hits_allowed_diff
* I trained on non-2010 data and tested on 2010
* This improved the model performance
  * Accuracy: 56.9%
  * Precision: 61%
  * False Negative: 35.2%
  * Specificity: 46.7%

* But wait!
  * you won't see this model in my final
  * I realized that by testing on 2010 using training data from 2011 I introduced target leakage into my result since I'm using rolling metrics
  * I removed this and trained on pre 2012 and tested on 2012 and the model result dropped back down

* Random Forest accuracy improved to 54%, not as good as the target leakage model but better than where I started

