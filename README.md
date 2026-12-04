
# Premier League Match Prediction Using Poisson Regression

A quantitative football forecasting project that uses historical Premier League results, recent team performance, and statistical modelling to estimate match outcomes.

The model predicts expected goals, calculates win/draw/loss probabilities, and converts these probabilities into theoretical fair decimal odds.

## Project Overview

Football match outcomes are inherently uncertain. Rather than predicting a single winner with certainty, this project uses probabilistic modelling to estimate the likelihood of different outcomes.

The model combines historical Premier League results with current-season performance to account for both long-term team strength and recent form.

**Research Objective:** Investigate whether historical team performance and recent form can generate informative and well-calibrated match outcome probabilities.

## Data Sources

### Historical Premier League Data (2021/22–2025/26)

Historical match results are obtained from [Football-Data.co.uk](https://www.football-data.co.uk/).

The dataset includes:

- Home and away teams
- Full-time goals scored
- Full-time match results
- Match dates

### Current Season Data (2026/27)

Current-season match results are reconstructed from the [PL Catalogue GitHub repository](https://github.com/oladeeayo/pl-catalogue).

Although the original dataset contains player-level observations, this project uses the records to reconstruct team-level match results.

The model does not directly incorporate individual player statistics.

## Methodology

### 1. Data Processing

Historical and current-season datasets are cleaned and standardized into a consistent match-level format.

The data processing pipeline:

- Standardizes team names across datasets
- Reconstructs current-season fixtures
- Removes incomplete match results
- Checks match-level data consistency
- Orders historical observations chronologically

### 2. Feature Engineering

The model constructs pre-match features based on historical team performance.

These include:

- Recent goals scored and conceded
- Historical attacking and defensive performance
- Home and away performance
- Exponentially weighted recent form

Recent observations receive greater emphasis while older matches provide information about longer-term team strength.

Features are calculated using historical information available before the match being predicted.

### 3. Poisson Regression

The model estimates the expected number of goals scored by each team using regularized Poisson regression.

The goal distributions are:

- **Home goals: Gₕ ~ Poisson(λₕ)**
- **Away goals: Gₐ ~ Poisson(λₐ)**

Where:

- **λₕ** = Expected home goals
- **λₐ** = Expected away goals
- **Gₕ** = Actual home goals
- **Gₐ** = Actual away goals

The regression model uses a logarithmic link function:

**log(λ) = β₀ + β₁X₁ + β₂X₂ + ... + βₖXₖ**

Here, X represents a pre-match feature and β represents its estimated coefficient.

Regularization reduces sensitivity to noisy historical observations and helps control overfitting.

### 4. Match Outcome Probabilities

Assuming independent Poisson goal counts, the difference between home and away goals follows a Skellam distribution.

**Gₕ − Gₐ ~ Skellam(λₕ, λₐ)**

The model calculates three possible outcomes.

**Home Win**

P(Home Win) = P(Gₕ > Gₐ)

**Draw**

P(Draw) = P(Gₕ = Gₐ)

**Away Win**

P(Away Win) = P(Gₕ < Gₐ)

The three probabilities sum to 1.

### 5. Fair Decimal Odds

Predicted probabilities are converted into theoretical fair decimal odds.

**Fair Odds = 1 / P(Outcome)**

For example, if a team has a 50% predicted probability of winning:

**Fair Odds = 1 / 0.50 = 2.00**

These are model-implied fair odds without bookmaker margins.

## Model Evaluation

The model uses chronological training and testing to evaluate predictive performance on later matches.

Evaluation metrics include:

| Metric | Description | Preferred Direction |
|---|---|---|
| Mean Absolute Error (MAE) | Average absolute error in predicted goals | Lower |
| Log Loss | Evaluates match outcome probability estimates | Lower |
| Classification Accuracy | Percentage of correctly predicted match outcomes | Higher |

Chronological evaluation is important because football predictions must use only information available before kickoff.

Predictive reliability should be assessed over a sufficiently large sample of historical matches.

## Example Prediction

The following output was generated during development for an Arsenal home match against Tottenham.

### Arsenal vs Tottenham

| Metric | Arsenal | Tottenham |
|---|---:|---:|
| Expected Goals | 2.501 | 0.786 |
| Win Probability | 74.77% | 9.65% |
| Fair Decimal Odds | 1.34 | 10.36 |

**Draw Probability:** 15.59%

**Draw Fair Odds:** 6.41

**Most Likely Outcome:** Arsenal Win

These figures illustrate the model's output and are not a verified forecast for a specific upcoming fixture.

## Technologies Used

| Technology | Application |
|---|---|
| Python | Statistical modelling and data processing |
| pandas | Data cleaning and feature engineering |
| NumPy | Numerical computations |
| SciPy | Poisson and Skellam distributions |
| scikit-learn | Regularized Poisson regression and model evaluation |
| Jupyter Notebook | Interactive analysis and predictions |

## Running the Project


### 1. Clone the Repository

Clone this repository to your local machine:

```bash
git clone https://github.com/pradheep512/premier-league-poisson-model.git
```

Navigate into the project folder:

```bash
cd premier-league-poisson-model
```


### 2. Install Dependencies

Install the required Python libraries:

```bash
pip install pandas numpy scipy scikit-learn matplotlib jupyter
```

### 3. Open the Notebook

Open the Jupyter Notebook in VS Code or JupyterLab.

Ensure the current-season dataset is accessible. If necessary, place `player_data.csv` in the notebook's working directory.

Run the notebook cells sequentially to load data, construct features, and train the prediction model.

### 4. Generate Predictions

The notebook supports interactive team selection.

Example:

```text
Enter HOME team: Arsenal
Enter AWAY team: Spurs
```

The model returns:

- Expected goals for both teams
- Home-win probability
- Draw probability
- Away-win probability
- Theoretical fair decimal odds
- Most likely match outcome
- Five most likely scorelines

## Model Limitations

The model has several limitations:

1. **Independent Goal Distributions:** The model assumes home and away goal counts are conditionally independent.

2. **Player Availability:** Injuries, suspensions, and confirmed starting lineups are not directly incorporated.

3. **Data Freshness:** Predictions depend on the latest available match results.

4. **Promoted Teams:** Teams with limited Premier League history may have less reliable estimates.

5. **Model Calibration:** Predicted probabilities may require additional calibration and validation.

6. **Changing Team Strength:** Transfers, managerial changes, and tactical adjustments may cause historical relationships to become less predictive.

## Future Improvements

Potential research extensions include:

- Team-level expected goals (xG) and expected goals against (xGA)
- Stronger opponent-strength adjustments
- Expanded walk-forward backtesting
- Probability calibration analysis
- Dixon–Coles and bivariate Poisson goal models
- Comparison with historical bookmaker-implied probabilities
- Dynamic team ratings
- Injury and lineup adjustments

## Disclaimer

This project is intended for educational purposes and quantitative research.

Model-generated probabilities and fair odds are statistical estimates, not guaranteed outcomes or validated betting recommendations.
