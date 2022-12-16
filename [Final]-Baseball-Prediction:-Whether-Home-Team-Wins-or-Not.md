# Final Project Instruction
- This project is built with docker container.
- The report will be available in 'src/hw5' folder with the analyzer result and random forest variable importance ranking for all predictors; and for reduced variable list that provides the best performance, the model scores and its random forest variable importance ranking will be generated at the bottom of the report.html file. 

# BACKGROUND
- [Disclaimer] I had tried as many different combination of predictors as I could, but the model score still has lots of room to improve.
- Finding the best combination of predictors that provide the best model performance.
- I came across the temperature data from the boxscore table, that gave me the idea of looking into whether the temperature affects whether home team wins or away team.
  - Article about how weather affects baseball games: https://www.foxweather.com/lifestyle/weather-baseball-mlb-opening-day

# Predictors selected from tables:
### boxscore
game_id, temp, winner_home_or_away
### game
game_id, local_date
### team_pitching_counts
game_id, local_date, team_id, plateApperance, (Hit/atBat) AS BA, Hit, Home_Run, Walk, Strikeout, Triple Play, Flyout, Grounded_Into_DP, Fan_interference, Field_Errors, win, Double_Play, Sac_Fly

# Full variable list 
- Number of variables: 55
- Rolling day concept applied, with testing done on 14, 30, 60, 75, 90, 100 days, and 60 day seems to be performing better. 
### [Home Team]
"r_home_PA", "r_home_BA", "r_home_H", "r_home_HR", "r_home_HR9", "r_home_BB", "r_home_BB9", "r_home_K", "r_home_K9", "r_home_KBB", "r_home_TP", "r_home_Flyout", "r_home_GIDP", "r_home_FI", "r_home_FE", "r_home_SF", "r_home_DB", "home_WP"
### [Away Team]
"r_away_PA", "r_away_BA", "r_away_H", "r_away_HR", "r_away_HR9", "r_away_BB", "r_away_BB9", "r_away_K", "r_away_K9", "r_away_KBB", "r_away_TP", "r_away_Flyout", "r_away_GIDP", "r_away_FI", "r_away_FE", "r_away_SF", "r_away_DB", "away_WP"
### [Difference]
"r_diff_PA", "r_diff_BA", "r_diff_H", "r_diff_HR", "r_diff_HR9", "r_diff_BB", "r_diff_BB9", "r_diff_K", "r_diff_K9", "r_diff_KBB", "r_diff_TP", "r_diff_Flyout", "r_diff_GIDP", "r_diff_FI", "r_diff_FE", "r_diff_SF", "r_diff_DB", "r_diff_WP"
### [Other]
"temp"

# Data
- This project is using the baseball.sql dataset provided my Dr. Pierret. 
- Something seems a bit weird… Game 175986 has the temperature record of 7882 degrees…
- Since there's only one game that has this impossibly high temperature, I removed the game before further analysis.
- "WP": Winning Percentage with rolling 100 day applied 
  - Reference: https://www.mlb.com/glossary/standard-stats/winning-percentage
- On December 7th 2022, I realized that my rolling way in sql file was not correctly done, so I updated my code and re-started all the testing and modeling building for the new data. 

# Model Building
### Models:
- Random Forest Classifier
- Logistic Regression
- Decision Tree Classifier
- Gaussian Naive Bayes
- Gradient Boosting Classifier
- K Neighbors Classifier
- SVC
- Quadratic Discriminant Analysis

# Correlation Plot
![](https://github.com/hsinlingchen/bda602/blob/3c3880f476fb7490aabdf02741fcf6a9093cd675/src/fig/Screen%20Shot%202022-12-12%20at%2011.17.03%20PM.png)
# Logistic Regression Plot
- 'r_home_WP' example
![](https://github.com/hsinlingchen/bda602/blob/3c3880f476fb7490aabdf02741fcf6a9093cd675/src/fig/Screen%20Shot%202022-12-12%20at%2011.27.34%20PM.png)
# Distribution & Violin Plots
- 'r_home_WP' example
![](https://github.com/hsinlingchen/bda602/blob/3c3880f476fb7490aabdf02741fcf6a9093cd675/src/fig/Screen%20Shot%202022-12-12%20at%2011.27.15%20PM.png)
![](https://github.com/hsinlingchen/bda602/blob/3c3880f476fb7490aabdf02741fcf6a9093cd675/src/fig/Screen%20Shot%202022-12-12%20at%2011.27.25%20PM.png)
# Difference with Mean of Response
- 'r_home_WP' example
![](https://github.com/hsinlingchen/bda602/blob/3c3880f476fb7490aabdf02741fcf6a9093cd675/src/fig/Screen%20Shot%202022-12-12%20at%2011.27.49%20PM.png)
# Bin & Residual Plots
- Pair: r_home_WP and r_away_KBB
![](https://github.com/hsinlingchen/bda602/blob/ad5757d70d7a8e2081844b35b3f33af76f885627/src/fig/Screen%20Shot%202022-12-12%20at%2011.38.05%20PM.png)
![](https://github.com/hsinlingchen/bda602/blob/ad5757d70d7a8e2081844b35b3f33af76f885627/src/fig/Screen%20Shot%202022-12-12%20at%2011.38.17%20PM.png)

# Model Building
### I tested 80/20 and 70/30 train/test split, 70/30 provided higher accuracy score; therefore, the model building part is using 70/30 split.
- All Predictors
  - The best score was **51.19%** with **K Neighbors Classifier**.
- Top Ten Most Important on RF VarImp List
  - The best score was **51.02%** with **Decision Tree Classifier**.
  - Predictors: "r_diff_WP", "r_home_WP", "r_diff_DP", "r_away_KBB", "r_diff_PA", "r_diff_KBB", "r_diff_SF", "r_away_DP", "r_diff_BA", "r_diff_K9" 
- Removing some variables that are highly correlated with each other, for example 'Hits' and 'BA', which is calculated by (Hits / atBat), cutoff at 0.9.
  - The best score was **51.27%** with **Gradient Boosting Classifier**. 
  - Predictors removed: 'r_home_H', 'r_home_HR', 'r_home_BB', 'r_home_K', 'r_away_H', 'r_away_HR', 'r_away_BB', 'r_away_K', 'r_away_Flyout', 'r_diff_H', 'r_diff_HR', 'r_diff_BB', 'r_diff_K',
- Removing variables that has p-value higher than 0.05 one by one.
  - The best score was **52.72%** with **K Neighbors Classifier**.
  - The predictors **removed** are 'r_away_TP', 'r_home_FI', 'r_away_FE', 'r_home_HR9', 'r_home_HR', 'r_diff_FI', 'r_diff_DP'.
- Removing all variables that have 0 variable importance rate.
  - The best score was **51.04%** with **Gradient Boosting Classifier**.
  - The predictors that were dropped were r_away_PA, r_away_TP, r_home_HR9, r_home_BB, r_home_K9, r_home_BB9, r_diff_TP, r_home_K, r_home_DP, r_home_FI, and r_diff_BB.
- Removing variables that have the lowest random forest importance score one by one.
  - The best score was **52.25%** with **Random Forest Classifier**.
  - The predictors included are 'r_diff_WP', 'r_home_WP', 'r_diff_DP', 'r_away_KBB', 'r_diff_PA', 'r_diff_KBB', 'r_diff_SF', 'r_away_DP', 'r_diff_BA', 'r_diff_K9', 'r_diff_K', 'r_away_GIDP', 'r_diff_H', 'r_away_FI', 'r_diff_GIDP', 'r_diff_HR', 'r_home_GIDP', 'r_home_BA', 'r_home_KBB', 'r_away_BA', 'r_away_FE', 'r_diff_FE', 'r_away_H', 'r_diff_HR9', 'r_diff_FI', 'r_away_HR9', 'r_home_PA', 'r_home_SF', 'r_away_K9'. 
- Only using differenced variables.
  - The model scores overall aren't performing as good, even with dropping variable one by one, still weren't giving me a good performance. The top score I got was about **50.6%** with **Decision Tree Classifier**.
  - Dropping one variable at once with the lowest p-value, the best score is **51.57%** with **Quadratic Discriminant Analysis**, including "r_diff_BA", "r_diff_H", "r_diff_K", "r_diff_K9", "r_diff_KBB", and "r_diff_WP".
- Using predictors that have the highest weighed difference with mean of response, cut off at 0.000045
  - The best scores is **51.07%** with **Quadratic Discriminant Analysis**.
  - The predictors are "r_home_Flyout", "home_WP", "r_away_FE", "away_WP", and "r_diff_runs".
- Adding the variable pairs that have the highest weighted difference with mean of response
  - The best score is **51.91%** with **Random Forest Classifier**.
  - Predictors: 'r_home_WP', 'r_away_KBB', 'r_home_Flyout', 'r_away_WP', 'r_diff_WP', 'r_away_H', 'r_diff_H','r_diff_K', 'r_diff_K9'
- Others: I've tried running model selection with RFE, but it was not providing good enough results for comparison. I've decided to remove this step from my code completely. 

# Conclusion 
- Unfortunately, the temperature variable doesn't seem to affect much on whether the home team will be winning the game on the game day. 
- The best score I could get is 52.72% after trying as many different combination of variables as I could, with the highly correlated variables removed first, and not removing anything and directly dropping variables from the full list, for example. However, I would like to explore more on better feature selection method or more and better variables available, and hopefully I can get a better model score in the future. 

# Presentation Slides [12/06/2022 Version]
https://docs.google.com/presentation/d/1BMXE86QfzmGlY3yP_M3U4AepqfarOnmFoMZk_z64JVI/edit?usp=sharing 

# References
- https://stackoverflow.com/questions/24458163/what-are-the-parameters-for-sklearns-score-function
- https://stackoverflow.com/questions/43838052/how-to-get-a-non-shuffled-train-test-split-in-sklearn
- https://regenerativetoday.com/four-popular-feature-selection-methods-for-efficient-machine-learning-in-python/
- https://stackoverflow.com/questions/45346550/valueerror-unknown-label-type-unknown
- https://stackoverflow.com/questions/47942417/valueerror-unknown-label-type-continuous-when-applying-random-forrest
- https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.binned_statistic.html
- https://stackoverflow.com/questions/51828828/given-the-scipy-stats-binned-statistic-function-how-to-work-with-diferent-si
- https://www.naukri.com/learning/articles/feature-selection-in-machine-learning-python-code/