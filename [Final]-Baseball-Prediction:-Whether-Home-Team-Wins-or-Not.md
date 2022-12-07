# BACKGROUND
- Finding the best combination of predictors that provide the best model performance.
- I came across the temperature data from the boxscore table, that gave me the idea of looking into whether the temperature affects whether home team wins or away team.
- There's also home_errors and away_errors variables that I want to see if they affect the result at all.

# Predictors selected from tables:
### boxscore
game_id, temp, away_runs, away_errors, home_runs, home_errors
### game
game_id, local_date
### team_pitching_counts
game_id, local_date, team_id, plateApperance, (Hit/atBat) AS BA, Hit, Home_Run, Walk, Strikeout, Triple Play, Flyout, Grounded_Into_DP, Fan_interference, Field_Errors

# Full variable list 
## Number of variables: 52
### Rolling 100 day concept applied
### [Home Team]
"r_home_PA", "r_home_BA", "r_home_H", "r_home_HR", "r_home_HR9", "r_home_BB", "r_home_BB9", "r_home_K", "r_home_K9", "r_home_KBB", "r_home_TP", "r_home_Flyout", "r_home_GIDP", "r_home_FI", "r_home_FE", "r_home_runs", "r_home_errors"
### [Away Team]
"r_away_PA", "r_away_BA", "r_away_H", "r_away_HR", "r_away_HR9", "r_away_BB", "r_away_BB9", "r_away_K", "r_away_K9", "r_away_KBB", "r_away_TP", "r_away_Flyout", "r_away_GIDP", "r_away_FI", "r_away_FE", "r_away_runs", "r_away_errors"
### [Difference]
"r_diff_PA", "r_diff_BA", "r_diff_H", "r_diff_HR", "r_diff_HR9", "r_diff_BB", "r_diff_BB9", "r_diff_K", "r_diff_K9", "r_diff_KBB", "r_diff_TP", "r_diff_Flyout", "r_diff_GIDP", "r_diff_FI", "r_diff_FE", "r_diff_runs", "r_diff_errors"
### [Other]
"temp"


# Reduced variables for model building 
### Methods:
- Removing some variables that are highly correlated with each other, for example 'Hits' and 'BA', which is calculated by (Hits / atBat)
- Removing variables that has p-value higher than 0.05 one by one 
- Removing variables that has the lowest random forest importance score one by one
- Only using differenced variables
  - The model scores overall aren't performing as good, even with dropping variable one by one, still weren't giving me a good performance. The top score I got was about 50.9%.



# Something seems a bit weird…
- Game 175986 has the temperature record of 7882 degrees…
- Since there's only one game that has this impossibly high temperature, I removed the game before further analysis.

# Correlation Plot

# Logistic Regression Plot

# Distribution & Violin Plots

# Difference with Mean of Response

# Bin & Residual Plots

# Model Scores
## All Predictors

## Top Ten Most Important on RF VarImp List

## Removed high correlated variables, cutoff at 0.9



# Conclusion 

# Presentation Slides [12/06/2022 Version]
https://docs.google.com/presentation/d/1BMXE86QfzmGlY3yP_M3U4AepqfarOnmFoMZk_z64JVI/edit?usp=sharing 