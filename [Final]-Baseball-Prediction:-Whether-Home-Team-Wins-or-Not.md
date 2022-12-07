# BACKGROUND
### * Finding the best combination of predictors that provide the best model performance.
### * I came across the temperature data from the boxscore table, that gave me the idea of looking into whether the temperature affects whether home team wins or away team.
### * There's also home_errors and away_errors variables that I want to see if they affect the result at all.

# Predictors selected from tables:
## boxscore
### game_id, temp, away_runs, away_errors, home_runs, home_errors
## game
### game_id, local_date
## team_pitching_counts
### game_id, local_date, team_id, plateApperance, (Hit/atBat) AS BA, Hit, Home_Run, Walk, Strikeout, Triple Play, Flyout, Grounded_Into_DP, Fan_interference, Field_Errors

# Full variable list 
## Number of variables: 
### [Home Team]
### [Away Team]
### [Difference]
## Method:
### Apply rolling 100 day concept 

# Reduced variables for model building 
## Methods:
### Removing some variables that are highly correlated with each other, for example 'Hits' and 'BA', which is calculated by (Hits / atBat)
### Removing variables that has p-value higher than 0.05 one by one 
### Removing variables that has the lowest random forest importance score one by one

# Something seems a bit weird…
## Game 175986 has the temperature record of 7882 degrees…
### Since there's only one game that has this impossibly high temperature, I removed the game before further analysis.

# Correlation Plot

# Logistic Regression Plot

# Distribution & Violin Plots

# Difference with Mean of Response

# Bin & Residual Plots

# Model Scores

# Conclusion 