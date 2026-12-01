# NFL Team Rankings

This project combines the season score files in `Season_Scores/` and ranks NFL teams using completed games from the 2020 season through the latest available 2026 results. The analysis is implemented in [`best_team.ipynb`](best_team.ipynb).

The notebook produces two rankings:

- **All teams:** all 32 teams ranked with Super Bowl wins included.
- **No-title teams:** teams that did not win a Super Bowl in the 2020-2026 data window. The current data produces a list of 27 teams.

These are rankings of the specified data window, not a claim about a team's entire franchise history or the completed 2020-2029 decade. The 2026 season is partial; only games with final scores are included.

## Data Preparation

1. Python's `glob` and `os` modules locate every CSV file in `Season_Scores/`.
2. Pandas reads the files and concatenates them into one DataFrame.
3. Games are restricted to seasons 2020-2026. Rows marked as `BYE`, `Clinched Playoffs`, or `TBD` are removed, as are Hall of Fame, preseason, and Pro Bowl games.
4. Only rows with a `FINAL` game status and valid team names and numeric scores are retained.
5. The 2026 Arizona team code `AZ` is changed to `ARI` to match earlier seasons and avoid counting Arizona twice.
6. Each remaining game is expanded into two team-game records, one from each team's perspective. Wins and losses are determined by comparing the team's score with its opponent's score.

The filtering starts from the notebook's `combined_df_filtered` DataFrame, so the two rankings use the same completed-game dataset.

## Metrics

- **Wins and losses:** Counted for each team across included games.
- **Win percentage:** Team wins divided by its included games.
- **Super Bowl appearances:** Counted when a team appears in a completed game whose `Week` contains `SUPER BOWL`.
- **Super Bowl wins:** The winner of each such game is determined by comparing the final scores.
- **Average quality of wins:** For every win, the opponent's win percentage in that same season is calculated from the included games. The metric is the average of those opponent win percentages across the team's wins. For the partial 2026 season, it uses games completed so far.

## Scoring and Ranking

Each metric is normalized by dividing a team's value by the highest value for that metric in the ranking's comparison group. Scores are therefore relative to the other teams and can change when the input data changes.

### All-Team Score

```text
4.5 × (team Super Bowl wins / maximum Super Bowl wins)
+ 2.0 × (team Super Bowl appearances / maximum appearances)
+ 2.5 × (team win percentage / maximum win percentage)
+ 0.5 × (team average quality of wins / maximum average quality of wins)
```

Teams are sorted by score, then by Super Bowl wins, Super Bowl appearances, and win percentage, all descending. The weights sum to 9.5 even though the displayed column is labeled `Score / 10`; the formula does not rescale the result to use all ten points.

### No-Title Score

First, any team that won a Super Bowl in the 2020-2026 data window is excluded. Super Bowl wins do not contribute to this cohort's score. The remaining teams are scored as follows, with each metric normalized against the remaining cohort:

```text
2.5 × (team Super Bowl appearances / maximum appearances)
+ 4.0 × (team win percentage / maximum win percentage)
+ 3.5 × (team average quality of wins / maximum average quality of wins)
```

Teams are sorted by score, then by Super Bowl appearances and win percentage, all descending. The score weights sum to 10.

## Outputs

The notebook prints the complete ranked table and plots a horizontal bar chart for each ranking. The all-team output contains 32 teams; the no-title output contains each team that has not won a Super Bowl in the data window.

To reproduce the analysis, open `best_team.ipynb` in VS Code or Jupyter and run the notebook from top to bottom with the project directory as the working directory.

## Tools Used

- **Python 3** for the notebook workflow.
- **Pandas** for CSV loading, filtering, team-game transformations, aggregation, and scoring.
- **Matplotlib** for ranking charts.
- **Python standard library (`glob`, `os`)** to locate and load the season CSV files.
- **Jupyter Notebook in VS Code** to execute and display the analysis.

All input data is read from the local `Season_Scores/` folder; the notebook does not use a predictive model or an external data API.
